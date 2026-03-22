# Templates Rules

**Purpose:** Guidelines for PAUL template files.

---

## Template Categories

### Core Templates
- `PROJECT.md` - Business context
- `STATE.md` - Living memory
- `ROADMAP.md` - Phase structure
- `PLAN.md` - Executable plans
- `SUMMARY.md` - Completion docs

### Session Templates
- `HANDOFF.md` - Session handoff
- `DEBUG.md` - Debug log

### Planning Templates
- `CONTEXT.md` - Phase vision
- `DISCOVERY.md` - Codebase exploration
- `RESEARCH.md` - Research findings

### Quality Templates
- `UAT-ISSUES.md` - Acceptance testing issues
- `ISSUES.md` - Deferred issues

### Milestone Templates
- `MILESTONES.md` - Milestone archive
- `milestone-context.md` - Milestone vision
- `milestone-archive.md` - Completed milestone

### Configuration Templates
- `config.md` - Project config
- `SPECIAL-FLOWS.md` - Skills config
- `paul-json.md` - Satellite manifest

---

## Template Structure

### Header

```markdown
# {Name} Template

Template for `{path}` - {purpose}.

**Purpose:** [One sentence]

---
```

### File Template Section

```markdown
## File Template

```markdown
{Template content with placeholders}
```
```

### Section Specifications

```markdown
## Section Specifications

### Section Name
**Purpose:** [Why this section exists]
**Contains:** [What goes here]
**Update:** [When to update]
```

### Lifecycle

```markdown
## Lifecycle

**Creation:** [When created]
**Reading:** [When read]
**Writing:** [When updated]
```

---

## Placeholder Rules

### Format

Use `[placeholder]` for user-filled content:
```markdown
# Project: [project_name]
```

Use `{placeholder}` for workflow-filled content:
```markdown
Plan: {plan-path}
```

### Examples

**User-filled:**
```markdown
## Core Value
[Single sentence about value]
```

**Workflow-filled:**
```markdown
Last activity: {timestamp} — {activity}
```

---

## Template Quality Rules

### 1. Complete Examples

Templates show full structure:
```markdown
<!-- GOOD: Complete -->
<tasks>
<task type="auto">
  <name>Task name</name>
  <files>path/to/file.ts</files>
  <action>Action details</action>
  <verify>Verification command</verify>
  <done>Done criteria</done>
</task>
</tasks>

<!-- BAD: Incomplete -->
<tasks>
{tasks here}
</tasks>
```

### 2. Comments for Guidance

Include comments explaining usage:
```markdown
## Prior Work (only if genuinely needed)
# Only reference prior SUMMARYs if:
# - This plan imports types from prior plan
# - Prior plan made decision affecting this plan
#
# Do NOT reflexively chain: Plan 02 refs 01...
```

### 3. Anti-Patterns Section

Show what not to do:
```markdown
## Anti-Patterns

**Vague tasks:**
```xml
<!-- BAD -->
<name>Set up auth</name>

<!-- GOOD -->
<name>Create JWT login endpoint</name>
```
```

---

## Template Updates

### When to Update

- New patterns discovered
- User confusion reported
- Process changes
- Anti-patterns observed

### How to Update

1. Edit template file
2. Update examples
3. Add new guidance
4. Commit with clear message

---

## Anti-Patterns

**Empty placeholders:**
```markdown
<!-- BAD: No guidance -->
{content here}

<!-- GOOD: Guidance included -->
[Single sentence: What problem for whom?]
```

**Missing comments:**
```markdown
<!-- BAD: No explanation -->
<skills>
{skills}
</skills>

<!-- GOOD: Explained -->
<skills>
## Required Skills (from SPECIAL-FLOWS.md)
<!-- If .paul/SPECIAL-FLOWS.md exists, auto-populated -->
<!-- If no SPECIAL-FLOWS.md, omit this section -->
</skills>
```

**Outdated templates:**
```
<!-- BAD: Template doesn't match practice -->
Template shows X, but workflows create Y

<!-- GOOD: Templates stay current -->
Template matches current workflow output
```
