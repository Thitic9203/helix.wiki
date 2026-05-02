# Test Sub-Skills — Index

`/helix test` opens a selection menu. Every test type can also be invoked directly.

---

## All Test Types

| Command | What It Tests | Wiki Page |
|---------|--------------|-----------|
| `/helix test-unit` | Individual functions and components in isolation | [[Test-Unit]] |
| `/helix test-integration` | Module-to-module interactions, API-to-DB, auth flows | [[Test-Integration]] |
| `/helix test-e2e` | Full user flows through a real browser (Playwright) | [[Test-E2E]] |
| `/helix test-perf` | Performance — routes to sub-skill menu | [[Test-Perf-Overview]] |
| `/helix test-perf-load` | p95/p99 latency at expected concurrent users | [[Test-Perf-Load]] |
| `/helix test-perf-stress` | Breaking point + recovery verification | [[Test-Perf-Stress]] |
| `/helix test-perf-soak` | Memory/connection leak detection over 30–60 min | [[Test-Perf-Soak]] |
| `/helix test-perf-frontend` | Core Web Vitals (LCP, CLS, INP) + bundle size | [[Test-Perf-Frontend]] |
| `/helix test-perf-db` | Slow queries, missing indexes, N+1 patterns | [[Test-Perf-DB]] |
| `/helix test-perf-profile` | CPU flamegraph + heap snapshot (root cause) | [[Test-Perf-Profile]] |
| `/helix test-security` | OWASP Top 10 + dependency CVEs + secret detection | [[Test-Security]] |
| `/helix test-contract` | API shape contracts between services (Pact) | [[Test-Contract]] |
| `/helix test-a11y` | WCAG 2.1 AA accessibility violations | [[Test-A11y]] |
| `/helix test-visual` | Visual regression via Playwright screenshots | [[Test-Visual]] |

---

## Recommended Test Order

```
test-unit          (fastest — run first, always)
test-integration   (slower — real DB connections)
test-e2e           (slowest functional — full browser)
test-security      (static analysis — catches what runtime tests miss)
test-a11y          (accessibility — before any UI release)
test-visual        (visual regression — after design stabilizes)
test-contract      (API contracts — when services are separate)

Performance pipeline (after all above pass):
test-perf-load → test-perf-stress → test-perf-soak → test-perf-db → test-perf-profile → test-perf-frontend
```

---

## CI Pipeline — When to Run Each Test Type

Not every test should run on every commit. Match test frequency to cost and feedback value:

| CI Stage | Trigger | Tests to Run | Target Time |
|----------|---------|-------------|-------------|
| **Pre-commit** (local hook) | Every `git commit` | unit only | < 30s |
| **Pull request opened** | Every PR push | unit + integration + security | < 5 min |
| **Pre-merge to main** | Before merging | + e2e + contract + a11y | < 15 min |
| **Pre-deploy to staging** | Before staging deploy | + visual regression | < 20 min |
| **Weekly / scheduled** | Cron | full performance pipeline | 60–120 min |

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
