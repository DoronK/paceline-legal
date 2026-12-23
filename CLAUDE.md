# CLAUDE.md

## Which issues an agent may pick up (owner, 2026-11-22)

An agent picks up only GitHub issues that carry its own work label:

- `Claude-work`: Claude Code agents (local sessions, their subagents, cloud sessions, auto-pilot).
- `Instinct-work`: Instinct.

Every new ticket gets a work label (owner, 2026-12-09; every repo since 2026-12-14): `Instinct-work` if Instinct can do it, else `Claude-work` with a comment saying why; only a ticket waiting on an owner choice or action takes `owner-action` instead. Who else may add work labels, the lane test, claims, hand-offs and the ledger: `DoronK/paceline` `AGENTS.md`, the one contract for this repo, paceline and mywoosh_garmin_sync. Every ticket being worked carries `in-progress`, whoever works it and however it was picked (owner, 2026-12-23): add it before the first step, take it off when you stop or finish; one that another session holds is taken. The `Claude Agent` lane note (the cloud lane has none since 2026-11-22), priority and ROADMAP order never make an issue workable. An issue without your work label may be worked only when the owner names it in the current request. If no issue carries your work label, say so and stop. Reviewing, merging or releasing work the owner asks for directly is not pickup.
