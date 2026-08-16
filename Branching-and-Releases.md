# Branching & Releases

This page defines the git model, the release pipeline, and the client-server compatibility policy. The repository is one product with three deliverables (`:server`, `:app:desktopApp`, `:app:androidApp`) that share a single contract (`:core`).

## The Branching Model (Single Train)

```text
main                       latest STABLE of the whole app
  ^  (PR: only from release/x.y.z)
  |
release/x.y.z              the chosen version, assembled as ONE clean commit (protected)
  ^  (PR: from develop-* ; feature/* | bugfix/* allowed for hotfixes)
  |
develop-<name>             integration branch for the next release (protected)
  ^  (PR: only from feature/* or bugfix/*)
  |
feature/<desc>             a single feature or tight group
bugfix/<desc>              a single bug fix
```

| Branch | Named | From | Receives PRs from | Protected |
| :--- | :--- | :--- | :--- | :--- |
| `main` | `main` | — | `release/*` only | yes |
| `release` | `release/x.y.z` (e.g. `release/0.1.0`) | `develop-*` | `develop-*`; `feature/*` / `bugfix/*` (hotfix) | yes |
| `develop` | `develop-<name>` (e.g. `develop-next`) | `main` | `feature/*`, `bugfix/*` | yes |
| `feature` | `feature/<desc>` | its develop branch | (merges into develop) | no |
| `bugfix` | `bugfix/<desc>` | its develop branch | (merges into develop) | no |

* `main` always holds the latest stable. It advances when a finished `release/x.y.z` is merged in.
* `develop-*` is the integration branch for the next release. Work branches merge into it while the version number is still undecided, so you never have to commit to a `release/x.y.z` number prematurely. When the release is ready, its `develop-*` branch lands on a fresh `release/x.y.z` as one clean (squashed) commit — keeping release branches tidy and the version choice deferred to the last responsible moment. Name it anything after `develop-` (`develop-next`, `develop-0.2`, a theme); the ruleset matches `develop-*`.
* A release branch is named for the target version (`release/x.y.z`). The version-only form is the canonical, preferred style, with pre-release qualifiers (`-alpha`, `-rc`) carried in tags. An optional `v` prefix and/or a pre-release suffix on the branch name are also accepted (e.g. `release/v0.1.0-alpha-1`) — the branch-flow check matches `release/v?x.y.z[-suffix]`. Either way, the published pre-release identity lives in the tag (`v0.1.0-alpha.1`).
* Optional `feature/server-...`, `feature/desktop-...`, `feature/android-...`, `feature/shared-...` prefixes (convention, not enforced) keep intent legible.

### Lifecycle

```bash
git switch main && git pull
git switch -c develop-next && git push -u origin develop-next   # next release, version TBD
git switch -c feature/server-cycles                             # PR -> develop-next
git tag v0.1.0-alpha.1 && git push origin v0.1.0-alpha.1        # pre-release build off develop

# when the version is decided and the release is ready:
git switch main && git switch -c release/0.1.0 && git push -u origin release/0.1.0
#   PR develop-next -> release/0.1.0  (SQUASH merge -> release is one clean commit)
#   PR release/0.1.0 -> main
git tag v0.1.0 && git push origin v0.1.0
```

## Tags & Versioning

Per-component vs. full-suite releases: from v0.2.0 onward, the server and clients can be released independently using component-scoped tags. A `v*` tag still builds and publishes all three together (lockstep).

| Tag format | Targets | Example |
| :--- | :--- | :--- |
| `vX.Y.Z[-pre.N]` | All three — full lockstep release | `v0.3.0`, `v0.3.0-rc.1` |
| `server-vX.Y.Z[-pre.N]` | Server only | `server-v0.2.1` |
| `desktop-vX.Y.Z[-pre.N]` | Desktop only | `desktop-v0.2.1` |
| `android-vX.Y.Z[-pre.N]` | Android only | `android-v0.2.1` |
| `clients-vX.Y.Z[-pre.N]` | Desktop + Android together, no server | `clients-v0.2.1` |

Pre-release ordering (SemVer): `-alpha.N` < `-beta.N` < `-rc.N` < final — tags only.

**Version source of truth:** three per-component keys in `gradle.properties` (`version.server`, `version.desktop`, `version.android`). Each deliverable module reads its own key. `:core` and `:app:shared` are never released independently and carry no version. For Android, `versionName` = the tag's `X.Y.Z` and `versionCode` is a monotonic integer derived from it. Desktop installer version = same `X.Y.Z`.

A `clients-v*` release requires `version.desktop` and `version.android` to already match (bump both together with `sh scripts/bump-version.sh clients`).

**Changelog:** one `CHANGELOG.md` at the repo root (Keep-a-Changelog). Component-only releases use prefixed headers (`## [Server X.Y.Z]`, `## [Desktop X.Y.Z]`, `## [Android X.Y.Z]`, `## [Clients X.Y.Z]` for a combined desktop+Android release); full-suite releases use `## [X.Y.Z]`.

## Release Pipeline

The release pipeline is implemented as the `.github/workflows/release-*.yml` workflows. Pushing a `vX.Y.Z` tag (or triggering `workflow_dispatch`) builds and publishes all three deliverables and attaches them to a single GitHub Release.

### Deliverables (What a Release Contains)

| # | Deliverable | Artifact filename(s) | Built on | How produced |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Server distribution | `homeflow-server-<version>.zip`, `homeflow-server-<version>.tar.gz` | ubuntu-latest | `:server:installDist` -> archived |
| 2 | Server container image | `ghcr.io/<owner>/homeflow-multiplatform-server:<version>` (+ `:latest` for finals) | ubuntu-latest | thin runtime image over the prebuilt dist, `linux/amd64,linux/arm64` |
| 3 | Desktop — Windows | `HomeFlow-<version>.msi` | windows-latest | `:app:desktopApp:packageDistributionForCurrentOS` |
| 4 | Desktop — macOS | `HomeFlow-<version>.dmg` | macos-latest | same task |
| 5 | Desktop — Linux | `homeflow_<version>_amd64.deb` | ubuntu-latest | same task |
| 6 | Android APK | `homeflow-android-<version>.apk` | ubuntu-latest | `:app:androidApp:assembleRelease` |
| 7 | Android AAB | `homeflow-android-<version>.aab` | ubuntu-latest | `:app:androidApp:bundleRelease` |

`<version>` is the tag without the leading `v` (e.g. tag `v0.2.0` -> `0.2.0`; `v0.2.0-rc.1` -> `0.2.0-rc.1`). Tags with a pre-release suffix are published as GitHub pre-releases and do not move the image `:latest` tag.

### Key Design Decisions

* **The server image is built from the prebuilt distribution — not via `server/Dockerfile`.** The server is pure JVM bytecode. Running Gradle under QEMU emulation for `linux/arm64` on an `amd64` runner is slow and fragile. The pipeline runs `:server:installDist` once on the `amd64` runner, then builds a thin `server/Dockerfile.dist` that only `COPY`s that directory onto `eclipse-temurin:21-jre`. Buildx produces `amd64` + `arm64` variants in seconds. `server/Dockerfile` (the original) is kept for the on-Pi build path.
* **Desktop versioning: jpackage requires major >= 1.** macOS `dmg`/`pkg` reject a `0.x` major. Windows `msi` and Linux `deb` accept `0.x` fine. The pipeline computes two installer versions: `desktop_version` (Windows/Linux) = the resolved `X.Y.Z` verbatim, including `0.x`; `desktop_version_mac` (macOS) = `X.Y.Z` if MAJOR >= 1, otherwise `1.0.0`. This matters because Windows Installer only replaces an existing install when the new `ProductVersion` is greater — if every pre-1.0 build reported `1.0.0`, reinstalling would never update the app. Pre-1.0 macOS `dmg` installers still report `1.0.0` internally; distinguish pre-1.0 macOS builds by the artifact filename.
* **Android `versionCode` must be monotonic.** Derived deterministically from the version core: `versionCode = MAJOR * 1_000_000 + MINOR * 1_000 + PATCH` (e.g. `0.1.19` -> `1_019`; `0.2.0` -> `2_000`; `1.0.0` -> `1_000_000`). Monotonic for any normal version increment (minor/patch < 1000).
* **Android signing comes from CI secrets**, written into the existing `keystore.properties` mechanism at build time. If secrets are absent the build still succeeds (unsigned APK), so forks/dry-runs do not hard-fail. The `.jks` and passwords must be backed up safely — losing them means you can never ship an upgrade signed by the same key (Android refuses to install over a differently-signed APK).
* **Multi-job fan-out, single publish.** Each deliverable is a separate job (parallel, `fail-fast: false`) that uploads its output as a workflow artifact. A final `publish` job downloads them all and creates one GitHub Release.

### On-Demand Android Test APK

`build-android-apk.yml` builds an Android APK from any branch for local sideloading onto a test phone — separate from the release pipeline. It creates no GitHub Release and commits nothing: the APKs are temporary workflow artifacts, downloadable from the run's "Artifacts" section for 14 days. Outputs a release APK (signed with the `ANDROID_KEYSTORE_*` secrets) and a debug APK (always debug-signed and installable). `versionCode` = `2000000000 + run_number` — a high, monotonic value so a test APK always installs over any prior build.

## Compatibility Matrix

Records which client versions are compatible with which server versions. Update before any release that changes the API contract or raises the minimum supported client version.

| Server version | Min client version | API version | Notes |
| :--- | :--- | :--- | :--- |
| 0.1.x | 0.1.x | v1 | Lockstep initial releases — server and both clients always matched |

Newest first. Add rows above the existing row when cutting a release that changes the compatibility requirements.

### Runtime Enforcement

The server exposes `GET /api/v1/version` (no authentication required). Clients call this endpoint on every login to check compatibility:

* If `clientVersion < minClientVersion` -> the client shows an upgrade prompt and refuses to connect.
* If the server returns 404 -> the server predates this feature; the client treats it as compatible (backward-compatible behavior).

The server reads two env vars at startup:

| Env var | Default | Effect |
| :--- | :--- | :--- |
| `SERVER_VERSION` | `"unknown"` | Self-reported version in the `/version` response |
| `MIN_CLIENT_VERSION` | equals `SERVER_VERSION` | Oldest client the server will accept |

A `clients-v*` release ships desktop + Android together without a server change, so the server's `MIN_CLIENT_VERSION` requirement is unaffected — it assumes the current server already satisfies the new client build. If a client change needs a newer server, cut a `server-v*` (or lockstep `v*`) release instead and update the matrix above.

## CI Security & Quality Gates (Every PR)

| Job | Purpose | Blocks merge |
| :--- | :--- | :--- |
| `build` | `./gradlew build` (compile all modules) | yes |
| `test` | `./gradlew check` (unit + Testcontainers integration) | yes |
| `detekt` / `ktlint` | Kotlin lint/format | yes |
| `validate-branch-flow` | head -> base branch policy | yes |
| `semgrep` | SAST (OSS rule packs incl. `p/kotlin`, `p/java`) | yes |
| `gitleaks` | committed-secret scan (`.gitleaks.toml`) | yes |

SAST: Semgrep OSS (free on private repos). Add CodeQL (free Kotlin/Java analysis when public) if the repo is made public.

Secret scanning: gitleaks in CI mirrors the Husky/pre-commit hook — defense-in-depth across the full history.

Branch protection (rulesets in `.github/rulesets/`, applied via `.github/scripts/apply-branch-protection.sh`) enforces PR-required, up-to-date, required checks, no force-push/delete on `main`, `release/*`, and `develop-*`. Rulesets need a public repo or a paid plan for private repos.

Testcontainers integration tests need a Docker daemon on the CI runner. If that is not available, split them into a separate non-blocking job or a self-hosted runner rather than dropping the coverage.