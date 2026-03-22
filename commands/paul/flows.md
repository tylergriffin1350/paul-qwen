---
name: paul/flows
description: Configure specialized workflow integrations
---

<objective>
Configure specialized workflow integrations and skill requirements.

**When to use:** Setting up project-specific skills and workflows.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/configure-special-flows.md
</execution_context>

<context>
@.paul/PROJECT.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/configure-special-flows.md

1. Create/update SPECIAL-FLOWS.md
2. Define required skills per work type
3. Configure skill enforcement at APPLY time
4. Link to Qwen Skills in ~/.qwen/skills/
</process>

<success_criteria>
- [ ] SPECIAL-FLOWS.md created/updated
- [ ] Skills defined with priorities
- [ ] Enforcement configured
</success_criteria>
