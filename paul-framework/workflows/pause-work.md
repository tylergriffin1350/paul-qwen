<purpose>
Create handoff file when pausing work. Capture complete context for session resumption.
</purpose>

<when_to_use>
- Before ending session
- Switching to different project
- Context limit approaching
- Taking extended break
</when_to_use>

<loop_context>
Creates pause point for later resumption.
Does not change loop position.
</loop_context>

<process>

<step name="load_current_state">
1. Read `.paul/STATE.md`
2. Read `.paul/PROJECT.md`
3. Read current PLAN.md (if in APPLY)
4. Gather:
   - Current position
   - What was being worked on
   - Pending decisions
   - Blockers
</step>

<step name="gather_session_context">
1. Ask user (if needed):
   - "What were you working on?"
   - "Any pending decisions?"
   - "What should happen next?"
2. Or extract from conversation context
</step>

<step name="create_handoff">
Create `.paul/HANDOFF-{context}.md`:

```markdown
# Handoff: {context}

**Created:** {timestamp}
**Session:** {session-id}

## Current Position

**Milestone:** {name}
**Phase:** {N} of {Y}
**Plan:** {NN-PP}
**Loop:** PLAN {✓/○} → APPLY {✓/○} → UNIFY {✓/○}

## What Was Completed

- [Task 1]
- [Task 2]

## In Progress

[What was being worked on]

## Next Actions

1. [Next immediate action]
2. [Following action]

## Decisions Made

| Decision | Rationale |
|----------|-----------|
| [What] | [Why] |

## Blockers

| Blocker | Resolution |
|---------|------------|
| [What's blocked] | [How to resolve] |

## Files Modified

- `path/to/file.ts` — [What changed]

## Context to Restore

[Key information for continuation]

---
*Resume with: /paul/resume .paul/HANDOFF-{context}.md*
```
</step>

<step name="update_state">
Update STATE.md session continuity:
- Last session: timestamp
- Stopped at: description
- Next action: clear instruction
- Resume file: handoff path
</step>

<step name="optional_wip_commit">
If git is enabled and user agrees:
```bash
git add -A
git commit -m "wip: Phase {N} in progress

Handoff: .paul/HANDOFF-{context}.md"
```
</step>

<step name="display_confirmation">
```
════════════════════════════════════════
PAUSED
════════════════════════════════════════

Handoff created: .paul/HANDOFF-{context}.md

────────────────────────────────────────
To Resume:
  /paul/resume .paul/HANDOFF-{context}.md
────────────────────────────────────────
```
</step>

</process>

<output>
- HANDOFF-{context}.md created
- STATE.md updated
- Optional WIP commit
- Clear resume instructions
</output>
