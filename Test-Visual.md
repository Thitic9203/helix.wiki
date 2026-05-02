# `/helix test-visual` — Visual Regression Tests

> **Tier 2 — Non-Functional: Usability** · ISO 25010 · Run after all Tier 1 functional tests pass

## Purpose

CSS is notoriously easy to break accidentally. A z-index change fixes one bug and breaks three components' layouts elsewhere. A font import change shifts spacing site-wide. Visual regression testing catches these **pixel-level changes** that unit and integration tests will never detect. `/helix test-visual` uses Playwright's built-in screenshot comparison — no additional install, no paid service — to compare UI against approved baseline screenshots.

---

## What It Does

1. **Detects existing Playwright installation** — uses it if present, asks before installing
2. **First run:** generates baseline screenshots for every important page/component
3. **Subsequent runs:** compares screenshots pixel-by-pixel against baselines
4. **On difference detected:**
   - Shows side-by-side diff with highlighted changes
   - Asks: intentional design change, or regression?
   - If intentional → update baseline and commit
   - If regression → find root cause in CSS/component changes
5. **Reports** with visual diff thumbnails

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `visual-patterns.md` | Playwright snapshot strategy, handling dynamic content (dates, avatars, animations), threshold configuration, viewport/OS consistency, CI considerations, false positive prevention | [Playwright: Visual Comparisons Documentation](https://playwright.dev/docs/test-snapshots) · [CSS Visual Regression Testing — Argos CI Blog](https://argos-ci.com/blog/) · [Storybook: Visual Testing](https://storybook.js.org/docs/writing-tests/visual-testing) |

---

## Key Concepts

### How Playwright Visual Snapshots Work
Playwright captures a PNG screenshot of a page or element and compares it to a stored baseline:
```typescript
await expect(page).toHaveScreenshot('homepage.png');
```
If no baseline exists, it creates one. If a baseline exists, it compares pixel-by-pixel. Differences above the configured threshold fail the test.

The first run is always a "golden" run — you review and commit the baseline screenshots. Future runs compare against those committed baselines.

### Handling Dynamic Content
Dynamic content is the primary source of false positives. Mask elements that change between runs:
```typescript
await expect(page).toHaveScreenshot('dashboard.png', {
  mask: [
    page.locator('[data-testid="current-time"]'),
    page.locator('[data-testid="user-avatar"]'),
    page.locator('.ad-banner'),
  ],
});
```

Alternatively, replace dynamic values with stable fixtures in the test environment.

### Threshold Configuration
For most UIs, exact pixel match is too strict (anti-aliasing differences between renders). Configure a small tolerance:
```typescript
// In playwright.config.ts
expect: {
  toHaveScreenshot: {
    maxDiffPixelRatio: 0.02,  // allow 2% pixel difference
  },
}
```

### Viewport and OS Consistency
Screenshots must be taken in a **consistent environment** — different OS, GPU, or font rendering produces legitimate visual differences that aren't regressions:
- Use `--project=chromium` only (not cross-browser) for visual tests
- Pin browser version in CI
- Use Docker for CI to guarantee consistent rendering

### When a Diff Is Found: Decision Process
```
Visual diff detected
    ↓
Intentional design change?
  Yes → npx playwright test --update-snapshots
        git add tests/visual/snapshots/
        git commit -m "test: update visual baselines for [change]"
  No  → Find CSS/component commit that caused it → revert or fix
```

---

## First Run Setup

```bash
# Step 1: Generate baselines (commit these)
npx playwright test tests/visual/ --update-snapshots
git add tests/visual/snapshots/
git commit -m "test: add visual regression baselines"

# Step 2: Future runs compare against baselines
npx playwright test tests/visual/ --reporter=html
npx playwright show-report
```

---

## Test Structure

```
tests/visual/
├── home.spec.ts
├── dashboard.spec.ts
└── snapshots/            ← committed baseline screenshots
    ├── home-1.png
    └── dashboard-1.png
```

---

## Run Commands

```bash
# Compare against baselines
npx playwright test tests/visual/ --reporter=html

# Update baselines after intentional design change
npx playwright test tests/visual/ --update-snapshots

# View detailed diff report
npx playwright show-report
```

---

## HTML Report

```bash
npx playwright test tests/visual/ --reporter=html
npx playwright show-report
```
_(Playwright's native HTML reporter — includes visual diff images inline)_

---

## When to Use

- After any CSS/styling changes
- After design system / token updates
- After component library version upgrades
- When a designer approves a new UI and you want to lock in the approved state

## When NOT to Use

- For pages with heavy dynamic content where masking is impractical
- For animated components (capture after animation completes, or mask)
- As a substitute for UX review — pixel matches don't verify usability

---

## Related Skills

- **Functional flows:** [[Test-E2E]] — visual tests verify appearance, E2E tests verify behavior
- **Accessibility:** [[Test-A11y]] — run both to catch visual and a11y regressions together
