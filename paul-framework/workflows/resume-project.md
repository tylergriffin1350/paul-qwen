<purpose>
Resume PAUL context after a session break. Restore state from STATE.md and any HANDOFF files, determine current position, and suggest exactly ONE next action.
</purpose>

<when_to_use>
- Starting a new session on existing PAUL project
- After context limit reset
- When picking up work after pause/handoff
</when_to_use>

<loop_context>
Restores session to position before pause.
Routes to appropriate next action based on loop state.
</loop_context>

<process>

<step name="verify_paul_exists">
1. Check if `.paul/` directory exists:
   ```bash
   ls .paul/STATE.md 2>/dev/null
   ```
2. If not exists:
   - "PAUL not initialized in this project."
   - Route to `/paul/init`
   - Exit workflow
</step>

<step name="load_state">
1. Read `.paul/STATE.md`
2. Extract:
   - Current milestone and phase
   - Current plan (if any)
   - Loop position (PLAN/APPLY/UNIFY)
   - Session continuity (next action)
   - Last activity timestamp
</step>

<step name="detect_handoffs">
1. Find HANDOFF files:
   ```bash
   ls .paul/HANDOFF-*.md 2>/dev/null
   ```
2. If $ARGUMENTS provided:
   - Use specified handoff path
3. If no argument:
   - Use most recent handoff (by filename or mtime)
4. If handoffs found:
   - Read handoff content
   - Present to user
5. If no handoffs:
   - Note: "No pending handoffs"
</step>

<step name="reconcile">
1. Compare handoff vs STATE.md:
   - Do they agree on position?
   - Any discrepancies?
2. If discrepancies:
   - Present both versions
   - Ask user to confirm correct state
3. Store reconciled position
</step>

<step name="determine_next_action">
Based on loop position, determine ONE next action:

| Loop State | Next Action |
|------------|-------------|
| PLAN ○ ○ | Review plan, then `/paul/apply` |
| ✓ APPLY ○ | Execute plan via `/paul/apply` |
| ✓ ✓ UNIFY ○ | Close loop via `/paul/unify` |
| ✓ ✓ ✓ | Next phase via `/paul/plan` |
| Blocked | Address blocker first |
</step>

<step name="display_resume">
Show resume status:

```
════════════════════════════════════════
PAUL RESUMED
════════════════════════════════════════

Project: {project-name}
Milestone: {milestone} ({version})
Phase: {N} of {Y} — {phase-name}
Plan: {NN-PP}

Loop Position:
┌─────────────────────────────────────┐
│  PLAN ──▶ APPLY ──▶ UNIFY          │
│    {✓/○}      {✓/○}      {✓/○}             │
└─────────────────────────────────────┘

Last Activity: {timestamp}
{activity-description}

────────────────────────────────────────
▶ NEXT: /paul/{next-command}
  {next-action-description}
────────────────────────────────────────

Type "yes" to proceed, or redirect.
```

If handoff was read:
```
Handoff consumed: .paul/HANDOFF-{context}.md
(Archived after work proceeds)
```
</step>

<step name="archive_handoff">
After user proceeds with work:
1. Move consumed handoff to archive:
   ```bash
   mv .paul/HANDOFF-{context}.md .paul/archive/HANDOFF-{context}.md
   ```
2. Or delete if no archive needed
</step>

</process>

<output>
- Context restored
- Handoff presented (if exists)
- ONE next action suggested
- Handoff archived after work proceeds
</output>

<error_handling>
**STATE.md corrupted:**
- Try to parse what's readable
- Ask user to confirm/reconstruct state
- Offer to create fresh STATE.md from ROADMAP.md

**Handoff missing:**
- If STATE.md references handoff that doesn't exist
- Note: "Referenced handoff not found"
- Continue with STATE.md alone
</error_handling>
