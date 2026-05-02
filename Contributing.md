# Contributing

## Before Opening a PR

Run the full validation suite — it takes under 5 seconds and catches the most common mistakes:

```bash
bash tests/run.sh
```

All 4 checks must pass before a PR is mergeable.

---

## What Gets Validated

### Check 1 — YAML Frontmatter (`01-frontmatter.sh`)

Every `SKILL.md` must have valid frontmatter:

```yaml
---
name: skill-name          # letters, numbers, hyphens only
description: "..."        # max 1024 characters
---
```

**Catches:** Invalid characters in `name`, missing fields, descriptions over the agentskills.io limit.

### Check 2 — Knowledge File References (`02-dead-refs.sh`)

Every knowledge file declared in a SKILL.md header must exist on disk:

```markdown
> 📚 **Knowledge References** (loaded automatically):
> `load-patterns.md` — threshold guidelines ...
```

If `load-patterns.md` doesn't exist in the same directory → check fails.

**Catches:** Creating a skill and forgetting to create the knowledge file it references.

### Check 3 — Skill Cross-References (`03-cross-refs.sh`)

Every `` `helix:skill-name` `` reference in any SKILL.md must point to a real skill directory:

```markdown
→ invoke `helix:analyze` เพื่อทำ requirement breakdown
```

`skills/analyze/` must exist.

**Catches:** Typos in skill names, referencing a skill that was renamed or not yet created.

### Check 4 — Skill Map Consistency (`04-skill-map.sh`)

The three sources of truth must agree:

```
skills/ directory  ↔  commands/helix.md argument mapping
```

Every skill directory must have a corresponding entry in `commands/helix.md`, and every mapping must have a real directory.

**Catches:** Adding a new skill and forgetting to add it to the command router.

---

## Adding a New Skill

1. Create `skills/<name>/SKILL.md` with valid frontmatter
2. Create any knowledge reference files declared in the SKILL.md header
3. Add the skill to `commands/helix.md` argument mapping
4. Update `README.md` — add to the relevant sub-skill list
5. Run `bash tests/run.sh` — all 4 checks must pass
6. Open PR

---

## Running Individual Checks

```bash
bash tests/run.sh       # all checks
bash tests/run.sh 1     # frontmatter only
bash tests/run.sh 2     # knowledge file refs only
bash tests/run.sh 3     # cross-references only
bash tests/run.sh 4     # skill map consistency only
```

---

## Skill File Conventions

| Requirement | Detail |
|------------|--------|
| `name` field | Only `[a-zA-Z0-9-]` — no spaces, underscores, special chars |
| `description` field | Under 1024 characters (agentskills.io spec) |
| Knowledge ref header | `` > `filename.md` — description `` format |
| Self-Evaluation Loop | Every SKILL.md must include this section |
| Cross-skill invokes | Use `` `helix:skill-name` `` format |
