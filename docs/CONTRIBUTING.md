# Contributing to Memuvi

*(Formerly Engram — technical specs, commands, and internal package paths retain `engram` names during the transition.)*

## Docs first — code follows

Authority order, no exceptions:
1. `SRS-engram-v2.md` — what/why. Does not get reopened by a PR.
2. `DESIGN.md` — how. Disputes go here first, as text, before code.
3. `TECH-STACK.md` — with-what.
4. `BUILD-PLAN.md` / `BUILD-RANKS.md` — build order and importance.

If your change contradicts any of the above, update the doc first (small, explicit edit) and get it acknowledged — otherwise the PR will be closed.

## Frozen rules (will fail review)
- No LLM calls anywhere in `emit` / `recall` / `consolidate` paths (`NFR2`).
- No vector DB — embedded KV only (`NFR3`).
- Append-only: records are never mutated in place (`FR17`).
- No hidden scheduler: maintenance runs only inside `consolidate(tick)` (`FR10`).
- ACL pre-filter before any ranking/combining (`FR13`).
- No new external dependencies without discussion — stdlib-first (see `TECH-STACK.md`).

## Current status & where to help
`v0.1.0` (P0–P6) is shipped and green (see `BUILD-PLAN.md`). Current focus areas:
- **Platform verification:** macOS runtime testing and clean-room Windows standalone archive-to-MCP verification.
- **v1.1 candidates:** Dogfood feedback (`UC5`) and parked proposals in `IDEAS.md` §4.

Open an issue naming the file(s) or platform check you want (e.g. `internal/index/rebuild.go`) so it can be marked claimed. Small, finished slices beat large drafts.

## PR expectations
- `gofmt -l` clean, `go build ./...`, `go vet ./...`, and `go test -race ./...` green.
- New logic ships with a test proving the doc clause it implements (cite the FR/M-item in the test name, e.g. `TestM6_SupersedeAppendOnly`).
- No test-compat shims: phases must test against real outputs of prior phases.
- Update the relevant doc if behavior changes — code and docs land together.

## Setup
```bash
go build ./...
go vet ./...
go test -race ./...
