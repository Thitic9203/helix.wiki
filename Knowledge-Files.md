# Knowledge Files

Each Helix skill ships with one or more **knowledge reference files** — domain-specific patterns, checklists, and templates stored alongside `SKILL.md`.

These files load into Claude's context automatically when the skill is invoked, at no extra token cost beyond the normal session.

---

## What knowledge files contain

- Proven patterns with before/after code examples
- Checklists that would be tedious to memorise
- Templates ready to adapt (not fill-in-the-blank)
- Common failure modes and how to diagnose them

They encode domain knowledge that makes each skill smarter without requiring separate lookups.

---

## File Map

### `skills/analyze/`

| File | Contents |
|------|---------|
| `requirement-patterns.md` | 5 underspecification patterns, clarification questions by requirement type, red flags, acceptance criteria template |
| `risk-patterns.md` | Top 10 technical risks, severity matrix, cost traps, good vs. bad mitigations |

### `skills/plan/`

| File | Contents |
|------|---------|
| `planning-patterns.md` | Task sizing rules, dependency ordering, estimation heuristics, task description template |
| `review-checklist.md` | 45 review questions across 3 rounds (Completeness / Technical / Risk & Cost) |

### `skills/execute/`

| File | Contents |
|------|---------|
| `impact-analysis.md` | How to trace dependencies before making a change, change risk categories, safe-change patterns |
| `bug-fix-patterns.md` | 50-point bug-fix checklist (Logic / Integration / Security), code bug vs. test bug guide |

### `skills/test-unit/`

| File | Contents |
|------|---------|
| `testing-patterns.md` | AAA pattern, test naming conventions, coverage types, mock patterns, common mistakes |

### `skills/test-integration/`

| File | Contents |
|------|---------|
| `integration-patterns.md` | What to test at integration level, DB test patterns, API integration structure |

### `skills/test-e2e/`

| File | Contents |
|------|---------|
| `e2e-patterns.md` | Page Object Model, `data-testid` convention, critical flows, flaky test prevention, Playwright config template |

### `skills/test-perf/`

| File | Contents |
|------|---------|
| `perf-thresholds.md` | Threshold guidelines, k6 and locust script templates, bottleneck patterns, load test stage definitions |

### `skills/test-security/`

| File | Contents |
|------|---------|
| `owasp-checklist.md` | OWASP Top 10 item-by-item checklists, grep patterns for secrets, scan tool commands, severity classification, `SECURITY_SCAN.md` template |

### `skills/test-contract/`

| File | Contents |
|------|---------|
| `contract-patterns.md` | Pact concepts, matcher types (like/eachLike/regex), state handlers, CI integration, common failures |

### `skills/test-a11y/`

| File | Contents |
|------|---------|
| `a11y-patterns.md` | WCAG 2.1 levels, top 7 violations with fixes, sr-only pattern, ARIA quick reference, axe violation structure |

### `skills/test-visual/`

| File | Contents |
|------|---------|
| `visual-patterns.md` | Snapshot strategy, dynamic content handling, threshold config, update workflow, CI integration, false positive prevention |

### `skills/deploy/`

| File | Contents |
|------|---------|
| `env-separation.md` | Separation audit table, secret naming convention, GitHub Actions pattern, 5 common separation failures |
| `smoke-test-patterns.md` | Smoke test script template, per-stack examples (Next.js, Firebase, Docker), go/no-go decision table, rollback commands |

### `skills/review/`

| File | Contents |
|------|---------|
| `code-quality-patterns.md` | 5 quality dimensions, code smell catalog, TypeScript and Python specific patterns, review priority matrix |
| `review-output-format.md` | Standard review output structure, finding classification guide, category labels, self-evaluation checklist |

---

## Adding knowledge files

Place any `.md` file in a skill's directory alongside `SKILL.md`. Claude will pick it up automatically on the next invocation. No configuration required.
