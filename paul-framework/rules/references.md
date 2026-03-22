# References Rules

**Purpose:** Guidelines for PAUL reference documents.

---

## Reference Document Structure

```markdown
# {Topic} Reference

**Purpose:** [One sentence purpose]

---

## Section 1

Content...

## Section 2

Content...

## Anti-Patterns

What not to do...
```

---

## Reference Categories

### Process References
- `loop-phases.md` - Loop structure
- `plan-format.md` - PLAN.md structure
- `work-units.md` - Sizing guidelines

### Technical References
- `tdd.md` - TDD workflow
- `checkpoints.md` - Checkpoint usage
- `git-strategy.md` - Git workflow

### Integration References
- `sonarqube-integration.md` - SonarQube setup
- `specialized-workflow-integration.md` - Skills

### Quality References
- `quality-principles.md` - Quality standards
- `research-quality-control.md` - Research guidelines
- `subagent-criteria.md` - Subagent usage

### Context References
- `context-management.md` - Context handling

---

## Reference Quality Rules

### 1. Purpose Statement

Every reference starts with purpose:
```markdown
**Purpose:** [One sentence]
```

### 2. Examples

Include good and bad examples:
```markdown
<!-- BAD: What not to do -->
<!-- GOOD: What to do -->
```

### 3. Tables

Use tables for comparisons:
```markdown
| Option | When | Why |
|--------|------|-----|
| A | Case 1 | Reason |
| B | Case 2 | Reason |
```

### 4. Anti-Patterns Section

Every reference includes anti-patterns:
```markdown
## Anti-Patterns

What not to do and why.
```

---

## Reference Maintenance

### When to Update

- Process changes
- New patterns discovered
- User confusion reported
- Anti-patterns observed

### How to Update

1. Edit reference file
2. Update examples if needed
3. Add new anti-patterns
4. Commit with clear message

---

## Reference Linking

### Internal Links

```markdown
See: @./.qwen/paul-framework/references/plan-format.md
```

### Cross-References

```markdown
Related:
- [Topic 1](./topic1.md)
- [Topic 2](./topic2.md)
```

---

## Anti-Patterns

**Outdated references:**
```
<!-- BAD: Reference doesn't match current practice -->
Reference says X, but workflows do Y

<!-- GOOD: Keep references current -->
Reference matches current workflow behavior
```

**No examples:**
```
<!-- BAD: Abstract only -->
Do the thing correctly.

<!-- GOOD: Concrete examples -->
Example:
1. Step 1
2. Step 2
```

**Missing anti-patterns:**
```
<!-- BAD: Only shows good -->
Do it this way.

<!-- GOOD: Shows good and bad -->
Do it this way.
Not that way (because...).
```
