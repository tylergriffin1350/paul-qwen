<purpose>
Generate structured codebase overview for context.
</purpose>

<when_to_use>
- New project onboarding
- Before research/planning
- Understanding unfamiliar codebase
</when_to_use>

<process>

<step name="analyze_structure">
1. List top-level directories
2. Identify language(s)
3. Detect framework patterns
</step>

<step name="identify_key_files">
1. Find entry points (main.ts, index.js, etc.)
2. Find config files (package.json, tsconfig.json)
3. Find test files
</step>

<step name="map_architecture">
1. Identify layers (controllers, services, models)
2. Map dependencies
3. Note patterns used
</step>

<step name="create_map">
Create `.paul/CODEBASE-MAP.md`:

```markdown
# Codebase Map

## Overview
**Languages:** {list}
**Framework:** {name}
**Structure:** {pattern}

## Key Directories

| Directory | Purpose |
|-----------|---------|
| src/ | Source code |
| tests/ | Test files |

## Key Files

| File | Purpose |
|------|---------|
| src/main.ts | Entry point |

## Architecture
{Description of architecture}
```
</step>

<step name="display_summary">
```
════════════════════════════════════════
CODEBASE MAPPED
════════════════════════════════════════

Languages: {list}
Framework: {name}
Key files: {N}

────────────────────────────────────────
Saved: .paul/CODEBASE-MAP.md
────────────────────────────────────────
```
</step>

</process>

<output>
- CODEBASE-MAP.md created
- Structure documented
- Ready for reference
</output>
