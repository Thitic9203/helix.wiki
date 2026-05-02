# `/helix review` — Code Review & Security Audit

## Purpose

Code review is the last line of defense before merge. `/helix review` performs a structured multi-dimension review covering code quality, security vulnerabilities, performance regressions, breaking changes, and architecture — and produces a clear **go / no-go** decision with categorized findings that distinguish must-fix blockers from optional improvements.

---

## What It Does

1. **Asks what to review** — PR number, branch, or specific files
2. **Asks which dimensions to cover** (defaults to all):
   - Code quality & readability
   - Security vulnerabilities (OWASP)
   - Performance impact
   - Breaking changes
   - Test coverage
   - Architecture
3. **Reviews each dimension** with specific criteria
4. **Classifies every finding:**
   - `🚫 Must Fix` — blocks merge
   - `⚠️ Should Fix` — strong recommendation
   - `💡 Suggestion` — optional improvement
   - `✅ Good` — positive callouts
5. **Produces a metrics table** — changed lines, test coverage delta, complexity
6. **Issues a go / no-go decision** with explicit rationale

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `code-quality-patterns.md` | 5 quality dimensions, code smell catalog, complexity thresholds, naming conventions | [Clean Code — Robert C. Martin](https://www.oreilly.com/library/view/clean-code-a/9780136083238/) · [Google Engineering Practices: What to Look for in a Code Review](https://google.github.io/eng-practices/review/reviewer/looking-for.html) · [Accelerate: Building and Scaling High Performing Technology Organizations — Forsgren, Humble, Kim](https://itrevolution.com/product/accelerate/) |
| `review-output-format.md` | Standard output structure, finding classification system, metrics table format, go/no-go criteria | [Google Engineering Practices: Code Review Developer Guide](https://google.github.io/eng-practices/review/) · [Conventional Comments — Paul Slaughter](https://conventionalcomments.org/) |

---

## Key Concepts

### 5 Quality Dimensions
Derived from research on what makes code maintainable over time (Accelerate, DORA metrics):

| Dimension | What It Checks |
|-----------|---------------|
| Readability | Naming, function length, comments where needed |
| Correctness | Logic, edge case handling, null safety |
| Security | OWASP Top 10 patterns, secret exposure, auth |
| Performance | N+1 queries, unnecessary re-renders, blocking I/O |
| Testability | Can this be tested? Is it actually tested? |

### OWASP Top 10 Integration
Security review is not a separate pass — it's embedded in the main review. Every changed file is checked against the [OWASP Top 10](https://owasp.org/www-project-top-ten/) most critical web application security risks:
- A01: Broken Access Control
- A02: Cryptographic Failures
- A03: Injection (SQL, command, template)
- A04: Insecure Design
- A05: Security Misconfiguration
- ... through A10

### Finding Classification
Borrowed from Conventional Comments and Google's code review practices. Every comment has a type prefix so the author knows exactly what's blocking vs optional:
```
🚫 Must Fix: SQL query uses string concatenation — injection risk
⚠️ Should Fix: Function is 120 lines — split into smaller units
💡 Suggestion: Could use Array.flatMap here for clarity
✅ Good: Excellent error handling in the auth middleware
```

### Go / No-Go Decision
The final verdict is binary:
- **Go** — zero Must Fix items; Should Fix items noted but don't block
- **No-Go** — one or more Must Fix items; lists exactly what needs to change

---

## Output

```
Code Review — [PR/branch] — [date]

Dimensions reviewed: Quality · Security · Performance · Breaking Changes · Tests

Findings:
🚫 Must Fix (2):
  - [file:line] SQL injection risk in query builder
  - [file:line] Missing authentication check on /api/admin route

⚠️ Should Fix (1):
  - [file:line] Function processOrder() is 180 lines — consider splitting

✅ Good (3):
  - Comprehensive error handling in payment flow
  - Tests cover all happy paths
  - No breaking changes to public API

Metrics:
| Metric | Value |
|--------|-------|
| Lines changed | +340 / -120 |
| Test coverage delta | +4.2% |
| Cyclomatic complexity | avg 4.2 (threshold: 10) |

Decision: ❌ NO-GO — 2 must-fix items
```

---

## When to Use

- Before merging any PR
- Before deploying to production (catches what CI misses)
- For security-critical changes

## When NOT to Use

- For exploratory/prototype code not intended to merge
- For docs-only PRs

---

## Related Skills

- **Before deploy:** [[Skill-Deploy]] — review should precede production deployment
- **If security issues found:** [[Test-Security]] — deeper security scan
- **Full pipeline:** [[Skill-Full]]
