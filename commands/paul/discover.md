---
name: paul/discover
description: Research technical options before planning a phase
argument-hint: "<topic>"
---

<objective>
Research technical options and patterns before planning a phase.

**When to use:** When you need to explore codebase patterns before committing to an approach.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/discovery.md
</execution_context>

<context>
$ARGUMENTS

@.paul/PROJECT.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/discovery.md

1. Explore codebase for relevant patterns
2. Document findings
3. Identify best practices
4. Create DISCOVERY.md for planning reference
</process>

<success_criteria>
- [ ] Codebase patterns documented
- [ ] Findings available for planning
</success_criteria>
