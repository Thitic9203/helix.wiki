# ◈ Helix Wiki

**Full-cycle project orchestrator — works with any AI**

Helix is a skill pack that guides any AI through every stage of software development: requirements analysis, planning, implementation, testing, deployment, and code review.

Skills follow the [agentskills.io](https://agentskills.io/specification) open format — they work with Claude Code, Copilot CLI, Gemini CLI, Cursor, or any AI that can read Markdown.

---

## Quick Start

### Claude Code
```bash
claude plugin marketplace add Thitic9203/helix
claude plugin install helix
```

### Other platforms
```bash
git clone https://github.com/Thitic9203/helix /tmp/helix-install
# then follow the guide for your AI → [[Using with Other AI Tools]]
```

---

## Core Skills

| Skill | Command | Wiki Page |
|-------|---------|-----------|
| Requirements Analysis | `/helix analyze` | [[Skill-Analyze]] |
| Development Planning | `/helix plan` | [[Skill-Plan]] |
| Implementation | `/helix execute` | [[Skill-Execute]] |
| Deployment | `/helix deploy` | [[Skill-Deploy]] |
| Code Review | `/helix review` | [[Skill-Review]] |
| Full Pipeline | `/helix full` | Runs analyze → plan → execute → test → deploy → review |

---

## Test Skills

> Test types are classified per **ISO/IEC 25010 (SQuaRE)** and **ISTQB CTFL v4.0**:
> **Functional** = verifies *what* the system does · **Non-Functional** = verifies *how well* it does it.
> Always run all Functional tests before Non-Functional tests.

### Functional Testing — ISO 25010: Functional Suitability

| Skill | Command | Wiki Page |
|-------|---------|-----------|
| Unit Tests | `/helix test-unit` | [[Test-Unit]] |
| Integration Tests | `/helix test-integration` | [[Test-Integration]] |
| API Contract Tests (Pact) | `/helix test-contract` | [[Test-Contract]] |
| End-to-End Tests (Playwright) | `/helix test-e2e` | [[Test-E2E]] |

### Non-Functional Testing — ISO 25010: Security

| Skill | Command | Wiki Page |
|-------|---------|-----------|
| Security Audit (OWASP Top 10 + CVE) | `/helix test-security` | [[Test-Security]] |

### Non-Functional Testing — ISO 25010: Usability

| Skill | Command | Wiki Page |
|-------|---------|-----------|
| Accessibility (WCAG 2.1) | `/helix test-a11y` | [[Test-A11y]] |
| Visual Regression | `/helix test-visual` | [[Test-Visual]] |

### Non-Functional Testing — ISO 25010: Performance Efficiency

| Skill | Command | Wiki Page |
|-------|---------|-----------|
| Performance Overview | `/helix test-perf` | [[Test-Perf-Overview]] |
| Load Test | `/helix test-perf-load` | [[Test-Perf-Load]] |
| Stress Test | `/helix test-perf-stress` | [[Test-Perf-Stress]] |
| Soak Test (leak detection) | `/helix test-perf-soak` | [[Test-Perf-Soak]] |
| Frontend / Core Web Vitals | `/helix test-perf-frontend` | [[Test-Perf-Frontend]] |
| Database Performance | `/helix test-perf-db` | [[Test-Perf-DB]] |
| CPU / Memory Profiling | `/helix test-perf-profile` | [[Test-Perf-Profile]] |

---

## QA Skills

> For QA Engineers running full release cycles — process skills (strategy, planning, reporting) and technical skills (data management, CI pipeline) with a full pipeline orchestrator.

### QA Process

| Skill | Command | Wiki Page |
|-------|---------|-----------|
| QA Strategy (ISO 25010 + ISTQB) | `/helix qa-strategy` | [[QA-Strategy]] |
| Test Plan (IEEE 829) | `/helix qa-plan` | [[QA-Plan]] |
| Risk-Based Prioritization | `/helix qa-risk` | [[QA-Risk]] |
| Exploratory Testing Session | `/helix qa-explore` | [[QA-Explore]] |
| Test Report + Sign-off | `/helix qa-report` | [[QA-Report]] |
| Defect Report | `/helix qa-defect` | [[QA-Defect]] |
| Quality Metrics Dashboard | `/helix qa-metrics` | [[QA-Metrics]] |

### QA Technical

| Skill | Command | Wiki Page |
|-------|---------|-----------|
| Test Data Management | `/helix qa-data` | [[QA-Data]] |
| CI/CD Pipeline Setup | `/helix qa-ci` | [[QA-CI]] |

### QA Pipeline Orchestrator

| Skill | Command | Wiki Page |
|-------|---------|-----------|
| Full QA Pipeline | `/helix qa-full` | [[QA-Full]] |

See [[QA-Sub-Skills]] for the full QA skills index.

---

## Reference Pages

| Page | What's Inside |
|------|--------------|
| [[Installation]] | Install, update, uninstall — all platforms |
| [[Using with Other AI Tools]] | Claude Code, Copilot CLI, Gemini, Cursor, Windsurf |
| [[Commands Reference]] | Every command with usage examples |
| [[Full Workflow Guide]] | End-to-end walkthrough of all phases |
| [[Skills Overview]] | Complete skill map + feature table |
| [[Test-Sub-Skills]] | All test types index |
| [[QA-Sub-Skills]] | All QA skills index (process + technical + pipeline) |
| [[Knowledge Files]] | Built-in reference files per skill |
| [[Core Rules]] | Principles that govern every Helix action |
| [[Troubleshooting]] | Common issues and fixes |
| [[Contributing]] | QA validation scripts + how to add new skills |

---

## Architecture

### Main Pipeline (`/helix full`)

```
analyze → plan → execute → bug-fix ×3 → test → deploy → review
```

### Test Phase — Tier 1: Functional (ISO 25010: Functional Suitability)

```
unit → integration → contract → e2e
```

### Test Phase — Tier 2: Non-Functional Quality (run after Tier 1 passes)

```
security → a11y → visual
```

### Test Phase — Tier 3: Non-Functional Performance (run separately via `/helix test-perf`)

```
perf-load → perf-stress → perf-soak → perf-db → perf-frontend → perf-profile
```

Each phase is a standalone skill — run the full pipeline or jump directly into any phase. Per ISTQB CTFL v4.0, always run Tier 1 (Functional) before Tier 2 (Non-Functional Quality). The performance pipeline (Tier 3) requires a running environment and is not part of `/helix full`; run it when validating capacity, investigating a regression, or profiling a confirmed issue.

### QA Pipeline (`/helix qa-full`)

```
qa-strategy → qa-plan → qa-risk → Tier 1 tests → Tier 2 tests
→ qa-explore → qa-data → qa-report → qa-defect → qa-metrics
→ (optional) Tier 3 perf if critical paths flagged
```

Run standalone QA skills directly (`/helix qa-strategy`, `/helix qa-metrics`, etc.) or use `/helix qa-full` to orchestrate the complete release cycle. See [[QA-Sub-Skills]] for details.

---

## Platform Compatibility

| Component | Universal | Claude Code only |
|-----------|:---------:|:----------------:|
| Skills (process + knowledge) | ✅ | — |
| Plugin entry point / slash commands | — | ✅ |

---

> **Plugin version:** 1.0.0 · [Repository](https://github.com/Thitic9203/helix) · [Report an issue](https://github.com/Thitic9203/helix/issues)
