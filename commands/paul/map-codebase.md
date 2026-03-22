---
name: paul/map-codebase
description: Generate codebase map for context
---

<objective>
Generate a structured overview of the codebase for context.

**When to use:** 
- New project onboarding
- Before research or planning
- Understanding unfamiliar codebase
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/map-codebase.md
</execution_context>

<context>
Current directory state
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/map-codebase.md

1. Analyze project structure
2. Identify key files and directories
3. Detect language(s) and frameworks
4. Map architectural patterns
5. Create CODEBASE-MAP.md
</process>

<success_criteria>
- [ ] Codebase structure documented
- [ ] Key files identified
- [ ] Patterns documented
- [ ] MAP.md created
</success_criteria>
