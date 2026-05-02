# `/helix qa-report` — Test Report

> **QA Process** · IEEE 829 + ISTQB CTFL v4.0 · Run after all test tiers complete

## Purpose

A test report is the primary artifact for a go/no-go shipping decision. It aggregates results from all test tiers into a single document with a clear sign-off recommendation — removing ambiguity about whether a release is ready to ship.

---

## What It Does

1. **Collects results** — scans `test-results/` and `playwright-report/` for all tier outputs
2. **Builds summary table** — pass/fail/skipped per tier, coverage, status
3. **Aggregates defect summary** — severity breakdown, open vs fixed vs deferred
4. **Makes sign-off decision** — PASS / CONDITIONAL PASS / FAIL with explicit reasoning
5. **Outputs `docs/qa/reports/qa-report-YYYY-MM-DD.md`** — committed to repo

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `qa-report-patterns.md` | IEEE 829 test report structure, sign-off decision matrix, trend analysis, defect classification | [IEEE 829](https://standards.ieee.org/ieee/829/1689/) · [ISTQB CTFL v4.0](https://www.istqb.org/certifications/certified-tester-foundation-level) |

---

## Key Concepts

### Sign-off Decision Matrix

| Condition | Decision |
|-----------|----------|
| All tiers green + 0 P0/P1 | ✅ PASS — Deploy |
| Tier 1 green + P2 accepted by PO | ⚠️ CONDITIONAL — Deploy with docs |
| Any P0/P1 open | ❌ FAIL — Do not deploy |
| Tier 1 failure | ❌ FAIL — Do not deploy |

### Report Audiences
- **Executive** — go/no-go decision, 1 page
- **QA Lead** — full metrics and trend
- **Dev team** — specific failures and root cause
- **Product Owner** — feature coverage and sign-off

### Defect Status at Report Time
- **Resolved** — fixed and verified this release
- **Deferred** — accepted by PO for future sprint
- **Won't fix** — product decision, documented
- **Open** — blocks deployment (P0/P1)

---

## When to Use

- After all planned test tiers have completed
- Before any production deployment decision
- At the end of each sprint (quality summary)

## When NOT to Use

- Mid-sprint as a partial report — wait until all tiers complete
- Without running tests — the report is generated from actual results

---

## Related Skills

- **Requires:** All test tiers to have run
- **Next:** [[QA-Defect]] — open defects from report need formal documentation
- **Then:** [[QA-Metrics]] — trends built from accumulated reports
- **If PASS:** [[Skill-Deploy]] — safe to proceed with deployment
