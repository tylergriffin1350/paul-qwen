<purpose>
Register/update satellite manifest for external system discovery.
</purpose>

<when_to_use>
- After STATE.md changes
- During init
- External system sync
</when_to_use>

<process>

<step name="check_manifest">
1. Check if `.paul/paul.json` exists
2. If not: create from template
3. If exists: read current state
</step>

<step name="sync_with_state">
1. Read STATE.md
2. Update paul.json:
   - phase.number
   - phase.name
   - phase.status
   - loop.plan
   - loop.position
   - timestamps.updated_at
</step>

<step name="write_manifest">
Write updated `.paul/paul.json`:

```json
{
  "name": "{project-name}",
  "phase": {
    "number": {N},
    "name": "{phase-name}",
    "status": "{status}"
  },
  "loop": {
    "plan": "{plan-path or null}",
    "position": "{position}"
  },
  "timestamps": {
    "updated_at": "{ISO timestamp}"
  }
}
```
</step>

</process>

<output>
- paul.json synced
- Manifest registered
</output>
