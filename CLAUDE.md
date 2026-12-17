# Know Your Curve: rules for agents

## Never

- Never bind anything to port 5173. Use 5290 for the app and 5291 for tests.
- Never commit `data/` or any real person's answers, notes or recordings.
- Never change the schedule, items or grading while a run is in progress.
- Never add dependencies without a reason written in the plan.

## Language

Everything is in English: UI, material, code, comments, docs, commits and PRs.

## Working

- Plans follow Plan and Act: `tasks/<number>-<name>/draft.md`, then `implementation_plan.md`, then `audit_report.md`.
- Test with a temporary data folder, never the real one.
- Say how each claim was checked: measured, read in code or a source, or a guess.
- Comments: none by default, at most 2 lines.

## Design

Atelier style: warm paper, warm ink `#1c1814`, one vermilion accent `#d94f30` for state only, Instrument Serif, DM Sans and JetBrains Mono, paper grain overlay, honour `prefers-reduced-motion`.
