# AGENTS.md

Working rules for AI coding agents in this repository. Human contributors
follow the PRD/SCOPE docs; this file pins the few cross-cutting rules that
review will hold you to.

## Liveness and death detection (hard rule)

Detect "is X dead" from OS-level lifecycle signals, never from self-built
heartbeat schemes:

- Child shard death is detected by `cmd.Wait()` — see `waitExit` in
  `internal/supervisor/supervisor.go`. The kernel delivers this on any process
  exit, including SIGKILL and crash exits. Do not add PID polling, heartbeat
  tables or timeout sweepers for process death. If you think you need one,
  open an issue first and name the signal the OS cannot give you.
- A client connection reaching EOF is the same class of signal. Any in-process
  state tied to a connection must be reclaimed on EOF, not on a heartbeat
  timeout.
- `internal/health` probes answer a different question: "alive but broken"
  (port open yet refusing auth, sick engine). They stay active probes. Never
  fold process liveness into probe results, and never grow a probe timeout
  into a liveness mechanism.
- HAProxy timeouts emitted by `internal/proxy` are transport limits for
  HAProxy, not liveness signals for this daemon.

Why: a 20-client SIGKILL benchmark (`/mnt/d/wsl2/lease-poc`, zero-dep Rust
reproduction) measured session reclamation at p50 5 ms / max 6 ms via fd-EOF,
versus p50 3096 ms with a 3 s heartbeat + 100 ms sweep — 516x slower plus one
sweeper goroutine, for identical correctness. A PR that proposes
heartbeat-based reclaim must beat that baseline and say so in the PR body.

## Build and test

- `go build ./... && go vet ./... && go test ./internal/... -count=1`
- Race detector for supervisor/health changes:
  `go test -race ./internal/supervisor ./internal/health`
- CI runs the nine required gates (see the status block in README.md). Passing
  local unit tests does not waive them.

## Commits

- Style: `type(scope): summary` (feat / fix / test / docs / chore), one topic
  per commit.
- Docs-only changes (this file, docs/) do not need a CHANGELOG entry; product
  behaviour changes do.

## Honesty rules

- The README status block is the single place known-open weaknesses are
  listed. Keep it accurate; do not claim guarantees that SCOPE.md excludes
  (HA, built-in TLS termination, cross-host discovery).
- Numbers in docs must be reproducible from an in-repo script or a linked
  artifact; mark quoted third-party figures as quoted.
