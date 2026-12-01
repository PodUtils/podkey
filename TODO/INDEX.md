# Index

Each entry of the work record for podkey, one row each, sorted by id.
The entry is in the area file that its row links. It closes there, with
its Prove run and the result written.

`TODO/PROGRESS.md` has the only work order. `TODO/RULES.md` gives the
rules of the record. `TODO/issues.md` maps each GitHub issue to its
entries.

`pod-todo set` and `pod-todo counts` derive the counts from the rows.
`pod-todo check` makes sure that the counts, the rows and the entries
agree.

## Values

**Priority.**

- **P0**: correctness fails, data is lost, or the process stops.
- **P1**: work on the path of the next milestone, or a check that the
  rules need.
- **P2**: worth doing; nothing is wrong without it.
- **P3**: worth recording, so that nobody must find it again.

**Effort.** S is less than one day. M is some days. L is one week. There
is no XL: make two entries.

**Status.** `open`, `partial`, `blocked` or `done` (`TODO/RULES.md`).

**Milestone.** As in `TODO/ROADMAP.md`: M0 Bootstrap and protocol spec, M1 Runtime guard and memory store, M2 Cross-platform IPC and exec hand-off, M3 Release and QA.

**Category.** `defect`, `feature`, `measurement`, `release`, `chore`,
`research` or `docs`.

## Entries

**6 entries: 6 open, 0 partial, 0 blocked, 0 done.**

| Priority | open | partial | blocked | done | total |
| --- | --- | --- | --- | --- | --- |
| P0 | 0 | 0 | 0 | 0 | 0 |
| P1 | 6 | 0 | 0 | 0 | 6 |
| P2 | 0 | 0 | 0 | 0 | 0 |
| P3 | 0 | 0 | 0 | 0 | 0 |
| **All** | 6 | 0 | 0 | 0 | 6 |

| ID | Priority | Effort | Milestone | Category | Status | Item |
| --- | --- | --- | --- | --- | --- | --- |
| [T-001](bootstrap.md) | P1 | M | M0 | chore | open | Bootstrap Rust workspace, static musl CI, pod-todo member and release workflow |
| [T-002](bootstrap.md) | P1 | M | M0 | docs | open | Write socket protocol, secret hand-off contract and file inventory specification (GitHub #3) |
| [T-003](core.md) | P1 | M | M1 | feature | open | Implement kernel instance guard, RAM runtime directory, guarded stale sweep and signal cleanup (GitHub #2) |
| [T-004](core.md) | P1 | L | M1 | feature | open | Implement in-memory age key store with mlock, no-core-dump, zeroize and time-window expiry (GitHub #3) |
| [T-005](core.md) | P1 | L | M2 | feature | open | Implement peer-checked Unix socket and Windows named pipe server with CLI commands and JSON audit (GitHub #3) |
| [T-006](core.md) | P1 | M | M2 | feature | open | Implement podkey exec child hand-off over memfd or pipe with canary leak and identity tests (GitHub #1) |
