# `/helix test-perf-load` — Load Test

> **Tier 3 — Non-Functional: Performance Efficiency** · ISO 25010 · Requires a running environment · Not part of `/helix full`

## Purpose

Before deploying a new feature or release, you need to know: **does it hold up under realistic traffic?** Load tests establish whether your p95 and p99 response times stay within SLO at the number of concurrent users you actually expect. This is your baseline validation — run it before any stress or soak test.

---

## What It Does

1. **Asks three questions before starting:**
   - Expected concurrent users (VUs) at peak?
   - What are your SLO targets? (default: p95 < 500ms, p99 < 1000ms, error rate < 1%)
   - Which endpoints / user flows to test?
2. **Selects the right free tool** for the stack
3. **Generates test script** with ramp-up → sustained load → ramp-down profile
4. **Runs the test** and streams results
5. **Analyzes bottlenecks** from the result data
6. **Reports with HTML output** and recommends next steps

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `load-patterns.md` | Threshold matrix by application type (API, web, mobile backend), k6/locust/autocannon script templates, bottleneck signal interpretation | [k6 Documentation: Test Types](https://k6.io/docs/test-types/load-testing/) · [Google SRE Book: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) · [Brendan Gregg: Systems Performance](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) · [The Art of Capacity Planning — John Allspaw](https://www.oreilly.com/library/view/the-art-of/9780596518578/) |

---

## Key Concepts

### Service Level Objectives (SLOs)
Derived from Google's SRE practices. A load test without a target threshold is just data — you need a defined SLO to determine pass/fail:
```
p95 < 500ms   → 95% of requests complete within 500ms
p99 < 1000ms  → 99% of requests complete within 1 second
error rate < 1%
```
Default thresholds in `load-patterns.md` vary by application type — an internal admin tool can tolerate slower p99 than a customer-facing checkout page.

### Three-Stage Load Profile
```
Stage 1: Ramp up   0 → target VUs over 2 min  (fill connection pools)
Stage 2: Sustained  target VUs for 5 min       (steady-state measurement)
Stage 3: Ramp down  target VUs → 0 over 1 min  (graceful teardown)
```
The ramp-up avoids false spikes from cold-start connection pool establishment.

### Interpreting Results

| Signal | Meaning |
|--------|---------|
| p95 within SLO, low error rate | ✅ Healthy — system handles expected load |
| p95 within SLO but climbing | ⚠️ Watch — system is near limit |
| p95 beyond SLO | ❌ Failing SLO — investigate DB or CPU |
| Error rate > 1% | ❌ Reliability issue — check logs |
| Throughput plateaus before reaching target VUs | ❌ Bottleneck detected — profile it |

### Tool Selection

| Tool | Best For | Install |
|------|---------|---------|
| [k6](https://k6.io/) | HTTP APIs, scripted scenarios, any stack | `brew install k6` |
| [autocannon](https://github.com/mcollina/autocannon) | Node.js services, simple HTTP benchmarks | `npm i -D autocannon` |
| [locust](https://locust.io/) | Python services, complex user flows | `pip install locust` |
| `ab` (ApacheBench) | Quick one-off checks, no install | Pre-installed macOS/Linux |

---

## k6 Template

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 },  // ramp up
    { duration: '5m', target: 100 },  // hold
    { duration: '1m', target: 0 },    // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500', 'p(99)<1000'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const res = http.get('http://localhost:3000/api/v1/products');
  check(res, { 'status 200': (r) => r.status === 200 });
  sleep(1);
}
```

---

## HTML Report

```bash
k6 run --out json=test-results/load-raw.json tests/performance/load.js
# Convert k6 JSON to normalized format, then:
node scripts/helix-report.mjs --input=test-results/results.json --title="Load Test"
open playwright-report/index.html
```

---

## When to Use

- Before any production release
- After significant code changes to request-handling paths
- As the first performance test (establishes the baseline for stress/soak)

## When NOT to Use

- Don't run against production without a load balancer and user-visible traffic — use staging
- Don't run before unit + integration tests pass

---

## Related Skills

- **After load test reveals DB is slow:** [[Test-Perf-DB]]
- **After load test to find breaking point:** [[Test-Perf-Stress]]
- **After load test to find memory leak:** [[Test-Perf-Soak]]
- **Overview:** [[Test-Perf-Overview]]
