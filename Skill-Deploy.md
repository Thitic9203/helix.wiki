# `/helix deploy` — Staging-First Deployment

## Purpose

Deploying directly to production is the fastest way to cause an outage. `/helix deploy` enforces a **staging-first** discipline — every deployment must pass a smoke test on staging before the skill will offer to deploy to production. It also runs an environment separation audit to catch secret mismatches, config drift, and schema inconsistencies between environments.

---

## What It Does

1. **Pre-deploy checklist** — verifies tests pass, lint is clean, migrations are ready, rollback plan exists
2. **Deploy to staging first** — never production as the first target
3. **Runs smoke tests on staging** — verifies critical endpoints are alive
4. **Shows smoke test results** — waits for explicit user confirmation before production
5. **Deploy to production** — only after green staging and user sign-off
6. **Post-deploy verification** — smoke tests production environment
7. **Environment separation audit** — compares staging vs production across project IDs, secrets, deployed schema, workflow targets

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `env-separation.md` | Environment separation audit checklist, secret naming conventions (`_STAGING` / `_PROD` variants), common misconfiguration patterns | [The Twelve-Factor App — Config](https://12factor.net/config) · [AWS Well-Architected Framework: Operational Excellence](https://docs.aws.amazon.com/wellarchitected/latest/framework/oe.html) · [GitOps Principles — OpenGitOps](https://opengitops.dev/) |
| `smoke-test-patterns.md` | Smoke test scripts for common stacks, go/no-go decision criteria, rollback command templates | [DevOps Handbook — Kim, Humble, Debois, Willis](https://itrevolution.com/product/the-devops-handbook-second-edition/) · [DORA: Deployment Frequency and Recovery Time Metrics](https://dora.dev/guides/dora-metrics-four-keys/) |

---

## Key Concepts

### Staging-First as a Non-Negotiable Rule
The skill will never deploy to production without completing a staging deployment first — even if explicitly asked. This is derived from the **DORA (DevOps Research and Assessment)** finding that high-performing teams deploy to staging/pre-prod environments with every change, dramatically reducing Mean Time to Recovery (MTTR).

### Environment Separation Audit
Before any deploy, the skill checks:
```
Staging project ID  ≠  Production project ID?   ✅ / ❌
Staging secrets present and named correctly?     ✅ / ❌
Production secrets present and named correctly?  ✅ / ❌
Schema deployed to both envs?                    ✅ / ❌
Workflow targets correct env?                    ✅ / ❌
```
A single ❌ blocks the deployment until resolved.

### Smoke Tests (Not Full Test Suite)
Smoke tests check that the deployed app is *alive and functional at the surface* — not that every edge case works. Typically:
- GET `/health` → 200
- GET `/api/v1/ping` → 200
- Login flow completes without 500
- Critical read endpoint returns data

Full correctness is verified by unit/integration/E2E tests — that runs in CI, not here.

### Rollback Plan Requirement
The pre-deploy checklist requires a rollback plan before proceeding. The rollback plan is documented in the deploy output so it can be executed without thinking during an incident.

---

## Output

```
Pre-Deploy Checklist: ✅ All checks passed

Staging Deploy: ✅ Completed
Smoke Tests (staging): ✅ 5/5 passed

--- AWAITING PRODUCTION APPROVAL ---
Production Deploy: ✅ Completed
Smoke Tests (production): ✅ 5/5 passed

Environment Separation Audit:
✅ Project IDs separated
✅ Secrets properly named
✅ Schema in sync across envs
```

---

## When to Use

- When code has passed all tests and is ready to ship
- After `/helix review` gives a go/no-go decision

## When NOT to Use

- Do not skip staging even for "trivial" changes — the checklist exists precisely for those cases

---

## Related Skills

- **Before:** [[Skill-Review]] — code should be reviewed before deploying
- **Test coverage required:** [[Test-Unit]], [[Test-Integration]], [[Test-E2E]]
