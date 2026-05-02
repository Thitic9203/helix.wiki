# `/helix test-contract` — API Contract Tests (Consumer-Driven)

> **Tier 1 — Functional** · ISO 25010: Functional Suitability · Verifies *what* the system does

## Purpose

When a frontend and backend are developed separately — or when multiple microservices call each other — API contracts are the agreement between teams about what requests look like and what responses will be returned. Without contract tests, this agreement exists only in documentation and Slack threads, and **breaking changes go undetected until integration**. `/helix test-contract` implements Consumer-Driven Contract testing using Pact, where the consumer writes what it needs, generates a contract file, and the provider verifies it can actually deliver.

---

## What It Does

1. **Identifies consumer/provider relationship** — which service calls which
2. **Asks if a Pact Broker is available** — falls back to local pact files if not
3. **Writes consumer tests** — define expected request/response shapes
4. **Generates Pact JSON files** — the machine-readable contract
5. **Writes provider verification tests** — run the real provider against the contract
6. **Reports any mismatches** as specific field-level failures

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `contract-patterns.md` | Pact concepts, matcher types (`like`, `eachLike`, `term`, regex), provider state setup, CI integration with Pact Broker | [Pact Documentation — docs.pact.io](https://docs.pact.io/) · [Consumer-Driven Contracts: A Service Evolution Pattern — Ian Robinson (2006)](https://martinfowler.com/articles/consumerDrivenContracts.html) · [Martin Fowler: Contract Test](https://martinfowler.com/bliki/ContractTest.html) |

---

## Key Concepts

### Consumer-Driven Contracts
Introduced by Ian Robinson (2006), popularized by Martin Fowler. The core insight: **the consumer knows what it needs, the provider shouldn't guess**. Traditional approach:
- Provider publishes API docs
- Consumer tries to use it
- Mismatch discovered at integration time

Consumer-Driven Contract approach:
- Consumer writes tests expressing what it needs
- Consumer generates a contract (Pact file)
- Provider's CI runs the contract → fails immediately if it can't deliver

This moves breaking change detection from integration time to the provider's CI build.

### How Pact Works

```
Consumer tests → Pact JSON file → Provider verification
```

**Consumer test (TypeScript):**
```typescript
// Consumer defines the interaction
await provider.addInteraction({
  state: 'user 123 exists',
  uponReceiving: 'a request for user 123',
  withRequest: {
    method: 'GET',
    path: '/api/users/123',
  },
  willRespondWith: {
    status: 200,
    body: {
      id: like(123),          // any number (not exact value)
      name: like('Alice'),    // any string
      email: term({ generate: 'alice@example.com', matcher: '.+@.+' }),
    },
  },
});
```

**Provider verification:**
```typescript
// Provider runs the real API against the pact file
const verifier = new Verifier({
  provider: 'UserService',
  providerBaseUrl: 'http://localhost:3000',
  pactUrls: ['./pacts/frontend-userservice.json'],
});
await verifier.verifyProvider();
```

### Pact Matchers — Flexible vs Exact

| Matcher | Meaning | Use When |
|---------|---------|---------|
| Exact value | `"Alice"` must equal `"Alice"` | Rarely — too brittle |
| `like(value)` | Same type, any value | Most field values |
| `eachLike(item)` | Array with at least one item of this shape | Arrays |
| `term({ matcher })` | Value matches regex | Email, UUID, date formats |

Using `like()` rather than exact values makes contracts resilient to test data changes.

### Provider States
Before running each interaction, the provider needs to be in the right state:
```typescript
stateHandlers: {
  'user 123 exists': async () => {
    await db.users.create({ id: 123, name: 'Alice' });
  },
  'no users exist': async () => {
    await db.users.deleteAll();
  },
}
```

---

## Run Commands

```bash
# Consumer: run tests and generate pact files
npx jest tests/contract/consumer/

# Provider: verify pact files against real API
npx jest tests/contract/provider/

# View generated pact file
cat pacts/frontend-userservice.json
```

---

## HTML Report

```bash
node scripts/helix-report.mjs --input=test-results/results.json --title="Contract Tests"
open playwright-report/index.html
```

---

## When to Use

- When frontend and backend are in separate repos or developed by different teams
- When multiple microservices call each other
- When a backend team needs to know if their API changes break consumers
- When adding a new API consumer (mobile app, third-party integration)

## When NOT to Use

- For monoliths where all code is in one repo and tests can directly call internal functions
- As a replacement for integration tests — contract tests verify the shape, integration tests verify the behavior

---

## Related Skills

- **Complementary:** [[Test-Integration]] — verifies behavior, contract tests verify shape
- **Before API changes:** [[Skill-Review]] — review should catch breaking API changes
