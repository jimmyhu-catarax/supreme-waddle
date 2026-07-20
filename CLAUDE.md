# CLAUDE.md

Project memory for **supreme-waddle**. Every session — on every Claude account — reads this file first. Keep it accurate; it is the shared brain of the project.

## What this repo is

A **multi-agent orchestration framework** for Claude Code. The operating model is strategist/executor:

- **Fable** is the strategist/manager: it plans, decomposes work, delegates, reviews results, and decides next steps.
- **Opus** and **Sonnet** are executors: they do the bulk of the work in isolated subagent contexts.

The goal is **token efficiency, not speed** — the expensive model does the small planning-and-judgment share; the cheaper models carry the large execution share at their own rates, in contexts that never bloat the strategist's history.

Full rationale and reference: `docs/ORCHESTRATION.md`.

## How to work in this repo

**Start every session by invoking the protocol: type `/orchestrate`.** It installs the strategist/executor operating mode for the session and works regardless of which model is in the prompt box:

- If the prompt box is **Fable**, Fable is the strategist directly and delegates execution to the `executor-opus` / `executor-sonnet` subagents.
- If the prompt box is **Opus or Sonnet**, the main model becomes a dispatcher: it routes planning and review to the `strategist` subagent (Fable) and execution to the executor subagents.

Recommended: set the prompt box to **Fable** for the leanest, cheapest strategist context.

### Delegation targets (subagents in `.claude/agents/`)

| Agent | Model | Use for |
|---|---|---|
| `strategist` | Fable | Planning/review, only when the main model is not Fable |
| `executor-opus` | Opus | Complex or high-stakes execution |
| `executor-sonnet` | Sonnet | Routine/bulk execution (the default) |
| `reviewer` | Sonnet | Mechanical verification (run tests/lint/repro) |

Subagents cannot spawn subagents — the prompt-box model always drives the loop.

## Documentation discipline (required)

This repo is worked on by **2–3 different Claude accounts**, so the shared docs are the only memory between sessions. Every iteration:

1. **`WORKLOG.md`** — add a newest-first entry (template: `docs/worklog/TEMPLATE.md`): date, account/session handle, models used, what changed, verification, next steps. For substantial sessions also add `docs/worklog/YYYY-MM-DD-<slug>.md` (one file per session → no merge conflicts).
2. **`CLAUDE.md`** — append durable decisions/conventions/gotchas to "Living decisions" below. Small, additive entries only.
3. `git pull --rebase` before committing. If `WORKLOG.md` conflicts, **keep both entries**.

## Git conventions

- Work on a feature branch, not the default branch. Branch names: `claude/<topic>-<shortid>`.
- Commit with clear, descriptive messages.
- `git push -u origin <branch>`; open a **draft** PR if one doesn't already exist for the branch.
- Never force-push a shared branch. Pull/rebase before pushing to avoid clobbering another account's work.
- A merged PR is finished — start follow-up work as a fresh change off the latest default branch.

## Multi-account coordination

- Prefer **one branch per account per line of work** to avoid stepping on each other.
- Announce intent in the worklog before large changes so a concurrent session can see it.
- Keep `CLAUDE.md` edits small and additive; treat it as append-mostly.

## Living decisions

Append durable decisions here (newest first), each as a dated one- or two-line entry.

- **2026-07-19** — Adopted the Fable-strategist / Opus-Sonnet-executor model via a `/orchestrate` skill + subagents. Chose subagent delegation (not the Claude Code advisor tool) as the core mechanism, because the advisor tool runs the *stronger* model as an advisor to a *weaker* main model — the opposite of Fable-directs-down — and Fable is not currently offered as an advisor. Token savings come from (a) executors billing at cheaper rates and (b) keeping the Fable context lean since history is re-billed every turn.
