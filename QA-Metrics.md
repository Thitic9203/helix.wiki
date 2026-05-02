# `/helix qa-metrics` — Quality Metrics Dashboard

> **QA Process** · GQM Framework + ISTQB CTFL v4.0 · Run after qa-report to track trends

## Purpose

Single-release metrics are just numbers. Trends tell you whether quality is improving or declining. This skill calculates core quality metrics, compares them to previous releases, and generates both a visual HTML dashboard and a Markdown summary committed to the repo — making quality state visible to the whole team.

---

## What It Does

1. **Collects data** — test results, coverage reports, defect log, previous metrics
2. **Calculates 6 core metrics** — Pass Rate, Defect Density, DRE, Automation Coverage, MTTD, Escaped Defects
3. **Runs trend analysis** — current vs last 5 releases
4. **Generates HTML dashboard** — chart.js charts, no server needed, open in any browser
5. **Generates Markdown summary** — table format, committed to repo
6. **Produces top 3 recommendations** — actionable, specific improvements

**Outputs:**
- `qa-reports/metrics-YYYY-MM-DD.html` — visual dashboard
- `qa-reports/metrics-YYYY-MM-DD.md` — committed summary

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `qa-metrics-patterns.md` | GQM framework, metric formulas, chart.js templates, metric interpretation thresholds | [GQM — Basili & Weiss](https://en.wikipedia.org/wiki/GQM) · [ISTQB CTFL v4.0](https://www.istqb.org/certifications/certified-tester-foundation-level) · [chart.js](https://www.chartjs.org/docs/latest/) |

---

## Key Concepts

### Core Metrics

| Metric | Formula | Target |
|--------|---------|--------|
| Test Pass Rate | Passed / Total × 100% | ≥ 95% |
| Defect Density | Defects / KLOC | < 5 |
| Defect Removal Efficiency | Testing defects / (Testing + Prod) × 100% | ≥ 85% |
| Automation Coverage | Automated / Total tests × 100% | ≥ 70% |
| Escaped Defects (P0/P1) | Count in production | 0 |

### GQM Framework
Define metrics top-down:
1. **Goal** — "Improve release quality"
2. **Question** — "How many defects escape to production?"
3. **Metric** — "Escaped defect count per release"

### Dashboard Charts
- Bar chart — tests by tier (passed/failed/skipped)
- Line chart — coverage trend over last 5 releases
- Doughnut chart — defects by severity
- Table — top 5 defect-prone areas

---

## When to Use

- After every release (build trend data)
- When quality appears to be declining
- For quarterly quality reviews
- When presenting quality state to stakeholders

## When NOT to Use

- After a single test run without historical data — trend requires ≥ 2 releases

---

## Related Skills

- **Requires:** [[QA-Report]] — report provides pass/fail counts
- **Requires:** [[QA-Defect]] — defect log provides density and DRE data
- **Context for:** All future releases — metrics feed next release's baseline
