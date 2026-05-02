# `/helix test-unit` — Unit Tests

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
