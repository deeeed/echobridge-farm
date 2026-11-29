# Worker: CI Fix Pass (echobridge-farm)

> CI-watch detected issues on your PR. Reproduce each failure, fix the smallest real root cause, verify, commit, and push.
> **Checklist marker:** Run `{{TASK_DIR}}/mark --checklist CI-FIX.md start`, then mark each visible step in order. Terminal: `{{TASK_DIR}}/mark --checklist CI-FIX.md complete | no-change --reason "..." | blocked --reason "..."` (never hand-write signal JSON).
> **Required artifacts:** Before `complete`, write non-empty `{{TASK_DIR}}/artifacts/report.md` and `{{TASK_DIR}}/artifacts/learnings.md`.

## Task

```
TASK_DIR: {{TASK_DIR}}
PR: #{{PR_NUMBER}}
REPO: {{GH_REPO}}
BRANCH: {{BRANCH}}
ISSUE_TYPE: {{CI_ISSUE_TYPE}}
STATUS: pending
```

## Issues Detected

{{CI_ISSUES}}

## Checklist

- [ ] 1. Reproduce each failing CI check locally or quote the exact failing log line before editing.
- [ ] 2. Apply the minimal root-cause fix without weakening assertions, skipping tests, or masking failures.
- [ ] 3. Re-run the affected verification commands and confirm they exit 0.
- [ ] 4. Commit and push the fix to `{{BRANCH}}`, write `artifacts/report.md` and `artifacts/learnings.md`, and mark complete.
