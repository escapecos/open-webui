---
name: new-custom-component
description: Guided workflow for adding a new custom component or feature to the Open WebUI fork. Use when creating new UI components, pages, backend endpoints, or features.
---

# Add New Custom Component / Feature

Follow this workflow when adding anything new to the project.

## Step 1: Create a Feature Branch

Before any code changes, branch from `custom/main`:

```bash
git checkout custom/main
git pull origin custom/main
git checkout -b custom/feature/{feature-name}
```

All work happens on this branch. It will be merged into `custom/main` via PR when complete.

## Step 2: Determine Scope

Ask the developer:
1. Is this a **frontend component**, a **backend endpoint**, a **new page/route**, or a **full-stack feature**?
2. Does it need to interact with any existing upstream components? If so, which ones?
3. Does it need new database models/tables?

## Step 3: Plan File Locations

Based on scope, plan where files will go:

- **Svelte components** → `src/lib/components/custom/{feature-name}/`
- **Pages/routes** → `src/routes/(app)/custom/{feature-name}/`
- **Backend routers** → `backend/apps/custom/routers/{feature_name}.py`
- **Backend models** → `backend/apps/custom/models/{feature_name}.py`
- **Backend utils** → `backend/apps/custom/utils/{feature_name}.py`
- **Static assets** → `static/custom/{feature-name}/`
- **Shared types** → `src/lib/types/custom/{feature-name}.ts`

All paths must be inside `custom/` directories.

## Step 4: Check for Upstream Integration Points

If the new feature needs to appear in existing UI (sidebar, nav, settings):
1. Identify the upstream file that renders that area
2. Determine the minimal Tier 2 edit needed (usually an import + one line to render)
3. Plan a wrapper component if the integration is complex
4. Note the Tier 2 edit for `docs/imperiagent/CUSTOMIZATIONS.md`

## Step 5: Create the Component

1. Create all new files in the planned `custom/` locations
2. Follow project Svelte/Python conventions
3. If upstream files need editing, make the minimum change and add `<!-- CUSTOM -->` or `# CUSTOM` markers

## Step 6: Update Tracking

1. If any upstream files were touched, update `docs/imperiagent/CUSTOMIZATIONS.md`
2. Add Tier 2/3 entries with file path, change description, reason, and conflict risk

## Step 7: Verify Isolation

Run a self-check:
- Could this feature be cleanly removed by deleting the `custom/` files and reverting the documented Tier 2 edits?
- If yes, the isolation is good. If no, reconsider the approach.

## Step 8: Merge

1. Push the feature branch: `git push -u origin custom/feature/{feature-name}`
2. Create a PR targeting `custom/main` in your fork
3. Review the diff — confirm only expected files are changed
4. Merge the PR
