---
name: paul/register
description: Register PAUL satellite manifest (internal)
---

<objective>
Register PAUL satellite manifest for external system discovery.

**Internal command** - used by the framework for paul.json management.
</objective>

<execution_context>
@./.qwen/paul-framework/workflows/register-manifest.md
</execution_context>

<context>
@.paul/paul.json (if exists)
@.paul/STATE.md
</context>

<process>
Follow workflow: @./.qwen/paul-framework/workflows/register-manifest.md

1. Check/create paul.json manifest
2. Sync with STATE.md
3. Update timestamps
</process>

<success_criteria>
- [ ] paul.json synced
- [ ] Manifest registered
</success_criteria>
