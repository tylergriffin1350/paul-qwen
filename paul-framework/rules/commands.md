# Commands Rules

**Purpose:** Guidelines for PAUL command behavior.

---

## Command Naming

**Format:** `/paul/{command}`

**Examples:**
- `/paul/init`
- `/paul/plan`
- `/paul/apply`
- `/paul/unify`

**Not:** `/paul:plan` (Claude Code format)

---

## Command Structure

Every command file has:

```markdown
---
name: paul/{command}
description: What this command does
argument-hint: "[expected-args]"
---

<objective>
What this command accomplishes
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/{workflow}.md
</execution_context>

<context>
$ARGUMENTS
@.paul/STATE.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/{workflow}.md
</process>

<success_criteria>
- [ ] Criterion 1
- [ ] Criterion 2
</success_criteria>
```

---

## Command Categories

### Core Loop
- `/paul/init` - Initialize PAUL
- `/paul/plan` - Create plan
- `/paul/apply` - Execute plan
- `/paul/unify` - Close loop
- `/paul/help` - Show help

### Session
- `/paul/pause` - Create handoff
- `/paul/resume` - Restore context
- `/paul/progress` - Status + routing
- `/paul/handoff` - Comprehensive handoff

### Roadmap
- `/paul/add-phase` - Add phase
- `/paul/remove-phase` - Remove phase

### Milestone
- `/paul/milestone` - Create milestone
- `/paul/complete-milestone` - Archive milestone
- `/paul/discuss-milestone` - Explore milestone vision

### Pre-Planning
- `/paul/discuss` - Articulate phase vision
- `/paul/assumptions` - Surface assumptions
- `/paul/discover` - Codebase exploration
- `/paul/consider-issues` - Triage deferred issues

### Research
- `/paul/research` - External research
- `/paul/research-phase` - Phase research

### Specialized
- `/paul/flows` - Configure skills
- `/paul/config` - View/modify config
- `/paul/map-codebase` - Generate codebase map

### Quality
- `/paul/verify` - Manual acceptance testing
- `/paul/audit` - Architectural audit
- `/paul/plan-fix` - Plan fixes for UAT issues

---

## Command Behavior Rules

### 1. Commands Are Thin

Commands delegate to workflows:
```markdown
<process>
Follow workflow: @./.qwen/paul-framework/workflows/init-project.md
</process>
```

### 2. State Is Required

Every command reads STATE.md:
```markdown
<context>
@.paul/STATE.md
</context>
```

### 3. One Next Action

Commands suggest ONE next action, not multiple.

### 4. Explicit Approval Required

Commands that change state require explicit user approval:
- `/paul/apply` - Requires plan approval
- `/paul/unify` - Requires confirmation
- `/paul/audit` - Requires plan approval

### 5. Blocking Checks

Commands block on required preconditions:
- `/paul/apply` blocks if skills not loaded
- `/paul/unify` blocks if APPLY incomplete

---

## Argument Handling

### No Arguments
```markdown
argument-hint:
```

### Optional Arguments
```markdown
argument-hint: "[plan-path]"
```

### Required Arguments
```markdown
argument-hint: "<topic>"
```

### Usage in Process
```markdown
<context>
$ARGUMENTS
@.paul/STATE.md
</context>
```

---

## Anti-Patterns

**Fat commands:**
```markdown
<!-- BAD: Logic in command -->
<process>
1. Do this
2. Do that
3. Then this
...50 steps...
</process>

<!-- GOOD: Delegate to workflow -->
<process>
Follow workflow: @./.qwen/paul-framework/workflows/{name}.md
</process>
```

**Missing state:**
```markdown
<!-- BAD: No state reference -->
<context>
$ARGUMENTS
</context>

<!-- GOOD: State included -->
<context>
$ARGUMENTS
@.paul/STATE.md
</context>
```

**Multiple next actions:**
```markdown
<!-- BAD: Confusing options -->
Next: /paul/plan or /paul/pause or /paul/research

<!-- GOOD: One action -->
▶ NEXT: /paul/plan
```
