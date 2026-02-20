---
name: sync-upstream
description: Guided workflow for merging upstream Open WebUI updates into the customized fork. Use when a new upstream release is available or it's time for a periodic sync.
---

# Sync Upstream Updates

Use this workflow to safely merge new upstream Open WebUI changes into your fork.

## Step 1: Preparation

1. **Read `docs/imperiagent/CUSTOMIZATIONS.md`** — review all Tier 2 and Tier 3 entries. These are your expected conflict points.
2. **Check upstream release notes** — understand what changed in the new version.
3. **Ensure your working tree is clean** — commit or stash all current work.
4. **Run the application** and verify it works before starting the merge.

## Step 2: Update the Clean Mirror

First, bring your `main` branch up to date with upstream:

```bash
git fetch upstream
git checkout main
git merge upstream/main
```

This should always be a fast-forward (no conflicts). If it's not, something was committed to `main` by mistake — investigate before continuing.

## Step 3: Create a Merge Branch

Never merge directly into `custom/main`. Use a dedicated merge branch:

```bash
git checkout custom/main
git checkout -b custom/merge-upstream-vX.Y.Z
git merge main
```

## Step 4: Resolve Conflicts

Work through conflicts in this order:

1. **Tier 1 files (custom/ directories):** Should have zero conflicts. If they do, something unexpected happened — investigate.
2. **Tier 2 files (import swaps, registrations):** Quick to resolve. Re-apply your import swap or registration line.
3. **Tier 3 files (direct edits):** Use `docs/imperiagent/CUSTOMIZATIONS.md` as your guide. For each conflicting file:
   - Accept the upstream version first
   - Re-apply your custom changes on top, guided by your documentation
   - Update the `<!-- CUSTOM -->` markers if the surrounding code changed

## Step 5: Test

1. Build the frontend: `npm run build`
2. Run the backend
3. Test all custom features listed in `docs/imperiagent/CUSTOMIZATIONS.md`
4. Test core Open WebUI functionality (chat, settings, model management)

## Step 6: Finalize

1. Update `docs/imperiagent/CUSTOMIZATIONS.md` baseline section with the new upstream version and today's date
2. Commit and merge into `custom/main` via PR
3. Tag: `git tag baseline/vX.Y.Z`

## Step 7: Post-Merge Review

Check if any of your Tier 3 changes are now unnecessary because upstream added similar functionality. If so, remove your custom code and update `docs/imperiagent/CUSTOMIZATIONS.md`.
