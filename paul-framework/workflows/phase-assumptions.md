<purpose>
Surface assumptions about a phase before planning. Catch misalignments early.
</purpose>

<when_to_use>
- Before /paul/plan
- When you want to verify AI understanding
- Catching potential misalignments
</when_to_use>

<process>

<step name="load_phase">
1. Read ROADMAP.md for phase goals
2. Read any CONTEXT.md if exists
3. Read PROJECT.md for constraints
</step>

<step name="surface_assumptions">
Generate assumptions about:
1. Technical approach
2. Files to modify
3. Dependencies
4. Expected outputs
5. Potential challenges
</step>

<step name="display_assumptions">
```
════════════════════════════════════════
PHASE {N} ASSUMPTIONS
════════════════════════════════════════

If given free rein, here's what I would do:

## Technical Approach
{My assumed approach}

## Files to Modify
{Files I'd change}

## Expected Outputs
{What I'd deliver}

## Potential Challenges
{What might be hard}

────────────────────────────────────────
Do these match your expectations?
If not, clarify before I create the plan.
────────────────────────────────────────
```
</step>

<step name="capture_corrections">
1. User confirms or corrects assumptions
2. Note corrections for planning
3. Route to /paul/plan with corrected understanding
</step>

</process>

<output>
- Assumptions surfaced
- Gaps identified
- Ready for aligned planning
</output>
