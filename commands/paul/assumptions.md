---
name: paul/assumptions
description: Surface assumptions about a phase before planning
argument-hint: "<phase>"
---

<objective>
Surface assumptions about a phase before planning to identify gaps in understanding.

**When to use:** Before `/paul/plan` to catch misalignments early.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/phase-assumptions.md
</execution_context>

<context>
$ARGUMENTS

@.paul/ROADMAP.md
@.paul/PROJECT.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/phase-assumptions.md

1. Read phase goals from ROADMAP.md
2. Surface assumptions about:
   - Technical approach
   - Dependencies
   - Expected outputs
   - Potential risks
3. Display assumptions for review
4. Identify gaps to clarify in planning
</process>

<success_criteria>
- [ ] Assumptions surfaced
- [ ] Gaps identified
- [ ] User can correct misunderstandings before planning
</success_criteria>
