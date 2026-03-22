---
name: paul/plan-fix
description: Plan fixes for UAT issues from verify
---

<objective>
Create a targeted plan to fix issues identified during verification.

**When to use:** After `/paul/verify` identifies issues that need fixing.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/plan-phase.md
</execution_context>

<context>
@.paul/phases/*/[*]-UAT.md (most recent)
@.paul/STATE.md
</context>

<process>
1. Read issues from most recent UAT.md
2. Create targeted fix plan:
   - Smaller scope than full phase plan
   - Focused on specific issues
   - Quick turnaround
3. Follow standard PLAN workflow
</process>

<success_criteria>
- [ ] Fix plan created
- [ ] Issues addressed
- [ ] Plan ready for APPLY
</success_criteria>
