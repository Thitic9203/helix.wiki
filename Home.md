# ◈ Helix Wiki

**Full-cycle project orchestrator for Claude Code**

Helix is a Claude Code plugin that guides you through every stage of software development — requirements analysis, planning, implementation, testing, deployment, and code review.

---

## Quick Start

```bash
claude plugins install helix@https://github.com/Thitic9203/helix
```

Then in any Claude Code session:

```
/helix
```

---

## Wiki Pages

| Page | What's inside |
|------|--------------|
| [[Installation]] | Install, update, and verify |
| [[Commands Reference]] | Every command with usage examples |
| [[Full Workflow Guide]] | End-to-end walkthrough of all phases |
| [[Skills Overview]] | What each skill does + available sub-commands |
| [[Test Sub-Skills]] | Unit, integration, E2E, performance, security |
| [[Knowledge Files]] | Built-in reference files per skill |
| [[Core Rules]] | Principles that govern every Helix action |
| [[Troubleshooting]] | Common issues and fixes |

---

## Architecture at a Glance

```
analyze → plan → execute → bug-fix ×3 → test → deploy → review
```

Each phase is a standalone skill. Run the full pipeline with `/helix full`, or jump directly into any phase.

---

> **Plugin version:** 1.0.0 · [Repository](https://github.com/Thitic9203/helix) · [Report an issue](https://github.com/Thitic9203/helix/issues)
