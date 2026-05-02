# `/helix test-perf-frontend` — Frontend Performance (Core Web Vitals)

> **Tier 3 — Non-Functional: Performance Efficiency** · ISO 25010 · Requires a running environment · Not part of `/helix full`

## Purpose

Frontend performance directly affects user retention and Google search ranking. Google's Core Web Vitals — LCP, CLS, and INP — are not just metrics; they are **Google ranking signals** and the closest proxies available for "did the user have a good experience?" `/helix test-perf-frontend` measures these vitals, checks bundle size against defined budgets, and produces actionable fixes when thresholds are exceeded.

---

## What It Does

1. **Asks what to measure** — Core Web Vitals, bundle size, TTI, render performance
2. **Asks which pages/URLs** to test
3. **Sets up Lighthouse CI** (free, automated, CI-compatible)
4. **Runs measurements** across specified pages
5. **Checks bundle size** against defined budgets using `bundlesize`
6. **Analyzes bundle composition** with `source-map-explorer` when over budget
7. **Reports findings** with specific optimization recommendations per issue

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `frontend-perf-patterns.md` | Core Web Vitals thresholds table, Lighthouse CI configuration, LCP/CLS/INP optimization checklists, bundle analysis commands, render-blocking resource identification | [Google Web Vitals — web.dev](https://web.dev/vitals/) · [Lighthouse Documentation — Chrome Developers](https://developer.chrome.com/docs/lighthouse/overview/) · [HTTP Archive / Web Almanac](https://almanac.httparchive.org/) · [High Performance Web Sites — Steve Souders](https://www.oreilly.com/library/view/high-performance-web/9780596529307/) |

---

## Key Concepts

### Core Web Vitals: Google's "Good" Thresholds

| Metric | Full Name | Measures | Good | Needs Work | Poor |
|--------|-----------|----------|------|------------|------|
| LCP | Largest Contentful Paint | Loading performance | < 2.5s | 2.5–4.0s | > 4.0s |
| CLS | Cumulative Layout Shift | Visual stability | < 0.1 | 0.1–0.25 | > 0.25 |
| INP | Interaction to Next Paint | Responsiveness | < 200ms | 200–500ms | > 500ms |
| TTFB | Time to First Byte | Server response | < 800ms | 800–1800ms | > 1800ms |

Source: [web.dev/vitals/](https://web.dev/vitals/). LCP, CLS, and INP are the three official Core Web Vitals used in Google's Page Experience ranking signal.

### Why CWV Matters Beyond SEO
The Core Web Vitals are not just about ranking — they're proxies for business metrics. Google's research shows:
- +0.1 in CLS → 24% higher abandonment rate
- LCP > 4s → ~50% of users leave
- INP > 500ms → users perceive the page as unresponsive

Source: [web.dev/case-studies/](https://web.dev/tags/case-study/)

### Lighthouse CI
Lighthouse CI runs Lighthouse headlessly, compares results against defined thresholds, and fails a CI build when scores drop. It outputs an HTML report compatible with the helix reporting format.

```json
// lighthouserc.json
{
  "ci": {
    "collect": {
      "url": ["http://localhost:3000/", "http://localhost:3000/checkout"],
      "numberOfRuns": 3
    },
    "assert": {
      "assertions": {
        "largest-contentful-paint": ["error", {"maxNumericValue": 2500}],
        "cumulative-layout-shift": ["error", {"maxNumericValue": 0.1}],
        "interactive": ["warn", {"maxNumericValue": 3800}]
      }
    }
  }
}
```

### Bundle Size Budget
Every JS/CSS chunk gets a defined size budget. Going over budget automatically triggers `source-map-explorer` analysis to identify which dependencies are responsible.

```json
// bundlesize config in package.json
"bundlesize": [
  { "path": "./dist/main.*.js",   "maxSize": "150 kB" },
  { "path": "./dist/vendor.*.js", "maxSize": "300 kB" },
  { "path": "./dist/main.*.css",  "maxSize": "30 kB"  }
]
```

### Common Fix Patterns

| Issue | Root Cause | Fix |
|-------|-----------|-----|
| High LCP | Large unoptimized image | `<link rel="preload">`, WebP/AVIF format, CDN delivery |
| High CLS | Images without `width`/`height` | Always set explicit dimensions or `aspect-ratio` |
| High INP | Long task > 50ms on interaction | Code-split, defer non-critical JS, `scheduler.yield()` |
| Over bundle budget | Unused imports | Tree-shaking, `import()` dynamic imports, analyze with `source-map-explorer` |

---

## Tools (All Free)

| Tool | Purpose | Install |
|------|---------|---------|
| [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) | Automated CWV measurement, CI integration | `npm i -D @lhci/cli` |
| [bundlesize](https://github.com/siddharthkp/bundlesize) | JS/CSS size budget enforcement | `npm i -D bundlesize` |
| [source-map-explorer](https://github.com/danvk/source-map-explorer) | Bundle composition analysis | `npm i -D source-map-explorer` |
| Playwright | CWV measurement in integration tests | (existing) |

---

## Run Commands

```bash
# Run Lighthouse CI
npx lhci autorun --config=lighthouserc.json

# Check bundle budgets
npx bundlesize

# Analyze bundle composition (when over budget)
npx source-map-explorer dist/main.*.js
```

---

## HTML Report

```bash
# Lighthouse generates HTML directly
npx lhci autorun --config=lighthouserc.json
# Open .lighthouseci/report-*.html

# Or convert lhci JSON to Helix format:
node scripts/helix-report.mjs --input=test-results/results.json --title="Frontend Performance"
open playwright-report/index.html
```

---

## When to Use

- Before every UI release
- When Google Search Console reports CWV degradation
- After adding new JavaScript dependencies
- When marketing reports high bounce rates on landing pages

## When NOT to Use

- For backend-only API changes with no UI impact
- Before a basic staging deployment where CWV isn't a success criterion yet

---

## Related Skills

- **If TTFB is high:** [[Test-Perf-DB]] — server slowness from the database
- **If LCP is high and server-side:** [[Test-Perf-Load]] — API latency baseline
- **Overview:** [[Test-Perf-Overview]]
