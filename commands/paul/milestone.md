---
name: paul/milestone
description: Create a new milestone with phases
argument-hint: "<name>"
---

<objective>
Create a new milestone with phase structure.

**When to use:** Starting a new version or major feature set.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/create-milestone.md
</execution_context>

<context>
$ARGUMENTS

@.paul/ROADMAP.md
@.paul/PROJECT.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/create-milestone.md

1. Guide through milestone definition
2. Create phase structure within milestone
3. Update ROADMAP.md with milestone grouping
4. Initialize milestone state
</process>

<success_criteria>
- [ ] Milestone created in ROADMAP.md
- [ ] Phase structure defined
- [ ] STATE.md updated
</success_criteria>
