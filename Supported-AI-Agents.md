# Supported AI agents

Helix is a **portable skill pack** ([Agent Skills](https://agentskills.io) / `SKILL.md`). It does not depend on one vendor’s API.

Full file on GitHub: [docs/supported-agents.md](https://github.com/Thitic9203/helix/blob/main/docs/supported-agents.md)

---

## Install

```bash
curl -sL https://raw.githubusercontent.com/Thitic9203/helix/main/scripts/install.sh | bash
```

Optional — link skills into the **current project**:

```bash
cd /path/to/your/project
HELIX_LINK_WORKSPACE=$PWD bash ~/.helix/tc-fe-prep/scripts/link-skills.sh
```

---

## Global skill directories

| Agent / IDE | Global path | Menu entry |
|-------------|-------------|------------|
| **Claude Code** | `~/.claude/skills/` + plugin **`helix@helix`** | `/helix`, `/tc-fe-prep`, … |
| **Cursor** | `~/.cursor/skills/` | `@helix` or ask to run `helix` skill |
| **OpenAI Codex** | `~/.codex/skills/` | Per Codex CLI |
| **GitHub Copilot** | `~/.copilot/skills/` | Agent picks skill from description |
| **Gemini CLI** | `~/.gemini/skills/` | `/skills list` · skill `helix` |
| **Windsurf** | `~/.codeium/windsurf/skills/` | `@helix` |
| **Cline** | `~/.cline/skills/` | Skill list in Cline UI |
| **OpenCode** | `~/.config/opencode/skills/` | Per OpenCode docs |
| **Pi** | `~/.pi/agent/skills/` | Per Pi docs |
| **Cross-agent** | `~/.agents/skills/` | Shared alias |

Only directories that exist on your machine are linked.

**Claude plugin:** use **`helix@helix`** only. Legacy **`helix@local`** is auto-disabled by the installer.

---

## Project / team directories

| Location | Typical agent |
|----------|----------------|
| `.github/skills/` | GitHub Copilot (teams) |
| `.agents/skills/` | Copilot, Gemini, Windsurf |
| `.windsurf/skills/` | Windsurf |
| `.cline/skills/` | Cline |
| `.gemini/skills/` | Gemini CLI |

---

## Slash commands vs skills

| Platform | Helix menu | Workflows |
|----------|------------|-----------|
| Claude Code | `/helix`, `/tc-fe-prep`, … | `commands/` + skills |
| Others | No native `/helix` | Skill **`helix`** or workflow by name |

Copy-paste prompts: [agent-entry.md](https://github.com/Thitic9203/helix/blob/main/references/agent-entry.md)

---

## Requirements

The agent should be able to read the workspace, use Jira/browser when you have access, and run Playwright for ticket testing. Web-only chat without `SKILL.md` discovery is not supported — use prompts from agent-entry instead.
