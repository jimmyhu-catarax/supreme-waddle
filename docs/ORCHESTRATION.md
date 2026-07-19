# Orchestration framework — rationale & reference

This document explains **why** the framework is shaped the way it is and gives the full reference. The operational "do this now" instructions live in the `/orchestrate` skill (`.claude/skills/orchestrate/SKILL.md`); day-to-day conventions live in `CLAUDE.md`.

## The idea in one paragraph

Most of the tokens in a coding task are spent on **execution** (reading files, writing code, running commands), not on **reasoning** (deciding what to do). Reasoning is roughly 5–15% of tokens; execution is the other 85–95%. So run the reasoning on the most capable, most expensive model (Fable) and the execution on cheaper models (Opus, Sonnet). The strategist plans and judges; the executors do the volume. You get near-top-tier decision quality while paying top-tier rates on only a small slice of the tokens.

## Why this actually saves money (two mechanisms)

1. **Cheaper rates on the bulk.** Execution runs on Opus ($5/$25 per MTok) or Sonnet ($3/$15, intro $2/$10 through 2026-08-31) instead of Fable ($10/$50). The large token volume is billed at the lower rate.
2. **A lean strategist context — the bigger win.** The Claude API is stateless: every turn resends the entire conversation history and re-bills it. If the strategist read every file and command output itself, its history would balloon and be re-billed at Fable's rates *on every subsequent turn*. Because executors run in **isolated subagent contexts** and return only short reports, the strategist's context stays small. Fable pays for its briefs and the executors' summaries — not for the raw execution transcript.

The combination is what makes "not for speed, for token efficiency" real. (It is often *not* faster — there's delegation overhead and the strategist waits on executors. Speed is not the goal.)

## Why not the Claude Code advisor tool?

The [advisor tool](https://code.claude.com/docs/en/advisor) pairs a **fast main model** with a **stronger advisor** that it consults at decision points. That is the inverse of what we want:

- The advisor must be **≥** the main model in capability. Here Fable would be the advisor — sitting *above* Opus/Sonnet — which is the right *tier* relationship but the wrong *control* relationship: the advisor is consulted *by* the executor, it doesn't *direct* the executor.
- Claude Code currently **does not offer Fable as an advisor** (rollout-gated), and a Fable *main* model accepts only a Fable advisor.

So the advisor tool can't express "Fable plans and hands work down to Opus/Sonnet." Subagent delegation can, and it's the native primitive for it. The advisor tool is still a useful *complement* — see "Optional: advisors for executors" below.

## The pieces

| Piece | File | Role |
|---|---|---|
| Entry-point skill | `.claude/skills/orchestrate/SKILL.md` | Invoked as `/orchestrate`; installs the protocol for the session |
| Strategist subagent | `.claude/agents/strategist.md` (Fable) | Plans/reviews when the main model isn't Fable |
| Opus executor | `.claude/agents/executor-opus.md` (Opus) | Complex/high-stakes execution |
| Sonnet executor | `.claude/agents/executor-sonnet.md` (Sonnet) | Routine/bulk execution (default) |
| Reviewer | `.claude/agents/reviewer.md` (Sonnet) | Mechanical verification, evidence for Fable |
| Project memory | `CLAUDE.md` | Conventions + living decisions, read first each session |
| Work log | `WORKLOG.md` + `docs/worklog/` | Cross-account, cross-session memory |

## Two operating modes

The framework must work "regardless of what model is in the prompt box." It does so in one of two modes, chosen automatically at Step 0 of the skill:

**Mode A — Fable in the prompt box (recommended).**
Fable is the strategist directly. It plans, delegates execution to `executor-opus` / `executor-sonnet`, calls `reviewer` for verification, and judges the results itself. Leanest possible strategist context.

**Mode B — Opus or Sonnet in the prompt box.**
The main model is a *dispatcher*, not the strategist. It sends planning and review to the `strategist` subagent (Fable) and execution to the executor subagents. This still gives you Fable-quality strategy, but the main model's context accumulates the plans and reviews (not the heavy execution), so it's slightly less efficient than Mode A.

> **Key constraint:** subagents cannot spawn their own subagents. Whatever model is in the prompt box is the only one that can launch subagents, so it always drives the delegation loop. In Mode B the Fable `strategist` returns a plan; it's the main model that then dispatches executors.

If Fable isn't available on an account, fall back to Opus-as-strategist and Sonnet-as-executor, and note it in the worklog.

## The loop

```
load shared state (CLAUDE.md, WORKLOG, git)
        │
        ▼
   PLAN (Fable) ──► write self-contained briefs
        │
        ▼
  DELEGATE ──► executor-opus / executor-sonnet (isolated contexts, parallel when independent)
        │
        ▼
   REVIEW (Fable) ◄── reviewer (Sonnet) gathers verification evidence
        │
        ▼
   RECORD (WORKLOG + CLAUDE.md) ──► decide next steps ──► loop or hand back
```

## Model routing table

| Work type | Model | Why |
|---|---|---|
| Strategy, decomposition, final judgment | Fable | Best planning; kept to a small token share |
| Architecture, tricky debugging, cross-file refactor, security-sensitive code | Opus | Strong reasoning where mistakes are costly |
| Clear specs, mechanical edits, boilerplate, docs, wiring, bulk changes | Sonnet | The default workhorse; cheapest capable executor |
| Running tests/lint/build, reproduction, diff-checks | Sonnet (`reviewer`) | Evidence-gathering so Fable confirms cheaply |
| Trivial lookups/formatting (optional) | Haiku | Cheapest; only for the most mechanical tasks |

Default to Sonnet; escalate to Opus deliberately; reserve Fable for thinking.

## Practices that maximize efficiency

- **Keep the strategist context lean** — no large pastes; executors summarize.
- **Batch** related edits into one brief; each delegation has fixed overhead.
- **Over-specify briefs** so executors finish without a clarification round-trip.
- **Don't re-derive** facts already in the worklog or a prior report.
- **Right-size the model** per task.
- **Parallelize independent briefs** — it doesn't save tokens, but it costs nothing extra and shortens wall-clock.

## Cross-account collaboration

- Read `CLAUDE.md` and the top of `WORKLOG.md` first, every session.
- One branch per account per line of work; announce large changes in the worklog.
- Per-session detail files (`docs/worklog/YYYY-MM-DD-<slug>.md`) avoid merge conflicts; the single `WORKLOG.md` summary is append-at-top, keep-both-on-conflict.
- Keep `CLAUDE.md` edits small and additive.
- `git pull --rebase` before committing; never force-push shared branches.

## Optional: advisors for executors

Independently of the strategist role, you can give the **executor** subagents a Claude Code advisor so they escalate hard sub-decisions to a stronger model without involving Fable. Today, Opus-as-advisor for a Sonnet executor is available; Fable-as-advisor is rollout-gated. Configure with `advisorModel` in `.claude/settings.json` or `/advisor` — see the advisor docs. This is a refinement, not part of the core loop; add it only if executors are getting stuck on decisions that don't warrant a full trip back to the strategist.

## Honest caveats

- This is usually **not faster** — delegation and review add overhead. The win is cost and context hygiene.
- Very small tasks don't benefit; the delegation overhead can exceed the savings. For a two-line fix, just do it directly.
- Savings depend on discipline: vague briefs cause round-trips, and pasting big outputs into the strategist context defeats the purpose.
