# `/helix qa-full` — QA Full Pipeline

> **QA Orchestrator** · Runs the complete QA lifecycle for a release

## Purpose

`/helix qa-full` orchestrates every QA phase in sequence — from strategy to metrics — for a full release cycle. Each phase produces a committed artifact. Each test tier waits for the previous tier to pass before starting. The pipeline ends with a signed-off HTML dashboard and a go/no-go decision.

---

## Pipeline

```
Step 1: qa-strategy   → docs/qa/qa-strategy.md
Step 2: qa-plan       → docs/qa/qa-plan-[date].md
Step 3: qa-risk       → docs/qa/qa-risk-[date].md
              ↓
Step 4: Tier 1 Functional
        unit → integration → contract → e2e
              ↓ (only if Tier 1 green)
Step 5: Tier 2 Non-Functional Quality
        security → a11y → visual
              ↓
Step 6: qa-explore    → docs/qa/explore-sessions/
Step 7: qa-data       → tests/factories/ + seed scripts
              ↓
Step 8: qa-report     → docs/qa/reports/qa-report-[date].md
Step 9: qa-defect     → docs/qa/defects/
Step 10: qa-metrics   → qa-reports/metrics-[date].html + .md
              ↓
Step 11: Tier 3 Performance (conditional — if qa-risk flagged critical)
         perf-load → perf-stress → perf-db → perf-frontend
```

---

## What It Does

1. **Intake** — asks for repo, release name, start step
2. **Steps 1–3** — builds QA foundation docs, waits for user confirmation each
3. **Step 4** — runs Tier 1 functional tests, reports progress every 10 min
4. **Step 5** — runs Tier 2 non-functional quality (only if Tier 1 passes)
5. **Steps 6–7** — structured exploration + test data verification
6. **Steps 8–10** — generates all report artifacts
7. **Step 11** — conditional Tier 3 performance based on risk flags

---

## Key Behaviors

- **Never skips a step** — each phase executes in full
- **Tier gating** — Tier 2 does not start if Tier 1 has failures
- **User confirmation** after QA foundation docs (strategy/plan/risk)
- **10-minute progress updates** during test execution
- **All outputs committed to repo** — nothing lives only in chat

---

## Final Output

```
📊 QA Pipeline Complete — [Release] — [Date]

| Phase        | Status | Output |
|--------------|--------|--------|
| qa-strategy  | ✅     | docs/qa/qa-strategy.md |
| qa-plan      | ✅     | docs/qa/qa-plan-[date].md |
| qa-risk      | ✅     | docs/qa/qa-risk-[date].md |
| Tier 1 Tests | ✅/❌  | N passed, N failed |
| Tier 2 Tests | ✅/❌  | N passed, N failed |
| qa-explore   | ✅     | N sessions, N defects |
| qa-report    | ✅/❌  | Sign-off: PASS / FAIL |
| qa-metrics   | ✅     | qa-reports/metrics-[date].html |
```

If PASS → suggests `/helix deploy`
If FAIL → lists P0/P1 blockers with defect IDs

---

## When to Use

- Full release cycle for a sprint or version
- Onboarding a project to systematic QA for the first time
- When a major feature ships and full coverage is required

## When NOT to Use

- For a single bug fix — use individual skills directly
- For continuous deployment of small changes — use the CI pipeline from [[QA-CI]]

---

## Related Skills

- **Individual skills:** [[QA-Strategy]] · [[QA-Plan]] · [[QA-Risk]] · [[QA-Explore]] · [[QA-Data]] · [[QA-CI]] · [[QA-Report]] · [[QA-Defect]] · [[QA-Metrics]]
- **After PASS:** [[Skill-Deploy]] — safe to deploy
- **Test tiers:** [[Test-Sub-Skills]] — Tier 1, 2, 3 reference
