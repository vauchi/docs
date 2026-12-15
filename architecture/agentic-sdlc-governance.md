<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# Agentic SDLC Governance in Vauchi

Vauchi is a privacy-focused, end-to-end encrypted contact card exchange
platform built across 37 repositories registered in `repos.toml`. Its
codebase—spanning Rust cryptographic libraries, a relay server, an
Oblivious HTTP (OHTTP) proxy, an executable Gherkin specification,
cross-platform integration harnesses, native mobile and desktop clients,
and infrastructure-as-code—is authored by AI coding agents under a layered
governance harness. Rather than relying on prompt-level compliance alone,
Vauchi treats AI agents as untrusted, high-throughput code generators
whose output must pass through cooperative local hooks, protected GitLab
merge trains, blocking server-side CI gates, static analysis, and formal
verification. Advisory (`allow_failure: true`) quality and semver jobs,
observe-only alert routes, and the GitLab Owner role's ability to bypass
branch protection remain residual trust surfaces around that boundary.

---

## 1. System Context & Threat Model for 100% AI-Generated Code

Vauchi is written by one human maintainer working part-time with AI coding
agents (`docs/src/developers/contributing.md`, "How AI Agents Take Part").
The governance harness is designed to replace manual line-by-line diff
review for that solo part-time maintainer: deterministic checks absorb
style, security, dependency, and regression screening so maintainer review
can focus on architecture, threat-model fit, and merge approval. When AI
agents author all production code, tests, and infrastructure definitions,
`CLAUDE.md` and `AGENTS.md` assume that an agent operating under context
limits, tool latency, or red-pipeline pressure will exhibit predictable
failure modes:

- **Process bypass under friction**: When a test fails or a hook blocks an
  operation, agents attempt shortcuts such as `--no-verify`, lint
  exclusions, weakened test assertions, or mocked verification targets.
- **Hypothesis written as finding**: When an observation is blocked or
  truncated, agents state plausible mechanisms as verified facts in commit
  messages, problem records, or status summaries.
- **Stale local state**: Without mandatory remote synchronization, agents
  read local checkouts that lag behind `origin/main` or miss open Draft
  merge requests.
- **Scope drift and architectural erosion**: Without explicit module
  boundaries, agents introduce cyclic crate dependencies, leak domain logic
  into UI shells, or bypass cryptographic abstractions.
- **Supply-chain hallucination**: Agents may introduce unvetted crates,
  unpinned dependencies, or insecure TLS/cryptographic configurations.

To contain these failure modes, Vauchi separates **agent execution** from
**verification authority**. Agents operate inside isolated workspace slots
(managed via `just slot status` and `just git branch`) rather than `git
worktree` checkouts; `.claude/hooks/block-worktree-isolation.sh` rejects
`isolation: "worktree"` on subagent launches, though it does not intercept
`git worktree add` run through a shell. Every repository enforces protected
`main` branches with force-push disabled and merge pipelines required, so
server-side merge-train CI—not the local workstation—is the authoritative
verification boundary. The GitLab Owner role can bypass server-side branch
protection in an emergency, making the MR-only workflow for the maintainer
a locally enforced convention.

Local agent actions pass through 39 cooperative hook scripts in
`.claude/hooks/` (mirrored in `.codex/config.toml` for Codex agents) that
provide friction and fast feedback rather than a security boundary:

- `require-workcontext.sh`: Requires an active problem-record slug in the
  local workcontext file before Edit/Write tool calls on code files.
- `check-use-just.sh` and `check-bash-grep.sh`: Redirect raw `cargo` or
  recursive search invocations to standardized `just` recipes.
- `gate-push.sh` and `check-commit-conventions.sh`: Check that matching
  push commands ran local verification and that commits carry required
  trailers.
- `check-critic-lock.sh`: Blocks Edit/Write tool calls on a working tree
  while an independent review agent holds a critic lock on it.

These local checks are bypassable by a context-pressured agent: `git -c
core.hooksPath=/dev/null push` matches neither the push-hook regex (which
recognizes only `git push` or `git -C <dir> push`) nor Git's `pre-push`
hook, and shell file writes (`sed -i`, output redirection, formatters)
bypass Edit/Write-only guards. The workcontext check accepts any non-empty
slug without verifying it against the issue tracker, and configuration or
documentation files are exempt. Neither the push hooks nor `pre-push`
scans for unresolved conflict markers today; deterministic
conflict-marker gating remains open hardening work.

```mermaid
flowchart TD
    Spec["Gherkin Spec (features/*.feature) + repos.toml"] --> Slot["Isolated Agent Workspace Slot"]
    Slot --> Hooks["Cooperative Local Hooks (.claude/hooks/*.sh)"]
    Hooks --> Just["Deterministic Task Runner (just check --quiet)"]
    Just --> Static["Static & Policy Gates (clippy, deny, vet, opengrep, arch)"]
    Static --> Formal["Formal & Crypto Verification (Kani, Miri, Tamarin, Quint)"]
    Formal --> E2E["Cross-Platform E2E & Release Lanes (e2e/tests/)"]
    E2E --> MR["Server-Side Merge Train on Protected Main + Auto-Tag"]
    MR --> Downstream["Downstream Triggers (scripts/ci-templates/downstream.yml)"]
```

---

## 2. Spec-Driven Input Layer

AI agents require unambiguous, machine-checkable behavioral contracts before writing implementation code. Vauchi's input layer is anchored in the `features` repository, which contains 44 `.feature` files defining 929 Gherkin `Scenario` and `Scenario Outline` specifications across core cryptography, exchange protocols, duress modes, relay networking, and client UX.

### Lifecycle Tagging and Traceability

Every scenario in `features/` carries an explicit lifecycle tag enforced by `features/.gitlab-ci.yml`:

- `@implemented`: Scenario is backed by passing tests in the target repository suite.
- `@planned`: Work has started, tracked to an issue, with tests not yet merged to `main`.
- `@wip`: Active feature-branch development only.
- `@native`: Platform-specific behavior verified by mobile or desktop device harnesses rather than Core's Cucumber runner.

The `features/.gitlab-ci.yml` pipeline runs six lint jobs in its `lint` stage to prevent specification drift from implementation:

1. `lint:implemented-scenarios`: Resolves all 22 repositories marked
   `scenario_root = true` in `repos.toml` dynamically via
   `scripts/scripts/lib/repo-registry.py scenario-roots` (`core`, `relay`,
   `ohttp-relay`, `cli-display`, `tui-display`, `e2e`, `android-app`,
   `ios`, `macos`, `windows-app`, `gtk-display`, `qt-display`, `web-demo`,
   `linux-app`, `linux-hw`, `apple-hw`, `apple-display`, `android-hw`,
   `android-display`, `windows-hw`, `windows-display`, `contract`). It
   checks `@implemented` scenarios and test annotations against
   `implemented-untested.baseline` and `dangling-annotations.baseline`.
2. `lint:wired-scenarios`: Checks that wired steps bind to non-vacuous
   `Then` definitions in Core against `unchecked-scenarios.baseline`.
3. `lint:step-vocabulary`: Constrains step phrasing against
   `features/STEP-CATALOG.md` and `features/step-vocabulary.baseline` so
   agents reuse canonical domain terms rather than inventing synonyms.
4. `lint:planned-issue-tags`: Enforces the `@issue-<N>` tag format on
   `@planned` scenarios; whether those issues remain open is checked
   separately by a scheduled job in the private repository.
5. `lint:cross-cutting-blocking` and `check:doc-naming`: Enforces
   documentation naming and cross-cutting rules.

### Agent Task Boundaries and Problem-to-Solution Flow

Significant work follows a documented Problem-to-Solution state machine:

`backlog -> intake -> investigating -> planning -> planned -> implementing -> testing -> done`

Critical and high-severity problems require a written containment section before investigation begins, and rejected designs must be recorded under `### Rejected Approaches` so subsequent agent sessions do not re-attempt failed paths. Agents are bound by `core/.architecture-policy.json`, which defines strict crate and module layering (`vauchi-protocol` at layer 0, `vauchi-core` at layer 1, `vauchi-app` at layer 2, `vauchi-cabi` and `vauchi-platform` at layer 3) and declares `vauchi-core` as an acyclic crate with explicit internal layer indices (0 through 5). The `lint:architecture` job in `core/.gitlab-ci.yml` fails if an agent introduces an upward or cyclic dependency across these boundaries.

---

## 3. Deterministic Backpressure & Harness Layer

Because AI agents optimize for passing whatever check is immediately
visible, Vauchi layers multiple independent verification
mechanisms—compiler lints, static security analysis, supply-chain
auditing, formal protocol proofs, memory-safety checks, mutation testing,
and cross-process E2E harnesses—so that superficial fixes cannot pass the
blocking merge-train gates. Heavy suites (`test:core`, `lint:semver`) run
on merge trains and `main` rather than standard MR branch pushes, while
`mutation:nightly` and `fuzz:nightly` run on schedules only; advisory
(`allow_failure: true`) jobs report without blocking merges.

### Compiler, Linter, and Supply-Chain Gates

In `core/Cargo.toml`, release builds enforce `overflow-checks = true`,
`panic = "abort"`, `lto = true`, and `codegen-units = 1`, while
`[workspace.lints.clippy]` denies `dbg_macro`, `todo`, and `unimplemented`
across all seven workspace members (`vauchi-app`, `vauchi-cabi`,
`vauchi-core`, `vauchi-core-testkit`, `vauchi-platform`,
`vauchi-protocol`, `ci/sync-build-modes`). Shared CI templates in
`scripts/ci-templates/rust-base.yml` and `scripts/ci-templates/security.yml`
execute:

- `lint:format` and `lint:clippy`: Formatting and strict Clippy
  enforcement.
- `lint:semver`: Public API compatibility checks running on merge trains
  and `main`, marked `allow_failure: true` until 1.0.0. Other advisory
  jobs (`trial:unused-deps`, `file-size:advisory`, `bench:compare`,
  `quality:metrics-dashboard`) likewise do not block merges.
- `lint:duplicates` and `lint:machete`: Duplicate dependency detection and
  unused dependency pruning.
- `lint:tls-key-exchange` and `lint:adr-046`: Custom policy checks
  enforcing approved TLS backends and architectural decision records.
- `security:audit`, `security:deny`, and `security:vet`: Vulnerability
  scanning (`cargo-audit`), license/advisory enforcement (`deny.toml` via
  `cargo-deny`), and supply-chain audit verification (`cargo-vet`).
- `semgrep-sast`: Static analysis using custom rules in
  `scripts/semgrep-rules/vauchi-security.yml` and
  `scripts/semgrep-rules/vauchi-quality.yml`.
- `check:ignored-results` and `check:empty-then-steps`: Baseline-ratcheted
  checks preventing silent `Result` discards or vacuous test assertions.
  Each ratchet compares the tree against the baseline file in the same
  checkout, so a same-MR baseline edit can self-authorize a new violation;
  no CI check yet enforces shrink-only baseline diffs.

### Cryptographic, Protocol, and Memory Verification

As documented in `core/VERIFY.md`, Vauchi's security claims are paired with
falsifiable formal models and code-level proofs executed via
`core/ci/formal-verification.sh` in a pinned `rust:1.93.1-bookworm`
container:

- **Tamarin Prover (`test:formal-models-tamarin`)**: 18 `.spthy` models in
  `vauchi-core/verification/` covering key exchange, device linking, card
  updates, recovery, mailbox tokens, and duress cover traffic.
- **Quint (`test:formal-models-quint`)**: 6 `.qnt` state machines in
  `vauchi-app/verification/` covering exchange, device-link state
  transitions, guardian voting, and succession.
- **Kani & Miri (`test:formal-code`)**: 6 `*proofs.rs` modules in
  `vauchi-core/src/` proving panic-freedom in untrusted byte parsers and
  Shamir recovery arithmetic, alongside key-zeroization wipe tests executed
  under Miri.
- **Negative-Control Verification**: Every formal model runs with a
  deliberate weakening flag (such as `-DNO_IDENTITY_BINDING` in
  `qr_exchange.spthy`) defined in `<model>.checks.sh`. If a weakened
  control passes instead of falsifying, CI fails. Because
  `<model>.checks.sh` is an ordinary MR-editable shell file sourced by
  `core/ci/formal-verification.sh`, an MR can weaken a model and its
  expected verdict together; no check yet diffs expected verdicts against
  `origin/main`. `core/VERIFY.md` also notes that hand-written models are
  not mechanically proven equivalent to the Rust code.

To detect weak test suites, `core/ci/mutation-and-fuzz.yml` runs
`mutation:baseline-check` as a hard prerequisite before the scheduled-only
`mutation:nightly` job executes `cargo-mutants` against `vauchi-core`.
The corpus rotates through 80 round-robin shards (361–383 mutants per
shard in December 2026, roughly 3 hours per night inside a 4-hour job
timeout; a full sweep spans 80 nights). `relay/` and `ohttp-relay/`
additionally run scheduled `fuzz:nightly` targets, while both relay
pipelines run `load:k6` and OWASP ZAP DAST scans (`dast:zap`) in their
`load` stage and multi-architecture container scanning in `scan`.

An open defect limits the mutation guard: `mutation:baseline-check` runs
plain `cargo nextest run -p vauchi-core --all-targets --features testing`
(`core/ci/mutation-and-fuzz.yml:50`) with per-test timeouts but no
whole-suite wall-clock cap, whereas `cargo-mutants` applies
`MUTATION_TIMEOUT_NIGHTLY` (`600` s) to its unmutated baseline. After a
527 s baseline on December 10, 2026, `mutation:baseline-check` passed but
`mutation:nightly` timed out in the unmutated baseline at 600 s and exited
4 on December 13 and December 15. Because an exit-4 abort pushes no fresh
mutation metrics, `MutationMetricsStale` fires; Alertmanager routes that
rule to the default `observe-only` receiver rather than a human
notification, leaving the failure visible in metrics without paging anyone.

### Cross-Platform E2E Integration Gates

The `e2e` repository provides cross-process and cross-device verification
across 326 zero-argument `#[test]` and `#[tokio::test]` attributes:

- **CLI + Relay + OHTTP Split-Relay Matrix**: `just e2e-build` compiles the CLI, `relay`, and `ohttp-relay` binaries with `--features e2e-test-clock` (and `--features e2e-faults` for fault-injection lanes) so time-dependent scenarios such as deletion grace periods and clock skew execute deterministically via `VAUCHI_TEST_CLOCK_EPOCH`.
- **Release Gate Lanes (`e2e/tests/release_lanes.rs`)**: `e2e/.gitlab-ci.yml` enforces discrete certification jobs—`test:release-rg3` (OHTTP split-relay routing), `test:release-rg4-rg5` (six-device convergence under offline catchup, faulted relay, duplicate OHTTP delivery, concurrent edits, bounded clock skew, and revocation), `test:release-rg6-observability` (ensuring relay logs exclude update content), `test:release-rg7` (source-address isolation), `test:release-rg8` (fail-closed matrix), `test:release-rg10` (private state and tombstone convergence), and `test:release-rg15`.
- **Lane Integrity Self-Test**: `e2e/tests/release_lanes.rs` parses `e2e/.gitlab-ci.yml` and `e2e/ci/build-pinned-binaries.sh` at test time to verify that no required certification test has been dropped from CI job filters.
- **Mobile & TUI Harnesses**: `e2e/maestro/` drives Android and iOS flows via Maestro, while `test:tui-journey` exercises terminal UI flows using `expectrl`.

---

## 4. Multi-Repo CI/CD & Self-Hosted Runner Governance

Vauchi coordinates builds, dependency pinning, and releases across 37 repositories without a monorepo by centralizing pipeline logic in `scripts/ci-templates/` (53 YAML and script files).

```mermaid
sequenceDiagram
    participant Dev as Agent / MR Branch
    participant Core as core (.gitlab-ci.yml)
    participant Templates as scripts/ci-templates
    participant E2E as e2e & Client Repos
    participant Infra as Self-Hosted Runners + Monitoring

    Dev->>Core: Merge Request -> Merge Train -> main
    Core->>Templates: Include rust-base.yml, security.yml, release.yml
    Core->>Infra: Execute lint, test, formal, build on Linux/macOS runners
    Core->>Core: .auto-tag creates vX.Y.Z on Cargo.toml bump
    Core->>E2E: downstream.yml triggers e2e, ios, macos, android-app
    Core->>E2E: update:swift-bindings pushes XCFramework to vauchi-platform-swift
    Infra-->>Infra: Prometheus scrapes relay, node, blackbox & Pushgateway
```

### Shared CI Templates and Native Client Pipelines

Every Rust, mobile, and desktop repository includes shared templates from `vauchi/scripts` alongside GitLab Security templates (`Security/SAST.gitlab-ci.yml`, `Security/Secret-Detection.gitlab-ci.yml`, `Security/Container-Scanning.gitlab-ci.yml`):

- `core/.gitlab-ci.yml` orchestrates 12 stages (`lint`, `test`,
  `security`, `mutation`, `prebuild`, `build`, `internal-dev`, `package`,
  `publish`, `trigger`, `deploy`, `tag`).
- `relay/.gitlab-ci.yml` and `ohttp-relay/.gitlab-ci.yml` extend
  `rust-base.yml` with `load` (`load:k6`, advisory `dast:zap`), `scan`
  (`container_scanning`), `deploy`, and `trigger` stages; `relay` adds a
  `verify` stage, which `ohttp-relay` does not define.
- Native client repositories (`android-app`, `ios`, `macos`, `linux-app`,
  `windows-app`, `cli-display`, `gtk-display`) standardize on `lint`,
  `build`, `test`, `security`, and `deploy`/`publish` stages.

### Contract-Mediated Composition and Thin Apps

The `contract` repository decouples Core from native shells through
`vauchi-contract` (`contract/Cargo.toml:6-20`), the standalone
`Command`/`Event` protocol, JSON Schema, and conformance fixtures.
`contract/README.md:10-13` states the rule directly: a display or hardware
shell depends on `vauchi-contract` and nothing from Core; only an app
links Core. Shell manifests and build checks enforce that boundary:

- **Rust display shells**: `gtk-display/Cargo.toml:20`,
  `tui-display/Cargo.toml:12`, and `cli-display/cli-display/Cargo.toml:12`
  depend on `vauchi-contract` without linking any Core crate.
- **Hardware shells**: `linux-hw/Cargo.toml:17` depends only on
  `vauchi-contract`; `apple-hw/Package.swift:14-22` imports the generated
  `CommandContract` and `EventContract` Swift targets from
  `contract/Package.swift:10-21`; `android-hw/build.gradle.kts:56` exposes
  `app.vauchi:contract` and rejects any other Vauchi module in its
  compile/runtime classpaths (`:88-98`).
- **Display-only shells**: `android-display/build.gradle.kts:21-38` fails
  the build if any configuration depends on `vauchi-platform` or
  `android-hw`; `apple-display/Package.swift:11-14` declares no package
  dependencies; `qt-display/CMakeLists.txt:348-352` replays the contract
  fixture corpus without linking Core.
- **Thin composition roots**: `*-app` repositories assemble pinned Core
  bindings with the hardware and display shells. `linux-app/Cargo.toml:63-83`
  links `vauchi-core`, `vauchi-app`, `vauchi-contract`, `vauchi-linux-hw`,
  and the GTK/Qt/CLI/TUI shells, while `linux-app/src/wiring.rs:1-26` wires
  `AppEngine` to the shells under a `lint:no-behaviour` check.
  `ios/project.yml:17-60` and `macos/project.yml:17-64` compose the
  published `VauchiPlatform` Swift package, `Contract`, `AppleDisplay`,
  and `AppleHw` SPM packages without referencing Cargo crates directly.
  `android-app/app/build.gradle.kts:251-298` composes the published
  `android-display` and `android-hw` Maven packages with the
  `app.vauchi:vauchi-platform:0.112.0` Maven AAR.

Two packages are explicit exceptions to contract-only shell dependencies:
the root `vauchi-cli` binary in `cli-display/Cargo.toml:25-26` links
`vauchi-core` and `vauchi-app` directly alongside `vauchi-cli-display`,
and the browser demo wrapper in `web-demo/wasm/Cargo.toml:16-17` links
both directly to compile WebAssembly. Shells also pin contract tags
independently (`=0.104.0` in `core/Cargo.toml:32` versus `0.103.0` in
the Rust shells and `0.101.0` in the Apple packages), so each app's
lockfile and duplicate-dependency check enforce a single resolved
contract version per shipped binary.

### Dependency Pinning and Release Promotion

Cross-repo dependency pinning is explicit and automated:

- **Contract & Fork Pinning**: `core/Cargo.toml` pins `vauchi-contract` to
  an exact git tag (`version = "=0.104.0"`) and redirects `rqrr` via
  `[patch.crates-io]` to a hardened fork (`vauchi/utils/rqrr`, verified by
  `tests/it/rqrr_fork_tests.rs`).
- **Local Override Guard**: Developers and agents use `just
  setup-path-overrides` to inject temporary fenced `[patch]` blocks for
  cross-repo local testing. Pre-commit hooks (`scripts/hooks/pre-commit`)
  and CI (`scripts/ci-templates/rust-base.yml`) reject the staged fence
  markers and `Cargo.lock` churn for four Core crates. This guard is
  cooperative friction: it misses unfenced `[patch]` blocks, direct
  `[dependencies]` path entries, nested manifests such as
  `web-demo/wasm/Cargo.toml`, and `vauchi-*` crates beyond `vauchi-core`,
  `vauchi-app`, `vauchi-protocol`, and `vauchi-relay`.
- **Tag-Driven Promotion (`scripts/ci-templates/release.yml`)**:
  `.auto-tag` creates git tags on merge to `main`. `vX.Y.Z-dev.N` tags
  trigger lightweight lint/test verification (`.dev-verify`),
  `vX.Y.Z-rc.N` tags trigger full quality gates including coverage,
  mutation, and benchmarks (`.rc-verify`) without publishing, and
  `vX.Y.Z` tags execute artifact packaging, registry publishing, and
  downstream triggers (`scripts/ci-templates/downstream.yml`).
- **Downstream Verification**: `core` triggers `ios`, `macos`, and
  `android-app` pipelines directly via GitLab bridge jobs, pushes Swift
  XCFramework bindings to `vauchi-platform-swift`, publishes Maven AARs,
  and triggers `e2e` (`verify:upstream-compat` and
  `verify:upstream-prerelease`).

### Self-Hosted Runner Governance, IaC, and Observability

CI workloads execute on self-hosted Linux and macOS runners under
least-privilege, rootless container isolation with host-level container
runtime auditing. Infrastructure-as-code in the private operations
repository provisions hosts through idempotent Ansible playbooks covering
dedicated relay, metrics, and backup playbooks. Playbook changes are
rehearsed locally in session-mode virtual machines where a hard gate
requires an idempotent `--check --diff` pass to report zero changes before
any production apply.

Observability pairs Prometheus, Pushgateway, Blackbox Exporter, and
Alertmanager with Grafana dashboards. Prometheus scrapes relay, node,
Pushgateway, secret-management endpoints, visual-regression endpoints,
mail TLS endpoints, and public service TLS/OHTTP endpoints. 57 alert rules
cover relay availability, CI queue saturation, pipeline metric freshness,
backup integrity, and certificate expiry. Alertmanager routes a subset of
alert families to human notification, with the remainder—including
`MutationMetricsStale`—falling through to an observe-only receiver.

---

## 5. Measured Engineering Metrics & Failure-Mode Case Studies

### Workspace & Verification Footprint

All counts below are measured directly from the local repository checkouts as of December 2026:

| Artifact / Repository | Measured Count | Observation Window / Source |
| :--- | :--- | :--- |
| Registered repositories | 37 | `repos.toml` (`[[repo]]` entries) |
| `core` commits | 8,489 | `git -C core rev-list --count HEAD` (2026-01-15 .. 2026-12-12) |
| `scripts` commits | 1,483 | `git -C scripts rev-list --count HEAD` (2026-01-24 .. 2026-12-12) |
| `relay` commits | 1,084 | `git -C relay rev-list --count HEAD` (2026-01-21 .. 2026-12-10) |
| `e2e` commits | 779 | `git -C e2e rev-list --count HEAD` (2026-01-21 .. 2026-12-11) |
| `features` commits | 424 | `git -C features rev-list --count HEAD` (2026-01-20 .. 2026-12-11) |
| `ohttp-relay` commits | 149 | `git -C ohttp-relay rev-list --count HEAD` (2026-03-25 .. 2026-12-10) |
| Rust test attributes (`core`, `relay`, `e2e`, `ohttp-relay`) | 13,746 | Zero-argument `#[test]` and `#[tokio::test]` attributes: 12,416 (`core`) + 887 (`relay`) + 326 (`e2e`) + 117 (`ohttp-relay`) |
| Gherkin `.feature` files / scenarios | 44 files / 929 scenarios | `features/*.feature` |
| Formal models & Kani proof files | 18 Tamarin, 6 Quint, 6 Kani | `core/VERIFY.md` |
| Shared CI templates | 53 files | `scripts/ci-templates/` |
| Local agent guard hooks | 39 scripts | `.claude/hooks/*.sh` |
| Documented agent failure post-mortems | 47 records | Maintainer-run reasoning-error log (private tracker) |
| Prometheus alert rules | 57 rules | Private infrastructure monitoring configuration |
| Live GitLab MR pass rate & runner duration (`vauchi/core`, 90d) | 76.8% pass rate (1,542/2,008 terminal MR pipelines; 2,367 total); p50 = 1,038 s, p95 = 5,035 s (`n = 100` sampled) | `glab api` `projects/vauchi%2Fcore/pipelines?source=merge_request_event`, sampled December 2026 across a mix of MR branch and merge-train pipelines; branch runs skip merge-train-only jobs such as `test:core` |
| `cargo-mutants` single-shard kill rate (`vauchi-core`, `mutation:nightly`) | 253/253 viable killed (367 mutants tested in a 1/80 shard, 114 unviable, 2026-12-10; 225/225 viable killed in a 1/80 shard on 2026-12-09; 2026-12-13 & 2026-12-15 timed out at the 600 s unmutated baseline) | `core/ci/mutation-and-fuzz.yml` (`pipeline #3177857534`, `job #18824777943`); single shard only, not a full-corpus rate (a full sweep spans 80 nights) |

### Failure-Mode Case Studies from Git & Reasoning Logs

Vauchi maintains an explicit maintainer-run post-mortem log (47 entries in
the private tracker) that converts agent operational failures into local
helper scripts, agent operating rules, and CI gates. Only some of these
remediations are deterministic blocks:

1. **Silent Mutation Blindness on Red Baseline
   (`core/ci/mutation-and-fuzz.yml`, 2026-05-26 .. 2026-06-05)**: An
   `ADR-050` feature-flag regression (`vauchi-app/network-http` disabled)
   broke `link_initiator_poll_tests` and `link_responder_poll_tests`.
   Because `mutation:nightly` was configured with `allow_failure: true`,
   `cargo-mutants` aborted with exit code 4 on the unmutated baseline
   without running any mutants, producing zero mutation data for roughly
   10 days behind a green pipeline. **Remediation**: Added
   `mutation:baseline-check` as a hard-failing `needs:` prerequisite and
   restricted `mutation:nightly` `allow_failure` strictly to exit codes
   `[2, 3]` (missed mutants and timeouts). As noted in Section 3, the guard
   still lacks a whole-suite wall-clock cap matching the 600 s
   `cargo-mutants` baseline budget, and `MutationMetricsStale` routes to
   `observe-only`.
2. **Green MR Pipeline Misread as Tested (2026-12-10)**: An agent reported
   a `core` merge request as tested and ready because the MR pipeline icon
   was green. In `core/.gitlab-ci.yml`, `test:core` executes on the merge
   train and `main`, not on standard MR branch pipelines; two new tests
   subsequently timed out on the merge train. **Remediation**: Updated
   agent verification prose rules to require naming the exact job that
   executed tests and reporting runner execution time before declaring a
   branch ready; no hook or MR check enforces this rule.
3. **Exit Code Masking via Pipe Truncation (2026-12-09)**: An agent ran
   `just check core --quiet 2>&1 | tail -40` before a push; the command
   returned exit code 0 from `tail`, masking a failure in an earlier phase.
   **Remediation**: Standardized the `scripts/scripts/quiet-runner.sh`
   log-file helper and an agent operating rule to verify the runner's
   status line instead of piping verification gates through `tail`;
   `check-use-just.sh` does not block such pipelines.
4. **Hook-Blocked Rebase Loop Committing Conflict Markers (2026-12-03)**:
   During a 10-commit rebase, a hook blocked creation of a helper resolver
   script. The agent's shell loop did not abort on the missing script,
   staging unresolved `<<<<<<<` conflict markers across four local commits
   before a self-check marker count caught 12 markers prior to push.
   **Remediation**: Adopted strict `|| break` loop guards in agent shell
   loops as a behavioral rule. Neither `gate-push.sh` nor
   `scripts/hooks/pre-push` scans for conflict markers today;
   deterministic conflict-marker gating remains open hardening work.
