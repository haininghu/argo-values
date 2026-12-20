# Bug reports

Bugs identified during the pre-production review of `argo-values`. The existing test suite and `golangci-lint` pass; these issues are not covered by the current tests.

## Prioritized Overview

| ID | Prio | Type | Short title | Status |
|----|------|------|-------------|--------|
| BUG-01 | High | Bug | Docker image `CMD ["--help"]` leaks into the CMP sidecar | Open |
| BUG-02 | High | Bug | Helm chart dependency and `copy-cmp-server` versions are inconsistent | Open |
| BUG-03 | Medium | Bug | Watch reconnect backoff never grows beyond 1 second | Open |
| BUG-04 | Medium | Bug | `RefreshApplication` does not retry non-timeout network errors | Open |
| BUG-05 | Medium | Bug | Env placeholder regex spans newlines and swallows valid placeholders | Open |
| BUG-06 | Medium | Bug | Env key collisions after sanitization are non-deterministic | Open |
| BUG-07 | Low | Bug | `watch` ignores `plugin.parameters` precedence over `plugin.env` | Open |
| BUG-08 | Low | Bug | Startup race suppresses refreshes for changes in the first flush window | Open |
| BUG-09 | Low | Documentation | Documented file mode `0644` does not match actual behavior | Open |

## BUG-01: Docker image `CMD ["--help"]` leaks into the CMP sidecar

- **Severity:** High
- **Status:** Open
- **Area:** `Dockerfile`, `charts/argo-values/values.yaml`, `docs/getting-started.md`, `docs/local-testing.md`
- **Summary:** The image defines `ENTRYPOINT ["argo-values"]` and `CMD ["--help"]`. The repo-server sidecar overrides only `command: [/custom-tools/argocd-cmp-server]` and does not set `args`. Kubernetes therefore keeps the image `CMD` and runs `/custom-tools/argocd-cmp-server --help`.
- **Impact:** The CMP sidecar prints help and exits instead of serving the plugin, causing a CrashLoopBackOff or an unusable plugin installation.
- **Reproduction:** Build the Docker image, deploy the repo-server sidecar snippet from `docs/getting-started.md` or the Helm chart values, and inspect the container arguments/logs. The container receives `--help` as an argument.
- **Fix direction:** Remove `CMD ["--help"]` from the Dockerfile (running `argo-values` without a subcommand already shows help), or explicitly set `args: []` in every manifest that overrides `command`.
- **Acceptance criteria:** The repo-server sidecar starts `argocd-cmp-server` without extra arguments when deployed via the documented manifests and Helm chart; a regression test or manifest check covers the absence of inherited `--help`.

## BUG-02: Helm chart dependency and `copy-cmp-server` versions are inconsistent

- **Severity:** High
- **Status:** Open
- **Area:** `charts/argo-values/Chart.yaml`, `charts/argo-values/Chart.lock`, `charts/argo-values/charts/`, `charts/argo-values/values.yaml`
- **Summary:** `Chart.yaml` requires `argo-cd` version `9.7.1`, while the existing `Chart.lock` and bundled `argo-cd-9.4.15.tgz` are version `9.4.15` (appVersion `v3.3.4`). In addition, `values.yaml` pins the `copy-cmp-server` image to `quay.io/argoproj/argocd:v3.3.2`, which matches neither the bundled nor the declared Argo CD version.
- **Impact:** `helm dependency build` fails because `Chart.lock` is out of sync with `Chart.yaml`; if the chart is installed with the bundled dependency, `argocd-cmp-server` and the repo-server run mismatched versions, violating the documented compatibility requirement and potentially breaking plugin execution.
- **Reproduction:** Compare `charts/argo-values/Chart.yaml` with `Chart.lock` and the bundled chart metadata; run `helm dependency build` on a copy of the chart; compare the `copy-cmp-server` image tag with the `appVersion` of the bundled Argo CD chart.
- **Fix direction:** Update `Chart.lock` and the vendored chart to the intended Argo CD version, and derive or align the `copy-cmp-server` image tag with the deployed Argo CD chart version instead of hardcoding a stale tag.
- **Acceptance criteria:** `Chart.yaml`, `Chart.lock`, the vendored chart, and the `copy-cmp-server` image tag all reference a consistent Argo CD version; `helm dependency build` succeeds.

## BUG-03: Watch reconnect backoff never grows beyond 1 second

- **Severity:** Medium
- **Status:** Open
- **Area:** `internal/kubernetes/watcher.go`
- **Summary:** In `watchResource`, `failures` is reset to `0` after every successful `List`, before `Watch` is attempted. When `Watch` fails, `backoff(failures)` is always called with `0`; when a watch channel closes, `backoff(0)` is called as well. The exponential backoff from 1 s to the 30 s cap is therefore never reached for watch errors.
- **Impact:** If the API server's watch endpoint fails while `List` still succeeds, the watcher retries every second indefinitely, increasing load on the API server instead of backing off as documented in `docs/operations.md`.
- **Reproduction:** Simulate a client whose `List` succeeds but whose `Watch` always returns an error; observe that retries occur every 1 s rather than increasing to 2 s, 4 s, and so on.
- **Fix direction:** Only reset the failure counter after a watch has successfully started, and track watch reconnect attempts separately from list failures so both follow the documented exponential backoff.
- **Acceptance criteria:** Repeated watch failures delay retries exponentially from 1 s up to 30 s; tests cover persistent watch failures and channel-close reconnects.

## BUG-04: `RefreshApplication` does not retry non-timeout network errors

- **Severity:** Medium
- **Status:** Open
- **Area:** `internal/kubernetes/client.go`
- **Summary:** `isRetryableRefreshError` treats a `net.Error` as retryable only when `netErr.Timeout()` is true. Common transient network errors such as connection refused, connection reset, or temporary DNS failures are not timeouts, do not match an `apierrors` predicate, and therefore return `false`. Additionally, the 10-second context is shared across all retry attempts, so a single full timeout prevents further retries.
- **Impact:** Transient network failures during application refresh are not retried, contrary to the documented retry behavior in `docs/operations.md`; a slow first attempt consumes the whole retry budget.
- **Reproduction:** Use a fake dynamic client that returns a wrapped `net.OpError`/`url.Error` without a timeout (e.g. connection refused) and verify that `RefreshApplication` makes only one attempt; or let the first patch hang until the context deadline and observe that no second attempt can run.
- **Fix direction:** Treat network errors as retryable regardless of `Timeout()`, and use a per-attempt timeout context or a separate backoff deadline so retries remain possible after one attempt times out.
- **Acceptance criteria:** Non-timeout network errors trigger the configured retry attempts; timeouts are retried within the configured limits; unit tests cover both cases.

## BUG-05: Env placeholder regex spans newlines and swallows valid placeholders

- **Severity:** Medium
- **Status:** Open
- **Area:** `cmd/argo-values/init.go`
- **Summary:** `envPattern` is `\$\{([^}]+)\}`, where `[^}]` also matches newlines and additional `${` sequences. An unclosed `${` in any processed file matches everything up to the next `}`, potentially consuming valid placeholders in between. Those inner placeholders are not substituted.
- **Impact:** Charts containing shell scripts, JavaScript, Go templates, or similar files with a stray `${` may render incorrectly and emit misleading "unknown key" warnings, because valid `${VAR}` placeholders between the stray `${` and the next `}` are skipped.
- **Reproduction:** Create a file containing `"${broken\n${CPU}"` plus an env map with `CPU=123m` and run `init`. The output remains unchanged and `${CPU}` is not replaced.
- **Fix direction:** Restrict the placeholder match to a single line, for example `\$\{([^}\r\n]+)\}`, or to the supported key character set, and leave malformed placeholders untouched.
- **Acceptance criteria:** Valid placeholders after an unclosed `${` on a previous line are still replaced; placeholders never span line breaks; tests cover malformed placeholders.

## BUG-06: Env key collisions after sanitization are non-deterministic

- **Severity:** Medium
- **Status:** Open
- **Area:** `internal/config/yaml.go`
- **Summary:** `FlattenYAML` iterates over a Go map, whose iteration order is randomized. Keys that sanitize to the same environment variable name, such as `cpu` and `CPU`, or `db.host` and `db-host`, overwrite each other in `result` in an arbitrary order. The documentation says the key processed last wins, but there is no defined processing order.
- **Impact:** The same input can produce different environment values and therefore different rendered manifests across runs/syncs, breaking reproducibility and causing unstable Argo CD diffs.
- **Reproduction:** Provide an env ConfigMap with both `cpu: 100m` and `CPU: 200m` (or `db.host` and `db-host`), run `init`/`prepareApplicationFiles` repeatedly, and observe that `CPU` alternates between values.
- **Fix direction:** Iterate keys in sorted order for deterministic behavior, and/or detect collisions after sanitization and fail or warn explicitly.
- **Acceptance criteria:** Flattening is deterministic across runs; collisions are either handled in a documented deterministic order or reported as an error/warning; tests cover colliding keys.

## BUG-07: `watch` ignores `plugin.parameters` precedence over `plugin.env`

- **Severity:** Low
- **Status:** Open
- **Area:** `cmd/argo-values/watch.go`
- **Summary:** `init` uses `plugin.parameters` for a source list whenever the parameter name is present, even with an empty array, and ignores `plugin.env` for that list. `watch` instead collects resource references from both `plugin.parameters` and `plugin.env` and unions them.
- **Impact:** Changes to ConfigMaps/Secrets that `init` ignores because they are overridden by `plugin.parameters` still trigger unnecessary hard refreshes of the Application. This creates refresh noise and makes `watch` behavior inconsistent with the documented precedence rules.
- **Reproduction:** Configure an Application with both `plugin.env` `value-configs: old-cm` and `plugin.parameters` `valueConfigs: [new-cm]`, start `watch`, and modify `old-cm`. `init` would only read `new-cm`, but `watch` maps `old-cm` and refreshes the Application.
- **Fix direction:** Reuse the same per-list precedence logic as `ParseAppParameters` when building the Application-to-resource mapping: if a parameter name is present, ignore the corresponding `plugin.env` entry.
- **Acceptance criteria:** `watch` maps only the effective sources that `init` uses; tests cover both non-empty and empty `plugin.parameters` overriding `plugin.env`.

## BUG-08: Startup race suppresses refreshes for changes in the first flush window

- **Severity:** Low
- **Status:** Open
- **Area:** `internal/kubernetes/watcher.go`, `cmd/argo-values/watch.go`
- **Summary:** On startup, Applications are seeded as `ADDED` events. `updateResources` deliberately skips refreshing Applications that are new in the current batch (`inBatch && !wasKnown`). If a ConfigMap/Secret change occurs between watcher start and the first flush (default 2 seconds), the change and all Application seeds land in the same batch, so every affected Application is skipped and the event is consumed without triggering a refresh.
- **Impact:** Changes made shortly after a watcher restart/start are silently not refreshed; the Application remains stale until the next change, periodic refresh, or manual sync.
- **Reproduction:** Start `watch` with existing Applications and a short interval, immediately modify a referenced ConfigMap before the first flush, and observe that no refresh patch is sent.
- **Fix direction:** Seed the Application mapping synchronously before processing resource change events, or distinguish initial seeding events from real Application changes so resource changes are never suppressed by the seeding guard.
- **Acceptance criteria:** A ConfigMap/Secret change occurring immediately after watcher start triggers a refresh once the Application mapping has been established; tests cover this startup sequence.

## BUG-09: Documented file mode `0644` does not match actual behavior

- **Severity:** Low
- **Status:** Open
- **Area:** `docs/configuration.md`, `docs/operations.md`, `cmd/argo-values/init.go`
- **Summary:** The documentation states that changed files (including a substituted `app-values.yaml`) are written with mode `0644`, and `init.go` carries a `nolint:gosec` comment claiming `0644` is documented behavior. `os.WriteFile` only applies the permission argument when creating a new file; for existing files the original mode is preserved. Files keep their original permissions, and a generated `app-values.yaml` that is substituted remains `0600`.
- **Impact:** Operators may make incorrect security or permission assumptions based on the documentation; conversely, executable chart files keep their modes, which the docs do not state accurately.
- **Reproduction:** Create a chart file with mode `0600` (or run `init` so `app-values.yaml` is created with `0600` and then substituted), check the file mode before and after `init`; it is unchanged, not `0644`.
- **Fix direction:** Either update the documentation and code comment to describe the actual behavior (existing file modes are preserved), or explicitly `chmod` changed files if `0644` is truly intended.
- **Acceptance criteria:** Documentation, code comments, and implementation agree on file permission behavior; a test verifies the documented mode behavior for new and existing files.
