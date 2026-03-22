<purpose>
Explore codebase for patterns before planning. Lightweight discovery.
</purpose>

<when_to_use>
- Before planning
- Understanding unfamiliar codebase
- Finding existing patterns to follow
</when_to_use>

<process>

<step name="identify_exploration_target">
1. Read $ARGUMENTS for topic
2. If no topic: ask user what to explore
3. Define scope of exploration
</step>

<step name="explore_codebase">
1. Search for relevant files:
   ```bash
   find . -name "*.ts" -o -name "*.js" | grep -i {topic}
   ```
2. Read key files
3. Identify patterns
</step>

<step name="document_findings">
Create `.paul/DISCOVERY.md` or `.paul/phases/{phase}/DISCOVERY.md`:

```markdown
# Discovery: {topic}

## Patterns Found

### Pattern 1: {name}
**Location:** `path/to/files/`
**Description:** {What it does}

## Key Files
{List of important files}

## Recommendations
{What we should do based on findings}
```
</step>

<step name="present_summary">
```
════════════════════════════════════════
DISCOVERY COMPLETE
════════════════════════════════════════

Patterns found: {N}
Key files: {M}

────────────────────────────────────────
Saved: .paul/DISCOVERY.md

▶ NEXT: Use findings during /paul/plan
────────────────────────────────────────
```
</step>

</process>

<output>
- DISCOVERY.md created
- Patterns documented
- Ready for planning reference
</output>
