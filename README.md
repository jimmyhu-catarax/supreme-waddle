# supreme-waddle

A **multi-agent orchestration framework** for Claude Code. **Fable** plans and manages; **Opus** and **Sonnet** execute. Built for **token efficiency, not speed**, and for a repo shared by 2–3 Claude accounts.

## Quick start

1. Open the repo in Claude Code (web or desktop). Set the prompt-box model to **Fable** for best efficiency (Opus or Sonnet also work).
2. Type **`/orchestrate`** at the start of the session.
3. Describe the task. Fable will plan it, delegate execution to Opus/Sonnet subagents, review the results, and record progress in `WORKLOG.md`.

That's it — the skill installs the strategist/executor protocol for the whole session.

## How it works

- **Strategist (Fable)** does the small planning-and-judgment share of the work and keeps a lean context.
- **Executors (Opus for complex, Sonnet for routine)** do the large execution share in isolated subagent contexts, billed at their cheaper rates, so their tokens never bloat Fable's history.

The savings come from (1) running the bulk of tokens on cheaper models and (2) keeping the expensive Fable context small, since the API re-bills the full history every turn. Full rationale: [`docs/ORCHESTRATION.md`](docs/ORCHESTRATION.md).

## Layout

```
.claude/
  skills/orchestrate/SKILL.md   # /orchestrate — session entry point
  agents/
    strategist.md               # Fable  — plans/reviews (when main model isn't Fable)
    executor-opus.md            # Opus   — complex/high-stakes execution
    executor-sonnet.md          # Sonnet — routine/bulk execution (default)
    reviewer.md                 # Sonnet — mechanical verification
  settings.json                 # modest permission allowlist for routine ops
CLAUDE.md                       # shared conventions + living decisions (read first)
WORKLOG.md                      # cross-account, cross-session memory (newest first)
docs/
  ORCHESTRATION.md              # rationale + full reference
  worklog/TEMPLATE.md           # worklog entry template + per-session detail files
```

## Working across accounts

This repo is meant to be worked on by more than one Claude account. Read `CLAUDE.md` and the top of `WORKLOG.md` first, work on your own branch, update the worklog every iteration, and `git pull --rebase` before committing. Details in `CLAUDE.md` → *Multi-account coordination*.
