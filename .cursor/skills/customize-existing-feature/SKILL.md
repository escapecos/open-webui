---
name: customize-existing-feature
description: Guided workflow for customizing existing Open WebUI functionality. Use when you want to change how an existing feature looks, behaves, or works — including layout changes, data flow modifications, adding fields, altering business logic, or restyling.
---

# Customize Existing Feature

Use this workflow when you want to modify how an existing Open WebUI feature works. This is different from adding something new (use `new-custom-component`) or making a quick upstream edit (use `modify-upstream`).

## Step 1: Create a Feature Branch

Before any code changes, branch from `custom/main`:

```bash
git checkout custom/main
git pull origin custom/main
git checkout -b custom/feature/{feature-name}
```

All work happens on this branch. It will be merged into `custom/main` via PR when complete.

## Step 2: Map the Existing Implementation

Before writing any code, understand what you're working with:

1. **Identify the entry point** — which route/page renders this feature?
2. **Trace the component tree** — which Svelte components are involved? List them from page down to leaf.
3. **Trace the data flow** — where does the data come from? (API endpoint → store → component)
4. **Identify the backend** — which API endpoints, models, and database tables support this feature?
5. **List all files involved** — create a checklist of every file in the chain.

Document this mapping before proceeding. It prevents surprises mid-implementation.

## Step 3: Define the Desired Change

Clearly state:
1. **What currently happens** (current behavior)
2. **What should happen instead** (desired behavior)
3. **What stays the same** (unchanged behavior you must not break)

## Step 4: Choose a Strategy

Work through this decision tree in order. Stop at the first strategy that works:

### Level 1 — Configuration (zero code changes)
- Can this be achieved with Open WebUI **admin settings** or **environment variables**?
- Check the admin panel and the `.env` / `docker-compose` configuration options first.
- If yes → done. No files to edit.

### Level 2 — CSS/Theme Override (Tier 1)
- Is this purely a visual/styling change?
- If yes → extend `tailwind.config.js` or add custom styles in `src/lib/components/custom/styles/`.
- Tier 2 cost: one config file edit at most.

### Level 3 — Wrapper Component (Tier 1 + one Tier 2 import swap)
- Can you wrap the existing component and add/modify behavior around it?
- Create a wrapper in `src/lib/components/custom/wrappers/` that imports the original.
- Swap the import in the parent (one-line Tier 2 edit).
- Best for: adding UI around an existing component, intercepting props, conditional rendering.

### Level 4 — Parallel Component (Tier 1 + one Tier 2 import swap)
- Is the change so extensive that wrapping doesn't work?
- Copy the upstream component to `src/lib/components/custom/overrides/` and modify the copy.
- Swap the import in the parent (Tier 2 edit).
- Trade-off: your copy won't get upstream updates automatically — you must manually sync changes to this file during upstream merges. Document this clearly.

### Level 5 — Slot Injection (small Tier 2 edit)
- Does the upstream component use Svelte `<slot>` elements?
- If yes → pass your custom content through the slot from the parent.
- If no → consider adding a `<slot>` to the upstream component (small, mergeable Tier 2 edit) and injecting from the parent.

### Level 6 — Direct Edit (Tier 3)
- Last resort. Edit the upstream component directly.
- Follow the `modify-upstream` skill for the mechanics.
- Mark all changes with `<!-- CUSTOM: [reason] -->`.

### Backend Strategy (same priority order)
1. **Configuration** → environment variables, admin settings
2. **Middleware/Hooks** → add custom middleware in `backend/apps/custom/` that intercepts requests/responses
3. **New endpoint + frontend redirect** → create a custom endpoint that wraps the upstream one with modified behavior
4. **Direct edit** → modify the upstream endpoint (Tier 3, use `modify-upstream` skill)

## Step 5: Plan the Implementation

Before writing code, list:
1. **New files to create** (Tier 1) — these are safe
2. **Upstream files to edit** (Tier 2/3) — these need tracking
3. **Expected Tier 2 edits** — list each file and the specific change (usually import swaps)
4. **Expected Tier 3 edits** — list each file, the change, and the conflict risk

Confirm this plan before proceeding.

## Step 6: Implement

1. Create all Tier 1 files first (new components, wrappers, utilities)
2. Make Tier 2 edits (import swaps, route registrations)
3. Make Tier 3 edits if unavoidable (with `CUSTOM` markers)
4. Test that the customized behavior works as expected
5. Test that unchanged behavior is not broken

## Step 7: Update Tracking

1. Update `docs/imperiagent/CUSTOMIZATIONS.md` with all Tier 2 and Tier 3 entries
2. If you used **Level 4 (Parallel Component)**, add a special note in Tier 3:
   - Mark conflict risk as **HIGH**
   - Note that this file needs manual sync during upstream merges
   - Record the upstream commit hash the copy was based on

## Step 8: Verify Reversibility

Answer these questions:
- If you removed all `custom/` files and reverted the documented Tier 2/3 edits, would the original feature work exactly as before?
- Is every upstream edit documented in `docs/imperiagent/CUSTOMIZATIONS.md`?
- Are all `CUSTOM` markers in place?

If yes, the customization is clean.

## Step 9: Merge

1. Push the feature branch: `git push -u origin custom/feature/{feature-name}`
2. Create a PR targeting `custom/main` in your fork
3. Review the diff — confirm only expected files are changed and all Tier 2/3 edits are documented
4. Merge the PR
