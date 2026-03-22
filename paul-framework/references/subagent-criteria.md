# Subagent Criteria Reference

**Purpose:** Define when subagent use is appropriate vs in-session work.

---

## Subagent Use Guidelines

### Appropriate Uses

**Research tasks:**
- External documentation gathering
- Web search for best practices
- Technology comparison
- Codebase exploration (parallel)

**Criteria met:**
- ✅ Task independence (self-contained)
- ✅ Clear scope (defined inputs/outputs)
- ✅ Parallel value (multiple agents useful)
- ✅ Sweet spot complexity (15-30 min each)

### Inappropriate Uses

**Implementation work:**
- Writing application code
- Refactoring existing code
- Bug fixes
- Feature implementation

**Why not:**
- ❌ Context gathering overhead (2000-3000 tokens)
- ❌ Results must be resynthesized
- ❌ ~70% quality gap vs in-session work
- ❌ Context rot from multiple subagent contexts

---

## Cost Analysis

### Subagent Launch Cost

```
Context gathering: 2000-3000 tokens
Research from scratch: Variable
Result synthesis: 500-1000 tokens
─────────────────────────────────
Total overhead: 2500-4000 tokens
```

### In-Session Work

```
No context gathering (already loaded)
Direct implementation
No synthesis needed
─────────────────────────────────
Total overhead: 0 tokens
```

---

## PAUL Subagent Usage

### Research Command

`/paul/research <topic>` uses subagents:
```
1. Deploy research agent(s)
2. Gather findings
3. Synthesize to RESEARCH.md
4. Main session reviews results
```

### Research Phase Command

`/paul/research-phase <N>` uses subagents:
```
1. Identify unknowns in phase
2. Deploy agents per unknown
3. Synthesize findings
4. Feed into planning
```

### Implementation

`/paul/apply` does NOT use subagents:
```
1. Main session executes all tasks
2. Checkpoints handled in-session
3. Context stays coherent
4. Quality maintained
```

---

## Decision Framework

```
                    ┌─────────────────┐
                    │   New Task      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ Research needed?│
                    └────────┬────────┘
                      Yes    │    No
                    ┌────────▼────────┐
                    │ Use subagents   │
                    │ for research    │
                    └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │ Implementation  │
                    │ in main session │
                    └─────────────────┘
```

---

## Anti-Patterns

**Subagent sprawl:**
```
<!-- BAD: Subagent for everything -->
Subagent 1: Write user model
Subagent 2: Write auth endpoint
Subagent 3: Write middleware
Result: Context chaos, quality gap

<!-- GOOD: In-session implementation -->
Main session: Write user model
Main session: Write auth endpoint
Main session: Write middleware
Result: Coherent context, high quality
```

**Research without synthesis:**
```
<!-- BAD: Raw subagent output -->
## Findings
{5000 words of unorganized output}

<!-- GOOD: Synthesized -->
## Findings
### Key Pattern 1: {summary}
### Key Pattern 2: {summary}
## Recommendations
{Actionable next steps}
```
