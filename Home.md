# ◈ Helix Wiki

**Full-cycle project orchestrator — works with any AI**

Helix is a skill pack that guides any AI through every stage of software development: requirements analysis, planning, implementation, testing, deployment, and code review.

Skills follow the [agentskills.io](https://agentskills.io/specification) open format — they work with Claude Code, Copilot CLI, Gemini CLI, Cursor, or any AI that can read Markdown.

---

## Quick Start

### Claude Code
```bash
claude plugins install helix@https://github.com/Thitic9203/helix
```

### Other platforms
```bash
git clone https://github.com/Thitic9203/helix /tmp/helix-install
# then follow the guide for your AI → [[Using with Other AI Tools]]
```

---

## Wiki Pages

| Page | What's inside |
|------|--------------|
| [[Installation]] | Install, update, uninstall — all platforms |
| [[Using with Other AI Tools]] | Claude Code, Copilot CLI, Gemini, Cursor, Windsurf, any AI |
| [[Commands Reference]] | Every command with usage examples |
| [[Full Workflow Guide]] | End-to-end walkthrough of all phases |
| [[Skills Overview]] | What each skill does + available sub-commands |
| [[Test Sub-Skills]] | Unit, integration, E2E, performance, security |
| [[Knowledge Files]] | Built-in reference files per skill |
| [[Core Rules]] | Principles that govern every Helix action |
| [[Troubleshooting]] | Common issues and fixes |
| [[Contributing]] | QA validation scripts + how to add new skills |

---

## Architecture

```
analyze → plan → execute → bug-fix ×3 → test → deploy → review
```

Each phase is a standalone skill. Run the full pipeline or jump directly into any phase.

---

## Platform Compatibility at a Glance

| Component | Universal | Claude Code only |
|-----------|:---------:|:----------------:|
| Skills (process + knowledge) | ✅ | — |
| Plugin entry point / slash commands | — | ✅ |

---

> **Plugin version:** 1.0.0 · [Repository](https://github.com/Thitic9203/helix) · [Report an issue](https://github.com/Thitic9203/helix/issues)
