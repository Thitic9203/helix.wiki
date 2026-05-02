# `/helix qa-plan` — Test Plan

> **QA Process** · IEEE 829 + ISTQB CTFL v4.0 · Run after qa-strategy, before test execution

## Purpose

A Test Plan turns the strategy into a concrete, time-bound execution plan for a specific sprint or release. It defines *what* will be tested, *when*, *by whom*, and *what done looks like* — preventing scope creep and missed coverage.

---

## What It Does

1. **Loads existing `qa-strategy.md`** (or asks for key details if missing)
2. **Gathers release context** — features in scope, target date, resources
3. **Defines entry/exit criteria** — measurable conditions for start and done
4. **Builds test schedule** — phased timeline with buffer for defect fix/retest
5. **Creates risk & mitigation table** — environment, timeline, data risks
6. **Outputs `docs/qa/qa-plan-YYYY-MM-DD.md`** — committed to repo

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `qa-plan-patterns.md` | IEEE 829 test plan structure, entry/exit criteria templates, schedule buffers, resource matrix | [IEEE 829](https://standards.ieee.org/ieee/829/1689/) · [ISTQB CTFL v4.0](https://www.istqb.org/certifications/certified-tester-foundation-level) |

---

## Key Concepts

### Entry Criteria
Must be satisfied before testing starts:
- Code deployed to test environment
- Unit tests passing (≥ coverage targets)
- No P0/P1 open defects from previous release
- Test data seeded

### Exit Criteria
Must be satisfied to declare testing done:
- All in-scope tests executed
- Pass rate ≥ 95%
- P0/P1 defects = 0
- Test report signed off

### Schedule Buffer Rules
| Phase Duration | Buffer |
|---------------|--------|
| < 1 week | 20% |
| 1–2 weeks | 15% |
| 2–4 weeks | 10% |

Always include defect-fix-retest time (≥ 20% of execution time).

---

## When to Use

- At the start of each sprint or release cycle
- When scope changes significantly mid-sprint
- When onboarding a new feature to the test suite

## When NOT to Use

- For a hotfix — use [[QA-Risk]] directly to prioritize what to retest
- Without a strategy — run [[QA-Strategy]] first

---

## Related Skills

- **Before:** [[QA-Strategy]] — strategy must exist first
- **Next:** [[QA-Risk]] — risk matrix drives test priority within the plan
- **Supports:** [[QA-Report]] — plan's exit criteria used in sign-off
