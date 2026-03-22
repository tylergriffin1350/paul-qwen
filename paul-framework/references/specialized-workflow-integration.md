# Specialized Workflow Integration Reference

**Purpose:** Configure and enforce specialized skills in PAUL.

---

## What Are Specialized Flows?

Specialized flows define skill requirements for specific work types.

**Example:**
- Frontend work → `/frontend-design` skill required
- API work → `/api-design` skill required
- Database work → `/database-schema` skill required

---

## Configuration

### Create SPECIAL-FLOWS.md

Run `/paul/flows` to configure.

Result: `.paul/SPECIAL-FLOWS.md`

```markdown
# Special Flows: My Project

## Skills Registry

| Skill | Location | Work Type | Priority |
|-------|----------|-----------|----------|
| /frontend-design | ~/.qwen/skills/frontend-design/ | frontend | required |
| /api-design | ~/.qwen/skills/api-design/ | api | required |

## Work Type Requirements

### Frontend Development

**When:** Building UI components, pages, layouts

**Required Skills:**
- /frontend-design

### API Development

**When:** Building backend APIs, endpoints

**Required Skills:**
- /api-design
```

---

## Skill Enforcement

### At PLAN Time

`/paul/plan` reads SPECIAL-FLOWS.md:
1. Identify work type
2. Extract required skills
3. Populate `<skills>` section in PLAN.md

### At APPLY Time

`/paul/apply` enforces skills:
1. Check `<skills>` section in PLAN.md
2. Verify each required skill loaded
3. BLOCK if skills missing
4. Proceed if all loaded

---

## Skill Loading

### Qwen Skills Location

Skills stored in:
- Global: `~/.qwen/skills/{skill-name}/SKILL.md`
- Project: `.qwen/skills/{skill-name}/SKILL.md`

### Loading Skills

Explicit load:
```
/skills frontend-design
```

Auto-load (if description matches):
```
"Design a responsive dashboard layout"
→ Auto-loads /frontend-design skill
```

---

## Enforcement Flow

```
/paul/plan
    ↓
Read SPECIAL-FLOWS.md
    ↓
Identify: Frontend work
    ↓
Add to PLAN.md:
<skills>
| /frontend-design | required |
</skills>
    ↓
/paul/apply
    ↓
Check: Is /frontend-design loaded?
    ↓
If NO: BLOCK with message
If YES: Proceed
```

---

## Override Mechanism

If skills not loaded but user wants to proceed:

```
════════════════════════════════════════
⛔ BLOCKED: Required skills not loaded
════════════════════════════════════════

This plan requires:
- /frontend-design

Load skill: /skills frontend-design
Or type "override" to proceed without (not recommended).
════════════════════════════════════════
```

User types "override":
- Proceed with warning
- Log deviation to STATE.md

---

## Creating Skills

### SKILL.md Format

```markdown
---
name: frontend-design
description: Expert frontend development with modern UI/UX patterns
---

# Frontend Design Skill

## Instructions

When invoked, apply modern design principles:
1. Responsive layout (mobile-first)
2. Accessible components (WCAG 2.1 AA)
3. Consistent design tokens
4. Performance-optimized rendering

## Examples

{Example implementations}
```

---

## Anti-Patterns

**Skills without enforcement:**
```
<!-- BAD: SPECIAL-FLOWS.md exists but not checked -->
<paul/apply proceeds without skill>

<!-- GOOD: Skills enforced -->
<paul/apply blocks until skill loaded>
```

**Vague skill definitions:**
```
<!-- BAD -->
name: coding
description: Write code

<!-- GOOD -->
name: api-design
description: RESTful API design with OpenAPI spec, validation, and error handling
```

**Too many required skills:**
```
<!-- BAD: Every task requires 5 skills -->
Required: /skill-1, /skill-2, /skill-3, /skill-4, /skill-5

<!-- GOOD: Targeted requirements -->
Required: /api-design (for API work only)
```
