# Test Sub-Skills — Index

`/helix test` opens a selection menu. Every test type can also be invoked directly.

Test types are classified per **ISO/IEC 25010 (SQuaRE)** and **ISTQB CTFL v4.0**.  
**Always run Tier 1 (Functional) first — if functional tests fail, non-functional results are meaningless.**

| Tier | ISO 25010 Characteristic | Skills |
|------|--------------------------|--------|
| **Tier 1 — Functional** | Functional Suitability | `unit` → `integration` → `contract` → `e2e` |
| **Tier 2 — Non-Functional Quality** | Security · Usability | `security` → `a11y` → `visual` |
| **Tier 3 — Non-Functional Performance** | Performance Efficiency | `perf-load` → `perf-stress` → `perf-soak` → `perf-db` → `perf-frontend` → `perf-profile` |

---

## Tier 1 — Functional Testing

*ISO 25010: Functional Suitability — verifies **what** the system does*

| Command | What It Tests | Wiki Page |
|---------|--------------|-----------|
| `/helix test-unit` | Individual functions and components in isolation | [[Test-Unit]] |
| `/helix test-integration` | Module-to-module interactions, API-to-DB, auth flows | [[Test-Integration]] |
| `/helix test-contract` | API shape contracts between services (Pact) | [[Test-Contract]] |
| `/helix test-e2e` | Full user flows through a real browser (Playwright) | [[Test-E2E]] |

---

## Tier 2 — Non-Functional Quality Testing

*ISO 25010: verifies **how well** the system does it — run after Tier 1 passes*

### Security — ISO 25010: Security

| Command | What It Tests | Wiki Page |
|---------|--------------|-----------|
| `/helix test-security` | OWASP Top 10 + dependency CVEs + secret detection | [[Test-Security]] |

### Usability — ISO 25010: Usability

| Command | What It Tests | Wiki Page |
|---------|--------------|-----------|
| `/helix test-a11y` | WCAG 2.1 AA accessibility violations | [[Test-A11y]] |
| `/helix test-visual` | Visual regression via Playwright screenshots | [[Test-Visual]] |

---

## Tier 3 — Non-Functional Performance Testing

*ISO 25010: Performance Efficiency — requires a running environment; not part of `/helix full`*

| Command | What It Tests | Wiki Page |
|---------|--------------|-----------|
| `/helix test-perf` | Performance — routes to sub-skill menu | [[Test-Perf-Overview]] |
| `/helix test-perf-load` | p95/p99 latency at expected concurrent users | [[Test-Perf-Load]] |
| `/helix test-perf-stress` | Breaking point + recovery verification | [[Test-Perf-Stress]] |
| `/helix test-perf-soak` | Memory/connection leak detection over 30–60 min | [[Test-Perf-Soak]] |
| `/helix test-perf-frontend` | Core Web Vitals (LCP, CLS, INP) + bundle size | [[Test-Perf-Frontend]] |
| `/helix test-perf-db` | Slow queries, missing indexes, N+1 patterns | [[Test-Perf-DB]] |
| `/helix test-perf-profile` | CPU flamegraph + heap snapshot (root cause) | [[Test-Perf-Profile]] |

---

## Recommended Run Order

Based on **ISTQB CTFL v4.0** fast-fail principle: functional correctness must be established before quality attributes are measured.

```
Tier 1 — Functional (fastest feedback, run always):
  unit → integration → contract → e2e

Tier 2 — Non-Functional Quality (run after Tier 1 passes):
  security → a11y → visual

Tier 3 — Non-Functional Performance (separate pipeline, requires running env):
  perf-load → perf-stress → perf-soak → perf-db → perf-frontend → perf-profile
```

---

## CI Pipeline — When to Run Each Test Type

Not every test should run on every commit. Match test frequency to cost and feedback value:

| CI Stage | Trigger | Tests to Run | Target Time |
|----------|---------|-------------|-------------|
| **Pre-commit** (local hook) | Every `git commit` | unit only | < 30s |
| **Pull request opened** | Every PR push | unit + integration + contract + security | < 5 min |
| **Pre-merge to main** | Before merging | + e2e + a11y | < 15 min |
| **Pre-deploy to staging** | Before staging deploy | + visual regression | < 20 min |
| **Weekly / scheduled** | Cron | full performance pipeline (Tier 3) | 60–120 min |

**Rationale:** Performance tests (load, stress, soak) are expensive and require a running environment — they don't belong in PR pipelines. Visual regression tests produce false positives on font-rendering differences between OS environments; run them in CI with a fixed Docker image.

---

## Coverage Targets

| Code Area | Unit Test Target | Integration Test Target |
|-----------|:---------------:|:-----------------------:|
| Business logic / pure functions | **≥ 90%** | n/a |
| API handlers / controllers | **≥ 80%** | **≥ 70%** |
| UI components | **≥ 70%** | n/a |
| Infrastructure / config | Skip | Skip |

Coverage is a *floor*, not a goal. 100% coverage with no assertions is meaningless.

---

## Common Rules (All Test Sub-Skills)

1. **Never mark a test as passed without fixing the actual issue**
2. **Never skip a test without user approval**
3. **Always read existing test structure before adding new tests** — augment, don't replace
4. **Existing passing tests are never modified without asking**
5. **Free tools only** — paid alternatives (k6 Cloud, Browserstack) require cost estimate + user approval

---

## How Sub-Skills Handle Existing Structure

| Situation | Action |
|-----------|--------|
| Test folder + tests exist | Read existing, identify gaps, add only what's missing |
| Test folder exists, no relevant tests | Add new tests, leave unrelated tests untouched |
| No test structure | Create standard structure for the stack, then write tests |

---

## QA Process Skills

These test execution skills pair with the **QA process skills** that handle strategy, planning, reporting, and metrics. See [[QA-Sub-Skills]] for the full QA index.

| Command | What It Does |
|---------|-------------|
| `/helix qa-strategy` | Define test strategy (ISO 25010 + ISTQB) before execution |
| `/helix qa-plan` | Create IEEE 829 test plan with entry/exit criteria |
| `/helix qa-risk` | Risk matrix — prioritize which areas to test most |
| `/helix qa-explore` | Exploratory testing session (SBTM methodology) |
| `/helix qa-report` | Aggregate results into a sign-off report |
| `/helix qa-defect` | Document defects with severity/priority + root cause |
| `/helix qa-metrics` | Generate HTML dashboard + Markdown metrics summary |
| `/helix qa-data` | Manage test data, PII masking, and seed scripts |
| `/helix qa-ci` | Set up GitHub Actions CI pipeline for all test tiers |
| `/helix qa-full` | Orchestrate the complete QA release lifecycle |
