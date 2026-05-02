# `/helix test-perf-soak` — Soak Test (Memory & Connection Leak Detection)

> **Tier 3 — Non-Functional: Performance Efficiency** · ISO 25010 · Requires a running environment · Not part of `/helix full`

## Purpose

Some bugs only appear after an application has been running for 30+ minutes. Memory leaks grow slowly and don't trigger under short tests. Connection pools get exhausted gradually. Event listener accumulation is invisible until the heap is full. `/helix test-perf-soak` runs **sustained normal load over 30–60 minutes** while monitoring memory, connections, and latency trend — detecting gradual degradation that no other test type catches.

---

## What It Does

1. **Confirms prerequisites** — load + stress tests should have passed first
2. **Asks:** soak duration (default: 30 min), which metrics to monitor, staging environment confirmed
3. **Runs sustained load** at normal baseline VUs (not stress-level)
4. **Monitors every 5 minutes:**
   - Heap memory (Node.js) — looking for monotonic growth
   - DB connection count — looking for pool exhaustion
   - p95 latency drift — looking for gradual slowdown
   - File descriptors — looking for fd leaks
5. **Compares first vs last measurement** — stable = healthy, growing = leak
6. **If leak detected** — recommends heap snapshot for root cause analysis

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `soak-patterns.md` | Healthy vs. leak heap signatures, common leak sources (closures, EventEmitter, caches, globals), monitoring scripts for Node.js / PostgreSQL / Redis, clinic.js heapdump workflow | [Node.js Memory Management — V8 Garbage Collection](https://v8.dev/blog/trash-talk) · [clinic.js Documentation (nearForm)](https://clinicjs.org/documentation/) · [Brendan Gregg: Memory Performance Analysis](https://www.brendangregg.com/memoryperf.html) · [Node.js Design Patterns — Casciaro & Mammino](https://www.nodejsdesignpatterns.com/) |

---

## Key Concepts

### Why Low Load, Long Duration?
The goal is not to stress the system — it's to observe it in a state as close to production as possible. Under stress, GC runs more aggressively and masks leaks. Under normal load, leaks accumulate at their natural rate and become visible.

### Heap Growth Pattern Recognition
```
Healthy (GC returns memory):
  heap: 120MB → 125MB → 121MB → 124MB → 120MB
  GC runs and brings heap back ✅

Leak (monotonic growth):
  heap: 120MB → 135MB → 148MB → 163MB → 180MB
  GC cannot reclaim all objects ❌
```
The key signal is the **trend** over 30 minutes, not any single point-in-time reading.

### Common Node.js Leak Sources

| Pattern | Description |
|---------|-------------|
| Closures holding references | Inner functions keep outer scope objects alive |
| EventEmitter listeners not removed | `.on()` without `.off()` accumulates indefinitely |
| Unbounded caches | `Map` or object that grows without eviction policy |
| Global state accumulation | `global.foo` that gets new entries but never cleaned |
| Request context not released | Middleware that stores per-request data but doesn't clean up on error |

### V8 Garbage Collector Behavior
Node.js uses V8's Orinoco GC (generational, incremental, concurrent). Memory is divided into:
- **Young generation** — short-lived objects, collected frequently
- **Old generation** — long-lived objects, collected infrequently

Leaks end up in old generation. A soak test watches old generation grow. Source: [V8 Trash Talk blog post](https://v8.dev/blog/trash-talk).

### Monitoring Scripts

**Node.js heap every 30 seconds:**
```bash
watch -n 30 'node -e "const u = process.memoryUsage(); console.log(new Date().toISOString(), \"heap:\", Math.round(u.heapUsed/1024/1024)+\"MB\")"'
```

**PostgreSQL connection count every 5 minutes:**
```sql
SELECT count(*), state FROM pg_stat_activity
WHERE datname = current_database() GROUP BY state;
```

---

## k6 Soak Template

```javascript
export const options = {
  vus: 50,            // use baseline load, not stress load
  duration: '30m',    // minimum; 60m ideal
  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed: ['rate<0.01'],
  },
};
```

---

## HTML Report

```bash
# Export time-series metrics to normalized format (one suite per 5-min interval)
node scripts/helix-report.mjs --input=test-results/results.json --title="Soak Test (30 min)"
open playwright-report/index.html
```

---

## When to Use

- When load and stress tests pass but OOM errors appear in production
- When response time gradually increases after an app has run for hours
- When DB connection count climbs in Grafana/monitoring over time
- For services using connection pools (DB, Redis, external APIs)

## When NOT to Use

- As the first performance test — run load test first to establish baseline
- For short-lived scripts or batch jobs (leaks don't matter if the process restarts)

---

## If a Leak is Found

1. **Take heap snapshot** at the start and end of a soak run
2. Compare in Chrome DevTools Memory tab: retained objects that grew
3. Use `/helix test-perf-profile` for full flamegraph + heap analysis

---

## Related Skills

- **Before:** [[Test-Perf-Load]] — need baseline first
- **After detecting leak:** [[Test-Perf-Profile]] — heap snapshot and flamegraph
- **After detecting DB connection leak:** [[Test-Perf-DB]]
- **Overview:** [[Test-Perf-Overview]]
