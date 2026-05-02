# `/helix test-a11y` — Accessibility Tests (WCAG 2.1 AA)

> **Tier 2 — Non-Functional: Usability** · ISO 25010 · Run after all Tier 1 functional tests pass

## Purpose

Accessibility isn't optional — it's a legal requirement in many jurisdictions and a quality signal that correlates with better UX for all users. `/helix test-a11y` uses `@axe-core/playwright` to automatically detect WCAG 2.1 AA violations across every important page, categorizes findings by severity, and provides specific fix guidance for each violation type. It catches ~57% of accessibility issues automatically, with the remainder requiring manual testing.

---

## What It Does

1. **Checks for Playwright** — asks before downloading browser binaries (~250 MB)
2. **Scans all important pages/routes** at WCAG 2.1 AA level
3. **Categorizes violations** by axe-core severity:
   - `critical` — completely blocks access for some users
   - `serious` — major barrier, fix before merge
   - `moderate` — significant issue, fix this sprint
   - `minor` — low impact, fix as time allows
4. **Provides specific fix guidance** per violation type
5. **Reports** with page-by-page violation breakdown

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `a11y-patterns.md` | WCAG 2.1 rule reference, common violation patterns with code fixes, ARIA landmark usage, keyboard navigation requirements, color contrast ratios, axe violation structure | [WCAG 2.1 — W3C Web Content Accessibility Guidelines](https://www.w3.org/TR/WCAG21/) · [axe-core Rules Documentation — Deque Systems](https://dequeuniversity.com/rules/axe/4.7/) · [WebAIM: Web Accessibility In Mind](https://webaim.org/) · [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility) |

---

## Key Concepts

### WCAG 2.1 — The Standard
The Web Content Accessibility Guidelines 2.1, published by the W3C, is the authoritative international standard for web accessibility. Level AA is the most commonly required compliance level and the one most jurisdictions (EU, US ADA, UK Equality Act) reference.

WCAG organizes guidelines around four principles — content must be:
- **Perceivable** — information can be presented to all users (contrast, alt text, captions)
- **Operable** — UI can be operated without a mouse (keyboard nav, no seizure-triggering content)
- **Understandable** — content and operation is clear (readable, predictable, error identification)
- **Robust** — compatible with assistive technologies (valid HTML, ARIA usage)

Source: [w3.org/TR/WCAG21/](https://www.w3.org/TR/WCAG21/)

### axe-core: What It Catches (Automatically)
Deque Systems' axe-core is the industry-standard automated accessibility engine used by Lighthouse, browser DevTools, and `@axe-core/playwright`. It detects ~57% of WCAG issues automatically.

**Most common violations it catches:**

| Violation | Rule ID | WCAG | What It Means |
|-----------|---------|------|---------------|
| Images without `alt` | `image-alt` | 1.1.1 | Screen reader can't describe the image |
| Form inputs without labels | `label` | 1.3.1 | Screen reader can't announce what field is for |
| Low color contrast | `color-contrast` | 1.4.3 | Text unreadable for low vision users |
| Missing page language | `html-has-lang` | 3.1.1 | Screen reader uses wrong language pronunciation |
| Broken heading order | `heading-order` | 1.3.1 | Document outline is meaningless |
| Interactive elements not keyboard-reachable | `tabindex` | 2.1.1 | Keyboard users can't reach the element |
| Links with no discernible text | `link-name` | 2.4.4 | "Click here" × 10 = unusable |

### What It Cannot Catch (Requires Manual Testing)
- Logical reading order (DOM order vs visual order)
- Focus management after modal open/close
- Meaningful alt text quality ("image.jpg" is not helpful)
- Video captions are present but not accurate
- Keyboard trap scenarios in complex widgets

### Severity → Fix Timeline

| Severity | Definition | Fix When |
|----------|-----------|---------|
| `critical` | Prevents some users from accessing content entirely | Block merge |
| `serious` | Major barrier, degrades experience significantly | Fix this PR |
| `moderate` | Noticeable barrier for some users | This sprint |
| `minor` | Minor annoyance, mostly cosmetic | As time allows |

---

## Test Structure

```typescript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('homepage accessibility', async ({ page }) => {
  await page.goto('/');

  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'])
    .analyze();

  expect(results.violations).toHaveLength(0);
});
```

---

## Run Commands

```bash
# Run all accessibility tests with HTML report
npx playwright test tests/a11y/ --reporter=html

# View the report
npx playwright show-report
```

---

## HTML Report

```bash
npx playwright test tests/a11y/ --reporter=html
npx playwright show-report
```
_(Playwright's native HTML reporter is used — no conversion needed)_

---

## When to Use

- Before any UI release
- After significant CSS or layout changes
- When the design system is updated
- When targeting WCAG compliance certification

## When NOT to Use

- For backend-only changes with no UI impact
- As a complete accessibility audit — automated tools only catch ~57% of issues; manual testing with screen readers is needed for full coverage

---

## Related Skills

- **Complements:** [[Test-E2E]] — E2E tests verify flows, a11y tests verify accessibility within those flows
- **Visual regressions:** [[Test-Visual]] — catches CSS changes that might also affect a11y
