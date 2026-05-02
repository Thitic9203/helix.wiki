# Commands Reference

## Main Entry Point

```
/helix [phase]
```

Without arguments — shows the interactive phase menu.  
With a phase name — invokes that skill directly.

---

## All Commands

### `/helix` or `/helix menu`
Opens the interactive phase selection menu.

---

### `/helix full`
Runs the complete workflow from start to finish:

```
Step 0: intake → Step 1: repo check → Step 2: analyze →
Step 3: plan → Step 4: execute → Step 5: test →
Step 6: deploy → Step 7: finalize
```

Asks for the repo and feature description before starting. Each phase waits for user confirmation before proceeding to the next.

---

### `/helix analyze`
Requirements breakdown and risk analysis.

**Produces:**
- 5-dimension requirement breakdown (Functional / Non-functional / Technical / Constraints / Out-of-scope)
- Risk table with Severity, Probability, Impact, Mitigation, Cost columns

**Asks:** repo location + what to build

**Example output:**
```
Requirement Breakdown — Payment Integration

Functional: process card payments, send confirmation email, update order status
Non-functional: p95 < 200ms, 99.9% uptime, PCI-DSS compliant
Out of scope: refunds, subscription billing

Risk Register:
| Risk                  | Severity | Probability | Score | Mitigation         |
|-----------------------|----------|-------------|-------|--------------------|
| Payment provider down | High (4) | Low (2)     | 8     | Circuit breaker    |
| Hardcoded API keys    | High (4) | Medium (3)  | 12    | secrets management |
```

---

### `/helix plan`
Creates a structured development plan using the team's MD template.

**Produces:** a Markdown plan file with 5 phases (Setup, Development, Testing, Review, Deployment) + Risk Register + Cost Analysis

**Process:** 3-round internal review before presenting to user — Completeness → Technical soundness → Risk & cost

**Requires:** user approval + path to commit plan before continuing

---

### `/helix execute`
Implements the approved plan.

**Behaviors:**
- Asks which phase to start from
- Creates a feature branch automatically
- Reports progress every 10 minutes as a table
- Runs a **mandatory 3-round bug-fix loop** after implementation (Logic → Integration → Security)

**Will not proceed to tests without completing the bug-fix loop.**

---

### `/helix test`
Opens the test type selection menu. Test types follow **ISO/IEC 25010 (SQuaRE)** classification — run Tier 1 first.

**Tier 1 — Functional Testing** *(ISO 25010: Functional Suitability — what the system does)*

| Command | Type | Wiki |
|---------|------|------|
| `/helix test-unit` | Unit tests (Jest / Vitest / pytest / Go test) | [[Test-Unit]] |
| `/helix test-integration` | Integration tests — real DB, auth flows | [[Test-Integration]] |
| `/helix test-contract` | API contract tests (Pact) | [[Test-Contract]] |
| `/helix test-e2e` | E2E via Playwright — full browser flows | [[Test-E2E]] |

**Tier 2 — Non-Functional Quality Testing** *(ISO 25010: Security + Usability — run after Tier 1 passes)*

| Command | Type | Wiki |
|---------|------|------|
| `/helix test-security` | OWASP Top 10 + static analysis + CVE scan | [[Test-Security]] |
| `/helix test-a11y` | Accessibility — WCAG 2.1 AA via axe-core | [[Test-A11y]] |
| `/helix test-visual` | Visual regression via Playwright snapshots | [[Test-Visual]] |

**Tier 3 — Non-Functional Performance Testing** *(ISO 25010: Performance Efficiency — requires running environment)*

| Command | Type | Wiki |
|---------|------|------|
| `/helix test-perf` | Performance orchestrator — routes to sub-type | [[Test-Perf-Overview]] |
| `/helix test-perf-load` | Load test — p95/p99 at expected concurrent users | [[Test-Perf-Load]] |
| `/helix test-perf-stress` | Stress test — find breaking point + verify recovery | [[Test-Perf-Stress]] |
| `/helix test-perf-soak` | Soak test — detect memory/connection leaks (30–60 min) | [[Test-Perf-Soak]] |
| `/helix test-perf-frontend` | Core Web Vitals (LCP, CLS, INP) + bundle size | [[Test-Perf-Frontend]] |
| `/helix test-perf-db` | Slow queries, missing indexes, N+1 patterns | [[Test-Perf-DB]] |
| `/helix test-perf-profile` | CPU flamegraph + heap snapshot | [[Test-Perf-Profile]] |

Each sub-command checks the repo's existing test structure and adds to it rather than replacing it.

---

### `/helix deploy`
Staging-first deployment workflow.

**Flow:**
1. Pre-deploy checklist (tests pass, lint clean, migrations ready, rollback plan)
2. Deploy to staging
3. Run smoke tests
4. Show results + wait for explicit production approval
5. Deploy to production
6. Post-deploy verification + environment separation audit

**Never deploys to production without user confirmation.**

---

### `/helix review`
Code review and security audit.

**Covers:** Code quality, security (OWASP), performance, breaking changes, test coverage, architecture

**Output format:** `✅ Good` / `🚫 Must Fix` / `⚠️ Should Fix` / `💡 Suggestions` + metrics table + go/no-go decision

---

---

## QA Skills

QA skills support standalone invocation for any release phase, or use `/helix qa-full` to run the complete QA lifecycle.

### `/helix qa-strategy`
Creates a test strategy document covering scope, risk appetite, approach, coverage goals (ISO 25010), tools, and exit criteria.

**Produces:** `docs/qa/qa-strategy.md`

---

### `/helix qa-plan`
Creates a formal test plan (IEEE 829) with entry/exit criteria, schedule, resource matrix, and risk mitigation.

**Produces:** `docs/qa/qa-plan-YYYY-MM-DD.md`

---

### `/helix qa-risk`
Builds a risk matrix using Likelihood × Impact scoring (ISO 31000). Flags critical areas (score ≥ 8) for Tier 3 performance testing.

**Produces:** `docs/qa/qa-risk-YYYY-MM-DD.md`

---

### `/helix qa-explore`
Runs a structured exploratory testing session (Session-Based Test Management). Uses HICCUPPS heuristic and PROOF debrief.

**Produces:** `docs/qa/explore-sessions/YYYY-MM-DD-001.md`

---

### `/helix qa-report`
Aggregates results from all test tiers into a test report with sign-off decision.

**Sign-off rules:**
- ✅ PASS — all tiers green, no open P0/P1
- ⚠️ CONDITIONAL PASS — P2 accepted by stakeholder
- ❌ FAIL — P0/P1 open or Tier 1 failures

**Produces:** `docs/qa/reports/qa-report-YYYY-MM-DD.md`

---

### `/helix qa-defect`
Creates a structured defect report with severity/priority classification (P0–P3), 5-Whys root cause analysis, and reproduction steps.

**Produces:** `docs/qa/defects/DEF-YYYYMMDD-001.md` + updates `docs/qa/defect-log.md`

---

### `/helix qa-metrics`
Calculates quality metrics (Pass Rate, Defect Density, DRE, Automation Coverage, MTTD, Escaped Defects) and outputs both an HTML dashboard and a Markdown summary.

**Produces:**
- `qa-reports/metrics-YYYY-MM-DD.html` — chart.js dashboard (opens in browser)
- `qa-reports/metrics-YYYY-MM-DD.md` — Markdown summary committed to repo

---

### `/helix qa-data`
Designs test data strategy: PII masking rules, factory functions, seed scripts, and transaction rollback patterns.

**Produces:** `tests/factories/`, `prisma/seed.test.ts`, `docs/qa/test-data-strategy.md`

---

### `/helix qa-ci`
Sets up GitHub Actions CI pipeline with 5 stages: pre-commit hook, PR pipeline, pre-merge gate, pre-deploy gate, and weekly performance schedule.

**Produces:** `.github/workflows/pr.yml`, `.github/workflows/pre-merge.yml`, `.github/workflows/perf.yml`, `.husky/pre-commit`

---

### `/helix qa-full`
Orchestrates the complete QA lifecycle in sequence. Waits for user confirmation after each foundational document before proceeding to test execution.

**Pipeline:**
```
Step 1: qa-strategy → Step 2: qa-plan → Step 3: qa-risk
Step 4: Tier 1 tests (unit → integration → contract → e2e)
Step 5: Tier 2 tests (security → a11y → visual)  ← only after Tier 1 passes
Step 6: qa-explore → Step 7: qa-data
Step 8: qa-report → Step 9: qa-defect → Step 10: qa-metrics
Step 11: Tier 3 perf ← only if qa-risk flagged critical paths
```

**Asks on start:**
1. Project / repo location?
2. Release name or sprint number?
3. Full pipeline or start from a specific step?
4. Enable parallel execution for test tiers?

See [[QA-Full]] for the complete pipeline documentation.

---

## Argument Shorthand

All phases accept the short form as an argument to `/helix`:

```
/helix analyze     →  invokes helix:analyze
/helix plan        →  invokes helix:plan
/helix execute     →  invokes helix:execute
/helix test            →  invokes helix:test
/helix test-unit       →  invokes helix:test-unit
/helix test-integration →  invokes helix:test-integration
/helix test-e2e        →  invokes helix:test-e2e
/helix test-security   →  invokes helix:test-security
/helix test-contract   →  invokes helix:test-contract
/helix test-a11y       →  invokes helix:test-a11y
/helix test-visual     →  invokes helix:test-visual
/helix test-perf       →  invokes helix:test-perf
/helix test-perf-load  →  invokes helix:test-perf-load
/helix test-perf-stress →  invokes helix:test-perf-stress
/helix test-perf-soak  →  invokes helix:test-perf-soak
/helix test-perf-frontend →  invokes helix:test-perf-frontend
/helix test-perf-db    →  invokes helix:test-perf-db
/helix test-perf-profile →  invokes helix:test-perf-profile
/helix deploy      →  invokes helix:deploy
/helix review      →  invokes helix:review
/helix full        →  invokes helix:full
/helix qa-strategy →  invokes helix:qa-strategy
/helix qa-plan     →  invokes helix:qa-plan
/helix qa-risk     →  invokes helix:qa-risk
/helix qa-explore  →  invokes helix:qa-explore
/helix qa-report   →  invokes helix:qa-report
/helix qa-defect   →  invokes helix:qa-defect
/helix qa-metrics  →  invokes helix:qa-metrics
/helix qa-data     →  invokes helix:qa-data
/helix qa-ci       →  invokes helix:qa-ci
/helix qa-full     →  invokes helix:qa-full
```
