# `/helix test-unit` — Unit Tests

> **Tier 1 — Functional** · ISO 25010: Functional Suitability · Verifies *what* the system does

## Purpose

Unit tests are the fastest feedback loop in software development — they run in milliseconds and tell you whether a function behaves correctly in isolation. `/helix test-unit` auto-detects the existing test framework, creates the standard structure if one doesn't exist, and writes tests following the **Arrange-Act-Assert** pattern with proper coverage for happy paths, edge cases, and error conditions.

---

## What It Does

1. **Auto-detects test framework** from `package.json`, `pyproject.toml`, `go.mod`, or `Gemfile`
2. **Reads existing test structure** — adds to what's there rather than replacing it
3. **Plans test cases** for each function/component:
   - Happy path — normal inputs, expected outputs
   - Edge cases — empty, null, zero, maximum values
   - Error cases — invalid input, exception handling
4. **Writes tests** following the Arrange-Act-Assert pattern
5. **Runs tests and reports** with coverage
6. **Fixes failures** — finds root cause, never marks as passed without fixing

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `testing-patterns.md` | AAA pattern, test naming conventions, mock patterns, test smell catalog, coverage strategy | [xUnit Test Patterns: Refactoring Test Code — Gerard Meszaros](http://xunitpatterns.com/) · [Test-Driven Development: By Example — Kent Beck](https://www.oreilly.com/library/view/test-driven-development/0321146530/) · [Martin Fowler: Unit Testing](https://martinfowler.com/bliki/UnitTest.html) · [Martin Fowler: Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html) |

---

## Key Concepts

### Arrange-Act-Assert (AAA) Pattern
Every unit test follows three clearly separated sections:
```typescript
it('should return 0 for empty cart', () => {
  // Arrange
  const cart = new Cart([]);

  // Act
  const total = cart.calculateTotal();

  // Assert
  expect(total).toBe(0);
});
```
Derived from Bill Wake's formalization and popularized by xUnit Test Patterns. The pattern makes test failures immediately interpretable: if Assert fails, the logic is wrong; if Act throws, the API contract is broken.

### Test Pyramid
The test suite is built following Martin Fowler's Test Pyramid:
- **Many** fast unit tests (milliseconds)
- **Some** integration tests (seconds)
- **Few** slow E2E tests (minutes)

Unit tests should be the largest layer. They're the cheapest to run and maintain.

### Mock Discipline
Mocks are used only at **system boundaries** (database, external HTTP, file system). Business logic should be testable without mocks. Over-mocking leads to tests that pass but hide real integration bugs.

### Test Doubles — Choosing the Right Tool
"Mock" is a generic term but there are four distinct types of test doubles (xUnit Test Patterns, Meszaros). Choosing the wrong one makes tests brittle:

| Double | What It Does | When to Use |
|--------|-------------|-------------|
| **Stub** | Returns canned values, never asserts | Isolate code from external data sources |
| **Mock** | Verifies specific calls were made | Assert that a side effect *happened* (e.g. email was sent) |
| **Fake** | Working implementation, simplified | Replace a DB with an in-memory map; replace an API with a local stub server |
| **Spy** | Wraps a real object, records calls | Observe production code without replacing its behavior |

**Common mistake:** using a Mock when a Stub is needed. If your test fails when the implementation changes but the *behavior* didn't change — you have a Mock where a Stub belongs.

### Frontend Components (React / Vue / Angular)
UI components need their own testing approach — a middle layer between pure unit tests and full E2E:

```typescript
// React Testing Library — renders component, tests user interaction
// No real browser needed; tests DOM behavior
import { render, screen, fireEvent } from '@testing-library/react';

test('submit button is disabled when form is empty', () => {
  render(<ContactForm />);
  expect(screen.getByRole('button', { name: /submit/i })).toBeDisabled();
});
```

| Tool | Framework | Install |
|------|-----------|---------|
| [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) | React | `npm i -D @testing-library/react` |
| [Vue Test Utils](https://test-utils.vuejs.org/) | Vue | `npm i -D @vue/test-utils` |
| Angular TestBed | Angular | Built-in |

**Selector philosophy** matches E2E: `getByRole` > `getByLabelText` > `getByTestId` > never query by CSS class.

---

## Coverage Targets

Coverage percentage without a target is just a number. These thresholds balance confidence with maintenance cost:

| Code Area | Target | Why |
|-----------|--------|-----|
| Business logic / pure functions | **≥ 90%** | Highest ROI — easy to test, highest risk if wrong |
| API handlers / controllers | **≥ 80%** | Medium complexity; integration tests fill the rest |
| UI components | **≥ 70%** | E2E and visual tests cover the remainder |
| Infrastructure / config / migrations | **Skip** | Framework code — testing it tests the framework, not your logic |

**Important:** 100% coverage does not mean tests are good. A test that hits a line but never asserts anything still counts as covered. Use coverage as a *floor*, not a goal.

---

## Going Further: Mutation Testing

Coverage tells you *which lines were executed*. Mutation testing tells you *whether your tests actually catch bugs*.

Tools like [Stryker](https://stryker-mutator.io/) (JS/TS) and [mutmut](https://github.com/boxed/mutmut) (Python) make small code mutations (flip `>` to `>=`, change `true` to `false`, delete a `return`) and run the test suite. If tests still pass after a mutation — the tests don't actually verify that behavior.

```bash
# Stryker for JavaScript/TypeScript
npm i -D @stryker-mutator/core @stryker-mutator/jest-runner
npx stryker run

# mutmut for Python
pip install mutmut
mutmut run
mutmut results
```

Run mutation testing on your most critical business logic modules — not the whole codebase (it's slow). A **mutation score of 70%+** on business-critical code indicates a healthy test suite.

---

## Framework Detection & Setup

| Stack | Framework Detected | Default Structure |
|-------|--------------------|-------------------|
| Node/TS | Jest | `__tests__/unit/` + `jest.config.ts` |
| Node/TS | Vitest | `src/__tests__/unit/` + `vitest.config.ts` |
| Python | pytest | `tests/unit/` + `conftest.py` + `pytest.ini` |
| Go | `testing` package | `<package>_test.go` next to source |
| Ruby | RSpec | `spec/unit/` + `spec_helper.rb` |

---

## Run Commands

```bash
# Jest
npx jest --testPathPattern=unit --coverage

# Vitest
npx vitest run --coverage

# pytest
pytest tests/unit/ -v --cov

# Go
go test ./... -v
```

---

## HTML Report

```bash
# Jest — built-in HTML reporter
npx jest --testPathPattern=unit --reporters=default --reporters=jest-html-reporter

# Or use helix-report.mjs with normalized JSON:
node scripts/helix-report.mjs --input=test-results/unit-results.json --title="Unit Tests"
open playwright-report/index.html
```

---

## When to Use

- After implementing any function or component
- Before committing to a feature branch
- As the first test type to run (fastest feedback)

## When NOT to Use

- For testing behavior that spans multiple components — use [[Test-Integration]]
- For testing UI flows — use [[Test-E2E]]

---

## Related Skills

- **Next:** [[Test-Integration]] — test modules working together
- **Deeper:** [[Test-Perf-Profile]] — if unit tests reveal performance-critical code paths
