# Using with Other AI Tools

Helix skills are written in plain Markdown and follow the [agentskills.io](https://agentskills.io/specification) open format. The skill content works with any AI. Only the activation mechanism differs by platform.

---

## What's Universal vs Platform-Specific

| Component | Works everywhere | Claude Code only |
|-----------|-----------------|-----------------|
| `skills/*/SKILL.md` | ✅ | — |
| Knowledge reference files | ✅ | — |
| `PRINCIPLES.md` | ✅ | — |
| `.claude-plugin/plugin.json` | — | ✅ |
| `commands/helix.md` (slash command entry point) | — | ✅ |

The skills are process guides — they tell the AI *what to do*. Any AI that can read text can follow them.

---

## Install by Platform

### Claude Code
```bash
claude plugin marketplace add Thitic9203/helix
claude plugin install helix
```

Verify:
```bash
claude plugins list | grep helix
```

---

### Copilot CLI / Codex (agentskills format)

Skills live in `~/.agents/skills/`. Each skill gets its own named subdirectory.

```bash
git clone https://github.com/Thitic9203/helix /tmp/helix-install
for d in /tmp/helix-install/skills/*/; do
  cp -r "$d" ~/.agents/skills/helix-$(basename "$d")/
done
```

Invoke in session:
```
@helix-analyze
@helix-plan
@helix-execute
@helix-test
```

---

### Gemini CLI

```bash
git clone https://github.com/Thitic9203/helix /tmp/helix-install
mkdir -p ~/.gemini/skills
for d in /tmp/helix-install/skills/*/; do
  cp -r "$d" ~/.gemini/skills/helix-$(basename "$d")/
done
```

Invoke in session:
```
/skill helix-analyze
/skill helix-plan
```

---

### Cursor

Copy skills as project rules into `.cursor/rules/`:

```bash
git clone https://github.com/Thitic9203/helix /tmp/helix-install
mkdir -p .cursor/rules

# Copy whichever skills you want
cp /tmp/helix-install/skills/analyze/SKILL.md .cursor/rules/helix-analyze.mdc
cp /tmp/helix-install/skills/plan/SKILL.md    .cursor/rules/helix-plan.mdc
cp /tmp/helix-install/skills/execute/SKILL.md .cursor/rules/helix-execute.mdc
cp /tmp/helix-install/skills/review/SKILL.md  .cursor/rules/helix-review.mdc
```

Then tell Cursor to apply the rule:
```
Apply the helix-analyze rule to analyze requirements for this feature.
```

---

### Windsurf

Same as Cursor — copy to `.windsurf/rules/`:

```bash
mkdir -p .windsurf/rules
cp /tmp/helix-install/skills/analyze/SKILL.md .windsurf/rules/helix-analyze.md
```

---

### Continue (VS Code / JetBrains)

Add skills as context files in `.continue/config.json`:

```json
{
  "contextProviders": [
    {
      "name": "file",
      "params": {
        "patterns": ["skills/**/*.md"]
      }
    }
  ]
}
```

Then reference in chat: `@helix-analyze`

---

### Any AI — Manual Context

The simplest approach: paste the skill content as context.

```bash
# Clone the repo
git clone https://github.com/Thitic9203/helix

# Then copy the SKILL.md content for whichever phase you need
# into your AI chat, system prompt, or project context.
```

Skills include all the knowledge reference files in the same directory — copy both `SKILL.md` and the `.md` files next to it for the full experience.

---

## Skill Name Conventions by Platform

| Phase | Claude Code | Copilot CLI | Gemini CLI | Generic |
|-------|------------|-------------|------------|---------|
| Full workflow | `/helix full` | `@helix-full` | `/skill helix-full` | "helix full" |
| Analyze | `/helix analyze` | `@helix-analyze` | `/skill helix-analyze` | "helix analyze" |
| Plan | `/helix plan` | `@helix-plan` | `/skill helix-plan` | "helix plan" |
| Execute | `/helix execute` | `@helix-execute` | `/skill helix-execute` | "helix execute" |
| Test | `/helix test` | `@helix-test` | `/skill helix-test` | "helix test" |
| Deploy | `/helix deploy` | `@helix-deploy` | `/skill helix-deploy` | "helix deploy" |
| Review | `/helix review` | `@helix-review` | `/skill helix-review` | "helix review" |

---

## Features by Platform

| Feature | Claude Code | Copilot CLI | Gemini CLI | Any AI |
|---------|:-----------:|:-----------:|:----------:|:------:|
| Core skill content | ✅ | ✅ | ✅ | ✅ |
| Knowledge reference files | ✅ | ✅ | ✅ | ✅ |
| Slash command menu (`/helix`) | ✅ | — | — | — |
| Parallel sub-agents option | ✅ | ✅* | ✅* | varies |
| MCP tool integrations | ✅ | — | — | — |

*Depends on platform's multi-agent support.

---

## Updating

### Claude Code
```bash
claude plugins update helix
```

### Other platforms
```bash
cd /tmp/helix-install && git pull origin main
# Re-run the copy commands for your platform
```
