# `/helix qa-defect` — Defect Report

> **QA Process** · ISTQB CTFL v4.0 + 5-Whys Root Cause Analysis · Use whenever a bug is found

## Purpose

A well-written defect report gets bugs fixed faster, prevents recurrence, and builds a knowledge base of failure patterns. This skill creates structured defect reports with severity/priority classification, reproduction steps, root cause analysis, and impact assessment.

---

## What It Does

1. **Classifies severity and priority** — independent dimensions (P0–P3)
2. **Runs 5-Whys root cause analysis** — finds the real cause, not just the symptom
3. **Writes reproduction steps** — precise enough for any dev to reproduce in < 5 minutes
4. **Assesses impact** — user scope, data risk, business consequence
5. **Outputs `docs/qa/defects/DEF-YYYYMMDD-001.md`** + updates defect log — committed to repo

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `qa-defect-patterns.md` | Severity vs priority matrix, 5-Whys examples, good vs bad reproduction steps, defect lifecycle, DRE formula | [ISTQB CTFL v4.0](https://www.istqb.org/certifications/certified-tester-foundation-level) · [5-Whys — Sakichi Toyoda](https://en.wikipedia.org/wiki/Five_whys) |

---

## Key Concepts

### Severity vs Priority (Independent)

| | High Priority | Low Priority |
|--|--------------|-------------|
| **High Severity** | P0 — crash on main flow | P2 — crash in rare edge case |
| **Low Severity** | P2 — wrong text on homepage | P3 — cosmetic in admin panel |

### 5-Whys Root Cause
```
Problem → Why 1 → Why 2 → Why 3 → Why 4 → Root Cause
```
Always fix at root cause, not at symptom.

### Good Reproduction Steps
```
1. Navigate to /checkout
2. Add item (Product ID: ABC-123)
3. Click "Pay Now"
Observed: POST /api/payment → 500
Expected: Redirect to /order-confirmation
```

### Defect Lifecycle
```
Open → In Progress → Fixed → In Verification → Closed
                                  ↓
                             Reopened (if fix incomplete)
```

---

## When to Use

- After any test failure (automated or manual)
- After an exploratory testing session (findings → defects)
- When a production issue is reported

## When NOT to Use

- For enhancement requests — use a different tracking format
- Without reproduction steps — investigate first

---

## Related Skills

- **Feeds from:** All test tiers + [[QA-Explore]] findings
- **Feeds into:** [[QA-Report]] — defect counts used in sign-off decision
- **Feeds into:** [[QA-Metrics]] — defect density and DRE calculations
