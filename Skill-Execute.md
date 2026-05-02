# `/helix execute` — Implementation with Mandatory Bug-Fix Loop

## Purpose

Writing code is only half the job. The other half is verifying it actually works — at the logic level, the integration level, and the security level. `/helix execute` implements an approved plan and then runs a **mandatory 3-round bug-fix loop** before handing off to testing, ensuring that the code delivered to the test phase is already the developer's best work.

---

## What It Does

1. **Pulls and reads the approved plan file** from the repo
2. **Creates a feature branch** (`feat/[feature-name]`)
3. **Implements each task in dependency order** — following the plan's phase sequence
4. **Reports progress every 10 minutes** as a status table
5. **After implementation — mandatory 3-round bug-fix loop:**
   - Round 1: Logic bugs — incorrect behavior, edge cases, null handling
   - Round 2: Integration bugs — does it work with other parts of the system?
   - Round 3: Security bugs — injection, auth, data exposure
6. **Will not hand off to test phase** until all 3 rounds are clean
7. **Impact analysis before every change** — checks what else might break

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `impact-analysis.md` | Dependency tracing, change risk categories, ripple effect analysis | [Working Effectively with Legacy Code — Michael Feathers](https://www.oreilly.com/library/view/working-effectively-with/0131177052/) · [SWEBOK: Software Maintenance — Change Impact Analysis](https://www.computer.org/education/bodies-of-knowledge/software-engineering) |
| `bug-fix-patterns.md` | 50-point bug-fix checklist, code-bug vs test-bug decision guide, root cause vs symptom fix | [Systematic Debugging — Andreas Zeller (Why Programs Fail)](https://www.whyprogramsfail.com/) · [The Pragmatic Programmer — Hunt & Thomas](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) |

---

## Key Concepts

### Mandatory 3-Round Bug-Fix Loop
Borrowed from formal code review practices — each round focuses on a single failure mode. Mixing all three types of bugs into one pass leads to fixes that solve one problem while introducing another.

| Round | Focus | What It Catches |
|-------|-------|-----------------|
| 1 — Logic | Behavioral correctness | Wrong output, missing edge cases, off-by-one errors |
| 2 — Integration | System-level correctness | Broken contracts with other modules, DB constraint violations |
| 3 — Security | Attack surface | SQL injection, XSS, auth bypass, hardcoded secrets |

### Impact Analysis Before Every Change
Before modifying any existing function, the skill traces:
- What other functions call this?
- What data does this touch?
- What tests currently cover this?

This prevents "fixed one thing, broke another" — the most common source of regression bugs.

### Progress Table (Every 10 Minutes)
```
| Phase | Task | Status | ETA |
|-------|------|--------|-----|
| 2 | Implement auth middleware | ✅ Done | — |
| 2 | Add rate limiting | 🔄 In progress | 5 min |
| 3 | Write unit tests | ⏳ Pending | — |
```

---

## Output

Upon completion:
- Feature branch with working, reviewed code
- 3-round bug-fix loop report showing what was found and fixed in each round
- Handoff summary for `/helix test`

---

## When to Use

- When a plan file has been approved and committed
- After `/helix plan` produces a green-lit plan

## When NOT to Use

- Before a plan exists — use `/helix plan` first
- For hotfixes where a formal plan would be overkill — use directly with a clear verbal scope

---

## Related Skills

- **Before:** [[Skill-Plan]] — the approved plan this phase implements
- **Next:** [[Test-Unit]], [[Test-Integration]], or the full test suite via `/helix test`
- **If bugs found post-execute:** [[Skill-Review]]
