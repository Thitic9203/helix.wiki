# Helix Wiki

> **Canonical docs:** [README on GitHub](https://github.com/Thitic9203/helix/blob/main/README.md) on `main`. Mirrors [docs/wiki/Home.md](https://github.com/Thitic9203/helix/blob/main/docs/wiki/Home.md).

**Version:** 1.5.29 · [VERSION](https://github.com/Thitic9203/helix/blob/main/VERSION) · **Releases:** [releases](https://github.com/Thitic9203/helix/releases)

---

## What is Helix?

Portable **QA skill pack** for AI coding agents ([Agent Skills](https://agentskills.io) / `SKILL.md`):

- **TC FE prep** — AC/EC coverage, optional Test Type, CSV/Excel/Test.md, four-axis final review
- **TC API prep** — spec + Swagger coverage, row ordering, post-publish verification
- **Testing ticket** — Playwright on one Jira ticket
- **Retest bug** — verify fix, post evidence, transition
- **Create bug** — file issues on Jira or GitHub

Full agent list: [[Supported-AI-Agents]]

---

## Skill layout (discovery stubs)

| Layer | Path |
|-------|------|
| **Discovery stub** | `skills/{name}/SKILL.md` → symlinked to `~/.cursor/skills/`, etc. |
| **Full procedure** | `skills/deprecated/{name}/WORKFLOW.md` |
| **Claude Code** | `commands/*.md` → `/helix`, `/tc-fe-prep`, … |

After install, `helix-doctor.sh` expects **6 skills** linked: `helix` + five `*-workflow` stubs.

---

## Install

See [[Installation]]. Quick start:

```bash
curl -sL https://raw.githubusercontent.com/Thitic9203/helix/main/scripts/install.sh | bash
bash ~/.helix/tc-fe-prep/scripts/helix-doctor.sh
```

---

## Usage

| Goal | Claude Code | Other agents |
|------|-------------|--------------|
| FE test cases | `/tc-fe-prep` | `tc-fe-prep-workflow` |
| API test cases | `/tc-api-prep` | `tc-api-prep-workflow` |
| Retest bug | `/retest-bug` | `retest-bug-workflow` |
| Test ticket | `/testing-ticket` | `testing-ticket-workflow` |
| Create bug | `/create-bug` | `create-bug-workflow` |
| Menu | `/helix` | skill **helix** |

Details: [[Commands-Reference]] · [menu-text.md](https://github.com/Thitic9203/helix/blob/main/references/menu-text.md)

---

## Update

Auto-update on new Claude Code / Cursor session (default). Manual: `HELIX_FORCE_UPDATE=1 bash ~/.helix/tc-fe-prep/scripts/helix-auto-update.sh`

Full detail: [README — Update](https://github.com/Thitic9203/helix/blob/main/README.md#update-when-a-new-version-ships)

---

## Workflow docs

| Workflow | Stub | Procedure |
|----------|------|-----------|
| Router | [helix](https://github.com/Thitic9203/helix/blob/main/skills/helix/SKILL.md) | — |
| TC FE | [SKILL.md](https://github.com/Thitic9203/helix/blob/main/skills/tc-fe-prep-workflow/SKILL.md) | [WORKFLOW.md](https://github.com/Thitic9203/helix/blob/main/skills/deprecated/tc-fe-prep-workflow/WORKFLOW.md) |
| TC API | [SKILL.md](https://github.com/Thitic9203/helix/blob/main/skills/tc-api-prep-workflow/SKILL.md) | [WORKFLOW.md](https://github.com/Thitic9203/helix/blob/main/skills/deprecated/tc-api-prep-workflow/WORKFLOW.md) |
| Retest | [SKILL.md](https://github.com/Thitic9203/helix/blob/main/skills/retest-bug-workflow/SKILL.md) | [WORKFLOW.md](https://github.com/Thitic9203/helix/blob/main/skills/deprecated/retest-bug-workflow/WORKFLOW.md) |
| Testing ticket | [SKILL.md](https://github.com/Thitic9203/helix/blob/main/skills/testing-ticket-workflow/SKILL.md) | [WORKFLOW.md](https://github.com/Thitic9203/helix/blob/main/skills/deprecated/testing-ticket-workflow/WORKFLOW.md) |
| Create bug | [SKILL.md](https://github.com/Thitic9203/helix/blob/main/skills/create-bug-workflow/SKILL.md) | [WORKFLOW.md](https://github.com/Thitic9203/helix/blob/main/skills/deprecated/create-bug-workflow/WORKFLOW.md) |

All six registered in [plugin.json](https://github.com/Thitic9203/helix/blob/main/.claude-plugin/plugin.json).

---

## More

- [[Troubleshooting]]
- [[Contributing]]
- [AGENTS.md](https://github.com/Thitic9203/helix/blob/main/AGENTS.md)
