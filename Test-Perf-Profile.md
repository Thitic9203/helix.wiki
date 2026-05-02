# `/helix test-perf-profile` — CPU Flamegraph & Heap Snapshot

> **Tier 3 — Non-Functional: Performance Efficiency** · ISO 25010 · Requires a running environment · Not part of `/helix full`

## Purpose

Profiling is **root cause analysis**, not discovery. You use it after a load or soak test has confirmed that a performance problem exists — to pinpoint the exact function consuming CPU or the exact object accumulating in memory. `/helix test-perf-profile` guides the process of generating CPU flamegraphs and heap snapshots for Node.js, Python, and Go applications using free, best-in-class tools.

---

## What It Does

1. **Confirms the problem exists first** — asks for load/soak test evidence
2. **Asks:** CPU spike, memory leak, or both?
3. **Selects profiling tools** by runtime (Node.js, Python, Go)
4. **Guides setup** — starts app in profiling mode
5. **Runs a short load test** (30s) while profiling to produce a representative sample
6. **Generates flamegraph / heap snapshot**
7. **Interprets findings** — identifies the hot path or leak source
8. **Reports** with specific code locations and fix recommendations

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `profile-patterns.md` | Flamegraph reading guide (axes, colors, what "wide" means), clinic.js command reference, common Node.js bottleneck patterns (JSON serialization, GC pressure, sync I/O), heap snapshot comparison workflow | [Brendan Gregg: Flame Graphs](https://www.brendangregg.com/flamegraphs.html) · [clinic.js Documentation — nearForm](https://clinicjs.org/documentation/) · [V8 CPU Profiler](https://v8.dev/docs/profile) · [py-spy — Ben Frederickson](https://github.com/benfred/py-spy) · [Go pprof — pkg.go.dev](https://pkg.go.dev/net/http/pprof) |

---

## Key Concepts

### Flamegraph: How to Read It
Invented by Brendan Gregg at Netflix. A flamegraph represents CPU time as a visualization:

```
                [handleRequest]         ← narrow = fast ✅
    [parseJSON]          [validateSchema]  ← wide = slow ❌
  [JSON.parse]         [ajv.compile]
```

- **X-axis** = CPU time (width = time spent, not wall-clock order)
- **Y-axis** = call stack depth (bottom = caller, top = callee)
- **Wide rectangles in the upper half** = your bottleneck — that's where to focus

**Reading the signal:**
- A wide bar means that function (and everything it calls) consumed a significant fraction of CPU
- A wide bar at a shallow depth means the caller is the problem
- A wide bar high up the stack means a specific inner function is expensive

Source: [Brendan Gregg: Flame Graphs](https://www.brendangregg.com/flamegraphs.html)

### clinic.js — Node.js Profiling Suite
Developed by nearForm. Three tools, each answering a different question:

| Tool | Command | Answers |
|------|---------|---------|
| `clinic doctor` | `clinic doctor -- node app.js` | What type of problem is it? (CPU, memory, I/O, event loop) |
| `clinic flame` | `clinic flame -- node app.js` | Where exactly is CPU being spent? (flamegraph) |
| `clinic bubbleprof` | `clinic bubbleprof -- node app.js` | Where are async operations blocking? |

Start with `doctor` to classify the problem, then use `flame` or `bubbleprof` based on the diagnosis.

### Heap Snapshot Comparison
Two snapshots — one at app start, one after 30 minutes under load — are compared in Chrome DevTools Memory panel. Objects that appear in snapshot 2 but not snapshot 1, and are retained (not collected by GC), are the leak candidates.

**Compare workflow:**
1. Start app: `node --inspect app.js`
2. Open `chrome://inspect` → Memory → Take Heap Snapshot (baseline)
3. Run load for 10–30 minutes
4. Take second Heap Snapshot
5. In DevTools: switch to "Comparison" view → filter by "Retained Size" descending

### V8 Built-in CPU Profiler
For cases where clinic.js isn't available:
```bash
node --prof app.js          # generates isolate-*.log
# run load test against running app
node --prof-process isolate-*.log > profile.txt
```

### Common Node.js Performance Anti-Patterns

| Pattern | Flamegraph Signal | Fix |
|---------|------------------|-----|
| Excessive JSON serialization | `JSON.stringify` / `JSON.parse` wide at top | Reduce serialization, cache parsed objects |
| Synchronous file I/O | `readFileSync` wide blocks event loop | Replace with `readFile` + async/await |
| Compiled regex on every request | `RegExp.exec` wide on hot path | Pre-compile regex outside request handler |
| Missing schema caching (e.g. ajv) | `ajv.compile` on every request | Cache compiled schema validators |

---

## Tools by Runtime

### Node.js
```bash
npm install -g clinic
clinic doctor -- node app.js   # diagnose
clinic flame -- node app.js    # CPU flamegraph
clinic heapdump -- node app.js # heap snapshot
```

### Python
```bash
pip install py-spy
py-spy record -o flamegraph.svg -- python app.py
py-spy top --pid $(pgrep -f app.py)  # live top view

pip install memray
memray run app.py && memray flamegraph memray-*.bin
```

### Go
```go
// Add to main.go
import _ "net/http/pprof"
go http.ListenAndServe(":6060", nil)
```
```bash
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
go tool pprof -http=:8080 profile.pb.gz  # interactive flamegraph
```

---

## HTML Report

```bash
# clinic.js / py-spy generate HTML directly:
clinic flame -- node app.js  # opens HTML automatically

# Or summarize findings in helix report format:
node scripts/helix-report.mjs --input=test-results/results.json --title="CPU & Memory Profile"
open playwright-report/index.html
```

---

## When to Use

- After load test confirms elevated p95 latency
- After soak test shows growing heap
- When CPU usage spikes under load and you need the exact function

## When NOT to Use

- **Do not profile speculatively** without confirmed evidence of a problem — profiling adds overhead and produces noisy results without a clear target
- Before running a load or soak test to confirm the problem exists

---

## Related Skills

- **Before:** [[Test-Perf-Load]] or [[Test-Perf-Soak]] — confirm problem first
- **If DB is the bottleneck instead:** [[Test-Perf-DB]]
- **Overview:** [[Test-Perf-Overview]]
