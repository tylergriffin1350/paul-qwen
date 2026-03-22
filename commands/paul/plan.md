---
name: paul/plan
description: Enter PLAN phase for current or new plan
argument-hint: "[phase-plan]"
---

<objective>
Create or continue a PLAN for the specified phase.

**When to use:** Starting new work or resuming incomplete plan.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/plan-phase.md
@./.qwen/paul-framework/templates/PLAN.md
@./.qwen/paul-framework/references/plan-format.md
</execution_context>

<context>
$ARGUMENTS

@.paul/PROJECT.md
@.paul/STATE.md
@.paul/ROADMAP.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/plan-phase.md
</process>

<success_criteria>
- [ ] PLAN.md created in correct phase directory
- [ ] All acceptance criteria defined
- [ ] STATE.md updated with loop position
</success_criteria>
