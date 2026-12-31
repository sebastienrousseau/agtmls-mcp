<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<p align="center">
  <img src="https://cloudcdn.pro/agtmls/v1/logos/agtmls.svg" alt="AgtMLS logo" width="128" />
</p>

<h1 align="center">agtmls-mcp</h1>

<p align="center">
  Model Context Protocol server for the AgtMLS skill registry: search, inspect, audit and verify skills over stdio JSON-RPC with SEP-2640 skill:// resources.
</p>

<p align="center">
  <a href="https://github.com/sebastienrousseau/agtmls-mcp/actions"><img src="https://img.shields.io/github/actions/workflow/status/sebastienrousseau/agtmls-mcp/ci.yml?style=for-the-badge&logo=github" alt="Build" height="28" /></a>
  <a href="https://crates.io/crates/agtmls-mcp"><img src="https://img.shields.io/crates/v/agtmls-mcp.svg?style=for-the-badge&color=fc8d62&logo=rust" alt="crates.io" height="28" /></a>
  <a href="https://sebastienrousseau.com/agtmls/"><img src="https://img.shields.io/badge/docs-reference-blue.svg?style=for-the-badge&labelColor=555555&logo=markdown" alt="Docs" height="28" /></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/sebastienrousseau/agtmls-mcp"><img src="https://img.shields.io/ossf-scorecard/github.com/sebastienrousseau/agtmls-mcp?style=for-the-badge&label=OpenSSF%20Scorecard&logo=openssf" alt="OpenSSF Scorecard" height="28" /></a>
  <a href="LICENSE-APACHE"><img src="https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue.svg?style=for-the-badge" alt="License: Apache-2.0 OR MIT" height="28" /></a>
  <a href="docs/POLICIES.md"><img src="https://img.shields.io/badge/rust-1.89.0%2B-93450a.svg?style=for-the-badge&logo=rust" alt="Rust 1.89.0+" height="28" /></a>
  <a href="https://glama.ai/mcp/servers/sebastienrousseau/agtmls-mcp"><img src="https://glama.ai/mcp/servers/sebastienrousseau/agtmls-mcp/badges/score.svg" alt="Glama MCP server score" height="28" /></a>
</p>

<p align="center">
  <img src="https://cloudcdn.pro/agtmls/v1/images/ecosystem-architecture-v1.svg" alt="AgtMLS Eight-Repository Lockstep Ecosystem Architecture" width="100%" />
</p>

---

## Contents

**Getting started**

- [Install](#install): `cargo install agtmls-mcp`, `claude mcp add`, or MCP client JSON config
- [Requirements](#requirements): toolchain floor, platforms
- [Quick Start](#quick-start): register the stdio MCP server and query `skill://` resources

**The agtmls-mcp ecosystem**

- [The agtmls-mcp ecosystem](#the-agtmls-mcp-ecosystem): all eight lockstep AgtMLS repositories

**Library reference**

- [Capabilities at a glance](#capabilities-at-a-glance): the current surface by theme
- [Ecosystem comparison](#ecosystem-comparison): short matrix; full table at [`docs/COMPARISON.md`](docs/COMPARISON.md)
- [Benchmarks](#benchmarks): performance budgets and measurement policy
- [Features](#features): core design, contracts and guarantees
- [Configuration](#configuration): options, inputs and environment variables
- [Examples](#examples): runnable examples and fixtures

**Operational**

- [When not to use agtmls-mcp](#when-not-to-use-agtmls-mcp): explicit boundaries and non-goals
- [Development](#development): local commands, tests and CI gates
- [Security](#security): vulnerability reporting, boundaries and supply-chain controls
- [Documentation](#documentation): reference docs and shared implementation plan
- [Stability guarantees](#stability-guarantees): SemVer axis, output stability and toolchain floor
- [License](#license)

---

## Install

```bash
cargo install agtmls-mcp
claude mcp add agtmls -- agtmls-mcp --registry ~/dev/agtmls
```

Cargo cannot install the manual page. In a clone, `make install` puts the
server and `man agtmls-mcp` under `/usr/local`, or under `PREFIX`.

Or configure any MCP client directly:

```jsonc
{
  "mcpServers": {
    "agtmls": {
      "command": "agtmls-mcp",
      "env": {
        "AGTMLS_HOME": "/path/to/agtmls",
        "AGTMLS_SPEC": "/path/to/agtmls-spec"
      }
    }
  }
}
```

---

## Requirements

- **Rust 1.89.0+** to install from crates.io or build from source.
- **`AGTMLS_HOME`** (or `--registry`) for registry queries; **`AGTMLS_SPEC`** for `agtmls_audit`.

---

## Quick Start

```bash
printf '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
' | agtmls-mcp
printf '{"jsonrpc":"2.0","id":2,"method":"resources/list"}
' | AGTMLS_HOME=/path/to/agtmls agtmls-mcp
```

With neither `--registry` nor `AGTMLS_HOME` set, the server still starts and
answers `initialize` and `tools/list`; tools needing the registry return an
actionable `isError: true` message naming `AGTMLS_HOME`.

---

## The agtmls-mcp ecosystem

`agtmls-mcp` pins `agtmls-core` (`=0.0.36`) in lockstep so MCP audits and digests match the Python CLI (`agtmls serve-mcp`) and Rust CLI byte-for-byte.

| Component | Purpose | Use case |
| :--- | :--- | :--- |
| [`agtmls`](https://github.com/sebastienrousseau/agtmls) | The registry, CLI and reference implementation (Python) | Install, verify and audit skills |
| [`agtmls-spec`](https://github.com/sebastienrousseau/agtmls-spec) | Normative documents, rules as data, schemas, conformance corpus | Implement a conforming tool |
| [`agtmls-core`](https://github.com/sebastienrousseau/agtmls-core) | Rust engine: digest, rules, analyzers, lockfile | Embed verification in a Rust tool |
| [`agtmls-wasm`](https://github.com/sebastienrousseau/agtmls-wasm) | `@sebastienrousseau/agtmls-wasm`, the engine compiled to WebAssembly | Run the analyzer in Node or a browser |
| [`agtmls-action`](https://github.com/sebastienrousseau/agtmls-action) | GitHub Action emitting SARIF to code scanning | Audit skills in pull requests |
| [`agtmls-mcp`](https://github.com/sebastienrousseau/agtmls-mcp) | Model Context Protocol server over stdio | Give an agent registry tools and resources |
| [`agtmls-lsp`](https://github.com/sebastienrousseau/agtmls-lsp) | Language server: diagnostics, frontmatter completion, code actions | Author skills in an editor |
| [`agtmls-scorecard`](https://github.com/sebastienrousseau/agtmls-scorecard) | Automated rubric scorer against `agtmls/docs/SCORECARD.md` | Gate repository quality in CI |

---

## Capabilities at a glance

| Area | Capability | Status |
| :--- | :--- | :--- |
| Tools | `agtmls_search`, `agtmls_show`, `agtmls_audit`, `agtmls_digest`, `agtmls_verify` with full schemas & annotations | Shipped |
| SEP-2640 Resources | Canonical `skill://{name}` URIs (`agtmls://skill/{name}` legacy alias accepted) plus `agtmls://index` | Shipped |
| Prompts | `prompts/get` templates (`review-skill`, `harden-skill`) | Shipped |
| Confinement | Strict refusal of `..`, URL-encoded escapes, absolute paths and symlinks | Shipped |

---

## Ecosystem comparison

`agtmls-mcp` is read-only, offline, and ships zero HTTP clients in its dependency tree, ensuring local skills never leave the machine.

| Property | `agtmls-mcp` | Remote Skill MCP Servers |
| :--- | :---: | :---: |
| Offline / zero network | Yes (no HTTP client) | No |
| SEP-2640 `skill://` URIs | Yes | Partial |
| Read-only trust boundary | Enforced in code | Varies |

See [`docs/COMPARISON.md`](docs/COMPARISON.md) for the complete family matrix.

---

## Benchmarks

Newline-delimited JSON-RPC over stdio answers `initialize`, `resources/list`, and `tools/call` in single-digit milliseconds locally.

---

## Features

### Tools

| Tool | Answers |
| :--- | :--- |
| `agtmls_search` | Ranked skill shortlist with content digest and risk level |
| `agtmls_show` | Full record for one skill |
| `agtmls_audit` | Static security findings with stable rule IDs |
| `agtmls_digest` | Skill content address compared against `index.json` |
| `agtmls_verify` | Verifies an installed runtime tree against its lockfile |

### Resources

| URI | Content |
| :--- | :--- |
| `agtmls://index` | The registry index |
| `skill://{name}` | That skill's `SKILL.md` (SEP-2640; `agtmls://skill/{name}` also accepted) |
| `skill://{name}/{file}` | Another file belonging to the skill (`agtmls://skill/{name}/{file}` also accepted) |

### Architecture

All dispatch lives in the library crate; the binary is a thin stdio shim. Tool
failures return `isError: true` content rather than JSON-RPC protocol errors so
the calling model can recover cleanly.

---

## Configuration

| Variable / Flag | Effect |
| :--- | :--- |
| `AGTMLS_HOME` / `--registry` | Path to local AgtMLS registry checkout |
| `AGTMLS_SPEC` | Path to `agtmls-spec` rules required by `agtmls_audit` (refuses to run unarmed) |

---

## Examples

- [`tests/protocol.rs`](tests/protocol.rs): JSON-RPC initialize, tool calls, SEP-2640 `skill://` reads, legacy alias, and path-traversal refusal tests
- [`tests/manifests.rs`](tests/manifests.rs): verifies `glama.json` and `server.json` match `Cargo.toml`

---

## When not to use agtmls-mcp

- **Mutating the registry.** `agtmls-mcp` never writes to the registry it vouches for.
- **Remote HTTP transport.** Local stdio only; there is no HTTP client or server in the dependency tree.

---

## Development

```bash
cargo fmt --all --check
cargo clippy --all-targets --all-features -- -D warnings
AGTMLS_HOME=../agtmls cargo test --all-features
```

---

## Security

Untrusted client resource URIs containing `..`, percent-encoded traversal, absolute paths, or symlinks are refused without canonicalisation. `#![forbid(unsafe_code)]`, zero HTTP dependencies, CycloneDX SBOM + Sigstore attestations, and `harden-runner` `egress-policy: block` in CI.

Report vulnerabilities according to [`SECURITY.md`](SECURITY.md).

---

## Documentation

| Document | Purpose |
| :--- | :--- |
| [`glama.json`](glama.json) | Glama MCP server directory manifest |
| [`server.json`](server.json) | MCP registry manifest |
| [`tests/protocol.rs`](tests/protocol.rs) | Protocol and security tests |
| [`DEVELOPMENT.md`](DEVELOPMENT.md) | Toolchain setup and local CI reproduction |
| [`docs/POLICIES.md`](docs/POLICIES.md) | Toolchain floor, dependency and support policies |
| [`docs/COMPARISON.md`](docs/COMPARISON.md) | Ecosystem comparison context |
| [`AGENTS.md`](AGENTS.md) | Invariants for AI-assisted contributors |
| [`SECURITY.md`](SECURITY.md) | Private disclosure policy and trust boundaries |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Pull request and commit signing guidelines |
| [`CHANGELOG.md`](CHANGELOG.md) | Per-release history |
| [`agtmls/docs/IMPLEMENTATION-PLAN.md`](https://github.com/sebastienrousseau/agtmls/blob/main/docs/IMPLEMENTATION-PLAN.md) | Shared family roadmap and scored audit |

---

## Stability guarantees

- **SemVer axis:** `agtmls-core` is pinned to the exact crates.io release (`=0.0.36`). Strict lockstep keeps MCP findings identical to the CLI.
- **URI stability:** `skill://{name}` is canonical; `agtmls://skill/{name}` remains accepted as a compatibility alias.

---

## License

Dual-licensed under the **Apache License, Version 2.0** and the **MIT License**,
at your option:

- [Apache License, Version 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)

<p align="right"><a href="#contents">Back to Top</a></p>
