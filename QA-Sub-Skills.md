# QA Sub-Skills — Index

`/helix qa-full` runs the complete QA pipeline. Every skill can also be invoked directly.

QA skills are divided into **Process** (strategy, planning, reporting) and **Technical** (data, CI, pipeline execution).

| Tier | ISO 25010 / Standard | Skills |
|------|---------------------|--------|
| **QA Process** | ISTQB CTFL v4.0 | `qa-strategy` → `qa-plan` → `qa-risk` → `qa-explore` → `qa-report` → `qa-defect` → `qa-metrics` |
| **QA Technical** | CI/CD + Test Data | `qa-data` · `qa-ci` |
| **QA Orchestrator** | Full pipeline | `qa-full` |

---

## QA Process Skills

*Plan, manage, and report on quality across the release cycle*

| Command | What It Does | Wiki Page |
|---------|-------------|-----------|
| `/helix qa-strategy` | Test strategy document — scope, risk appetite, coverage goals, tools | [[QA-Strategy]] |
| `/helix qa-plan` | Test plan — objectives, schedule, resources, entry/exit criteria | [[QA-Plan]] |
| `/helix qa-risk` | Risk matrix — likelihood × impact → prioritized test areas | [[QA-Risk]] |
| `/helix qa-explore` | Exploratory testing session — charter, time-box, session notes | [[QA-Explore]] |
| `/helix qa-report` | Test report — results summary, sign-off decision | [[QA-Report]] |
| `/helix qa-defect` | Defect report — severity/priority, root cause, reproduction steps | [[QA-Defect]] |
| `/helix qa-metrics` | Quality metrics — HTML dashboard + Markdown summary | [[QA-Metrics]] |

---

## QA Technical Skills

*Setup and automation infrastructure for quality*

| Command | What It Does | Wiki Page |
|---------|-------------|-----------|
| `/helix qa-data` | Test data — factory functions, seed scripts, PII masking | [[QA-Data]] |
| `/helix qa-ci` | CI pipeline — GitHub Actions for all 3 test tiers, 5 stages | [[QA-CI]] |

---

## QA Pipeline

| Command | What It Does | Wiki Page |
|---------|-------------|-----------|
| `/helix qa-full` | Full QA lifecycle orchestrator | [[QA-Full]] |

---

## Recommended Run Order

```
qa-strategy → qa-plan → qa-risk
     ↓
[Tier 1 Functional: unit → integration → contract → e2e]
     ↓
[Tier 2 Non-Functional: security → a11y → visual]
     ↓
qa-explore → qa-data
     ↓
qa-report → qa-defect → qa-metrics
     ↓
[Tier 3 Performance — if qa-risk flagged critical paths]
```

---

## CI Pipeline — When to Run Each Stage

| Stage | Trigger | Skills | Target Time |
|-------|---------|--------|-------------|
| Pre-commit (local) | Every `git commit` | unit | < 30s |
| Pull Request | Every PR push | unit + integration + contract + security | < 5 min |
| Pre-merge | Before merging to main | + e2e + a11y | < 15 min |
| Pre-deploy | Before staging deploy | + visual | < 20 min |
| Weekly | Cron | Full Tier 3 performance | 60–120 min |

---

## Common Rules (All QA Skills)

1. **Never skip a phase without user approval**
2. **Process docs (strategy, plan, risk) are committed to repo** — not just presented in chat
3. **Defects are documented before closing a release** — not tracked in memory only
4. **Metrics compare current vs previous release** — single-release numbers are meaningless alone
5. **Free tools only** — paid SaaS QA tools require cost estimate + user approval
