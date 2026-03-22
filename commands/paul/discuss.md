---
name: paul/discuss
description: Articulate vision and explore approach before planning
argument-hint: "<phase>"
---

<objective>
Articulate vision and explore approach for a phase before creating a plan.

**When to use:** Before `/paul/plan` to clarify goals and approach.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/discuss-phase.md
</execution_context>

<context>
$ARGUMENTS

@.paul/ROADMAP.md
@.paul/PROJECT.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/discuss-phase.md

1. Conversational discussion of phase goals
2. Explore implementation approach
3. Identify risks and unknowns
4. Create CONTEXT.md capturing vision
5. Prepare for `/paul/plan`
</process>

<success_criteria>
- [ ] Phase vision articulated
- [ ] Approach explored
- [ ] CONTEXT.md created
</success_criteria>
