---
name: paul/remove-phase
description: Remove a future phase from the roadmap
argument-hint: "<number>"
---

<objective>
Remove a future (not started) phase from the roadmap.

**When to use:** Removing work that is no longer needed.

**Cannot remove:** Completed or in-progress phases.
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

1. Validate phase number provided
2. Check phase status (must be "Not started")
3. Remove phase from ROADMAP.md
4. Renumber subsequent phases
5. Record decision in STATE.md
6. Display confirmation
</process>

<success_criteria>
- [ ] Phase removed from ROADMAP.md
- [ ] Subsequent phases renumbered
- [ ] STATE.md updated with decision log
</success_criteria>
