# paul.json Template

Template for `.paul/paul.json` — satellite manifest for external system discovery.

**Purpose:** Machine-readable project state for external tools.

---

## File Template

```json
{
  "name": "[project-name]",
  "version": "0.0.0",
  "milestone": {
    "name": "None",
    "version": "0.0.0",
    "status": "not_started"
  },
  "phase": {
    "number": 0,
    "name": "None",
    "status": "not_started"
  },
  "loop": {
    "plan": null,
    "position": "IDLE"
  },
  "timestamps": {
    "created_at": "2026-01-01T00:00:00Z",
    "updated_at": "2026-01-01T00:00:00Z"
  },
  "satellite": {
    "groom": true
  }
}
```

---

## Field Specifications

| Field | Purpose |
|-------|---------|
| `name` | Project name |
| `version` | Current project version |
| `milestone` | Current milestone info |
| `phase` | Current phase info |
| `loop.position` | IDLE / PLANNING / APPLYING / UNIFYING |
| `loop.plan` | Current plan path or null |
| `timestamps` | Creation and update times |
| `satellite.groom` | Enable external system grooming |

---

## When Created

During `/paul/init` — initialized with project.

## When Updated

- After each phase transition
- After each plan completion
- During `/paul/register`

---

## External System Integration

External tools can read `paul.json` to:
- Display project status in dashboards
- Trigger actions based on loop position
- Sync with issue trackers
