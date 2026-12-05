<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: How to contribute to Vauchi: branches and merge requests across repositories, the strict TDD workflow, atomic commits, and the checks to run before pushing. -->

# Contributing to Vauchi

## Quick Start

```bash
# Clone and setup workspace
git clone git@gitlab.com:vauchi/vauchi.git
cd vauchi
just setup

# Build and test
just build
just check
```

## Development Workflow

All repos have protected `main` branches — no direct
pushes, merge via MR only, force push disabled.

### Step 1: Create a branch

```bash
git checkout -b feature/my-feature
```

Branch naming: `{type}/{short-description}`

| Type | Use Case |
|------|----------|
| `feature/` | New functionality |
| `bugfix/` | Bug fixes |
| `refactor/` | Code restructuring |
| `tidy/` | Structural-only cleanup (Tidy First) |
| `investigation/` | Research/exploration |

For **multi-repo features**, use the **same branch
name** in every affected repo:

```bash
just git branch feature/remote-content-updates features core docs
```

### Step 2: Do the work — commit often

- **If changing code: strict TDD.** Tidy -> Red ->
  Green -> Refactor. No exceptions.
  1. Tidy first — small structural improvement if
     the code is hard to change (own `tidy:` commit)
  2. Write failing test first (Red)
  3. Write minimal code to pass (Green)
  4. Refactor
  5. Tests must trace to `features/*.feature` scenarios
- Commit atomically — each commit should be a single logical change.
- Run `just check` before pushing (formats, lints, tests).
- For tighter loops, run only what you changed: `just test-diff` runs
  each touched repo's tests (Rust, web, Android) scoped to your branch's
  diff, and `just mutants-diff` runs mutation testing on just the changed
  Rust lines. Both are on-demand — they are not push gates.
- See [Principles](../about/principles.md) for core values.

Commit message format:

```
{type}: {Short description}

{Longer description if needed}
```

Types: `feat`, `fix`, `refactor`, `tidy`, `docs`, `test`, `chore`,
`diag`

A `fix:` that changes code either includes the test that shows the fix or
ends with an `Evidence:` trailer saying what you saw before and after:

```text
fix: reject empty display names

Evidence: before: an empty name saved; after: the form shows "Name
required" and nothing is saved
```

If you have not yet seen the change work — for example, it can only be
checked in CI — use `diag:` and name what you are testing
(`diag: pin the font cache to test the slow-startup theory`). Once it is
confirmed, follow up with the `fix:`.

Use imperative mood: "Add feature" not "Added
feature". Keep first line under 72 characters.

Use `just commit` for interactive commits across all repos with changes.

### Step 3: Create a Merge Request

```bash
# Push all repos with changes (runs pre-push checks)
just git push-all

# Create MR for a specific repo
just gitlab mr-create core
```

CI must pass (security scans + tests) before merge.

If the work spans multiple repos, each MR **must
list the related MRs** it depends on:

```markdown
## Summary
- Bullet points of changes

## Related MRs
- vauchi/features!42 - Gherkin specs
- vauchi/core!78 - Implementation

## Test Plan
- [ ] Tests pass
- [ ] Manual testing done

## Checklist
- [ ] Follows TDD
- [ ] Documentation updated
- [ ] Feature file updated (if applicable)
- [ ] Follows [GUI Guidelines](gui-guidelines.md)
  and [UX Guidelines](ux-guidelines.md)
  (if UI changes)
```

Use GitLab MR reference format: `{group}/{project}!{mr_number}`

## Code Guidelines

### Rust

- Use the established crates Core already depends on: dalek-cryptography's
  (`ed25519-dalek`, `x25519-dalek`) and RustCrypto's
  (`chacha20poly1305`, `argon2`, `sha2`, `hmac`, `hkdf`);
  `aws-lc-rs` for TLS only (via rustls). Which of them have a published
  audit, and of which version, is in
  [Libraries and audits](crypto.md#libraries-and-audits)
- Never mock crypto in tests
- 90%+ test coverage for vauchi-core
- Use `Result`/`Option`, fail fast

### Structure

```
crate/
├── src/      # Production code only
└── tests/    # Integration tests only
```

## Mobile Bindings Workflow

UniFFI generates Swift/Kotlin bindings from Rust.
When modifying `vauchi-platform` or `vauchi-core`:

### When to Regenerate Bindings

Regenerate bindings when you:

- Add/remove/rename exported types or functions
- Change function signatures
- Add new `#[uniffi::export]` or `#[derive(uniffi::*)]` annotations

### How to Regenerate

```bash
cd core

# IMPORTANT: Build without symbol stripping to preserve metadata
RUSTFLAGS="-Cstrip=none" cargo build -p vauchi-platform --release

# Regenerate for both platforms (macOS required for iOS)
./scripts/build-bindings.sh

# Or regenerate Android only (works on Linux)
./scripts/build-bindings.sh --android

# Validate bindings have all expected types
./scripts/validate-bindings.sh
```

### Common Issues

**Empty or incomplete bindings:**

- Cause: Library built with symbol stripping (default in release)
- Fix: Use `RUSTFLAGS="-Cstrip=none"` when building

**Missing types in generated code:**

- Run `validate-bindings.sh` to check expected types
- Regenerate with the steps above

## Repository Organisation

This is a multi-repo project under the
[`vauchi` GitLab group](https://gitlab.com/vauchi).
The root repo (`vauchi/vauchi`) is the workspace
orchestrator — `just setup` clones all sub-repos as
sibling directories. Each subdirectory is its own
Git repo at `gitlab.com/vauchi/<name>`.

```
vauchi/                          ← root repo (justfile, CI config)
│
├── core/                        ← Rust workspace: vauchi-core + vauchi-platform (UniFFI)
├── relay/                       ← HTTP v2 relay server (standalone Rust)
├── cli/                         ← Command-line interface
├── tui/                         ← Terminal user interface
│
├── android-app/                 ← Kotlin/Compose native app
├── ios/                         ← SwiftUI native app
├── macos/                       ← SwiftUI macOS app
├── linux-gtk/                   ← GTK4 + libadwaita Linux app
├── linux-qt/                    ← Qt6 Linux app
├── windows-app/                 ← WinUI 3 Windows app (assembles the two below)
├── windows-display/             ← Windows display shell (WinUI 3 library)
├── windows-hw/                  ← Windows hardware shell
├── web-demo/                    ← SolidJS + WASM demo app
├── vauchi-platform-swift/       ← Generated Swift bindings + XCFramework (SPM distribution)
│
├── e2e/                         ← End-to-end tests
├── features/                    ← Gherkin specs (shared across all platforms)
├── locales/                     ← i18n locale files
├── themes/                      ← Design tokens
├── ohttp-relay/                 ← OHTTP relay proxy
│
├── docs/                        ← Public documentation (this site)
├── scripts/                     ← Dev tools, hooks, utilities
├── website/                     ← Landing page source
└── assets/                      ← Brand assets, logos
```

**Platform bindings** (`vauchi-platform-swift/`) are
**not manually edited** — `core/` CI generates
UniFFI bindings and pushes artifacts to this repo
when merging to `main`. Android bindings are
distributed as a Maven AAR published by core CI.

## Release Workflow

Vauchi uses a 3-tier versioning system. Each tier
triggers a different CI pipeline scope:

| Tier | Tag Format | What Runs | Publishes? |
|------|-----------|-----------|------------|
| **Dev** | `v0.2.3-dev.N` | Lint + test only | No |
| **RC** | `v0.2.3-rc.N` | Lint + test + coverage + mutation + security | No |
| **PROD** | `v0.2.3` | Full release: build, package, publish, deploy | Yes |

### Creating releases

```bash
just release-dev [repo]      # Fast feedback — default: core. E.g., just release-dev cli
just release-rc [repo]       # Full quality gate. E.g., just release-rc relay
just release-prod [repo]     # Full release. E.g., just release-prod core
just release-history [repo]  # Show promotion chain. E.g., just release-history tui
```

### Typical flow

1. Merge feature MRs to `main`
2. `just release-dev` — verify basic CI passes (~2 min)
3. `just release-rc` — full quality gate with coverage + mutation (~15 min)
4. `just release-prod` — publish to package registry,
   trigger mobile binding distribution

Dev and RC tags never publish artifacts, trigger
mobile repos, or create GitLab releases. Only PROD
tags do.

## Useful Commands

```bash
just help              # Show all commands
just check-annotations # Check test coverage vs features
just test-diff         # Test only the repos you changed (scoped to branch diff)
just mutants-diff      # Mutation-test only the Rust lines you changed
just relay             # Start local relay for testing
just run cli           # Run CLI
just git sync          # Fetch all + pull where on main
```

## How AI Agents Take Part

Vauchi is written by one maintainer with AI coding agents, and the
history says so: every commit an agent helped write carries a
`Tools used:` footer naming the agent and its provider. The commit
convention gate refuses a commit without a valid footer and rejects an
AI `Co-Authored-By` trailer. There is no map of "which module an agent
wrote", because that is not how the work is divided;
an agent may draft, test, review or document any part, and a human
reads and approves every change before it reaches `main`.

What stands between an agent's draft and `main` is the same for a
human draft:

- **Tests first.** A behaviour change needs a failing test before the
  code, and the test-quality rules are checked by hooks and in CI.
- **Deterministic gates.** Shell, git, documentation and release
  conventions are enforced by lint rules with stable identifiers,
  so a review argues about substance, not style.
- **No AI-written dependency audits.** `cargo vet` audits of third
  party crates are written by people; an agent may not file one.
- **A versioned log of reasoning errors.** When an agent's wrong
  claim or wrong fix is caught, in review or by a test, the mistake
  is written down under version control so the next session does not
  repeat it. Recurring patterns become rules.
- **Human merge.** Merge requests are reviewed and merged by the
  maintainer; agents cannot push to `main` or merge.

Security research against the code does not need to know which lines
an agent typed; it needs to know that nothing reaches `main` without
a test, a lint pass and a human read, which is the case.

## Getting Help

- Review existing issues
- Ask in [GitLab Issues](https://gitlab.com/vauchi/vauchi/-/issues)

## License and Contributor License Agreement

The core library and the relays are licensed under
AGPL-3.0-or-later; the apps and tooling under
GPL-3.0-or-later. Your contributions are published under
the license of the repository you contribute to.

Before your first contribution is merged, sign the
[Contributor License Agreement](./cla.md) — once, by adding
yourself to the [signature list](./cla-signatures.md). You
keep the copyright in your work. The agreement lets the
maintainer also offer Vauchi under other terms, such as a
commercial license for organizations that cannot accept
the AGPL, while committing that everything stays available
under an open source license.
