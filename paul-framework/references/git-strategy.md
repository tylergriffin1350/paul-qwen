# Git Strategy Reference

**Purpose:** Git workflow for PAUL projects.

---

## Commit Strategy

### Atomic Commits
Each task = one commit:
```bash
feat(phase-2): Create user model
feat(phase-2): Add authentication endpoint
feat(phase-2): Implement JWT token generation
```

### Phase Commits
Each phase = one commit (minimum):
```bash
feat(phase-2): User authentication system

- User model with bcrypt password hashing
- Login/logout endpoints
- JWT token generation and validation
- Protected route middleware

PAUL: Phase 2 complete
```

---

## Commit Message Format

```
<type>(phase-<N>): <description>

<body>

PAUL: Phase <N> <plan>
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `refactor` - Code restructuring
- `docs` - Documentation
- `test` - Tests
- `chore` - Maintenance
- `wip` - Work in progress

---

## Branching Strategy

### Default: Trunk Development
```
main ────────────────────────────────
       \        \        \
        P1       P2       P3
```

Each phase committed directly to main.

### Feature Branches (Optional)
```
main ─────────────────────────────────
       \
        phase-2-auth ─────────────────
```

For large phases or team collaboration.

### Milestone Branches (Recommended for large projects)
```
main ─────────────────────────────────
       \              \
        v0.1           v0.2
```

---

## Tagging

### Milestone Tags
```bash
git tag -a "v0.1.0" -m "Milestone v0.1 - MVP"
git push origin v0.1.0
```

### Phase Tags (Optional)
```bash
git tag "phase-2-complete"
```

---

## PAUL-Specific Workflows

### WIP Commits (Before Pause)
```bash
git add -A
git commit -m "wip: Phase 2 in progress

Handoff: .paul/HANDOFF-context.md"
```

### Phase Complete Commit
```bash
git add .paul/
git commit -m "feat(phase-2): Authentication complete

- User model
- Login/logout endpoints
- JWT middleware

PAUL: Phase 2 complete"
```

### Milestone Tag
```bash
git tag -a "v0.1.0" -m "Milestone v0.1 - MVP

Phases 1-4 complete:
- Phase 1: Foundation
- Phase 2: Authentication
- Phase 3: API
- Phase 4: UI

PAUL: Milestone v0.1 complete"
```

---

## .gitignore for PAUL

```gitignore
# PAUL internal files (optional)
.paul/HANDOFF-*.md
.paul/archive/
.paul/debug-*.md

# Keep these (core state)
!.paul/PROJECT.md
!.paul/STATE.md
!.paul/ROADMAP.md
!.paul/phases/
```

---

## Anti-Patterns

**Skipping commits:**
```
<!-- BAD: No commits during phase -->
Phase 2: [work work work] → [big commit at end]

<!-- GOOD: Atomic commits -->
Phase 2: [commit] [commit] [commit]
```

**Vague messages:**
```
<!-- BAD -->
git commit -m "stuff"

<!-- GOOD -->
git commit -m "feat(phase-2): Add password reset endpoint"
```

**Not tagging milestones:**
```
<!-- BAD: No record of releases -->
main ────────────────────────────────

<!-- GOOD: Tags mark releases -->
main ──v0.1───────v0.2───────v0.3───
```
