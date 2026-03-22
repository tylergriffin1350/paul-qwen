<purpose>
Manage roadmap: add, remove, reorder phases.
</purpose>

<when_to_use>
- Adding new work
- Removing obsolete work
- Reprioritizing
</when_to_use>

<process>

<step name="add_phase">
1. Read $ARGUMENTS for phase description
2. Read current ROADMAP.md
3. Append new phase to end
4. Update phase numbering
5. Log decision to STATE.md
</step>

<step name="remove_phase">
1. Read $ARGUMENTS for phase number
2. Verify phase is "Not started"
3. Remove from ROADMAP.md
4. Renumber subsequent phases
5. Log decision to STATE.md
</step>

<step name="insert_phase">
1. Read $ARGUMENTS for phase number and description
2. Insert between existing phases
3. Use decimal numbering (2.1, 2.2)
4. Mark as [INSERTED]
5. Include reason for insertion
</step>

<step name="display_confirmation">
```
════════════════════════════════════════
ROADMAP UPDATED
════════════════════════════════════════

{Action taken}

Current phases:
{Phase table}

────────────────────────────────────────
▶ NEXT: /paul/plan {next-phase}
────────────────────────────────────────
```
</step>

</process>

<output>
- ROADMAP.md updated
- Phase numbering correct
- Decision logged
</output>
