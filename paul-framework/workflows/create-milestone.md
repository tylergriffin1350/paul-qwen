<purpose>
Create a new milestone with phase structure.
</purpose>

<when_to_use>
- Starting new version
- Major feature set
- After completing previous milestone
</when_to_use>

<process>

<step name="gather_milestone_info">
1. Milestone name
2. Version number
3. Goal statement
4. Estimated phases
</step>

<step name="define_phases">
For each phase:
1. Phase name
2. Goal
3. Dependencies
4. Research needed? (Y/N)
</step>

<step name="update_roadmap">
Append to `.paul/ROADMAP.md`:

```markdown
## Milestone: {name} ({version})

**Goal:** {What it delivers}
**Status:** Planned
**Phases:** {N}

| Phase | Name | Plans | Status |
|-------|------|-------|--------|
| {N} | {name} | TBD | Not started |
```
</step>

<step name="display_confirmation">
```
════════════════════════════════════════
MILESTONE CREATED
════════════════════════════════════════

{name} ({version})
{N} phases defined

────────────────────────────────────────
▶ NEXT: /paul/plan {first-phase}
  Create first plan for this milestone.
────────────────────────────────────────
```
</step>

</process>

<output>
- Milestone added to ROADMAP.md
- Phases defined
- Ready for planning
</output>
