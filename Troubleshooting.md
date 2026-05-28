# Troubleshooting

## `/helix` not found (Claude Code)

**Cause:** Session started before install, or plugin cache not refreshed.

**Fix:**

1. Re-run install: `curl -sL https://raw.githubusercontent.com/Thitic9203/helix/main/scripts/install.sh | bash`
2. Start a **new** Claude Code session.
3. Confirm skills exist: `ls ~/.claude/skills/ | grep helix`

---

## Skill `helix` not listed (Cursor / Copilot / Gemini / etc.)

**Cause:** Global skills folder missing or not linked.

**Fix:**

```bash
bash ~/.helix/tc-fe-prep/scripts/link-skills.sh
```

Reload the IDE or agent session. See [[Supported-AI-Agents]] for expected paths.

---

## Copilot team repo does not see Helix

**Fix:** From repo root:

```bash
HELIX_LINK_WORKSPACE=$PWD ~/.helix/tc-fe-prep/scripts/link-skills.sh
```

Commit `.github/skills/` symlinks if your team shares the repo.

---

## Changes after `git pull` do not appear

**Cause:** Broken symlinks or editing a copy instead of `~/.helix/tc-fe-prep`.

**Fix:**

```bash
cd ~/.helix/tc-fe-prep && git pull
ls -la ~/.cursor/skills/helix  # should point into tc-fe-prep
```

Re-link if needed: `bash ~/.helix/tc-fe-prep/scripts/link-skills.sh`

---

## Install script fails (network / curl)

**Fix:** Manual clone:

```bash
git clone https://github.com/Thitic9203/helix.git ~/.helix/tc-fe-prep
cd ~/.helix/tc-fe-prep && ./scripts/setup.sh
```

---

## Workflow stops — missing Jira / browser / Playwright

Helix skills **stop and report** when a required tool is unavailable. Provide Jira access, log in via browser for UI steps, or run Playwright from the project that has tests installed.

Workspace guides (optional): `references/*-guide.md` in **your** application repo.

---

## More help

- [[Installation]]
- [README](https://github.com/Thitic9203/helix/blob/main/README.md)
- [Issues](https://github.com/Thitic9203/helix/issues)
