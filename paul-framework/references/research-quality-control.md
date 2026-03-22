# Research Quality Control Reference

**Purpose:** Guidelines for effective research using subagents.

---

## When Research is Appropriate

**Good candidates for subagent research:**
- External documentation gathering
- Best practices investigation
- Technology comparison
- Codebase pattern exploration

**Not appropriate:**
- Simple lookups (use direct search)
- Tasks requiring conversation context
- Work that needs iteration with user

---

## Research Scope Definition

### Clear Topic
```
Good: "JWT best practices 2026"
Bad: "auth stuff"
```

### Bounded Output
```
Good: "Find 3-5 key patterns for session management"
Bad: "Research everything about sessions"
```

### Success Criteria
```
Good: "Identify recommended token expiry times"
Bad: "Learn about tokens"
```

---

## Agent Deployment

### Parallel Research
Deploy multiple agents for broad topics:
```
Agent 1: Token security best practices
Agent 2: Session storage options
Agent 3: Refresh token patterns
Agent 4: Common vulnerabilities
```

### Sequential Research
For deep dives:
```
Agent 1: Gather overview
Agent 2: Deep dive on specific finding
```

---

## Synthesis Guidelines

### Organize Findings
1. Group by theme
2. Prioritize by relevance
3. Note contradictions

### Source Attribution
```markdown
## Sources

| Source | Type | Key Finding |
|--------|------|-------------|
| OWASP JWT Cheat Sheet | Documentation | Use RS256 for production |
| Auth0 Blog: JWT Best Practices | Article | 15min access token recommended |
```

### Actionable Recommendations
```markdown
## Recommendations

Based on research:
1. Use RS256 algorithm (not HS256)
2. Set access token expiry to 15 minutes
3. Implement refresh token rotation
```

---

## Research Output

### RESEARCH.md Structure
```markdown
# Research: {topic}

## Sources
{List of sources}

## Findings
### Finding 1: {title}
{Summary and implications}

## Recommendations
{What we should do}

## Open Questions
{What we still need to figure out}
```

### Quality Checklist
- [ ] Sources documented
- [ ] Findings synthesized (not copied)
- [ ] Recommendations actionable
- [ ] Open questions noted
- [ ] Relevant to current work

---

## Anti-Patterns

**Copy-paste research:**
```
<!-- BAD: Raw copy-paste -->
## Finding 1
[5000 words copied from source]

<!-- GOOD: Synthesized -->
## Finding 1
Key point: Use RS256 for production JWTs.
Rationale: Asymmetric crypto allows public key distribution.
```

**Unbounded research:**
```
<!-- BAD: No scope -->
Research: "authentication"

<!-- GOOD: Bounded -->
Research: "JWT refresh token rotation patterns"
```

**No recommendations:**
```
<!-- BAD: Just facts -->
## Findings
{List of facts}

<!-- GOOD: Actionable -->
## Findings
{Facts}

## Recommendations
1. Implement refresh token rotation
2. Store refresh tokens in database
3. Set access token expiry to 15min
```
