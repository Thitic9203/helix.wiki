# `/helix test-e2e` — End-to-End Tests (Playwright)

> **Tier 1 — Functional** · ISO 25010: Functional Suitability · Verifies *what* the system does

## Purpose

E2E tests verify that **complete user workflows work from the browser all the way through to the database** — login → navigate → fill form → submit → see result. They catch the class of bugs that unit and integration tests miss: routing issues, frontend/backend contract mismatches, session handling, and UI-state bugs. `/helix test-e2e` uses **Playwright exclusively** as the most reliable, cross-browser, TypeScript-native automation framework available.

---

## What It Does

1. **Checks for existing Playwright installation** — if missing, asks before downloading browser binaries (~250 MB)
2. **Reads existing E2E structure** — adds tests without disrupting existing ones
3. **Creates Page Object Models** for each major screen
4. **Maps critical user journeys** and writes test coverage for each
5. **Uses resilient selectors** (test IDs > roles > labels > text > never CSS/XPath)
6. **Runs in headed or headless mode** and reports with HTML output
7. **Fixes flaky tests** — replaces `waitForTimeout` with condition-based waiting

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `e2e-patterns.md` | Page Object Model implementation, `data-testid` selector strategy, flaky test prevention (condition-based waiting), auth state reuse, Playwright fixture patterns | [Playwright Documentation](https://playwright.dev/docs/intro) · [Martin Fowler: Page Object](https://martinfowler.com/bliki/PageObject.html) · [Selenium: Page Object Pattern](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/) · [Condition-Based Waiting (vs setTimeout)](https://playwright.dev/docs/waiting) |

---

## Key Concepts

### Page Object Model (POM)
Each page or major UI component gets a class that encapsulates its selectors and interactions:
```typescript
class LoginPage {
  constructor(private page: Page) {}

  async login(email: string, password: string) {
    await this.page.getByTestId('email-input').fill(email);
    await this.page.getByTestId('password-input').fill(password);
    await this.page.getByRole('button', { name: 'Log in' }).click();
  }
}
```
When the UI changes, you update the Page Object once — not every test that uses the login page. Introduced by Martin Fowler, formalized in Selenium documentation.

### Selector Priority (Resilience Ladder)
Selectors are chosen in this priority order, from most to least stable:
```
1. getByTestId('submit-btn')   ← stable, explicit, survives CSS changes
2. getByRole('button')         ← accessible, semantic
3. getByLabel('Email')         ← form-specific, accessible
4. getByText('Submit')         ← fragile to copy changes
5. CSS / XPath                 ← never use — breaks on any redesign
```
Based on Playwright's testing philosophy and the web accessibility tree.

### Condition-Based Waiting (No Sleep)
```typescript
// ❌ Flaky — assumes 1 second is always enough
await page.waitForTimeout(1000);

// ✅ Reliable — waits for actual condition
await page.waitForSelector('[data-testid="result"]');
await expect(page.getByTestId('success-message')).toBeVisible();
```
Arbitrary timeouts are the #1 cause of flaky E2E tests. Playwright's built-in auto-waiting handles most cases automatically.

### Auth State Reuse
Login flows are the slowest part of E2E tests. Playwright's `storageState` saves session cookies after one login, reusing them across tests:
```typescript
// Setup once
await page.context().storageState({ path: 'tests/e2e/fixtures/auth.json' });

// Reuse in tests
use: { storageState: 'tests/e2e/fixtures/auth.json' }
```

---

## Test Structure

```
tests/e2e/
├── fixtures/           ← test data, stored auth states
│   └── auth.json
├── pages/              ← Page Object Models
│   ├── LoginPage.ts
│   └── DashboardPage.ts
└── specs/              ← test files
    ├── auth.spec.ts
    └── checkout.spec.ts
```

---

## Run Commands

```bash
# Run all E2E tests with HTML report
npx playwright test tests/e2e/ --reporter=html

# View the report
npx playwright show-report

# Run a single test file
npx playwright test tests/e2e/specs/auth.spec.ts

# Update stored auth state
npx playwright test tests/e2e/setup/ --project=setup
```

---

## When to Use

- Before every production deployment
- When changing authentication flows, routing, or major UI components
- For verifying critical business workflows end-to-end

## When NOT to Use

- For testing business logic — use [[Test-Unit]]
- For testing API behavior — use [[Test-Integration]]
- When Playwright isn't installed and you're unsure about the ~250 MB download

---

## Related Skills

- **Before:** [[Test-Integration]] — API correctness should be verified before UI flow tests
- **Visual regression:** [[Test-Visual]] — catches CSS/layout regressions Playwright's functional tests miss
- **Accessibility:** [[Test-A11y]] — uses axe-core on top of Playwright
