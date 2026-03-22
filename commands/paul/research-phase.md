---
name: paul/research-phase
description: Research unknowns for a phase using subagents
argument-hint: "<number>"
---

<objective>
Research unknowns for a specific phase using subagents.

**When to use:** When a phase has significant unknowns that need investigation before planning.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/research.md
</execution_context>

<context>
$ARGUMENTS

@.paul/ROADMAP.md
@.paul/PROJECT.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/research.md

1. Identify unknowns in phase scope
2. Deploy research subagents
3. Synthesize findings
4. Create RESEARCH.md for planning reference
</process>

<success_criteria>
- [ ] Unknowns identified
- [ ] Research completed
- [ ] Findings available for planning
</success_criteria>
