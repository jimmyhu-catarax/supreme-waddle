# Worklog entry template

Copy this block to the **top** of `WORKLOG.md` for each meaningful chunk of work (newest first).
For a substantial session, also copy it into a new file `docs/worklog/YYYY-MM-DD-<slug>.md` and expand the detail there.

```md
### YYYY-MM-DD — <short title>

- **Account / session:** <handle or identifier>
- **Strategist:** <Fable | Opus (fallback)>  ·  **Executors used:** <Opus / Sonnet / Reviewer>
- **Branch / PR:** <branch name> · <PR link or "none yet">
- **Goal:** <one or two sentences>
- **What changed:** <bullet the concrete changes — files, features, fixes>
- **Verification:** <tests/lint/build run and their result, or "not verified — why">
- **Token notes (optional):** <rough split, surprises, anything worth tuning>
- **Next steps / open threads:** <what a later session or another account should pick up>
```

Guidance:
- Keep the `WORKLOG.md` entry to the summary above; put long detail in the per-session file.
- On merge conflict in `WORKLOG.md`, keep **both** entries — never drop another account's line.
