# Plan Format Reference

**Purpose:** Define the structure and requirements for PLAN.md files.

---

## File Location

```
.paul/phases/{NN}-{phase-name}/{NN}-{plan}-PLAN.md
```

**Example:** `.paul/phases/02-authentication/02-01-PLAN.md`

---

## Frontmatter

```yaml
---
phase: 02-authentication
plan: 01
type: execute                    # execute | tdd | research
wave: 1                          # Execution wave (1, 2, 3...)
depends_on: []                   # Plan IDs this plan requires
files_modified: []               # Files this plan touches
autonomous: true                 # false if has checkpoints
---
```

### Field Specifications

| Field | Required | Values | Purpose |
|-------|----------|--------|---------|
| `phase` | Yes | string | Phase identifier |
| `plan` | Yes | number | Plan number within phase |
| `type` | Yes | execute/tdd/research | Plan type |
| `wave` | Yes | number | Execution wave |
| `depends_on` | Yes | array | Dependency plan IDs |
| `files_modified` | Yes | array | Files touched |
| `autonomous` | Yes | boolean | Has checkpoints? |

---

## Required Sections

### `<objective>`

```markdown
<objective>
## Goal
[What this plan accomplishes]

## Purpose
[Why this matters]

## Output
[What artifacts created/modified]
</objective>
```

### `<context>`

```markdown
<context>
## Project Context
@.paul/PROJECT.md
@.paul/ROADMAP.md
@.paul/STATE.md

## Source Files
@path/to/relevant/file.ts
</context>
```

### `<acceptance_criteria>`

```markdown
<acceptance_criteria>

## AC-1: [Name]
```gherkin
Given [precondition]
When [action]
Then [outcome]
```

## AC-2: [Name]
```gherkin
Given [precondition]
When [action]
Then [outcome]
```

</acceptance_criteria>
```

### `<tasks>`

```markdown
<tasks>

<task type="auto">
  <name>Task 1: [Action name]</name>
  <files>path/to/file.ts</files>
  <action>[Implementation details]</action>
  <verify>[Verification command]</verify>
  <done>AC-1 satisfied</done>
</task>

<task type="checkpoint:human-verify" gate="blocking">
  <what-built>[What was built]</what-built>
  <how-to-verify>
    1. [Step 1]
    2. [Step 2]
  </how-to-verify>
  <resume-signal>Type "approved" to continue</resume-signal>
</task>

</tasks>
```

### `<boundaries>`

```markdown
<boundaries>

## DO NOT CHANGE
- database/migrations/*
- src/lib/auth.ts

## SCOPE LIMITS
- No UI changes in this plan
- No database schema changes

</boundaries>
```

### `<verification>`

```markdown
<verification>
Before declaring plan complete:
- [ ] [Test command]
- [ ] [Build passes]
- [ ] [All AC met]
</verification>
```

### `<success_criteria>`

```markdown
<success_criteria>
- All tasks completed
- All verification checks pass
- All acceptance criteria met
</success_criteria>
```

### `<output>`

```markdown
<output>
After completion, create `.paul/phases/02-authentication/02-01-SUMMARY.md`
</output>
```

---

## Optional Sections

### `<skills>`

```markdown
<skills>
## Required Skills (from SPECIAL-FLOWS.md)

| Skill | Priority | When to Invoke | Loaded? |
|-------|----------|----------------|---------|
| /skill-name | required | Before [work type] | ○ |

**BLOCKING:** Required skills MUST be loaded before APPLY.
</skills>
```

---

## Task Structure

Every `auto` task MUST have:

| Element | Purpose |
|---------|---------|
| `<name>` | Action-oriented description |
| `<files>` | Files created/modified |
| `<action>` | Specific implementation |
| `<verify>` | Verification command/check |
| `<done>` | Acceptance criteria link |

**If any element is missing, the task is too vague.**

---

## Task Types

| Type | Use For |
|------|---------|
| `auto` | Fully autonomous execution |
| `checkpoint:decision` | Human decision required |
| `checkpoint:human-verify` | Human verification required |
| `checkpoint:human-action` | Human action required (rare) |

---

## Acceptance Criteria Format

Use Given/When/Then (BDD):

```gherkin
Given [precondition / system state]
When [user action / trigger]
Then [expected outcome / observable result]
```

**Requirements:**
- Independently testable
- Include error states
- Behavior-focused (not implementation)

---

## Anti-Patterns

**Vague tasks:**
```xml
<!-- BAD -->
<task type="auto">
  <name>Add authentication</name>
  <action>Implement auth system</action>
</task>

<!-- GOOD -->
<task type="auto">
  <name>Create login endpoint with JWT</name>
  <files>src/api/auth/login.ts</files>
  <action>
    Create POST /api/auth/login:
    - Accept { email, password }
    - Validate with bcrypt
    - Return JWT (15min expiry)
    - Return 401 on invalid
  </action>
  <verify>curl -X POST /api/auth/login returns JWT</verify>
  <done>AC-1 satisfied</done>
</task>
```

**Missing boundaries:**
```markdown
<!-- BAD: No protection -->
<tasks>...</tasks>

<!-- GOOD: Explicit boundaries -->
<boundaries>
## DO NOT CHANGE
- database/migrations/* (schema locked)
</boundaries>
```

**Reflexive dependencies:**
```yaml
# BAD: False dependency
depends_on: ["01-01"]  # Doesn't actually need 01-01's output

# GOOD: Genuine dependency
depends_on: ["01-01"]  # Imports User type from 01-01
```
