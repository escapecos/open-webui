---
name: modify-upstream
description: Guided workflow for safely modifying upstream Open WebUI files. Use when a Tier 2 or Tier 3 change to an upstream file is necessary.
---

# Modify Upstream File Safely

Use this workflow whenever you need to edit a file that is part of the original Open WebUI codebase.

## Step 0: Ensure You're on a Feature Branch

This skill is typically invoked as part of the `new-custom-component` or `customize-existing-feature` workflows, which already create a feature branch. If you're not on a `custom/feature/*` branch, create one now:

```bash
git checkout -b custom/feature/{feature-name} custom/main
```

Never edit upstream files directly on `custom/main`.

## Step 1: Justify the Edit

Before proceeding, confirm:
1. **Why can't this be a Tier 1 change?** (new file, wrapper component, config)
2. **What is the specific upstream file** that needs editing?
3. **What is the minimum change** required?

If a Tier 1 alternative exists, stop here and use that instead.

## Step 2: Classify the Change

- **Tier 2** (import swap, route registration, adding a slot, config extension): Proceed with normal caution.
- **Tier 3** (modifying component logic, changing templates, altering backend behavior): Requires extra care. Consider one more time if a wrapper/override pattern could work.

## Step 3: Make the Change

1. Read the current upstream file to understand the full context
2. Make the smallest possible edit
3. Add marker comments:
   - Svelte/HTML: `<!-- CUSTOM: [brief reason] -->`
   - Python: `# CUSTOM: [brief reason]`
   - JS/TS: `// CUSTOM: [brief reason]`
4. Prefer adding new lines over modifying existing ones
5. Keep your additions contiguous — don't scatter changes throughout the file

## Step 4: Update docs/imperiagent/CUSTOMIZATIONS.md

Add an entry immediately with the following columns:

| File | Change | Why | Conflict Risk |
|------|--------|-----|---------------|

## Step 5: Verify

1. Does the application still build and run correctly?
2. Is the change clearly marked with CUSTOM comments?
3. Is `docs/imperiagent/CUSTOMIZATIONS.md` updated?
4. Could a future developer understand what was changed and why by reading the markers and tracking doc?
