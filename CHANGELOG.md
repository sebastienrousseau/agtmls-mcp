<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

## [Unreleased]

### Added

- The server has a manual page, `man agtmls-mcp`, in `man/`. It is written by
  hand, because the server reads its own arguments, and a test compares it
  with `--help` both ways. `make install` and `make uninstall` are new and
  take `PREFIX` and `DESTDIR`; CI fails when the page is missing or `man`
  warns.

### Changed

- step-security/harden-runner 2.24.0 -> 2.24.1.

## [0.0.36] - 2026-12-26

**In lockstep with the AgtMLS family.** Advances `agtmls-mcp` to `0.0.36`.

### Added

- SEP-2640 `skill://{name}` canonical resource URIs in `resources/list` and
  `resources/read`, retaining `agtmls://skill/{name}` as a backward-compatible
  alias (Plan P2.12).

### Changed

- Pinned `agtmls-core` to `=0.0.36` (Unicode 16.0.0 emoji bases, binary
  skipping, and `AGT-DRIFT-001` through `AGT-DRIFT-006`).
- Added OpenSSF Scorecard workflow (`egress-policy: block`) and family plan
  link in `README.md` (P0.2, P0.8).

## [0.0.35] - 2026-11-17

**In lockstep with the AgtMLS family.** Every member of the family now
releases at one version, so agtmls-mcp moves from 0.0.3 to 0.0.35.

### Changed

- `agtmls-core` pinned at `=0.0.35` (was `=0.0.3`), which brings lockfile
  path confinement (core 0.0.4) and JSON rule sources (core 0.0.5). `agtmls_audit` reads
  the agtmls-spec 0.0.35 rules (57) from `AGTMLS_SPEC` as before; no
  API change.

## [0.0.3] - 2026-11-13

### Added

- `prompts/get` handler rendering `review-skill` and `harden-skill` messages and
  rejecting missing required arguments with JSON-RPC `-32602`.
- Read-only behaviour annotations (`readOnlyHint`, `destructiveHint`,
  `idempotentHint`, `openWorldHint`), human titles, parameter descriptions and
  constraints, and `outputSchema` / `structuredContent` across all five tools.

### Changed

- **`agtmls-core` comes from crates.io**, pinned exactly at `=0.0.3` (was a git
  revision), so this crate can be published and a consumer can audit the
  dependency from the registry. `agtmls_audit` passes the loaded rule set to
  `skill::audit_skill`, and `agtmls_verify` resolves native agent directories
  (`aider`, `antigravity`, `claude`, `codex`) and per-agent lockfile entries
  through `agtmls_core::lockfile`.
- `KEYS.asc` trusts a second maintainer signing key,
  `SHA256:kIOPAavp1TCEauTr1tTIN3cv+tSs6F9m/4lZjuM9tqk`, so release tags can
  be signed on either maintainer machine. Each key line now carries its
  fingerprint for out-of-band checks.
- **The MSRV is now Rust 1.89.0** (was 1.86.0), the floor shared by the
  portfolio's Rust repositories. `rust-version` and the README badge move
  together.

## [0.0.2] - 2026-10-03

### Added

- Terminal demo animation `.github/demo.gif` and VHS tape `.github/demo.tape` with `make demo` target.
- Developer `Makefile` supporting `all`, `check`, `clippy`, `test`, `fmt`, `demo`, and `clean`.
- Directory and registry manifests `glama.json` and `server.json`.
- Complete dual licensing under `Apache-2.0 OR MIT` with `LICENSES/` directory and root `LICENSE`.
- Development invariants and verification gates documentation in `AGENTS.md`.

## [0.0.1] - 2026-09-19

### Added

- JSON-RPC 2.0 over stdio, MCP protocol `2025-06-18`.
- Tools: `agtmls_search`, `agtmls_show`, `agtmls_audit`, `agtmls_digest`,
  `agtmls_verify`.
- Resources: `agtmls://index` and `agtmls://skill/{name}[/{file}]`.
- Prompts: `review-skill`, `harden-skill`.
- `agtmls_audit` refuses to run without a rule set. An audit with no rules
  reports clean, which is indistinguishable from a clean skill.
- Resource URIs are treated as untrusted input: `..`, absolute paths and
  symlinks are refused rather than resolved.
- Tool failures are returned as content with `isError`, not as protocol
  errors, so the model can read them and decide.
- Eight protocol tests, including path traversal and the
  no-registry-configured path, which is the failure a user actually hits.
