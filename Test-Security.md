# `/helix test-security` — Security Audit (OWASP + Static Analysis)

> **Tier 2 — Non-Functional: Security** · ISO 25010 · Run after all Tier 1 functional tests pass

## Purpose

Security bugs are expensive to find in production and potentially catastrophic to users. `/helix test-security` runs a systematic security audit using static analysis, dependency scanning, and secret detection — covering the OWASP Top 10 without requiring any paid APM or SAST subscription. All tools are free and open source.

---

## What It Does

1. **Detects stack** — Node.js, Python, Go, or general filesystem
2. **Runs static analysis** (code vulnerability patterns)
3. **Scans dependencies** for known CVEs
4. **Scans git history** for hardcoded secrets
5. **Checks container images** and filesystem CVEs
6. **Categorizes findings by severity** with fix protocol
7. **Creates `tests/security/SECURITY_SCAN.md`** — persistent finding log

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `owasp-checklist.md` | OWASP Top 10 checklists per vulnerability category, grep patterns for common secret types, severity decision guide, fix templates per finding type | [OWASP Top 10 — 2021](https://owasp.org/www-project-top-ten/) · [OWASP Testing Guide v4.2](https://owasp.org/www-project-web-security-testing-guide/) · [CWE/SANS Top 25 Most Dangerous Software Weaknesses](https://cwe.mitre.org/top25/archive/2023/2023_top25_list.html) · [NIST National Vulnerability Database](https://nvd.nist.gov/) |

---

## Key Concepts

### OWASP Top 10 (2021)
The Open Web Application Security Project's authoritative list of the 10 most critical web application security risks, updated every 3–4 years based on industry data:

| # | Category | What Gets Checked |
|---|----------|--------------------|
| A01 | Broken Access Control | Missing auth checks, IDOR, privilege escalation paths |
| A02 | Cryptographic Failures | Weak ciphers, plaintext secrets, insecure TLS |
| A03 | Injection | SQL, command, template, LDAP injection patterns |
| A04 | Insecure Design | Missing threat modeling, insecure design patterns |
| A05 | Security Misconfiguration | Debug mode in prod, default credentials, open CORS |
| A06 | Vulnerable Components | Known CVEs in dependencies |
| A07 | Auth & Session Failures | Weak passwords, session fixation, JWT issues |
| A08 | Software & Data Integrity | Unsigned packages, insecure deserialization |
| A09 | Logging & Monitoring Failures | Missing audit logs, no alerting |
| A10 | Server-Side Request Forgery | SSRF patterns, unvalidated URL fetching |

Source: [owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/)

### Fix Protocol by Severity

| Severity | Action | Blocks Merge? |
|----------|--------|:-------------:|
| Critical | Fix immediately, notify security team | ✅ Yes |
| High | Fix in this PR before merging | ✅ Yes |
| Medium | Fix now OR open tracked issue (ask user) | ⚠️ Sometimes |
| Low | Open issue for next sprint | ❌ No |

### Tools Used (All Free)

| Tool | What It Scans | Install |
|------|--------------|---------|
| [semgrep](https://semgrep.dev/) `--config=auto` | Code patterns — injection, insecure functions, hardcoded values | `pip install semgrep` |
| `npm audit` / `pip audit` | Known CVEs in direct + transitive dependencies | Built-in |
| [trufflehog](https://github.com/trufflesecurity/trufflehog) `filesystem .` | Hardcoded secrets in code AND git history | `brew install trufflehog` |
| [trivy](https://trivy.dev/) `fs .` | Filesystem CVEs, misconfigurations, container images | `brew install trivy` |
| [bandit](https://bandit.readthedocs.io/) | Python-specific security issues (`eval`, `subprocess`, pickle) | `pip install bandit` |

### semgrep: Pattern-Based Static Analysis
semgrep uses the code's abstract syntax tree rather than regex, so it finds real injection vulnerabilities rather than just string matches:
```bash
semgrep --config=auto --output=results.json .
```
The `auto` config pulls the latest community rules for your detected language. Covers SQL injection, XSS, path traversal, SSRF, and more.

### Secret Detection (TruffleHog)
TruffleHog scans not just the current code but the full **git history** — finding secrets that were committed and "removed" but still exist in old commits:
```bash
trufflehog filesystem . --json --no-update
```

---

## Output

Creates `tests/security/SECURITY_SCAN.md`:
```markdown
# Security Scan — [timestamp]

## Critical (0)

## High (1)
- **[file:line]** SQL injection risk — query built with string concatenation
  Tool: semgrep | Rule: python.django.security.audit.raw-query
  Fix: Use parameterized queries / ORM

## Medium (2)
...

## Dependency CVEs (3)
| Package | Version | CVE | Severity | Fix |
|---------|---------|-----|----------|-----|
| lodash | 4.17.15 | CVE-2021-23337 | High | Upgrade to 4.17.21 |
```

---

## Run Commands

```bash
# Full scan
semgrep --config=auto .
npm audit --audit-level=moderate
trufflehog filesystem . --no-update
trivy fs .

# Python projects
bandit -r . -f json
pip audit
```

---

## HTML Report

```bash
node scripts/helix-report.mjs --input=test-results/results.json --title="Security Audit"
open playwright-report/index.html
```

---

## When to Use

- Before every PR that touches auth, data access, or external inputs
- After adding new dependencies
- As part of release checklist before production deployment
- Periodically (monthly) for long-running projects

## When NOT to Use

- As a replacement for a professional penetration test — this covers automated detection, not manual exploitation
- For infrastructure security (IAM, network policies) — those require different tooling

---

## Related Skills

- **If security issues are architectural:** [[Skill-Review]] — code review with security dimension
- **Before deploy:** [[Skill-Deploy]] — security scan is part of the pre-deploy checklist
