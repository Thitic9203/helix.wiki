# `/helix qa-data` — Test Data Management

> **QA Technical** · Test Data Management · Use before test execution to establish reliable, isolated test data

## Purpose

Flaky tests are often not flaky code — they're flaky data. Shared mutable test data causes test interference, false positives, and data-dependent failures that only appear in CI. This skill establishes a repeatable, safe, PII-compliant test data strategy with factory functions and seed scripts.

---

## What It Does

1. **Audits current test data** — finds hardcoded data, PII risks, shared state
2. **Recommends strategy** — factory + rollback, fixtures, seed scripts, or synthetic generation
3. **Applies PII masking rules** — `.test.invalid` emails, TEST-NET IPs, Stripe test cards
4. **Generates factory functions** — TypeScript/Python/Go per detected stack
5. **Generates seed scripts** — idempotent, deterministic, minimal
6. **Outputs factories + seed + `docs/qa/test-data-strategy.md`** — committed to repo

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `qa-data-patterns.md` | Test data strategy comparison, PII masking categories, factory pattern best practices, transaction rollback, idempotent seeds | [xUnit Test Patterns — Meszaros](http://xunitpatterns.com/) · [faker.js](https://fakerjs.dev/) · [GDPR Article 25](https://gdpr-info.eu/art-25-gdpr/) |

---

## Key Concepts

### PII Masking Rules
| Data Type | Masking |
|-----------|---------|
| Email | `user-{uuid}@test.invalid` |
| Phone | `+66-000-000-0000` |
| Credit card | `4111111111111111` (Stripe test) |
| Name | `faker.person.fullName()` |
| IP | `192.0.2.x` (TEST-NET RFC 5737) |

### Factory Pattern
```typescript
export function createUser(overrides = {}) {
  return {
    email: `u-${uuid()}@test.invalid`,
    role: 'member',
    ...overrides,
  };
}
```

### Transaction Rollback
```typescript
beforeEach(async () => { trx = await db.transaction(); });
afterEach(async () => { await trx.rollback(); });
```
No cleanup code. No data leaks. Full speed.

### Idempotent Seeds
```typescript
faker.seed(12345); // deterministic output
await db.user.upsert({ where: { email: '...' }, create: {...}, update: {} });
```

---

## When to Use

- Before setting up a new test suite
- When tests are flaky due to data conflicts
- When hardcoded data or PII is found in tests
- When preparing CI environment for integration tests

## When NOT to Use

- For production data operations
- When test data already has proper isolation

---

## Related Skills

- **Feeds into:** All test tiers — reliable data is prerequisite
- **After:** [[QA-Risk]] — risk areas need realistic test data coverage
- **Before:** [[QA-CI]] — seed scripts integrate into CI workflows
