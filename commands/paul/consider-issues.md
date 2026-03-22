---
name: paul/consider-issues
description: Review deferred issues with codebase context
argument-hint: "[source]"
---

<objective>
Review deferred issues with current codebase context and triage.

**When to use:** When ready to address previously deferred issues.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/consider-issues.md
</execution_context>

<context>
$ARGUMENTS (optional source file)

@.paul/STATE.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/consider-issues.md

1. Read deferred issues from STATE.md or specified source
2. Analyze with current codebase context
3. Triage each issue:
   - Fix now (create plan)
   - Defer (keep for later)
   - Close (no longer relevant)
4. Update STATE.md with decisions
</process>

<success_criteria>
- [ ] Issues reviewed
- [ ] Triage decisions made
- [ ] STATE.md updated
</success_criteria>
