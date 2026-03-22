<purpose>
Debug systematically with persistent state.
</purpose>

<when_to_use>
- Bug investigation
- Complex issue resolution
- Need to track debug progress
</when_to_use>

<process>

<step name="define_problem">
1. Read $ARGUMENTS for problem description
2. Clarify symptom vs cause
3. Define success criteria for fix
</step>

<step name="create_debug_log">
Create `.paul/DEBUG-{topic}.md`:

```markdown
# Debug: {topic}

## Symptom
{What's broken}

## Hypotheses

### Hypothesis 1
**Test:** {What to try}
**Result:** {Pending}
**Verdict:** {TBD}
```
</step>

<step name="test_hypotheses">
For each hypothesis:
1. Design test
2. Execute test
3. Record result
4. Confirm or rule out
</step>

<step name="identify_root_cause">
1. Synthesize findings
2. Identify root cause
3. Document in debug log
</step>

<step name="implement_fix">
1. Create fix plan
2. Execute fix
3. Verify fix works
</step>

<step name="document_prevention">
1. How to avoid in future
2. Add to project guidelines
3. Update debug log
</step>

</process>

<output>
- DEBUG-{topic}.md created
- Root cause identified
- Fix implemented
- Prevention documented
</output>
