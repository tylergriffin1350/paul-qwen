# SPECIAL-FLOWS.md Template

Template for `.paul/SPECIAL-FLOWS.md` — specialized workflow and skill requirements.

**Purpose:** Define required skills per work type for enforcement at APPLY time.

---

## File Template

```markdown
# Special Flows: [Project Name]

**Created:** [YYYY-MM-DD]
**Last Updated:** [YYYY-MM-DD]

## Skills Registry

| Skill | Location | Work Type | Priority |
|-------|----------|-----------|----------|
| /skill-name | ~/.qwen/skills/skill-name/ | [type] | required / optional |
| /skill-name | ~/.qwen/skills/skill-name/ | [type] | required / optional |

## Work Type Requirements

### [Work Type 1]

**When:** [Description of when this work type applies]

**Required Skills:**
- /skill-1
- /skill-2

**Optional Skills:**
- /skill-3

### [Work Type 2]

**When:** [Description of when this work type applies]

**Required Skills:**
- /skill-4

---

## Skill Definitions

### /skill-1

**Description:** [What this skill does]
**Location:** `~/.qwen/skills/skill-name/SKILL.md`
**When to Invoke:** [Trigger conditions]

### /skill-2

**Description:** [What this skill does]
**Location:** `~/.qwen/skills/skill-name/SKILL.md`
**When to Invoke:** [Trigger conditions]

---

## Enforcement

Required skills BLOCK `/paul/apply` until confirmed loaded.

**Override:** User can type "override" to proceed without (not recommended).

---
*Configure via /paul/flows*
```

---

## When Created

During `/paul/flows` — skill configuration workflow.

## When Referenced

- During `/paul/plan` (populates skills section)
- During `/paul/apply` (blocking check)

## Qwen Skills Integration

Skills are stored in `~/.qwen/skills/<skill-name>/SKILL.md` and invoked via:
- `/skills <skill-name>` — explicit invocation
- Auto-load when description matches request
