# podkey

`podkey` is an in-memory secret agent with a time window, like `ssh-agent`
for any secret. Unlock once at the console with a passphrase, hold keys in
locked non-dumpable memory only, serve `decrypt`, `sign`, `derive` and
child-process hand-off over a peer-checked local socket or Windows named
pipe, and lock automatically at window expiry.

## Status

Skeleton: design and work record only; no release exists (2026-12-01,
T-001).

## Planned capabilities

* Socket protocol, secret hand-off contract and complete runtime file and
  environment inventory specification (GitHub #1, #2, #3, T-002).
* Kernel-object single-instance guard (Linux abstract Unix socket or
  shared-XDG `flock`, Windows named mutex, macOS Mach port), guarded sweep
  of `podkey-run-<16 hex>` leftovers, RAM-backed `0700` per-process
  runtime directory and async-signal-safe cleanup on `SIGTERM`/`SIGINT`/
  `SIGHUP` (GitHub #2, T-003).
* In-memory age identity and secret store hardened with `mlock`,
  no-core-dump (`PR_SET_DUMPABLE=0`), zeroize on lock/drop and hard
  time-window expiry (`podkey unlock --window 24h`, `podkey lock`)
  (GitHub #3, T-004).
* Peer-verified Unix socket (`SO_PEERCRED`) and Windows named pipe server
  (Git Bash and PowerShell) serving `decrypt --in FILE`, `sign`, `derive`,
  `status --json` and `lock` with one JSON audit line per use and zero
  secrets on disk or in `argv` (GitHub #3, T-005).
* Zero-disk child secret hand-off (`podkey exec`) over sealed `memfd` (or
  pipe fallback), stripping unlock environment variables, checking caller
  identity policy before fd creation and proving zero canary leaks
  (GitHub #1, T-006).

## Relationship to PodUtils

* `PodUtils/podcrates`: provides shared crates (`pod-hostprobe`,
  `pod-identity`, `pod-tpm`, `pod-core`, `pod-manual`, `pod-lab`,
  `pod-todo`, `pod-testkit`).
* `PodUtils/podsnap`, `PodUtils/podrunner` and `PodUtils/podnet`:
  consumers that delegate credential custody and child secret hand-off to
  `podkey`.

## Documents

* [Agent rules](AGENTS.md)
* [Session handoff](docs/HANDOFF.md)
* [Owner decisions](docs/decisions.md)
* [Hosted sessions](docs/hosted-sessions.md)
* [Maintenance](docs/maintenance.md)
* [Work progress](TODO/PROGRESS.md)
* [Roadmap](TODO/ROADMAP.md)
* [Security](SECURITY.md)

## License

0BSD (`LICENSE`).
