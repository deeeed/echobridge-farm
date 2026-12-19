---
platforms: [mobile, ios, android, web]
postRunDebrief: true
---

# Fix an EchoBridge bug

- [ ] Read the task, acceptance criteria and affected code. Read {{recipe_quality_path}} and {{review_quality_path}} before planning proof.
- [ ] Reproduce the bug on the target where it was reported, before changing code. Select the closest recipe with the EchoBridge runner's list and describe commands, or use a focused failing test when no runtime is involved. Keep the failing output under `artifacts/`. If a valid target shows the bug is already fixed or does not reproduce, write `artifacts/no-change-report.md` and `artifacts/learnings.md`, then close with `./mark no-change --reason "..."` (add `--already-fixed` when it applies). A missing device, backend or credential is `./mark blocked --reason "..."`, never "not reproducible".
- [ ] Name the root cause with file and line references, then fix it with the smallest change. Add a regression test that fails without the fix.
- [ ] Run the same reproduction after the fix on the real target, retain the artifact package, and record any uncovered criteria. Use `recording.sync.lifecycle` when the fix affects recording or sync. The proof this task claims is the after-fix attempt selected in `artifacts/latest-valid-recipe-run.json`. To publish the failing capture, declare it as before evidence in the optional `artifacts/evidence-manifest.json`.
- [ ] Changed-file CI [DETERMINISTIC: ci.local_check] - call this step through `./mark N`; the engine runs the frozen command. Read failures and fix them; do not launch validation commands.

- [ ] Write artifacts/pr-description.md (symptom, root cause, fix, before and after evidence) and artifacts/learnings.md, then close the task through ./mark. Write `artifacts/learnings.md` in Learnings v1: first line `# Learnings v1`, then `- None` when there is none, or one entry per failure in this run that is likely to recur: `- <kind>: <one-line lesson>` with two-space-indented fields. Kinds: `add`, `edit` or `retire` for a review rule (`evidence: <repo> <path>:<line>`; `family: <file>.md#<section>`, or `examined: <file>.md#<section>, ...` for an add; `confirmation: run <other run id> <path>:<line>`, `fix <owner/repo#n>` or `none`, where this run's own report or review is `none`), `recipe-broken` or `recipe-missing` for a recipe, `workflow` for a template, tool or setup step. `./mark` validates the format and warns on a malformed file.
