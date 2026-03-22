<purpose>
Discuss phase vision before planning. Articulate goals and approach conversationally.
</purpose>

<when_to_use>
- Before /paul/plan for a phase
- When phase goals need clarification
- Aligning on approach before detailed planning
</when_to_use>

<process>

<step name="load_phase_context">
1. Read ROADMAP.md for phase goals
2. Read PROJECT.md for overall context
3. Identify what needs clarification
</step>

<step name="conversation">
Guide discussion:
1. "What does success look like for this phase?"
2. "What's the main technical approach?"
3. "Any risks or concerns?"
4. "What dependencies exist?"
</step>

<step name="create_context_doc">
Create `.paul/phases/{phase}/{phase}-CONTEXT.md`:

```markdown
# Phase {N}: {name} — Context

## Vision
{What this phase achieves}

## Approach
{How we'll accomplish it}

## Key Decisions
{Decisions made during discussion}

## Constraints
{Limitations and boundaries}

## Risks
{Identified risks and mitigations}
```
</step>

<step name="route_to_plan">
```
────────────────────────────────────────
▶ NEXT: /paul/plan {N}
  Create detailed plan based on this vision.
────────────────────────────────────────
```
</step>

</process>

<output>
- CONTEXT.md created
- Vision captured
- Ready for planning
</output>
