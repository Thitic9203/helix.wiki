# Troubleshooting

## `/helix` command not found after install

**Cause:** Claude Code session started before the plugin was installed.

**Fix:** Start a new Claude Code session.

```bash
# Verify plugin is registered
claude plugins list | grep helix
```

---

## Plugin install fails with "cannot access repo"

**Cause:** GitHub access or network issue.

**Fix:** Try local install instead:

```bash
git clone https://github.com/Thitic9203/helix
claude plugins install ./helix
```

---

## `claude plugins validate` fails

**Cause:** Usually a YAML frontmatter issue in a skill file.

**Fix:** Check all `SKILL.md` description fields for unquoted special characters (`—`, `→`). Wrap the description value in double quotes:

```yaml
# ❌ Breaks YAML parser
description: Plan creation → 3-round review

# ✅ Safe
description: "Plan creation — 3-round review"
```

---

## Helix stops mid-phase with no output

**Possible causes:**

1. **Waiting for user input** — Helix asks before taking risky actions. Check if there's a question above the silence.
2. **Context window full** — Very long sessions can hit limits. Start a new session and invoke the next phase directly (e.g. `/helix test`).
3. **Repo access issue** — If operating on a GitHub repo, re-check that `gh auth status` shows the right account.

---

## Playwright installation fails during E2E test

**Cause:** `npm init playwright@latest` requires network access and ~250MB disk space.

**Fix:**

```bash
# Manual install
npm install -D @playwright/test
npx playwright install
```

If disk is the issue, `npx playwright install chromium` installs only the Chromium browser (~100MB).

---

## Tests fail after execution phase

**Expected** — that's what tests are for. Helix's 3-round bug-fix loop catches many issues before tests run, but tests may still find things.

Follow the failed test protocol:
1. Read the error message — don't guess
2. Find root cause (code bug vs. test bug)
3. Fix the underlying issue — never skip or mark as passing without fixing

---

## Deploy fails: "staging environment not configured"

Helix requires both staging and production environments to be separately configured with their own secrets.

See [[Full Workflow Guide#step-6-deploy]] and the `env-separation.md` knowledge file for the required secret naming convention:

```
DATABASE_URL_STAGING  /  DATABASE_URL_PROD
API_SECRET_STAGING    /  API_SECRET_PROD
```

---

## Security scan produces too many findings

**Normal for a first run.** Prioritise:

1. **Critical** — fix before anything else
2. **High** — fix in the current PR
3. **Medium** — discuss with user (fix now or open issue)
4. **Low/Info** — open issues, address in a future sprint

The `owasp-checklist.md` knowledge file includes a severity classification guide.

---

## "Out of scope" keeps being flagged

Helix flags findings that weren't in the agreed plan. To accept or expand scope, confirm in chat:

```
"Yes, fix that too"
```
or
```
"Open an issue, don't fix now"
```

Helix won't make the call for you.

---

## Something else?

[Open an issue](https://github.com/Thitic9203/helix/issues) with:
- The command you ran
- The error message or unexpected behavior
- Your Claude Code version (`claude --version`)
