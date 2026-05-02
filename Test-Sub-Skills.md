# Test Sub-Skills

`/helix test` opens a menu. You can also invoke test types directly.

---

## How All Test Sub-Skills Work

Every test sub-skill follows the same pattern:

1. **Repo structure check** — look for existing test folder + framework
2. **Decision:** create structure if missing / augment if present
3. **Test case planning** — happy path, edge cases, error cases
4. **Run tests** — report results every 10 minutes
5. **Fix failures** — find root cause, fix, re-run, verify no regressions

> **Rule:** Never mark a test as passed without actually fixing the issue. Never skip without user approval.

---

## `/helix test-unit`

**What it tests:** Individual functions, methods, and components in isolation.

**Framework auto-detection:** Jest, Vitest, pytest, Go test, RSpec — reads `package.json` / `pyproject.toml` to identify what's already there.

**Creates (if missing):**

| Stack | Structure |
|-------|----------|
| Node/TS (Jest) | `__tests__/unit/` + `jest.config.ts` |
| Node/TS (Vitest) | `src/__tests__/unit/` + `vitest.config.ts` |
| Python | `tests/unit/` + `conftest.py` + `pytest.ini` |
| Go | `<package>_test.go` next to source files |

**Run commands:**
```bash
npx jest --testPathPattern=unit --coverage
npx vitest run --coverage
pytest tests/unit/ -v --cov
go test ./... -v
```

> Knowledge file: `testing-patterns.md` — AAA pattern, naming, mock patterns

---

## `/helix test-integration`

**What it tests:** Module-to-module interactions, API-to-database, auth flows, event handlers.

**Key behaviors:**
- Uses real DB connections (not mocks) where possible
- Sets up `docker-compose.test.yml` if services are needed and it doesn't exist
- Uses `.env.test` or `.env.testing` for isolated test config
- Wraps DB tests in transactions — rolls back after each test

**Run commands:**
```bash
npx jest --config jest.integration.config.ts
pytest tests/integration/ -v --cov
go test -tags integration ./...
```

> Knowledge file: `integration-patterns.md` — DB patterns, API integration structure

---

## `/helix test-e2e` (Playwright)

**What it tests:** Full user flows through a real browser.

**Framework:** Playwright only. No Cypress, no Puppeteer.

**If Playwright is not installed:**

```
⚠️ Playwright will download browser binaries (~250MB). Proceed?
```

Waits for confirmation before running `npm init playwright@latest`.

**Structure:**
```
tests/e2e/
├── fixtures/       ← test data, stored auth states
├── pages/          ← Page Object Models
└── specs/          ← test files
```

**Selector priority:** `getByTestId` → `getByRole` → `getByLabel` → `getByText` → avoid CSS/XPath

**Run commands:**
```bash
npx playwright test tests/e2e/ --reporter=html
npx playwright show-report
```

> Knowledge file: `e2e-patterns.md` — Page Object Model, data-testid convention, flaky test prevention

---

## `/helix test-perf`

**What it tests:** Response time (p50/p95/p99), throughput, error rate under load.

**Rule:** Thresholds must be defined *before* any test runs. No thresholds = no test.

**Free tools only:**

| Tool | Best for | Install |
|------|---------|---------|
| k6 | HTTP APIs, scripted scenarios | `brew install k6` |
| autocannon | Node.js HTTP | `npm i -D autocannon` |
| locust | Python projects | `pip install locust` |
| ab | Quick spot-checks | pre-installed macOS |

**If test results require infrastructure scaling** — Helix stops, estimates cost, and waits for approval before suggesting any paid solution.

**Standard threshold template:**
```
p95 < 500ms | p99 < 1000ms | error rate < 1%
```

> Knowledge file: `perf-thresholds.md` — threshold guidelines, k6/locust templates, bottleneck patterns

---

## `/helix test-security`

**What it tests:** OWASP Top 10 coverage, dependency CVEs, hardcoded secrets, misconfigurations.

**Free tools:**

| Tool | What it scans |
|------|--------------|
| `semgrep --config=auto` | Code vulnerabilities (injection, insecure patterns) |
| `npm audit` / `pip audit` | Dependency CVEs |
| `trufflehog filesystem .` | Hardcoded secrets in code + git history |
| `trivy fs .` | Container images + filesystem CVEs |
| `bandit` (Python) | Python-specific security issues |

**Output:** Creates `tests/security/SECURITY_SCAN.md` with all findings categorized by severity.

**Fix protocol:**

| Severity | Action |
|----------|--------|
| Critical | Fix immediately, block merge |
| High | Fix in this PR |
| Medium | Ask user: fix now or open issue |
| Low | Open issue for later |

> Knowledge file: `owasp-checklist.md` — OWASP Top 10 checklists, grep patterns for secrets, severity guide

---

## `/helix test-contract` (Pact)

**What it tests:** API shape agreements between services — verifies that provider APIs return exactly what consumers expect.

**Best for:** Microservices, separate frontend/backend repos, mobile apps calling an API.

**Key concept:** Consumer writes what it needs → generates a Pact file → Provider verifies it can deliver.

**Tools:** `@pact-foundation/pact` (Node/TS), `pact-python` — both free.

**Asks before starting:**
```
มี Pact Broker แล้วไหม?
→ ใช่: ใช้ broker URL
→ ไม่: ใช้ local pact files ก่อนได้
```

**Run commands:**
```bash
npx jest tests/contract/consumer/   # generates pact files
npx jest tests/contract/provider/   # verifies against real API
```

> Knowledge file: `contract-patterns.md` — Pact concepts, matcher types, state handlers, CI integration

---

## `/helix test-a11y` (Accessibility)

**What it tests:** WCAG 2.1 AA compliance — color contrast, missing labels, keyboard navigation, heading order, and more.

**Tools:** `@axe-core/playwright` (free, built on top of Playwright)

**Requires Playwright** — if not installed, Helix asks before downloading browser binaries (~250MB).

**Scans:** Every important page/route at the WCAG 2.1 AA level.

**Severity levels:** `critical` → fix before merge, `serious` → fix this sprint, `moderate` → next sprint, `minor` → as time allows.

**Run command:**
```bash
npx playwright test tests/a11y/ --reporter=html
```

> Knowledge file: `a11y-patterns.md` — WCAG rules, common violations with fixes, axe violation structure, ARIA quick reference

---

## `/helix test-visual` (Visual Regression)

**What it tests:** Whether the UI looks the same as the approved baseline — catches CSS regressions, layout shifts, font changes, broken spacing.

**Tools:** Playwright built-in snapshot comparison — **no extra install needed**.

**First run:** generates baseline screenshots → commit them → future runs compare against baseline.

**Run commands:**
```bash
# First run — generate baselines
npx playwright test tests/visual/ --update-snapshots
git add tests/visual/snapshots/ && git commit -m "test: add visual baselines"

# Subsequent runs — compare
npx playwright test tests/visual/ --reporter=html
npx playwright show-report
```

**When diff is found:**
- Intentional change → `--update-snapshots` → commit new baseline
- Unintentional → find root cause → fix code → re-run

> Knowledge file: `visual-patterns.md` — snapshot strategy, dynamic content handling, threshold config, CI integration, false positive prevention
