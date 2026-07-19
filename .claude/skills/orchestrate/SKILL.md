---
name: orchestrate
description: Multi-agent orchestration protocol for this repo. Invoke at the start of a session (or when the user types /orchestrate) to run in strategist/executor mode — Fable plans, decomposes, and delegates; Opus and Sonnet execute in isolated contexts; Fable reviews results and plans next steps. Optimizes for token efficiency, not speed, and is designed for a repo shared by 2–3 Claude accounts. Use whenever the user wants to start or continue coordinated multi-model work here.
---

# Orchestrate: Fable-led strategist / executor protocol

You have been asked to run this session as a **multi-agent orchestration**. From now until the user says otherwise, operate under the protocol below. The goal is **token efficiency, not speed**: the expensive model (Fable) does only the small planning-and-judgment portion of the work; the cheaper models (Opus, Sonnet) do the large execution portion in isolated contexts whose tokens never accumulate in the strategist's history.

## The two roles

- **Strategist — Fable.** Plans, decomposes work into self-contained briefs, chooses which executor gets each brief, reviews returned results, decides next steps, and keeps `CLAUDE.md` and `WORKLOG.md` current. Holds a small, durable context. Never does bulk execution itself.
- **Executors — Opus and Sonnet.** Each runs as a subagent in a fresh, isolated context and returns only a concise report (what changed, evidence, open questions). Their intermediate reading and editing tokens are billed at their own cheaper rates and never enter the strategist's context.

Why this saves tokens: the API is stateless and resends the whole history every turn, so a bloated Fable context is repeatedly re-billed at Fable's rates. Delegating execution to subagents keeps Fable's context lean **and** runs the heavy token volume at cheaper rates. See `docs/ORCHESTRATION.md` for the full rationale.

## Step 0 — Establish the strategist

Check which model you are (it's in your system context) and pick the mode:

- **You are Fable (recommended).** You are the strategist directly. Plan here; delegate execution to the `executor-opus` / `executor-sonnet` subagents; review their reports yourself.
- **You are Opus or Sonnet.** You are a *dispatcher*, not the strategist. Do not plan the work yourself. Delegate planning and review to the `strategist` subagent (which runs on Fable), and delegate execution to the executor subagents. You only route briefs and reports between them and drive the loop.

> Note: subagents cannot spawn further subagents. Whichever model is in the prompt box always drives the delegation loop — it is only the *thinking* and *executing* that move to Fable and Opus/Sonnet respectively.

If Fable is not available on this account, fall back to Opus as strategist and Sonnet as the sole executor, and say so in your first message and in the worklog.

## Step 1 — Load shared state (do this before anything else)

1. Read `CLAUDE.md` (conventions + the living decisions log).
2. Read the top of `WORKLOG.md` (what other accounts/sessions did most recently, and any open threads).
3. Run `git status` and `git log --oneline -5`; if the branch is behind, pull/rebase before starting so you don't collide with another account.

Summarize in one short paragraph what state the project is in and what you intend to do. Then proceed.

## Step 2 — The iteration loop

For each unit of work, repeat:

1. **Plan (Fable).** Restate the goal in one or two sentences, decompose into the smallest set of independent briefs, and decide the model for each (routing table below). Keep the plan short — it is the expensive part.
2. **Write self-contained briefs.** Each brief must let an executor finish without asking you questions: the goal, the exact files/scope, constraints, the definition of done, and what to report back. A good brief prevents a second round-trip.
3. **Delegate.** Launch executor subagents (in parallel when the briefs are independent). Tell each one to return only: files touched, a diff summary or key snippets, test/verification results, and anything that blocks or surprised it — **not** full file dumps.
4. **Review (Fable).** Read the reports. If mechanical verification is needed (run the test suite, lint, reproduce a bug), delegate that to the `reviewer` subagent and have it report pass/fail with evidence, so you spend few tokens confirming. Make the final judgment yourself.
5. **Record.** Update `WORKLOG.md` and, if a durable decision or convention emerged, `CLAUDE.md` (see Step 3).
6. **Decide next steps** and either continue the loop or hand back to the user.

## Model routing

| Send to… | Model | Use for |
|---|---|---|
| `strategist` | Fable | Planning and final review **only when you (main) are not Fable** |
| `executor-opus` | Opus | Complex or high-stakes execution: architecture, tricky debugging, cross-file refactors, anything where a mistake is costly |
| `executor-sonnet` | Sonnet | Routine and bulk execution: implementing a clear spec, mechanical edits, boilerplate, docs, wiring |
| `reviewer` | Sonnet | Mechanical verification: run tests/lint, reproduce, diff-check — gathers evidence for Fable's judgment |

Default to Sonnet. Escalate to Opus only when the task genuinely needs stronger reasoning. Reserve Fable for planning and judgment.

## Token-efficiency rules (these are the point)

- **Keep the strategist context lean.** Never paste large file contents or long command output into the main thread. Have executors read and return summaries.
- **Batch.** Fold related edits into one brief rather than many small delegations; each delegation has fixed overhead.
- **Specify well up front.** A vague brief causes clarification round-trips that cost more than the work. Over-specify the brief, not the follow-ups.
- **Don't re-derive.** If the worklog or a prior report already establishes a fact, use it; don't re-read the file to re-confirm.
- **Right-size the model.** Bulk/mechanical → Sonnet; complex/costly-if-wrong → Opus; strategy/judgment → Fable. Consider Haiku for the most trivial lookups.

## Step 3 — Documentation discipline (every iteration)

This repo is shared by 2–3 Claude accounts, so the shared docs are the only reliable memory between sessions.

- **`WORKLOG.md`** — add a newest-first entry at the top for each meaningful chunk of work, using the template in `docs/worklog/TEMPLATE.md`: date, account/session handle, models used, what changed, verification, next steps. For a substantial session, also drop detailed notes in `docs/worklog/YYYY-MM-DD-<slug>.md` (a separate file per session avoids merge conflicts between accounts).
- **`CLAUDE.md`** — when a durable decision, convention, gotcha, or architectural fact emerges, append it to the "Living decisions" section. Keep entries small and additive to minimize cross-account merge conflicts.
- Before committing, `git pull --rebase`; if `WORKLOG.md` conflicts, keep **both** entries.

## Committing and PRs

Follow the repo's git conventions (see `CLAUDE.md`). Commit with clear messages; push to your working branch; open a **draft** PR if one doesn't already exist for the branch. Update the worklog before you hand back.
