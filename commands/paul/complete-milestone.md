---
name: paul/complete-milestone
description: Archive milestone, tag, and reorganize roadmap
argument-hint: "[version]"
---

<objective>
Archive a completed milestone, create git tag (if configured), and prepare for next milestone.

**When to use:** All phases in milestone are complete.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/complete-milestone.md
</execution_context>

<context>
$ARGUMENTS

@.paul/ROADMAP.md
@.paul/STATE.md
@.paul/MILESTONES.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/complete-milestone.md

1. Verify all phases complete
2. Create git tag (if configured)
3. Archive milestone to MILESTONES.md
4. Evolve PROJECT.md for next milestone
5. Update ROADMAP.md
</process>

<success_criteria>
- [ ] Milestone archived
- [ ] Git tag created (if configured)
- [ ] ROADMAP.md updated
- [ ] PROJECT.md evolved
</success_criteria>
