# `/helix qa-explore` — Exploratory Testing Session

> **QA Process** · Session-Based Test Management — Bach & Hendrickson · Run after test tiers pass

## Purpose

Automated tests verify what you know to check. Exploratory testing discovers what you didn't know to check. Charter-based, time-boxed sessions find the defects that fall between test cases — edge cases, UX issues, unexpected state combinations, and systemic failures that only appear through human-guided investigation.

---

## What It Does

1. **Creates a charter** — defines what to explore, with what, to discover what
2. **Sets up session** — ID, time-box (default 90 min), environment
3. **Guides exploration with HICCUPPS heuristic** — structured thinking, not random clicking
4. **Captures session notes** — findings, issues filed, areas covered/skipped
5. **Runs debrief** — PROOF framework (Past, Results, Obstacles, Outlook, Feelings)
6. **Outputs `docs/qa/explore-sessions/YYYY-MM-DD-001.md`** — committed to repo

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `qa-explore-patterns.md` | SBTM methodology, charter templates, HICCUPPS/FEW HICCUPS heuristics, session time management, PROOF debrief | [James Bach — Exploratory Testing](https://www.satisfice.com/exploratory-testing) · [Elisabeth Hendrickson — Explore It!](https://pragprog.com/titles/ehxta/explore-it/) · [SBTM](https://www.satisfice.com/sbtm) |

---

## Key Concepts

### Charter Format
```
Explore [AREA]
Using [TOOLS/RESOURCES/DATA]
To discover [QUALITY RISK]
```

### Session Time Management
| Type | Duration | Split |
|------|----------|-------|
| Short recon | 45 min | 35 min test + 10 min notes |
| Standard | 90 min | 60 min test + 30 min debrief |
| Deep dive | 120 min | 90 min test + 30 min debrief |

### HICCUPPS Heuristic
Check against: **H**istory, **I**mage, **C**omparable products, **C**laims, **U**ser expectations, **P**roduct, **P**urpose, **S**tandards

### When to File vs Note
- Crash / data loss → file P0 immediately, stop session
- Broken core flow → file P1, continue session
- Degraded behaviour → file P2, note in session log
- UX inconsistency → file P3, note in session log

---

## When to Use

- After automated test tiers pass (finding what automation missed)
- When a new feature ships for the first time
- After a major refactor (regression exploration)
- When defect patterns suggest systemic issues

## When NOT to Use

- As a substitute for Tier 1 automated testing
- Without a charter — unstructured browsing is not exploratory testing

---

## Related Skills

- **Before:** [[QA-Risk]] — risk areas guide charter selection
- **Feeds into:** [[QA-Defect]] — findings from sessions become defect reports
- **After:** [[QA-Report]] — session defects included in report
