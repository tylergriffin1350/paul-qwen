---
name: paul/research
description: Research a topic using subagents
argument-hint: "<topic> [--codebase | --web]"
---

<objective>
Research a specific topic using subagents and save findings for review.

**When to use:** When you need to gather information on a topic before planning or implementing.

**Subagent use case:** Research is the APPROPRIATE use of subagents:
- Task Independence: Research is self-contained
- Clear Scope: Topic defines clear inputs/outputs
- Parallel Value: Multiple topics can run simultaneously
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/research.md
@./.qwen/paul-framework/references/subagent-criteria.md
</execution_context>

<context>
Topic: $ARGUMENTS (required)

Optional flags:
- `--codebase`: Focus on codebase exploration
- `--web`: Focus on web/documentation
- No flag: Auto-detect based on topic

@.paul/PROJECT.md
@.paul/STATE.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/research.md
</process>

<success_criteria>
- [ ] Topic validated (not trivial)
- [ ] Appropriate agent type selected
- [ ] Subagent spawned for research
- [ ] Findings saved to .paul/research/{topic}.md
- [ ] Summary presented for review
</success_criteria>
