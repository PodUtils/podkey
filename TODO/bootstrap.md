Workspace setup, build tooling, CI gates and protocol specification for
`podkey`.

# T-001: Bootstrap Rust workspace, static musl CI, pod-todo member and release workflow

**Source:** Repository skeleton setup (2026-12-01)
**Category:** chore
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

`PodUtils/podkey` holds only the skeleton documents and agent hooks. It
needs a Rust 2024 workspace, static musl and Windows CI, `podkey-todo`
member crate, `pod-manual` CLI shell and release/publish workflows
(`crates-io = false`).

## Premise

Read `PodUtils/podcrates:docs/design.md` on 2026-12-01. `PodUtils/podcrates`
`v0.86.0` provides `pod-todo`, `pod-manual`, `pod-lab`, `pod-hostprobe`,
`pod-identity`, `pod-tpm`, `pod-control` and `pod-core`.

## Approach

1. Create a Rust 2024 Cargo workspace with `podkey-core`, `podkey-cli` and
   `podkey-todo` (wrapping `pod_todo::main()`), matching the toolchain and
   lint rules of `PodUtils/podcrates` `v0.86.0`.
2. Add CI checks for format, clippy, Linux and Windows tests, static musl
   ELF verification (`PT_INTERP` / `DT_NEEDED`), 500-line file cap,
   commit-msg and `cargo todo check`.
3. Add beta release workflow (`SHA256SUMS`, `SHA256SUMS.sigstore.json`,
   `ghcr.io/podutils/podkey`, POSIX installer) and dry-run `publish.yml`
   with `crates-io = false`.

## Prove

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo todo check
```

# T-002: Write socket protocol, secret hand-off contract and file inventory specification (GitHub #3)

**Source:** GitHub #3
**Category:** docs
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

GitHub `#1`, `#2` and `#3` (cfb ask A-X-08) require a written local IPC
protocol (`unlock`, `decrypt`, `sign`, `derive`, `status`, `lock`), the
`podkey exec` child hand-off contract, the JSON audit record schema, exit
codes (including window-expired refusal) and the complete inventory of
files and environment variables `podkey` may touch.

## Premise

Read GitHub `#1` to `#3` on 2026-12-01. No protocol document exists yet
(2026-12-01, T-002).

## Approach

1. Write the protocol, hand-off and file-inventory specification under
   `docs/`.
2. Define exact message framing, peer authentication rules (`SO_PEERCRED`
   on Unix, DACL/SID check on Windows named pipe), audit fields and error
   codes.

## Prove

```sh
pod-todo check
```
