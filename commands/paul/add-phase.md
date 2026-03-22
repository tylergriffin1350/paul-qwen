---
name: paul/add-phase
description: Append a new phase to the roadmap
argument-hint: "<description>"
---

<objective>
Append a new phase to the end of the roadmap.

**When to use:** Adding new work that wasn't in the original roadmap.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/roadmap-management.md
</execution_context>

<context>
$ARGUMENTS

@.paul/ROADMAP.md
@.paul/STATE.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/roadmap-management.md

1. Validate phase description provided
2. Read current ROADMAP.md
3. Append new phase to end
4. Update phase numbering
5. Record decision in STATE.md
6. Display confirmation
</process>

<success_criteria>
- [ ] New phase added to ROADMAP.md
- [ ] Phase numbering updated
- [ ] STATE.md updated with decision log
</success_criteria>
