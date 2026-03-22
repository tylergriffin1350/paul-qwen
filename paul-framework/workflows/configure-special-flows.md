<purpose>
Configure specialized skills and workflow requirements for the project.
</purpose>

<when_to_use>
- Setting up project-specific skills
- Adding new skill requirements
- Modifying existing skill config
</when_to_use>

<process>

<step name="check_existing">
1. Check if `.paul/SPECIAL-FLOWS.md` exists
2. If exists: read current config
3. If not: create new
</step>

<step name="identify_skills">
1. Ask user about specialized skills:
   - "What custom skills do you have?"
   - "What work types need special handling?"
2. For each skill:
   - Name (e.g., /frontend-design)
   - Location (~/.qwen/skills/name/)
   - Work type it applies to
   - Priority (required/optional)
</step>

<step name="create_special_flows">
Create/update `.paul/SPECIAL-FLOWS.md`:

```markdown
# Special Flows: {project-name}

## Skills Registry

| Skill | Location | Work Type | Priority |
|-------|----------|-----------|----------|
| /skill-name | ~/.qwen/skills/name/ | frontend | required |

## Work Type Requirements

### Frontend Development

**When:** Building UI components

**Required Skills:**
- /frontend-design

### API Development

**When:** Building backend APIs

**Required Skills:**
- /api-design
```
</step>

<step name="display_confirmation">
```
════════════════════════════════════════
SKILLS CONFIGURED
════════════════════════════════════════

{N} skills configured:
- /skill-1 (required for {work-type})
- /skill-2 (optional for {work-type})

────────────────────────────────────────
These skills will be enforced at /paul/apply time.
────────────────────────────────────────
```
</step>

</process>

<output>
- SPECIAL-FLOWS.md created/updated
- Skills configured
- Enforcement active
</output>
