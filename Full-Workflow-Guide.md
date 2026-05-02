# Full Workflow Guide

This page walks through what happens when you run `/helix full` — or when you run each phase manually in sequence.

---

## The Pipeline

```
analyze → plan → execute → bug-fix ×3 → test → deploy → review
```

**Typical time per phase:**

| Phase | Simple feature | Medium feature | Complex feature |
|-------|:--------------:|:--------------:|:---------------:|
| Analyze | 2–5 min | 5–10 min | 10–20 min |
| Plan | 5–10 min | 10–20 min | 20–40 min |
| Execute | 10–30 min | 30–90 min | 1–3 hours |
| Test | 5–15 min | 15–45 min | 30–90 min |
| Deploy | 5–10 min | 10–20 min | 20–40 min |
| Review | 5–10 min | 10–20 min | 15–30 min |
| **Total** | ~30–80 min | ~80–3 hours | ~3–6 hours |

Times depend on codebase size, existing test coverage, and deployment complexity.

---

## Step 0: Intake

Helix asks two questions before anything starts:

```
1. Which repo? (GitHub link or local path)
2. What do you want to build? (brief description)
```

It won't proceed until both answers are provided.

---

## Step 1: Repo Access Check

```bash
gh repo view <owner/repo> --json name,defaultBranchRef,visibility
git checkout main && git pull origin main
```

If the repo is inaccessible, Helix stops and tells you what to fix.

---

## Step 2: Analyze

Breaks down the feature across 5 dimensions:

| Dimension | What gets examined |
|-----------|-------------------|
| Functional | Features, user stories, business rules |
| Non-functional | Performance, security, availability |
| Technical | Integrations, API contracts, schema changes |
| Constraints | Timeline, budget, compliance |
| Out of scope | Explicit boundary to prevent scope creep |

Produces a risk table with severity, probability, impact, mitigation, and cost for each identified risk.

> Uses built-in knowledge files: `requirement-patterns.md`, `risk-patterns.md`

---

## Step 3: Plan

Creates a 5-phase development plan:

1. Setup & Foundation
2. Core Development
3. Testing
4. Review & Bug Fix
5. Deployment

Runs 3 internal review rounds before presenting:
- **Round 1** — Completeness
- **Round 2** — Technical soundness
- **Round 3** — Risk & cost

Commits the plan as a Markdown file at the path you specify, then waits for your confirmation before continuing.

> Uses built-in knowledge files: `planning-patterns.md`, `review-checklist.md`

---

## Step 4: Execute

Creates a feature branch and implements all tasks in the plan.

Progress updates every 10 minutes:

```
📊 Progress Update — 14:32

| Phase | Task           | Status           | Notes |
|-------|---------------|------------------|-------|
| 2     | Auth service   | ✅ Done          | —     |
| 2     | API endpoints  | 🔄 In progress   | ~60%  |
| 2     | DB migrations  | ⏳ Pending       | —     |
```

### Mandatory Bug-Fix Loop (3 rounds)

After all tasks are complete, before moving to tests:

| Round | Checks |
|-------|--------|
| 1 — Logic | Correctness, edge cases, return values, null safety |
| 2 — Integration | Data flow, race conditions, DB transactions, existing feature compatibility |
| 3 — Quality/Security | Hardcoded secrets, input validation, injection surfaces, clean build |

Any bug found in a round is fixed before moving to the next round. Helix reports results after all 3 rounds complete.

> Uses built-in knowledge files: `impact-analysis.md`, `bug-fix-patterns.md`

---

## Step 5: Test

See [[Test-Sub-Skills]] for detail on each type. Tests follow the **ISO/IEC 25010** tier structure — Tier 1 must pass before Tier 2 is meaningful.

**Tier 1 — Functional** *(ISO 25010: Functional Suitability — run first)*
```
unit → integration → contract → e2e
```

**Tier 2 — Non-Functional Quality** *(ISO 25010: Security + Usability — run after Tier 1 passes)*
```
security → a11y → visual
```

**Tier 3 — Non-Functional Performance** *(separate pipeline, not part of `/helix full`)*
```
perf-load → perf-stress → perf-soak → perf-db → perf-frontend → perf-profile
```

Run the performance pipeline manually via `/helix test-perf` when:
- Pre-launch capacity validation is needed
- A performance regression is suspected
- Profiling a confirmed production issue

Each test type checks and creates/augments the repo's test structure. Failures are fixed before moving to the next type.

---

## Step 6: Deploy

```
staging deploy → smoke tests → staging verification → 
user approves → production deploy → post-deploy verification
```

Includes a mandatory environment separation audit comparing staging vs. production for: project ID, secrets, DB connections, feature flags.

> Uses built-in knowledge files: `env-separation.md`, `smoke-test-patterns.md`

---

## Step 7: Finalize

Updates the plan Markdown file:
- Ticks off completed tasks
- Adds test summary
- Updates Risk Register
- Adds deployment records

Final recheck:
```
✅ Build clean?         ✅ All tests pass?      ✅ Staging verified?
✅ Production verified? ✅ Docs updated?        ✅ No breaking changes?
```

---

## Running Phases Individually

Every phase can be run standalone. Helix picks up where you are:

```bash
/helix analyze          # just analysis, no plan
/helix plan             # just planning, assumes analysis is done
/helix execute          # just execution, needs plan file path
/helix test             # just testing
/helix deploy           # just deploy
/helix review           # just code review
```

---

## QA Release Pipeline (`/helix qa-full`)

For QA Engineers running a full release cycle, use the QA-focused pipeline instead of `/helix full`. It covers the entire QA lifecycle: strategy, planning, risk, test execution, exploratory testing, reporting, defect management, and metrics.

```
qa-strategy → qa-plan → qa-risk
→ Tier 1 tests (unit → integration → contract → e2e)
→ Tier 2 tests (security → a11y → visual)  ← only after Tier 1 passes
→ qa-explore → qa-data
→ qa-report → qa-defect → qa-metrics
→ (conditional) Tier 3 perf  ← if qa-risk flagged critical paths
```

Run any QA skill standalone or orchestrate all with `/helix qa-full`. See [[QA-Sub-Skills]] for the full index and [[QA-Full]] for the complete pipeline guide.
