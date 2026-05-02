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
