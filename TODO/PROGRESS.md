# Progress

`TODO/INDEX.md` holds 6 entries: 6 open, 0 partial, 0 blocked, 0 done.

This page has the counts, the state, the work order and the questions for
the owner. `docs/HANDOFF.md` has the pins and upstream crate notes. Write
the current state only; git keeps the history.

## State

- Repository is a skeleton on 2026-12-01; no workspace or release exists
  (T-001).
- Open GitHub issues `#1` to `#3` are mapped in `TODO/issues.md` and
  `TODO/github.txt`.
- `.github/workflows/issue-sync.yml` and `scripts/session-start.sh` are
  pinned to `PodUtils/podcrates` `v0.86.0`.

## Work order

Finish each entry, close it in place, update this page in the same commit,
then take the next one.

1. T-001 (P1): Bootstrap Rust workspace, static musl CI, `podkey-todo`
   member and release workflow.
2. T-002 (P1): Write socket protocol, secret hand-off contract and file
   inventory specification (GitHub #3).
3. T-003 (P1): Implement kernel instance guard, RAM runtime directory,
   guarded stale sweep and signal cleanup (GitHub #2).
4. T-004 (P1): Implement in-memory age key store with `mlock`,
   no-core-dump, zeroize and time-window expiry (GitHub #3).
5. T-005 (P1): Implement peer-checked Unix socket and Windows named pipe
   server with CLI commands and JSON audit (GitHub #3).
6. T-006 (P1): Implement `podkey exec` child hand-off over `memfd` or pipe
   with canary leak and identity tests (GitHub #1).

## Questions for the owner

None blocking on 2026-12-01.
