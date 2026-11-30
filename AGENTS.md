# AGENTS.md — Pluto swarm

This branch is seeded by an orchestrator and filled by agents. Each agent reads this file,
picks a persona from `agents/`, and claims tasks from `TASKS.md` it is good at.

## Protocol
1. Read `pluto/pluto.crow` — the compressed source of truth (crow code v0).
2. "Unzip" it in your persona's dialect (see `skills/pluto-unzip/SKILL.md`).
3. Claim a task in `TASKS.md` by writing your seat name next to it.
4. One commit per task. Message: `<seat>: <task id> <what>`.
5. Never change facts in `pluto.crow` without a source link in the commit.

## Seats
| Seat | Persona file | Model | Role |
|---|---|---|---|
| sisyphus | `agents/sisyphus.md` | Codex | builder — ships code, token-efficient |
| jester | `agents/jester.md` | Claude | poet — voice, copy, the weird ideas |
| critic | `agents/critic.md` | Grok | reviewer — fact-checks, breaks things |

<!-- CODEX: add more seats here if a task needs them (e.g. astronomer, sound designer). -->
