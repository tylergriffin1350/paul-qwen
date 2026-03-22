---
name: paul/audit
description: Run enterprise-grade architectural audit on a plan
argument-hint: "[plan-path]"
---

<objective>
Run enterprise-grade architectural audit on a plan before execution.

**When to use:** After `/paul/plan` and before `/paul/apply` for enterprise/commercial projects.

**Requires:** `enterprise_plan_audit: enabled: true` in `.paul/config.md`
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/audit-plan.md
</execution_context>

<context>
Plan path: $ARGUMENTS (or auto-detect most recent plan)

@.paul/config.md
@.paul/phases/*/*-PLAN.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/audit-plan.md

1. Read plan to audit
2. Perform senior engineer review:
   - Architecture soundness
   - Security considerations
   - Scalability implications
   - Edge cases
   - Compliance requirements
3. Auto-apply must-have findings to plan
4. Create AUDIT.md report
5. Present recommendations
</process>

<success_criteria>
- [ ] Audit completed
- [ ] AUDIT.md created
- [ ] Must-have findings applied to plan
- [ ] User can review and approve
</success_criteria>
