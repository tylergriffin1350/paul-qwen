<purpose>
Archive completed milestone, create git tag, prepare for next.
</purpose>

<when_to_use>
- All phases in milestone complete
- Ready to ship version
- Preparing for next milestone
</when_to_use>

<process>

<step name="verify_completion">
1. Read ROADMAP.md
2. Confirm all milestone phases show "Complete"
3. If incomplete: error and exit
</step>

<step name="create_archive">
Create `.paul/milestones/{version}-{name}.md`:

```markdown
# Milestone Archive: {version} {name}

**Shipped:** {date}
**Phases:** {N}

## Summary
{What was delivered}

## Goals Achieved
{Goals met}

## Features Shipped
{Feature list}

## Retrospective
{Lessons learned}
```
</step>

<step name="create_git_tag">
If git enabled:
```bash
git tag -a "{version}" -m "Milestone {version} - {name}"
git push origin {version}
```
</step>

<step name="update_roadmap">
1. Mark milestone as "Shipped"
2. Move to completed section
3. Update MILESTONES.md
</step>

<step name="display_confirmation">
```
════════════════════════════════════════
MILESTONE COMPLETE
════════════════════════════════════════

{version} {name} — Shipped
Git tag: {version}

────────────────────────────────────────
▶ NEXT: /paul/milestone {next-name}
  Or continue with existing roadmap.
────────────────────────────────────────
```
</step>

</process>

<output>
- Milestone archived
- Git tag created
- ROADMAP.md updated
</output>
