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

## Performance test tool not found (`k6: command not found`)

**Cause:** k6 is not installed.

**Fix:**
```bash
# macOS
brew install k6

# Linux
sudo gpg --no-default-keyring --keyring /usr/share/keyrings/k6-archive-keyring.gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb [signed-by=/usr/share/keyrings/k6-archive-keyring.gpg] https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update && sudo apt-get install k6
```

For Python projects, use locust instead:
```bash
pip install locust
```

---

## `semgrep: command not found` during security scan

**Fix:**
```bash
pip install semgrep
# or
brew install semgrep
```

If Python is not available:
```bash
docker run --rm -v "${PWD}:/src" semgrep/semgrep semgrep --config=auto /src
```

---

## `trufflehog` or `trivy` not found

```bash
# trufflehog
brew install trufflehog
# or: pip install trufflehogsecret

# trivy
brew install aquasecurity/trivy/trivy
# or: docker run --rm aquasec/trivy fs .
```

---

## Visual regression tests fail in CI but pass locally

**Cause:** Screenshot rendering differs between your OS and the CI environment (font rendering, GPU, anti-aliasing).

**Fix:** Run visual tests in CI using Docker to match the rendering environment exactly:

```yaml
# .github/workflows/visual.yml
jobs:
  visual:
    runs-on: ubuntu-latest
    container:
      image: mcr.microsoft.com/playwright:v1.44.0-jammy
```

Then update baselines inside the same container:
```bash
docker run --rm -v $(pwd):/app -w /app mcr.microsoft.com/playwright:v1.44.0-jammy \
  npx playwright test tests/visual/ --update-snapshots
```

---

## `clinic.js` not found during profiling

```bash
npm install -g clinic
clinic --version   # verify
```

If global install fails due to permissions:
```bash
npx clinic doctor -- node app.js   # run without global install
```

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
