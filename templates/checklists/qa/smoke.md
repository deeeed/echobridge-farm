---
platforms: [mobile, ios, android, web]
postRunDebrief: true
---

# Prove EchoBridge runtime smoke

- [ ] Record the checkout revision, selected runtime and acceptance criteria. Discover the bundled recipes through the EchoBridge runner. Read {{recipe_quality_path}} and {{review_quality_path}} before planning proof.
- [ ] Validate and run expo.config with the core adapter, saving its artifact package under this task's artifacts. Pass absolute task artifact paths; the runner resolves relative ones against the app directory.
- [ ] Validate and run smoke.navigation on the selected development runtime. Capture a screenshot and validate the artifact package. The default recipe HUD is recommended, especially in video, but is not mandatory. An unavailable runtime or failing smoke means blocked or failed QA.
- [ ] Run recording.sync.lifecycle when the change affects recording or sync. Add task-specific proof for criteria outside these bundled recipes and report uncovered criteria.
- [ ] Write artifacts/report.md and artifacts/learnings.md with scope, verdict, revision and evidence paths. Write `artifacts/learnings.md` in Learnings v1: first line `# Learnings v1`, then `- None` when there is none, or one entry per failure in this run that is likely to recur: `- <kind>: <one-line lesson>` with two-space-indented fields. Kinds: `add`, `edit` or `retire` for a review rule (`evidence: <repo> <path>:<line>`; `family: <file>.md#<section>`, or `examined: <file>.md#<section>, ...` for an add; `confirmation: run <other run id> <path>:<line>`, `fix <owner/repo#n>` or `none`, where this run's own report or review is `none`), `recipe-broken` or `recipe-missing` for a recipe, `workflow` for a template, tool or setup step. `./mark` validates the format and warns on a malformed file. Report strict lint and the reviewed-baseline lint check separately; never regenerate the baseline during QA. Typecheck counts only when echobridgelib is built; otherwise record it as out of scope. Finish through ./mark only after the required runtime proof passes.
