---
name: paul/config
description: View or modify PAUL configuration
---

<objective>
View or modify PAUL project configuration.

**When to use:** Checking or updating project-level settings.
</objective>

<context>
@.paul/config.md (if exists)
@.paul/PROJECT.md
</context>

<process>
1. Check if `.paul/config.md` exists
2. If exists: display current configuration
3. Allow modifications via conversation
4. Update config.md with changes

Configuration options:
- Enterprise plan audit (enabled/disabled)
- SonarQube integration (project key, enabled/disabled)
- Git commit preferences
- Other project settings
</process>

<success_criteria>
- [ ] Configuration displayed
- [ ] Modifications applied if requested
- [ ] config.md updated
</success_criteria>
