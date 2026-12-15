<!-- SPDX-FileCopyrightText: 2026 The TotalDrop Contributors -->
<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/totaldrop-app/totaldrop/main/docs/assets/lockup-dark.svg">
  <img src="https://raw.githubusercontent.com/totaldrop-app/totaldrop/main/docs/assets/lockup-light.svg" alt="TotalDrop" width="220">
</picture>

# TotalDrop Continuous Fuzzing

**Continuous cargo-fuzz harnesses covering TotalDrop wire, protocol, path, IPC, and platform parsers.**

[![CI](https://img.shields.io/github/actions/workflow/status/totaldrop-app/totaldrop-fuzz/ci.yml?branch=main&style=flat-square&label=CI&labelColor=09090B&color=27272E)](https://github.com/totaldrop-app/totaldrop-fuzz/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-27272E?style=flat-square&labelColor=09090B)](REUSE.toml)
[![Kanban](https://img.shields.io/badge/Kanban-Project%20%231-27272E?style=flat-square&labelColor=09090B)](https://github.com/orgs/totaldrop-app/projects/1)

[totaldrop.app](https://totaldrop.app) · [Organization Profile](https://github.com/totaldrop-app) · [Core Protocol & ADRs](https://github.com/totaldrop-app/totaldrop-core) · [Governance](https://github.com/totaldrop-app/.github/blob/main/GOVERNANCE.md)

</div>

---

> **Status: Standalone Split Bootstrap** — This repository isolates **TotalDrop Continuous Fuzzing** out of [`totaldrop-app/totaldrop-formal-fuzz`](https://github.com/totaldrop-app/totaldrop-formal-fuzz) so ownership, CI, packaging, and contributor assignment stay cleanly separated. While open PRs in `totaldrop-app/totaldrop-formal-fuzz` complete co-maintainer review, code migration is tracked via Issues and the [TotalDrop Organization Kanban Board](https://github.com/orgs/totaldrop-app/projects/1).

## Scope & Architecture

- **Category:** Continuous Fuzzing
- **Technology Stack:** Rust (`cargo-fuzz` / libFuzzer), nightly sanitizers (ASan/UBSan), corpus regression CI
- **Cryptographic Boundary:** All cryptography (`CPace`, `Noise XXpsk3` + `ML-KEM-768`, `ChaCha20-Poly1305 STREAM`, `BLAKE3`, Ghost Ring `Ed25519 + ML-DSA-65`) and wire parsing reside strictly in [`totaldrop-core`](https://github.com/totaldrop-app/totaldrop-core) with `unsafe_code = "forbid"`.
- **35-Language Parity:** User-facing text derives from [`totaldrop-core/l10n/`](https://github.com/totaldrop-app/totaldrop-core/tree/main/l10n) (including 4 RTL languages: `ar`, `fa`, `he`, `ur`).
- **License:** `MIT OR Apache-2.0` (verified automatically via REUSE 3.3 and `./tools/check-spdx.sh`).

## Isolated Targets & Sub-Platforms

- `fuzz/fuzz_targets/code.rs`
- `fuzz/fuzz_targets/message.rs`
- `fuzz/fuzz_targets/path.rs`
- `fuzz/fuzz_targets/portmap.rs`
- `fuzz/fuzz_targets/relay.rs`
- `fuzz/fuzz_targets/wire.rs`

See [`subplatforms/README.md`](subplatforms/README.md) for isolation rules (`SOURCE_DATE_EPOCH`, `SHA256SUMS`, and Sigstore provenance).

## Roadmap & Active Milestones

1. Migrate core `cargo-fuzz` harnesses plus Windows (#6) and macOS (#12) parser fuzz targets from `totaldrop-formal-fuzz`.
2. Pin immutable `core-vX.Y.Z` tag and run scheduled nightly fuzzing + corpus minimization CI.
3. Add fuzz harnesses for every new mobile, wearable, TV, spatial, and BSD parser.

## Contributing & Governance

- All issues, pull requests, commit messages, and reviews run **100% in English** ([ADR 0019](https://github.com/totaldrop-app/totaldrop-core/blob/main/docs/decisions/0019-english-by-default.md)).
- Direct pushes to `main` are forbidden; every change starts from an English Issue and merges via a rebase Pull Request with green `CI` and Co-Maintainer approval (`@ozdil` / `@sadikkuzu`).
- Read [`AGENTS.md`](AGENTS.md), [CONTRIBUTING.md](https://github.com/totaldrop-app/.github/blob/main/CONTRIBUTING.md), [GOVERNANCE.md](https://github.com/totaldrop-app/.github/blob/main/GOVERNANCE.md), and [SECURITY.md](https://github.com/totaldrop-app/.github/blob/main/SECURITY.md).
