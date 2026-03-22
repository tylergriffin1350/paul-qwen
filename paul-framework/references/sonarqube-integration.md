# SonarQube Integration Reference

**Purpose:** Configure SonarQube code quality scanning with PAUL.

---

## Prerequisites

1. SonarQube server (self-hosted or SonarCloud)
2. MCP server for SonarQube
3. Project configured in SonarQube

---

## Configuration

### Enable During Init

During `/paul/init`:
```
Would you like to enable SonarQube code quality scanning?

[1] Yes, enable SonarQube
[2] Skip for now
```

If yes:
```
SonarQube project key?
(Press Enter to use: {project-name})
```

### Manual Configuration

Create `.paul/config.md`:
```markdown
# Project Config

## Integrations

### SonarQube

```yaml
sonarqube:
  enabled: true
  project_key: my-project-key
  server_url: https://sonarqube.example.com
```
```

---

## MCP Server Setup

### Install SonarQube MCP

```bash
npx @sonarqube/mcp-server
```

### Configure in Qwen CLI

Add to `~/.qwen/settings.json`:
```json
{
  "mcpServers": {
    "sonarqube": {
      "command": "npx",
      "args": ["@sonarqube/mcp-server"],
      "env": {
        "SONAR_HOST_URL": "https://sonarqube.example.com",
        "SONAR_TOKEN": "$SONAR_TOKEN"
      }
    }
  }
}
```

---

## Usage in PAUL

### During APPLY

SonarQube scan as verification step:
```xml
<task type="auto">
  <name>Implement feature with quality gate</name>
  <action>...</action>
  <verify>
    Run SonarQube scan:
    - No new blocker issues
    - Coverage maintained >80%
    - No security hotspots
  </verify>
  <done>AC-1 satisfied, SonarQube gate passed</done>
</task>
```

### During UNIFY

Quality verification:
```markdown
## Verification Results

- SonarQube Quality Gate: PASSED
- New issues: 0
- Coverage: 85% (maintained)
```

---

## Quality Gates

### Default Gates
| Metric | Threshold |
|--------|-----------|
| Blocker issues | 0 |
| Critical issues | 0 |
| Security hotspots | 0 |
| Coverage | >80% |
| Duplication | <3% |

### Custom Gates

Configure per project:
```yaml
sonarqube:
  quality_gate:
    blocker_issues: 0
    critical_issues: 0
    coverage_min: 70
    duplication_max: 5
```

---

## Anti-Patterns

**Scanning without action:**
```
<!-- BAD: Run scan, ignore results -->
<verify>sonar-scanner</verify>
<!-- Results not checked -->

<!-- GOOD: Act on results -->
<verify>
  Run sonar-scanner
  Verify: No new blocker issues
  If issues found: fix before marking complete
</verify>
```

**Wrong project key:**
```
<!-- BAD: Generic key -->
project_key: my-project

<!-- GOOD: Specific key -->
project_key: team-project-module-auth
```
