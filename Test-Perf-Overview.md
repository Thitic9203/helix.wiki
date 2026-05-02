# `/helix test-perf` — Performance Testing Overview

> **Tier 3 — Non-Functional: Performance Efficiency** · ISO 25010 · Requires a running environment · Not part of `/helix full`

## Purpose

Performance isn't a single test — it's a **diagnostic pipeline**. Different test types answer different questions, and running them in the right order lets you drill from "something is slow" down to the exact function causing it. `/helix test-perf` is the orchestrator that shows a menu and routes to the right sub-skill.

---

## Recommended Pipeline

Run in this order. Each step gives you the data needed to make the next step meaningful:

```
test-perf-load
      ↓
  (if errors) → test-perf-db
      ↓
  (if memory grows) → test-perf-soak
      ↓
  (to find limits) → test-perf-stress
      ↓
  (to find root cause) → test-perf-profile
      ↓
  (for web/SEO) → test-perf-frontend
```

---

## Quick Decision Guide

| Situation | Start With |
|-----------|-----------|
| API is slow, don't know why | `test-perf-load` → see where it breaks → `test-perf-db` |
| Memory grows in production over time | `test-perf-soak` → `test-perf-profile` |
| Want to know how many users we can handle | `test-perf-load` → `test-perf-stress` |
| Web page feels slow / Google ranking concern | `test-perf-frontend` |
| Just added a new DB index, want to verify | `test-perf-db` → `test-perf-load` |
| CPU spikes under load, need root cause | confirm with `test-perf-load` → then `test-perf-profile` |

---

## Sub-Skills

| Command | What It Answers | Wiki Page |
|---------|----------------|-----------|
| `/helix test-perf-load` | Is p95 latency within SLO at expected users? | [[Test-Perf-Load]] |
| `/helix test-perf-stress` | Where does the system break, and does it recover? | [[Test-Perf-Stress]] |
| `/helix test-perf-soak` | Does memory/connections leak over 30–60 min? | [[Test-Perf-Soak]] |
| `/helix test-perf-frontend` | Are Core Web Vitals within Google's "Good" thresholds? | [[Test-Perf-Frontend]] |
| `/helix test-perf-db` | Are there slow queries, missing indexes, or N+1 patterns? | [[Test-Perf-DB]] |
| `/helix test-perf-profile` | Which exact function is consuming CPU/memory? | [[Test-Perf-Profile]] |

---

## Tool Philosophy

All tools recommended by Helix performance skills are **free and open source**. Paid services (k6 Cloud, BlazeMeter, Datadog APM) are never recommended without a cost estimate and explicit user approval.

| Free Tool | Used By |
|-----------|---------|
| k6 | `test-perf-load`, `test-perf-stress`, `test-perf-soak` |
| autocannon | `test-perf-load` (Node.js) |
| locust | `test-perf-load`, `test-perf-stress` (Python) |
| Lighthouse CI | `test-perf-frontend` |
| clinic.js | `test-perf-profile` (Node.js) |
| py-spy | `test-perf-profile` (Python) |
| pprof | `test-perf-profile` (Go) |
| EXPLAIN ANALYZE | `test-perf-db` (PostgreSQL/MySQL) |

---

## Related Skills

- **After confirming a problem:** [[Test-Perf-Profile]] — find the root cause
- **If DB queries are slow:** [[Test-Perf-DB]]
- **Full test coverage:** [[Test-Unit]], [[Test-Integration]], [[Test-E2E]]
