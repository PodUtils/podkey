# Roadmap

The milestones of the work record for `podkey`, in order. Open work is an
entry in `TODO/`.

## M0: Bootstrap and protocol design

The Cargo workspace, `podkey-todo` member, static musl CI, `publish.yml`
(`crates-io = false`), `pod-manual` CLI shell and the socket protocol,
child hand-off contract and runtime file inventory document exist (T-001,
T-002).

## M1: Instance guard, zero-leftover runtime and hardened memory store

The kernel single-instance guard, guarded `podkey-run-<16 hex>` sweep,
RAM-backed runtime directory, async-signal-safe cleanup, `mlock`,
no-core-dump hardening, zeroize and time-window expiry pass unit and
signal/kill tests (T-003, T-004).

## M2: Cross-platform IPC, CLI commands, audit log and child hand-off

Peer-checked Unix socket and Windows named pipe server, `unlock`,
`decrypt`, `sign`, `derive`, `status --json`, `lock`, JSON audit lines and
`podkey exec` `memfd`/pipe hand-off with canary leak tests pass on Linux
and Windows (T-005, T-006).

## M3: Release, cross-platform acceptance and blind QA

Linux and Windows (Git Bash and PowerShell) acceptance, core-dump absence
proof, `pod-lab` lanes, POSIX `sh` installer, blind QA pass,
`SHA256SUMS.sigstore.json` and `ghcr.io/podutils/podkey` publication are
verified for the first beta tag.
