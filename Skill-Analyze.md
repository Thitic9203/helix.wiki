# `/helix analyze` — Requirements Analysis & Risk Assessment

## Purpose

Before writing a single line of code, understanding **what to build** and **what can go wrong** is the single highest-leverage activity in software development. A requirement misunderstood at this stage costs 10–100× more to fix after deployment.

`/helix analyze` forces a structured breakdown of requirements across five dimensions and produces a risk register before any plan or code is written.

---

## What It Does

1. **Prompts for repo + feature description** — establishes the working context
2. **5-dimension requirement breakdown:**
   - Functional — what the system must do
   - Non-functional — performance, availability, security targets
   - Technical — stack constraints, dependencies, APIs
   - Constraints — deadlines, budget, team size, regulatory limits
   - Out-of-scope — explicitly names what will NOT be built to prevent scope creep
3. **Risk table** — each risk scored by Severity × Probability, with mitigation and cost impact
4. **Identifies underspecified requirements** — raises clarification questions before proceeding
5. **Hands off to `/helix plan`** with a structured summary

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `requirement-patterns.md` | Underspecification patterns, clarification question templates, INVEST criteria for user stories | [IEEE 830-1998: Recommended Practice for SRS](https://ieeexplore.ieee.org/document/720574) · [INVEST Criteria — Bill Wake](https://xp123.com/articles/invest-in-good-stories-and-smart-tasks/) · [User Stories Applied — Mike Cohn](https://www.mountaingoatsoftware.com/books/user-stories-applied) |
| `risk-patterns.md` | Risk severity matrix, cost trap detection, common architectural risks | [OWASP Risk Rating Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology) · [NIST SP 800-30: Guide for Risk Assessment](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) |

---

## Key Concepts

### Five-Dimension Requirements Model
Derived from IEEE 830 Software Requirements Specification standard. Separates *what the system does* (functional) from *how well it does it* (non-functional) and explicitly calls out *what it won't do* (out-of-scope) — a commonly skipped step that prevents scope creep.

### INVEST Criteria for User Stories
Each story checked against: **I**ndependent, **N**egotiable, **V**aluable, **E**stimable, **S**mall, **T**estable. Stories failing INVEST criteria are flagged for clarification.

### Risk Scoring: Severity × Probability
Borrowed from NIST SP 800-30. Each risk gets:
- **Severity** (1–5): impact if it occurs
- **Probability** (1–5): likelihood of occurring
- **Score** = Severity × Probability → prioritizes which risks need mitigation plans

---

## Output

```
Requirement Breakdown — [feature name]

Functional Requirements:
- [list]

Non-Functional Requirements:
- Performance: p95 < 200ms under 1000 concurrent users
- Availability: 99.9% uptime SLA

Technical:
- [stack, APIs, constraints]

Out of Scope:
- [explicit exclusions]

Risk Register:
| Risk | Severity | Probability | Score | Mitigation | Cost Impact |
|------|----------|-------------|-------|------------|-------------|
| ...  |          |             |       |            |             |

Open Questions (must resolve before planning):
1. ...
```

---

## When to Use

- **Always** — at the start of any non-trivial feature before planning or coding
- When requirements come as vague prose or verbal description
- When multiple stakeholders have conflicting expectations
- Before estimating effort (you can't size what you don't understand)

## When NOT to Use

- Hotfixes with a clear, well-understood scope — go directly to `/helix execute`
- Purely technical tasks with no ambiguity (e.g., "upgrade Node to v22")

---

## Related Skills

- **Next:** [[Skill-Plan]] — use analysis output as plan input
- **Full pipeline:** [[Skill-Full]] — runs analyze → plan → execute automatically
