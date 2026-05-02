# `/helix plan` — Development Planning with 3-Round Review

## Purpose

A plan that hasn't been reviewed is just a guess written down. `/helix plan` creates a structured, phased development plan and then runs it through **three internal review rounds** before presenting it to the user — catching completeness gaps, technical soundness issues, and missed cost/risk items before a human ever reads it.

---

## What It Does

1. **Pulls the team's MD plan template** from the agreed repo location
2. **Generates a 5-phase plan:**
   - Phase 1: Setup (repo, env, dependencies)
   - Phase 2: Development (feature work, migrations)
   - Phase 3: Testing (unit, integration, E2E)
   - Phase 4: Review (code review, security audit)
   - Phase 5: Deployment (staging → production)
3. **3-round internal self-review** before presenting:
   - Round 1: Completeness — are all requirements covered?
   - Round 2: Technical soundness — are the steps achievable?
   - Round 3: Risk & cost — are cost traps flagged, are risks mitigated?
4. **Presents plan for user approval** — will not proceed to execute without sign-off
5. **Commits the plan file** to the repo once approved

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `planning-patterns.md` | Task sizing, dependency ordering, estimation techniques, phase decomposition | [Shape Up — Basecamp (Ryan Singer)](https://basecamp.com/shapeup) · [Agile Estimating and Planning — Mike Cohn](https://www.mountaingoatsoftware.com/books/agile-estimating-and-planning) · [PERT Analysis (Project Evaluation and Review Technique)](https://en.wikipedia.org/wiki/Program_evaluation_and_review_technique) |
| `review-checklist.md` | 45 review questions across 3 rounds — completeness, technical, risk | [Google Engineering Practices: Code Review](https://google.github.io/eng-practices/review/) · [Software Engineering Body of Knowledge (SWEBOK)](https://www.computer.org/education/bodies-of-knowledge/software-engineering) |

---

## Key Concepts

### Shape Up: Appetite-Driven Scoping
From Basecamp's Shape Up methodology — tasks are sized by **appetite** (how much time we're willing to spend) rather than estimates (how long we think it'll take). This inverts the usual trap where estimates balloon but deadlines don't move.

### Dependency Ordering
Tasks listed in execution order with explicit dependency arrows. Prevents the failure mode of starting Phase 3 before Phase 2 prerequisites are complete.

### 3-Round Review Loop
Each plan is reviewed by the same AI that generated it, but from three distinct critical angles. This mimics peer review in software development — catching what the author's perspective misses.

### Risk Register
Part of every plan: a table of known risks with mitigation strategies and cost estimates attached. Linked back to the risk output from `/helix analyze`.

---

## Output

```markdown
# Development Plan — [Feature Name]
**Version:** 1.0 | **Date:** [date] | **Status:** Draft → Approved

## Phase 1: Setup
- [ ] Task 1 (depends on: nothing)
- [ ] Task 2 (depends on: Task 1)

## Phase 2: Development
...

## Risk Register
| Risk | Severity | Mitigation | Cost |
|------|----------|------------|------|

## Cost Analysis
- Free tier: ✅
- Paid services required: [list or none]
```

---

## When to Use

- After `/helix analyze` produces a requirements breakdown
- At the start of any sprint or feature cycle
- When a task has more than 2–3 steps and spans multiple files or services

## When NOT to Use

- Simple one-file changes or bug fixes — go directly to `/helix execute`
- When a plan already exists and has been approved — proceed to execute

---

## Related Skills

- **Before:** [[Skill-Analyze]] — requirements and risks that feed into planning
- **Next:** [[Skill-Execute]] — implements the approved plan
- **Full pipeline:** [[Skill-Full]]
