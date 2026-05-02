# Skills Overview

Helix is composed of 21 individual skills. Each skill is a `SKILL.md` file with domain knowledge files alongside it.

---

## Skill Map

| Skill | Command | Purpose | Wiki |
|-------|---------|---------|------|
| `full` | `/helix full` | Orchestrates all phases start-to-finish | [[Full-Workflow-Guide]] |
| `analyze` | `/helix analyze` | Requirements breakdown + risk analysis | [[Skill-Analyze]] |
| `plan` | `/helix plan` | Structured development plan with 3-round review | [[Skill-Plan]] |
| `execute` | `/helix execute` | Implementation + mandatory 3-round bug-fix loop | [[Skill-Execute]] |
| `test` | `/helix test` | Test orchestrator — shows sub-skill menu | [[Test-Sub-Skills]] |
| `test-unit` | `/helix test-unit` | Unit tests | [[Test-Unit]] |
| `test-integration` | `/helix test-integration` | Integration tests | [[Test-Integration]] |
| `test-e2e` | `/helix test-e2e` | E2E tests via Playwright | [[Test-E2E]] |
| `test-perf` | `/helix test-perf` | Performance orchestrator — choose sub-type | [[Test-Perf-Overview]] |
| `test-perf-load` | `/helix test-perf-load` | p95/p99 at expected concurrent users | [[Test-Perf-Load]] |
| `test-perf-stress` | `/helix test-perf-stress` | Find breaking point + verify recovery | [[Test-Perf-Stress]] |
| `test-perf-soak` | `/helix test-perf-soak` | Detect memory/connection leaks (30–60 min) | [[Test-Perf-Soak]] |
| `test-perf-frontend` | `/helix test-perf-frontend` | Core Web Vitals + bundle size | [[Test-Perf-Frontend]] |
| `test-perf-db` | `/helix test-perf-db` | Slow query, N+1, missing index analysis | [[Test-Perf-DB]] |
| `test-perf-profile` | `/helix test-perf-profile` | CPU flamegraph + heap snapshot | [[Test-Perf-Profile]] |
| `test-security` | `/helix test-security` | Security audit (OWASP + static analysis) | [[Test-Security]] |
| `test-contract` | `/helix test-contract` | API contract tests (Pact) | [[Test-Contract]] |
| `test-a11y` | `/helix test-a11y` | Accessibility (WCAG 2.1 via axe-core) | [[Test-A11y]] |
| `test-visual` | `/helix test-visual` | Visual regression (Playwright snapshots) | [[Test-Visual]] |
| `deploy` | `/helix deploy` | Staging-first deployment + verification | [[Skill-Deploy]] |
| `review` | `/helix review` | Code review + security audit | [[Skill-Review]] |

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

All test sub-skills check the repo's existing test structure before doing anything — this includes `test-unit`, `test-integration`, `test-e2e`, `test-security`, `test-contract`, `test-a11y`, `test-visual`, and all `test-perf-*` variants:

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
