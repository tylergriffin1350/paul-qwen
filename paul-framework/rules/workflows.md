# Workflows Rules

**Purpose:** Guidelines for PAUL workflow documents.

---

## Workflow Document Structure

```markdown
<purpose>
[One sentence: What this workflow does]
</purpose>

<when_to_use>
- When to use this workflow
- Trigger conditions
</when_to_use>

<loop_context>
Expected phase: [PHASE]
Prior phase: [PRIOR]
Next phase: [NEXT]
</loop_context>

<required_reading>
@.paul/STATE.md
@.paul/OTHER.md
</required_reading>

<references>
@./.qwen/paul-framework/references/ref.md
@./.qwen/paul-framework/templates/template.md
</references>

<process>

<step name="step_name" priority="first">
Step content...
</step>

<step name="another_step">
More content...
</step>

</process>

<output>
- What this workflow creates
- Files modified
</output>

<error_handling>
**Error condition:**
- How to handle
</error_handling>

<anti_patterns>
**What not to do:**
- Anti-pattern description
</anti_patterns>
```

---

## Workflow Categories

### Core Loop Workflows
- `init-project.md` - Initialize PAUL
- `plan-phase.md` - Create plan
- `apply-phase.md` - Execute plan
- `unify-phase.md` - Close loop
- `transition-phase.md` - Phase transition

### Session Workflows
- `pause-work.md` - Create handoff
- `resume-project.md` - Restore context

### Planning Workflows
- `discuss-phase.md` - Phase vision
- `phase-assumptions.md` - Surface assumptions
- `discovery.md` - Codebase exploration

### Research Workflows
- `research.md` - External research

### Milestone Workflows
- `discuss-milestone.md` - Milestone vision
- `create-milestone.md` - Create milestone
- `complete-milestone.md` - Archive milestone

### Quality Workflows
- `verify-work.md` - Acceptance testing
- `audit-plan.md` - Architectural audit

### Configuration Workflows
- `configure-special-flows.md` - Skills config
- `roadmap-management.md` - Roadmap changes

### Support Workflows
- `map-codebase.md` - Codebase mapping
- `debug.md` - Debugging
- `consider-issues.md` - Issue triage
- `register-manifest.md` - Manifest sync
- `quality-gate.md` - Quality check

---

## Workflow Quality Rules

### 1. Clear Purpose

First section states purpose clearly:
```markdown
<purpose>
Create an executable PLAN.md for the current or specified phase.
</purpose>
```

### 2. Step Names

Steps have descriptive names:
```markdown
<step name="validate_preconditions" priority="first">
<step name="create_plan">
<step name="update_state" priority="required">
```

### 3. Priority Markers

Mark critical steps:
```markdown
priority="first" - Run this first
priority="required" - Cannot skip
priority="blocking" - Must complete before continuing
```

### 4. Error Handling

Every workflow handles errors:
```markdown
<error_handling>
**STATE.md missing:**
- Offer to create from ROADMAP.md inference
- Or ask user to run init-project first
</error_handling>
```

### 5. Anti-Patterns

Document what not to do:
```markdown
<anti_patterns>
**Assuming approval:**
Do NOT start APPLY without explicit user approval.
</anti_patterns>
```

---

## Workflow Execution

### Step Order

Steps execute in document order unless `priority` specified.

### Priority Values

| Priority | Behavior |
|----------|----------|
| `first` | Run before other steps |
| `required` | Cannot skip |
| `blocking` | Must complete before next phase |

### Step Output

Steps produce output used by:
- Subsequent steps
- Command success criteria
- User display

---

## Workflow Referencing

### Reference Other Workflows

```markdown
Follow workflow: @./.qwen/paul-framework/workflows/plan-phase.md
```

### Reference Templates

```markdown
@./.qwen/paul-framework/templates/PLAN.md
```

### Reference References

```markdown
@./.qwen/paul-framework/references/plan-format.md
```

---

## Anti-Patterns

**Skipping required steps:**
```markdown
<!-- BAD: Optional when required -->
<step name="update_state">
(Maybe update state if you remember)
</step>

<!-- GOOD: Required -->
<step name="update_state" priority="required">
This step is REQUIRED. Do not skip.
</step>
```

**Missing error handling:**
```markdown
<!-- BAD: No error handling -->
<process>
Do the thing.
</process>

<!-- GOOD: Errors handled -->
<process>
Do the thing.
</process>

<error_handling>
**Thing fails:**
- Report error
- Offer retry
</error_handling>
```

**Vague steps:**
```markdown
<!-- BAD: Unclear -->
<step name="do_stuff">
Do stuff.
</step>

<!-- GOOD: Specific -->
<step name="create_plan">
1. Create phase directory
2. Generate PLAN.md with sections...
3. Validate plan structure
</step>
```
