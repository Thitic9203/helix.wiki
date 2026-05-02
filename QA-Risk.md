# `/helix qa-risk` — Risk-Based Test Prioritization

> **QA Process** · ISO 31000 + ISTQB CTFL v4.0 · Run after qa-plan, before test execution

## Purpose

Not all code carries equal risk. Risk-based testing focuses effort where failure would hurt most — so when time is short, the right things get tested first. This skill builds a risk matrix and maps high-risk areas to mandatory test coverage, including flagging which areas need Tier 3 performance testing.

---

## What It Does

1. **Identifies risk areas** — from codebase scan, change history, and defect log
2. **Scores each area** — Likelihood (1–4) × Impact (1–4) = Risk Score
3. **Maps risk to test tiers** — which tier must cover each high-risk area
4. **Flags Tier 3 performance candidates** — areas with score ≥ 8 AND high concurrent usage
5. **Outputs `docs/qa/qa-risk-YYYY-MM-DD.md`** — committed to repo

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `qa-risk-patterns.md` | ISO 31000 risk framework, ISTQB risk-based testing, likelihood/impact matrices, common high-risk areas | [ISO 31000:2018](https://www.iso.org/standard/65694.html) · [ISTQB CTFL v4.0](https://www.istqb.org/certifications/certified-tester-foundation-level) · [James Bach — Risk-Based Testing](https://www.satisfice.com/download/heuristic-risk-based-testing) |

---

## Key Concepts

### Risk Score Matrix

| | Impact 1 | Impact 2 | Impact 3 | Impact 4 |
|--|---------|---------|---------|---------|
| **Likelihood 4** | 4 🟡 | 8 🔴 | 12 🔴 | 16 🔴 |
| **Likelihood 3** | 3 🟢 | 6 🟡 | 9 🔴 | 12 🔴 |
| **Likelihood 2** | 2 🟢 | 4 🟡 | 6 🟡 | 8 🔴 |
| **Likelihood 1** | 1 🟢 | 2 🟢 | 3 🟢 | 4 🟡 |

### Priority Actions
- 🔴 Score 8–16 → test every release, automate, flag for perf if high load
- 🟡 Score 4–7 → test on change, partial automation
- 🟢 Score 1–3 → test on major releases only

### Common High-Risk Areas
Authentication, payment processing, data persistence, third-party integrations, file upload/download, concurrent operations, search with large datasets.

---

## When to Use

- Before every release or sprint test cycle
- After a major code change or refactor
- When planning regression test scope for a hotfix

## When NOT to Use

- For a trivial bug fix with no side effects
- Without context — needs access to codebase and defect history

---

## Related Skills

- **Before:** [[QA-Plan]] — risk appetite from strategy/plan defines thresholds
- **Feeds into:** All test tiers — priority order determined here
- **Tier 3 flags:** [[Test-Perf-Load]], [[Test-Perf-Stress]] — flagged endpoints
