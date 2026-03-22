<purpose>
Discuss milestone vision before detailed planning.
</purpose>

<when_to_use>
- Before creating new milestone
- Clarifying milestone goals
- Aligning on milestone scope
</when_to_use>

<process>

<step name="load_context">
1. Read PROJECT.md for overall vision
2. Read ROADMAP.md for current state
3. Identify milestone opportunity
</step>

<step name="conversation">
Guide discussion:
1. "What should this milestone achieve?"
2. "What features are essential?"
3. "What's the timeline?"
4. "Any constraints?"
</step>

<step name="create_milestone_context">
Create `.paul/milestones/{name}-CONTEXT.md`:

```markdown
# Milestone Context: {name}

## Vision
{What this milestone achieves}

## Goals
1. {Goal 1}
2. {Goal 2}

## Scope

### In Scope
- {Feature 1}
- {Feature 2}

### Out of Scope
- {Excluded 1}

## Success Criteria
{How we know it's done}
```
</step>

<step name="route_to_milestone">
```
────────────────────────────────────────
▶ NEXT: /paul/milestone {name}
  Create milestone with phase structure.
────────────────────────────────────────
```
</step>

</process>

<output>
- Milestone context created
- Vision captured
- Ready for milestone creation
</output>
