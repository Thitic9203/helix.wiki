# Skills Overview

Helix is composed of 18 individual skills. Each skill is a `SKILL.md` file with domain knowledge files alongside it.

---

## Skill Map

| Skill | Command | Purpose |
|-------|---------|---------|
| `full` | `/helix full` | Orchestrates all phases start-to-finish |
| `analyze` | `/helix analyze` | Requirements breakdown + risk analysis |
| `plan` | `/helix plan` | Structured development plan with 3-round review |
| `execute` | `/helix execute` | Implementation + mandatory 3-round bug-fix loop |
| `test` | `/helix test` | Test orchestrator — shows sub-skill menu |
| `test-unit` | `/helix test-unit` | Unit tests |
| `test-integration` | `/helix test-integration` | Integration tests |
| `test-e2e` | `/helix test-e2e` | E2E tests via Playwright |
| `test-perf` | `/helix test-perf` | Performance orchestrator — choose sub-type |
| `test-perf-load` | `/helix test-perf-load` | p95/p99 at expected concurrent users |
| `test-perf-stress` | `/helix test-perf-stress` | Find breaking point + verify recovery |
| `test-perf-soak` | `/helix test-perf-soak` | Detect memory/connection leaks (30–60 min) |
| `test-perf-frontend` | `/helix test-perf-frontend` | Core Web Vitals + bundle size |
| `test-perf-db` | `/helix test-perf-db` | Slow query, N+1, missing index analysis |
| `test-perf-profile` | `/helix test-perf-profile` | CPU flamegraph + heap snapshot |
| `test-security` | `/helix test-security` | Security audit (OWASP + static analysis) |
| `test-contract` | `/helix test-contract` | API contract tests (Pact) |
| `test-a11y` | `/helix test-a11y` | Accessibility (WCAG 2.1 via axe-core) |
| `test-visual` | `/helix test-visual` | Visual regression (Playwright snapshots) |
| `deploy` | `/helix deploy` | Staging-first deployment + verification |
| `review` | `/helix review` | Code review + security audit |

---

## Skill Features

Every skill includes:

- **Knowledge reference files** — domain patterns and checklists loaded at invocation
- **Self-evaluation loop** — before presenting output, the skill checks its own completeness
- **Scope discipline** — won't act beyond what was agreed
- **Free-first tool selection** — recommends only free tools; paid options require consent

Skills that support **parallel agents** (faster, uses more tokens) ask before enabling:
- `analyze`, `plan`, `full`

Skills that can connect to **MCP tools** (Jira, GitHub, Confluence, Slack) ask before connecting:
- `analyze`, `plan`, `review`, `deploy`

---

## How Each Skill Handles Existing Work

All test sub-skills (`test-unit`, `test-integration`, `test-e2e`, `test-perf`, `test-security`) check the repo's existing test structure before doing anything:

| If existing tests found | Action |
|------------------------|--------|
| Structure exists, cases present | Read existing cases, identify gaps, add only what's missing |
| Structure exists, no relevant cases | Add new cases, don't touch unrelated tests |
| No structure found | Create the standard structure for the tech stack, then write cases |

Existing passing tests are never modified without asking.

---

## Skill Files Location

```
skills/
├── full/SKILL.md
├── analyze/
│   ├── SKILL.md
│   ├── requirement-patterns.md
│   └── risk-patterns.md
├── plan/
│   ├── SKILL.md
│   ├── planning-patterns.md
│   └── review-checklist.md
├── execute/
│   ├── SKILL.md
│   ├── impact-analysis.md
│   └── bug-fix-patterns.md
├── test/SKILL.md
├── test-unit/
│   ├── SKILL.md
│   └── testing-patterns.md
├── test-integration/
│   ├── SKILL.md
│   └── integration-patterns.md
├── test-e2e/
│   ├── SKILL.md
│   └── e2e-patterns.md
├── test-perf/
│   ├── SKILL.md
│   └── perf-thresholds.md
├── test-perf-load/
│   ├── SKILL.md
│   └── load-patterns.md
├── test-perf-stress/
│   ├── SKILL.md
│   └── stress-patterns.md
├── test-perf-soak/
│   ├── SKILL.md
│   └── soak-patterns.md
├── test-perf-frontend/
│   ├── SKILL.md
│   └── frontend-perf-patterns.md
├── test-perf-db/
│   ├── SKILL.md
│   └── db-perf-patterns.md
├── test-perf-profile/
│   ├── SKILL.md
│   └── profile-patterns.md
├── test-security/
│   ├── SKILL.md
│   └── owasp-checklist.md
├── deploy/
│   ├── SKILL.md
│   ├── env-separation.md
│   └── smoke-test-patterns.md
└── review/
    ├── SKILL.md
    ├── code-quality-patterns.md
    └── review-output-format.md
```

See [[Knowledge Files]] for a description of each reference file's contents.
