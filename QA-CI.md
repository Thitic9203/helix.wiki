# `/helix qa-ci` — CI Pipeline Setup

> **QA Technical** · GitHub Actions + CI/CD Best Practices · Sets up the full 5-stage test pipeline

## Purpose

Running all tests on every commit is slow and wasteful. Running no tests until merge is dangerous. This skill creates a 5-stage GitHub Actions pipeline that runs the right tests at the right time — unit tests in 30 seconds pre-commit, full quality gates before merge, performance tests weekly.

---

## What It Does

1. **Detects stack** — package manager, test framework, existing workflows
2. **Generates 5 workflow files** — pre-commit hook, PR, pre-merge, pre-deploy, weekly
3. **Configures caching** — npm/pip/Playwright browser cache
4. **Sets up database services** — postgres/mysql/redis via Docker in CI
5. **Configures artifact upload** — test reports, screenshots on failure
6. **Outputs `.github/workflows/*.yml` + `.husky/pre-commit`** — committed to repo

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `qa-ci-patterns.md` | 5-stage pipeline architecture, caching patterns, database services, Playwright CI setup, fail-fast vs continue-on-error | [GitHub Actions Docs](https://docs.github.com/en/actions) · [Martin Fowler — CI](https://martinfowler.com/articles/continuousIntegration.html) · [Google Testing Blog](https://testing.googleblog.com/) |

---

## Key Concepts

### 5-Stage Pipeline

| Stage | Trigger | Max Time | Tests |
|-------|---------|----------|-------|
| Pre-commit | `git commit` | 30s | unit only |
| PR | `pull_request` | 5 min | unit + integration + contract + security |
| Pre-merge | push to main | 15 min | + e2e + a11y |
| Pre-deploy | deploy trigger | 20 min | + visual |
| Weekly | cron Mon 02:00 | 120 min | Tier 3 performance |

### Caching
npm, pip, and Playwright browser binaries all benefit from caching — reduces CI time by 40–60% on warm runs.

### Secrets
All credentials through GitHub Secrets — never hardcode connection strings in workflow files.

### Fail-Fast vs Continue-on-Error
- PR pipelines → fail-fast (fast feedback)
- Report generation → continue-on-error (collect all results)

---

## When to Use

- When setting up a new project's CI pipeline
- When migrating from a basic `npm test` job to a proper multi-stage pipeline
- When performance tests aren't isolated from PR pipelines (and should be)

## When NOT to Use

- On non-GitHub repos — adapt patterns to GitLab CI / CircleCI manually

---

## Related Skills

- **Requires:** [[QA-Data]] — seed scripts must work in CI environment
- **Runs:** All test tiers — unit, integration, e2e, security, a11y, visual, perf
- **Supports:** [[QA-Report]] — CI produces test results consumed by report
