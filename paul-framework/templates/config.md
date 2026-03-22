# config.md Template

Template for `.paul/config.md` — project-level PAUL configuration.

**Purpose:** Configure optional integrations and preferences.

---

## File Template

```markdown
# Project Config

**Project:** [project-name]
**Created:** [YYYY-MM-DD]
**Last Updated:** [YYYY-MM-DD]

## Project Settings

```yaml
project:
  name: [project-name]
  version: 0.0.0
```

## Integrations

### SonarQube

```yaml
sonarqube:
  enabled: false  # Set true to enable
  project_key: [your-project-key]
  server_url: https://sonarqube.example.com
```

### Enterprise Plan Audit

```yaml
enterprise_plan_audit:
  enabled: false  # Set true for enterprise/commercial projects
```

## Preferences

```yaml
preferences:
  auto_commit: false      # Auto-commit after each task
  verbose_output: false   # Verbose command output
  context_limit_warning: 80  # Warn at X% context usage
```

## Git Configuration

```yaml
git:
  commit_template: "feat({phase}): {description}"
  tag_milestones: true    # Create git tags on milestone completion
```

---
*Configure via /paul/config*
```

---

## When Created

During `/paul/init` — if integrations enabled.
Or via `/paul/config` — manual configuration.

## Configuration Options

| Option | Purpose |
|--------|---------|
| `sonarqube.enabled` | Enable SonarQube code quality scanning |
| `enterprise_plan_audit.enabled` | Require architectural audit before APPLY |
| `preferences.auto_commit` | Auto-commit after tasks |
| `git.tag_milestones` | Create git tags on milestone completion |

---

## Viewing/Modifying Config

```bash
/paul/config  # View current config
# Then ask AI to modify specific settings
```
