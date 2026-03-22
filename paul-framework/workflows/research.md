<purpose>
Research a topic using subagents. Gather external information for planning or decision-making.
</purpose>

<when_to_use>
- Before planning a phase with unknowns
- When external documentation needed
- Investigating technical options
</when_to_use>

<process>

<step name="validate_topic">
1. Check $ARGUMENTS for topic
2. If no topic: ask user
3. Validate topic is not trivial (doesn't need research)
</step>

<step name="determine_research_type">
1. Check for flags:
   - `--codebase`: Focus on internal code patterns
   - `--web`: Focus on external documentation
2. If no flag: auto-detect based on topic
</step>

<step name="deploy_research_agents">
**For web research:**
- Spawn subagent with web search capability
- Task: "Research {topic} and gather key findings"

**For codebase research:**
- Use Explore agent
- Task: "Find patterns related to {topic} in codebase"

**For both:**
- Deploy multiple agents in parallel
- Each with specific focus area
</step>

<step name="synthesize_findings">
1. Collect results from all agents
2. Organize into categories:
   - Key findings
   - Recommendations
   - Open questions
3. Create RESEARCH.md
</step>

<step name="create_research_doc">
Create `.paul/research/{topic}.md`:

```markdown
# Research: {topic}

**Researched:** {timestamp}

## Sources

[List of sources consulted]

## Findings

### Finding 1: {title}
{Summary and implications}

### Finding 2: {title}
{Summary and implications}

## Recommendations

[What we should do based on research]

## Open Questions

[What we still need to figure out]
```
</step>

<step name="present_summary">
Display research summary:
```
════════════════════════════════════════
RESEARCH COMPLETE
════════════════════════════════════════

Topic: {topic}
Sources: {N}
Key Findings: {N}

────────────────────────────────────────
Saved: .paul/research/{topic}.md

▶ NEXT: Review findings, then continue planning
────────────────────────────────────────
```
</step>

</process>

<output>
- RESEARCH.md created
- Findings synthesized
- Ready for planning reference
</output>
