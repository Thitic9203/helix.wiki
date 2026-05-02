# `/helix test-perf-stress` — Stress Test

> **Tier 3 — Non-Functional: Performance Efficiency** · ISO 25010 · Requires a running environment · Not part of `/helix full`

## Purpose

Every system has a breaking point. The question is whether you find it in a controlled test or during a production incident. `/helix test-perf-stress` deliberately ramps load beyond capacity to answer two questions: **at what point does the system fail**, and **does it recover fully after the overload stops**? Recovery verification is as important as finding the breaking point.

---

## What It Does

1. **Requires load test baseline** — needs a known normal VU count to multiply
2. **Asks three questions:**
   - What is the baseline load from your load test?
   - How far to ramp? (default: 10× baseline)
   - Should it verify recovery after overload? (recommended: yes)
3. **Runs 6-stage ramp profile** (see below)
4. **Monitors for breaking signals** — error rate spike, p99 beyond 5s, OOM, crash
5. **Verifies recovery** — after load drops to 0, checks that baseline load returns to normal latency
6. **Documents capacity limits** — saves to `RISK_REGISTER.md`

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `stress-patterns.md` | Ramp strategies, breaking point signal detection, recovery time measurement, capacity documentation templates | [Brendan Gregg: Systems Performance — Stress Testing](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) · [Chaos Engineering — Basiri et al. (Netflix)](https://www.oreilly.com/library/view/chaos-engineering/9781492043850/) · [AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html) · [Site Reliability Engineering — Google SRE Book](https://sre.google/sre-book/table-of-contents/) |

---

## Key Concepts

### 6-Stage Ramp Profile
```
Stage 1: baseline (2 min)    — verify normal behavior before stressing
Stage 2: 2× baseline (2 min) — warm up
Stage 3: 5× baseline (2 min) — stress zone
Stage 4: 10× baseline (2 min)— find the break
Stage 5: 0 VUs (3 min)       — recovery window
Stage 6: baseline (2 min)    — verify full recovery
```

The recovery verification stage (6) is what distinguishes a stress test from a simple ramp test. A system that fails under load but doesn't recover cleanly has a more serious problem than one that simply saturates and bounces back.

### Breaking Point Signals
You've found the breaking point when **any** of these occur:

| Signal | Threshold |
|--------|-----------|
| Error rate | Exceeds 10% |
| p99 latency | Exceeds 5 seconds |
| OOM kill | Any crash or restart in logs |
| Connection refused | Service stops accepting new requests |

The breaking point is the VU count just *before* the first signal appeared.

### Chaos Engineering Influence
The stress test concept is related to Netflix's Chaos Engineering work — deliberately inducing failure in a controlled environment to understand system behavior under stress. The key principle: **you want to find the failure mode in your test environment, not in production at 2 AM**.

### Recovery Verification
After the load drops to 0, the test waits 3 minutes and then restores baseline load. A healthy system should:
- Return to normal p95/p99 within ~1 minute
- Show zero error rate at baseline
- Not require a restart

If recovery takes more than 5 minutes or requires manual intervention, that's a reliability problem to document.

---

## k6 Stress Template

```javascript
const BASELINE = 50; // from your load test

export const options = {
  stages: [
    { duration: '2m', target: BASELINE },
    { duration: '2m', target: BASELINE * 2 },
    { duration: '2m', target: BASELINE * 5 },
    { duration: '2m', target: BASELINE * 10 },
    { duration: '3m', target: 0 },           // recovery
    { duration: '2m', target: BASELINE },    // verify recovery
  ],
  thresholds: {
    http_req_failed: ['rate<0.10'],  // allow 10% errors during peak
  },
};
```

---

## HTML Report

```bash
k6 run --out json=test-results/stress-raw.json tests/performance/stress.js
node scripts/helix-report.mjs --input=test-results/results.json --title="Stress Test"
open playwright-report/index.html
```

---

## Capacity Documentation (RISK_REGISTER.md)

After the test, results are written to `RISK_REGISTER.md`:
```
Performance Capacity — [date]
Max safe load: [N] VUs / [M] req/s
Breaking point: [X] VUs
Recovery time: [Y] seconds
Scaling options if higher load needed: [list with cost estimates]
```

---

## When to Use

- After load test establishes baseline (required prerequisite)
- Before a major launch or marketing event with expected traffic spike
- When planning horizontal scaling — understand limits before adding capacity

## When NOT to Use

- **Never against production** without explicit user approval and advance notice
- Before a load test baseline exists

---

## Related Skills

- **Before:** [[Test-Perf-Load]] — must have baseline
- **After stress reveals DB timeout:** [[Test-Perf-DB]]
- **After stress reveals memory issue:** [[Test-Perf-Soak]]
- **After stress reveals CPU spike:** [[Test-Perf-Profile]]
- **Overview:** [[Test-Perf-Overview]]
