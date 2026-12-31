<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Development Guide

Single entry point for working on `agtmls-mcp`: toolchain setup, local CI gate
reproduction, repository layout, and lockstep release flow.

## Toolchain

| Tool | Version | Purpose |
| :--- | :--- | :--- |
| Rust | 1.89.0+ | Builds and tests `agtmls-mcp` |
| AgtMLS checkout | `AGTMLS_HOME` | Required for live registry protocol tests |

## Everyday Commands

```console
cargo fmt --all --check
cargo clippy --all-targets --all-features -- -D warnings
AGTMLS_HOME=../agtmls cargo test --all-features
RUSTDOCFLAGS='-D warnings' cargo doc --no-deps
make man-check    # installs into target/stage and checks the manual page
```

## Layout

- `src/lib.rs`: JSON-RPC 2.0 dispatcher over stdio.
- `src/tools.rs`: Five read-only tools, prompts, and SEP-2640 `skill://` resource resolver.
- `tests/protocol.rs` & `tests/manifests.rs`: End-to-end protocol, traversal-refusal, and manifest-sync tests.

## Lockstep Release Model

`agtmls-mcp` releases in lockstep with all eight AgtMLS family repositories on the
`0.0.x` patch line (`v0.0.1` -> `v0.0.999` -> `v0.1.0`). Commits and release
tags are signed with keys in `KEYS.asc`. See
[`agtmls/docs/IMPLEMENTATION-PLAN.md`](https://github.com/sebastienrousseau/agtmls/blob/main/docs/IMPLEMENTATION-PLAN.md)
for the shared family roadmap and audit scorecard.
