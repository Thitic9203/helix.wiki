# `/helix test-integration` — Integration Tests

> **Tier 1 — Functional** · ISO 25010: Functional Suitability · Verifies *what* the system does

## Purpose

Unit tests verify that each piece works in isolation. Integration tests verify that **pieces work together** — that your API actually talks to your database correctly, that your auth middleware actually blocks what it should, and that data flowing from one service to another comes out intact. `/helix test-integration` focuses on these module-to-module interactions using real connections wherever possible.

---

## What It Does

1. **Scans for integration test targets:**
   - API endpoints to database
   - Authentication and authorization flows
   - Event handlers and message queue consumers
   - External service integrations (with real test accounts or sandboxes)
2. **Sets up test infrastructure** if missing:
   - `docker-compose.test.yml` for databases, queues, caches
   - `.env.test` / `.env.testing` for isolated test config
3. **Wraps DB tests in transactions** — rolls back after each test, no persistent state
4. **Uses real connections** — avoids mocking the database (mocks hide real schema/constraint bugs)
5. **Runs and reports** with clear per-test failure reasons

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `integration-patterns.md` | DB transaction rollback patterns, API integration test structure, test data management, docker-compose test setup | [Martin Fowler: IntegrationTest](https://martinfowler.com/bliki/IntegrationTest.html) · [Martin Fowler: Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html) · [Growing Object-Oriented Software, Guided by Tests — Freeman & Pryce](https://www.growing-oo-software.com/) · [Database Testing Patterns — xUnit Test Patterns](http://xunitpatterns.com/Patterns%20for%20Managing%20Temporary%20Persistent%20Test%20Data.html) |

---

## Key Concepts

### Real Database Connections (Not Mocks)
The most important decision in integration testing. Mocking the database means:
- You don't catch SQL constraint violations
- You don't catch schema migration bugs
- You don't catch ORM query translation errors

Martin Fowler's guidance: integration tests should use real infrastructure. Use `docker-compose` for local test environments.

### Transaction Rollback Pattern
Each test wraps its DB operations in a transaction and rolls back at teardown:
```typescript
beforeEach(async () => { await db.beginTransaction(); });
afterEach(async () => { await db.rollback(); });
```
This gives you:
- Isolation between tests (no state leak)
- No cleanup code needed
- Full speed (no truncate/seed between tests)

### Test Environment Isolation
Integration tests use a **separate config** from development and production:
```
.env.test → TEST_DATABASE_URL=postgres://localhost/myapp_test
```
Never run integration tests against a development or production database.

### What Integration Tests Cover

| Test Target | What Gets Verified |
|-------------|-------------------|
| API → DB | Real SQL executed, constraints enforced, data persisted |
| Auth middleware | Token validation, role-based access, 401/403 responses |
| Event handlers | Message published, consumer processes it, state changes |
| External APIs | HTTP contract fulfilled, error handling for 4xx/5xx |

### Test Data Strategy
How you create and manage test data is as important as the tests themselves. Choose the right pattern per scenario:

| Pattern | How It Works | Best For |
|---------|-------------|---------|
| **Transaction rollback** | Wrap test in transaction, rollback after | DB state tests — fastest, cleanest |
| **Factory functions** | `createUser({ email: 'test@example.com' })` returns a DB record | Complex entity graphs with defaults |
| **Fixtures (static)** | JSON/SQL files seeded before a test suite | Read-only reference data (countries, roles) |
| **In-memory fake** | Replace real DB with `Map`-based implementation | Unit tests that need DB-like behavior |

**Factory function example:**
```typescript
// tests/factories/user.ts
export async function createUser(overrides: Partial<User> = {}) {
  return db.users.create({
    email: `user-${Date.now()}@test.com`,
    role: 'member',
    ...overrides,
  });
}

// In tests:
const admin = await createUser({ role: 'admin' });
const guest = await createUser({ email: 'guest@test.com' });
```

**`beforeAll` vs `beforeEach`:**
- `beforeAll` + static fixtures → read-only reference data that tests don't mutate
- `beforeEach` + factory + rollback → per-test isolation for anything that writes

---

## Run Commands

```bash
# Jest with integration config
npx jest --config jest.integration.config.ts

# pytest
pytest tests/integration/ -v --cov

# Go (integration build tag)
go test -tags integration ./...
```

---

## HTML Report

```bash
node scripts/helix-report.mjs --input=test-results/integration-results.json --title="Integration Tests"
open playwright-report/index.html
```

---

## When to Use

- After unit tests pass
- When adding new API endpoints or changing DB schema
- When updating authentication or authorization logic
- Before any deploy to staging

## When NOT to Use

- For testing individual function logic — use [[Test-Unit]]
- For testing full user flows in a browser — use [[Test-E2E]]

---

## Related Skills

- **Before:** [[Test-Unit]] — unit tests should pass first
- **Next:** [[Test-E2E]] — full browser-level flow testing
- **DB performance:** [[Test-Perf-DB]] — if integration tests reveal slow queries
