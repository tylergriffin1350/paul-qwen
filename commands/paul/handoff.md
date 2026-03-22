---
name: paul/handoff
description: Generate comprehensive session handoff document
argument-hint: "[context]"
---

<objective>
Generate comprehensive session handoff document for complex session breaks.

**When to use:** Before extended breaks, handing off to another developer, or when detailed context capture is needed.

More thorough than `/paul/pause`.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/pause-work.md
</execution_context>

<context>
$ARGUMENTS

@.paul/STATE.md
@.paul/PROJECT.md
@.paul/ROADMAP.md
</context>

<process>
**Follow the pause-work workflow** from `@./.qwen/paul-framework/workflows/pause-work.md`.

Creates detailed HANDOFF-{context}.md with:
1. Current loop position
2. Phase and plan status
3. Decisions made in this session
4. Pending decisions
5. Blockers and concerns
6. Files modified
7. Next actions with detailed context
8. Any relevant technical notes

If `[context]` argument provided, use as handoff identifier (e.g., "phase10-audit" → HANDOFF-phase10-audit.md).
</process>

<success_criteria>
- [ ] Comprehensive HANDOFF.md created
- [ ] All relevant context captured
- [ ] Next developer can resume without questions
- [ ] STATE.md updated with handoff reference
</success_criteria>
