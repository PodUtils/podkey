# Handoff

Date: 2026-12-01.

## Current state

* Repository status: skeleton only; no Rust workspace or release binary
  exists (T-001).
* GitHub open issues: 3 (`#1` to `#3`). All are mapped in `TODO/issues.md`
  and `TODO/github.txt`.
* `PodUtils/podcrates` pin for watchers and `.github/workflows/issue-sync.yml`:
  `v0.86.0` (`22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`).

## Open GitHub issues

| Issue | Kind | Summary | Entries |
| --- | --- | --- | --- |
| #1 | report | Child process secret hand-off contract (`podkey exec`): `SO_PEERCRED`, identity policy, sealed `memfd` / pipe, unlock-env strip, opaque errors, canary tests | T-006 |
| #2 | report | Zero-leftover runtime lifecycle: kernel instance guard, guarded `podkey-run-<16 hex>` sweep, RAM `XDG_RUNTIME_DIR`, signal-pipe exit, file inventory test | T-003 |
| #3 | tracker | cfb ask A-X-08: in-memory secret agent with time window, `mlock`, no core dump, Unix socket + Windows named pipe, `unlock|decrypt|sign|derive|status|lock`, JSON audit | T-002, T-004, T-005 |

## Relevant upstream crates in `PodUtils/podcrates` (`v0.86.0`)

* Existing crates ready to consume on bootstrap: `pod-hostprobe`,
  `pod-identity`, `pod-tpm`, `pod-core`, `pod-manual`, `pod-lab`,
  `pod-todo`, `pod-testkit`, `pod-time`, `pod-control`.

## First steps for a fresh session

1. Run `sh scripts/session-start.sh` (or `--no-watchers` plus the two
   `--run-watcher` daemon tasks on Antigravity / Gemini Cloud; see
   `docs/hosted-sessions.md`).
2. Load `. ./scripts/cloud-env.sh`.
3. Follow `TODO/PROGRESS.md`: start with `T-001` (workspace bootstrap),
   `T-002` (socket protocol, hand-off contract and file inventory), then
   `T-003` through `T-006`.
4. Note donor licence rule on `#1`: `tailsplit` is GPL-3.0-or-later, so
   implement strictly from the clean-room specification in `#1` and never
   copy donor code.

## Open blockers and questions

* No owner ruling blocks any open entry on 2026-12-01.
