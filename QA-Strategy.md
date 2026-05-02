# `/helix qa-strategy` — Test Strategy

> **QA Process** · ISTQB CTFL v4.0 + ISO/IEC 25010 · Run first, before qa-plan

## Purpose

A Test Strategy is the highest-level QA document for a project. It answers *why* testing will happen, *what* will be tested, and *how* quality will be measured — before any test execution begins. Without a strategy, teams test inconsistently and miss systemic quality risks.

---

## What It Does

1. **Gathers project context** — type, compliance requirements, team structure
2. **Defines 6 strategy dimensions** — scope, risk appetite, test approach, coverage goals, tools, exit criteria
3. **Builds a risk appetite matrix** — identifies which quality characteristics are critical
4. **Maps coverage goals** to ISO 25010 quality characteristics
5. **Outputs `docs/qa/qa-strategy.md`** — committed to repo

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `qa-strategy-patterns.md` | ISTQB strategy types, ISO 25010 coverage model, exit criteria templates, risk appetite levels | [ISTQB CTFL v4.0 Syllabus](https://www.istqb.org/certifications/certified-tester-foundation-level) · [ISO/IEC 25010:2011](https://www.iso.org/standard/35733.html) · [Google Testing Blog](https://testing.googleblog.com/) |

---

## Key Concepts

### Strategy Types (ISTQB)
Six approaches — choose based on project context:
- **Analytical (risk-based)** — coverage driven by risk matrix (most common)
- **Model-based** — complex state machines or workflows
- **Methodical** — checklist-driven for regulated industries
- **Process-compliant** — standards compliance (GDPR, HIPAA, PCI-DSS)
- **Reactive** — exploratory-first, respond to findings
- **Consultative** — stakeholder-driven coverage decisions

### Coverage Goals by ISO 25010 Characteristic

| Characteristic | Key Test Types |
|----------------|----------------|
| Functional Suitability | Unit, Integration, E2E, Contract |
| Security | test-security (OWASP) |
| Usability | test-a11y (WCAG 2.1), test-visual |
| Performance Efficiency | test-perf-load, test-perf-stress |

### Exit Criteria
Must be measurable — "tests pass" is not enough:
- ✅ "All Tier 1 tests passing with ≥ 80% coverage"
- ✅ "Zero P0/P1 open defects"
- ❌ "Testing complete" (not measurable)

---

## When to Use

- At the start of a new project
- When onboarding a new QA engineer to a project
- When quality standards change (new compliance requirement)
- When a major version or product pivot happens

## When NOT to Use

- For a single bug fix or small feature — use [[QA-Plan]] directly
- When a strategy already exists and is current — update it instead

---

## Related Skills

- **Next:** [[QA-Plan]] — translates strategy into a sprint/release plan
- **Feeds into:** [[QA-Risk]] — risk appetite from strategy drives risk matrix
- **Supports:** [[QA-Report]] — exit criteria from strategy used in sign-off
