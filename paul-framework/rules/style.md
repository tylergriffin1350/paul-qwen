# Style Rules

**Purpose:** Coding and documentation style guidelines for PAUL projects.

---

## Markdown Style

### Headers

```markdown
# H1 - File title
## H2 - Major sections
### H3 - Subsections
#### H4 - Details
```

### Code Blocks

````markdown
```language
code here
```
````

### Tables

```markdown
| Header 1 | Header 2 |
|----------|----------|
| Cell 1   | Cell 2   |
```

---

## PLAN.md Style

### Frontmatter

```yaml
---
phase: 02-authentication
plan: 01
type: execute
wave: 1
depends_on: []
files_modified: []
autonomous: true
---
```

### Section Order

1. `<objective>`
2. `<context>`
3. `<skills>` (if applicable)
4. `<acceptance_criteria>`
5. `<tasks>`
6. `<boundaries>`
7. `<verification>`
8. `<success_criteria>`
9. `<output>`

### Task Naming

```markdown
<task type="auto">
  <name>Verb + Object: Specific detail</name>
  ...
</task>
```

**Good:**
- "Create login endpoint with JWT authentication"
- "Implement password reset email handler"

**Bad:**
- "Auth stuff"
- "Do the thing"

---

## STATE.md Style

### Section Order

1. Project Reference
2. Current Position
3. Loop Position
4. Performance Metrics
5. Accumulated Context
6. Session Continuity

### Loop Position Format

```markdown
## Loop Position

Current loop state:
```
PLAN ──▶ APPLY ──▶ UNIFY
  ✓        ✓        ○     [Unifying]
```
```

### Progress Bars

```markdown
Progress:
- Milestone: [██████░░░░] 60%
- Phase: [████████░░] 80%
```

---

## Git Commit Style

### Format

```
<type>(phase-<N>): <description>

<body>

PAUL: Phase <N> <plan>
```

### Types

- `feat` - New feature
- `fix` - Bug fix
- `refactor` - Code restructuring
- `docs` - Documentation
- `test` - Tests
- `chore` - Maintenance
- `wip` - Work in progress

### Examples

```bash
feat(phase-2): Add JWT authentication

- Create login endpoint
- Implement token generation
- Add auth middleware

PAUL: Phase 2 complete
```

```bash
wip(phase-3): In progress

Handoff: .paul/HANDOFF-phase3.md
```

---

## Acceptance Criteria Style

### Given/When/Then Format

```gherkin
Given [precondition / system state]
When [user action / trigger]
Then [expected outcome / observable result]
```

### Examples

**Good:**
```gherkin
Given a registered user with valid credentials
When the user submits login form
Then the system returns JWT token with 15min expiry
```

**Bad:**
```gherkin
Given user exists
When they login
Then it works
```

---

## SUMMARY.md Style

### One-Liner Requirements

**Must be substantive:**

**Good:**
- "JWT auth with refresh rotation using jose library"
- "Prisma schema with User, Session, Product models"

**Bad:**
- "Phase complete"
- "Authentication implemented"

### Tables

```markdown
## Acceptance Criteria Results

| Criterion | Status | Notes |
|-----------|--------|-------|
| AC-1: Login | Pass | JWT returned |
| AC-2: Refresh | Pass | Token rotated |
```

---

## Anti-Patterns

**Vague task names:**
```xml
<!-- BAD -->
<name>Do auth</name>

<!-- GOOD -->
<name>Create JWT login endpoint</name>
```

**Inconsistent progress bars:**
```markdown
<!-- BAD: Different lengths -->
- Milestone: [█████] 50%
- Phase: [██████████] 100%

<!-- GOOD: Consistent 10 chars -->
- Milestone: [█████░░░░░] 50%
- Phase: [██████████] 100%
```

**Missing PAUL footer:**
```bash
# BAD
git commit -m "feat(phase-2): Auth"

# GOOD
git commit -m "feat(phase-2): Auth

PAUL: Phase 2 complete"
```
