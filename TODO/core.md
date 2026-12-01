Runtime lifecycle guard, hardened in-memory store, cross-platform IPC
server and zero-disk child secret hand-off for `podkey`.

# T-003: Implement kernel instance guard, RAM runtime directory, guarded stale sweep and signal cleanup (GitHub #2)

**Source:** GitHub #2
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

A secret agent must leave no leftover socket, lock or scratch file after
clean exit, signal termination or `SIGKILL`. GitHub `#2` requires: a
kernel-object single-instance guard (Linux abstract Unix socket per uid or
`flock` in shared-`XDG_RUNTIME_DIR` namespace mode; refuse to start if
guard cannot be decided), stale sweep matching `podkey-run-<16 hex>` owned
by the current user running strictly after guard acquisition, mode `0700`
per-process directory under `XDG_RUNTIME_DIR` (logging any temp-dir
fallback), and an async-signal-safe signal pipe routing `SIGTERM`,
`SIGINT` and `SIGHUP` through normal cleanup.

## Premise

Read GitHub `#2` on 2026-12-01. Linux abstract socket guard property is
evidenced in `#2`.

## Approach

1. Acquire the kernel instance guard first; fail closed on bind error or
   active holder with a named message and zero filesystem side effects.
2. Sweep only `podkey-run-` plus exactly 16 hex digits owned by the
   current uid, then create the new random `0700` per-process directory.
3. Route `SIGTERM`, `SIGINT` and `SIGHUP` through a self-pipe to normal
   directory teardown.
4. Add tests for `SIGKILL` recovery, duplicate-instance refusal,
   `SIGTERM`/`SIGINT`/`SIGHUP` cleanup, non-matching/other-uid directory
   preservation, unset `XDG_RUNTIME_DIR` warning and scratch tree
   before/after identity.

## Prove

```sh
cargo test -p podkey-core lifecycle
```

# T-004: Implement in-memory age key store with mlock, no-core-dump, zeroize and time-window expiry (GitHub #3)

**Source:** GitHub #3
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

cfb ask A-X-08 (GitHub `#3`) requires unlocking an age identity once at
the console with a passphrase (`podkey unlock --window 24h`), holding keys
strictly in locked memory (`mlock`), disabling core dumps
(`PR_SET_DUMPABLE=0` / `RLIMIT_CORE=0`), zeroizing all key buffers on lock
or drop, and ending access deterministically with one documented exit code
when the time window expires or `podkey lock` runs.

## Premise

Read GitHub `#3` on 2026-12-01. Never pass passphrases or secrets via
`argv` or disk files.

## Approach

1. Harden process memory on startup (`RLIMIT_CORE=0`,
   `PR_SET_DUMPABLE=0`, `mlock` for key buffers) with explicit capability
   diagnostics if `mlock` is constrained by host limits.
2. Implement console passphrase unlock of age identities, in-memory key
   storage with explicit zeroization on drop/lock/expiry, and monotonic
   deadline enforcement.
3. Add tests verifying core-dump hardening, post-window expiry refusal
   with a dedicated exit code and zeroization on `lock`.

## Prove

```sh
cargo test -p podkey-core keystore
```

# T-005: Implement peer-checked Unix socket and Windows named pipe server with CLI commands and JSON audit (GitHub #3)

**Source:** GitHub #3
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

cfb ask A-X-08 (GitHub `#3`) requires serving `decrypt --in FILE`, `sign`,
`derive`, `status --json` and `lock` to allowed local callers over a Unix
socket (`SO_PEERCRED` peer uid verification) on Linux/macOS and a
SID-restricted Windows named pipe working from both Git Bash and
PowerShell, emitting one JSON audit line per operation without ever
logging secret bytes.

## Premise

Read GitHub `#3` on 2026-12-01. `pod-manual` exists in
`PodUtils/podcrates` `v0.86.0`.

## Approach

1. Implement the Unix socket listener enforcing `SO_PEERCRED` uid equality
   and the Windows named pipe listener enforcing current-user SID DACL.
2. Implement CLI commands `unlock --window`, `decrypt --in`, `sign`,
   `derive`, `status --json`, `lock` and `man` via `pod-manual`.
3. Emit one structured JSON audit line per operation and refusal; add
   tests verifying cross-user refusal and Windows Git Bash / PowerShell
   pipe interoperability.

## Prove

```sh
cargo test -p podkey-cli ipc
```

# T-006: Implement podkey exec child hand-off over memfd or pipe with canary leak and identity tests (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

When lending a secret to a child process (`podkey exec <secret> <argv>`),
the secret must never appear in `argv`, the environment, any file on disk,
audit logs or error output. GitHub `#1` requires explicit secret naming
(no default or search), `SO_PEERCRED` + unlocked agent check, caller
identity policy verification before fd creation, secret encoding/size/
header validation, sealed `memfd_create` (with pipe fallback when denied
and optional `/proc/self/fd/N`), stripping unlock environment variables,
forwarding `SIGTERM`/`SIGINT`, returning child exit code, JSON auditing
and one fixed opaque error sentence on internal failure.

## Premise

Read GitHub `#1` on 2026-12-01. Clean-room implementation in 0BSD from the
specification in `#1`; do not copy GPL donor code. Confirm `memfd`
usability via `pod-hostprobe` and fall back to a pipe when denied.

## Approach

1. Implement `podkey exec` behind injectable store, fd and spawn traits so
   unit tests can verify every contract invariant cleanly.
2. Strip unlock-related environment prefixes before spawning, inherit only
   the secret fd (`PODKEY_FD`), forward signals and emit one fixed error
   message on any internal failure.
3. Add all acceptance tests from `#1`: fake store/spawn assertions on
   `argv`/env/exit code, canary non-leak across all failure paths, missing
   secret usage error with 0 store calls, identity mismatch before fd
   creation, `SIGKILL` leaving zero files in state dir or `/tmp`, and
   wrong-uid refusal audit logging.

## Prove

```sh
cargo test -p podkey-core -p podkey-cli exec_handoff
```
