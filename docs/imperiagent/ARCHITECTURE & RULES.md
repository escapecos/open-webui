# Architecture & Rules

> **This is the master reference document for the customized Open WebUI fork.**
> Every architectural decision, Git workflow, coding pattern, development rule, and tooling convention is documented here. Consult this document whenever you're unsure how to proceed.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Repository Architecture](#2-repository-architecture)
3. [Git Fork & Branching Strategy](#3-git-fork--branching-strategy)
4. [The Change Tier System](#4-the-change-tier-system)
5. [Custom Code Directory Structure](#5-custom-code-directory-structure)
6. [Frontend Customization Patterns (Svelte)](#6-frontend-customization-patterns-svelte)
7. [Backend Customization Patterns (Python/FastAPI)](#7-backend-customization-patterns-pythonfastapi)
8. [The Strategy Ladder](#8-the-strategy-ladder)
9. [Upstream File Modification Rules](#9-upstream-file-modification-rules)
10. [Upstream Sync Workflow](#10-upstream-sync-workflow)
11. [CUSTOMIZATIONS.md — The Tracking Document](#11-customizationsmd--the-tracking-document)
12. [Cursor Rules (Automated Guardrails)](#12-cursor-rules-automated-guardrails)
13. [Cursor Skills (Guided Workflows)](#13-cursor-skills-guided-workflows)
14. [Development Workflows — End to End](#14-development-workflows--end-to-end)
15. [Deployment](#15-deployment)
16. [Quick Reference Cheat Sheet](#16-quick-reference-cheat-sheet)

---

## 1. Project Overview

This project is a **customized fork of [Open WebUI](https://github.com/open-webui/open-webui)** — an open-source web interface for interacting with LLMs. The fork is maintained with custom branding, additional features, and modified functionality while preserving the ability to merge upstream updates as the original project evolves.

### Core Principle

> **Treat the upstream codebase like a library you depend on.** You wouldn't edit `node_modules` — you'd wrap, extend, and compose. Apply that same mindset here, with the pragmatic exception that some upstream edits are unavoidable, and for those you track them meticulously.

### Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | SvelteKit, Tailwind CSS, TypeScript |
| Backend | Python, FastAPI |
| Database | SQLite / PostgreSQL (via upstream) |
| Deployment | Docker |

---

## 2. Repository Architecture

### Remotes

| Remote | URL | Purpose |
|--------|-----|---------|
| `origin` | `github.com/YOUR_USERNAME/open-webui` | Your fork — push your work here |
| `upstream` | `github.com/open-webui/open-webui` | The original project — fetch only, never push |

### Initial Setup

```bash
# 1. Fork on GitHub (via the GitHub UI)
# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/open-webui.git .

# 3. Add the upstream remote
git remote add upstream https://github.com/open-webui/open-webui.git
git fetch upstream

# 4. Create your customization branch
git checkout -b custom/main

# 5. Tag the starting point
git tag baseline/$(git describe --tags --abbrev=0 upstream/main 2>/dev/null || echo "initial")

# 6. Push custom/main to your fork
git push -u origin custom/main
```

---

## 3. Git Fork & Branching Strategy

### Branch Model

```
upstream (open-webui/open-webui)          your fork (YOUR_USERNAME/open-webui)
┌─────────────────────────┐               ┌─────────────────────────────────┐
│                         │               │                                 │
│  main ──────────────────────────────────▶  main (clean mirror)            │
│  (they push releases)   │  git fetch    │    │                            │
│                         │  upstream     │    │ merge                       │
│                         │               │    ▼                            │
│                         │               │  custom/main (production)       │
│                         │               │    │                            │
│                         │               │    ├── custom/feature/branding  │
│                         │               │    ├── custom/feature/dashboard │
│                         │               │    └── custom/release/v1.0     │
│                         │               │                                 │
└─────────────────────────┘               └─────────────────────────────────┘
```

### Branch Roles

| Branch | Purpose | Rules |
|--------|---------|-------|
| `main` | Clean mirror of upstream | **Never commit here.** Only updated via `git fetch upstream` + fast-forward merge. |
| `custom/main` | Production branch with all customizations | **Never commit directly.** Only receives merges from feature branches via PR. |
| `custom/feature/*` | Individual features or customizations | Created from `custom/main`. Merged back via PR. Deleted after merge. |
| `custom/release/*` | Stabilization before deploy (optional) | Created from `custom/main` when preparing a release. |

### Workflow Rules

- **Always branch from `custom/main`** when starting new work
- **Never commit directly to `custom/main`** — always use feature branches and PRs
- **Never commit to `main`** — it stays as a clean upstream mirror
- **Tag after each upstream merge**: `git tag baseline/vX.Y.Z`
- **Merges flow one direction**: `upstream/main` → `main` → `custom/main`

### Timeline Visualization

```
upstream:      v0.5 ─────── v0.6 ─────── v0.7 ─────── v0.8
                 │            │            │            │
main:          v0.5 ─────── v0.6 ─────── v0.7 ─────── v0.8     (clean mirror)
                 │            │            │            │
custom/main:   v0.5+C ───── v0.6+C ───── v0.7+C ───── v0.8+C   (C = customizations)
```

---

## 4. The Change Tier System

Every change to this project is classified into one of three tiers **before** any code is written. The tier determines the approach, the risk, and the tracking requirements.

### Tier 1 — Safe (New Files Only)

- **What:** Creating new files in `custom/` directories
- **Conflict risk:** None. Upstream will never touch these directories.
- **Tracking:** Listed in Tier 1 section of `docs/imperiagent/CUSTOMIZATIONS.md` (directory level)
- **Examples:** New Svelte components, new routes/pages, new backend endpoints, new static assets, new TypeScript types

### Tier 2 — Manageable (Minimal Upstream Edits)

- **What:** Small, contained edits to upstream files — typically import swaps, route registrations, or config extensions
- **Conflict risk:** Low to medium. Easy to re-apply after merges.
- **Tracking:** Each edit logged in Tier 2 section of `docs/imperiagent/CUSTOMIZATIONS.md` with file, change, reason, and date
- **Marker:** Add `<!-- CUSTOM -->` / `# CUSTOM` / `// CUSTOM` comment near the change
- **Examples:** Swapping a component import to point at your wrapper, registering a new FastAPI router, extending Tailwind config

### Tier 3 — Risky (Direct Upstream Modifications)

- **What:** Significant edits to upstream component logic, templates, or backend behavior
- **Conflict risk:** Medium to high. These are the primary pain points during merges.
- **Tracking:** Each edit logged in Tier 3 section of `docs/imperiagent/CUSTOMIZATIONS.md` with file, change, reason, conflict risk rating, and date
- **Marker:** Add `<!-- CUSTOM: [reason] -->` / `# CUSTOM: [reason]` / `// CUSTOM: [reason]` comment
- **Examples:** Modifying component rendering logic, changing API endpoint behavior, altering data models

### The Golden Rule

> **Always prefer Tier 1 > Tier 2 > Tier 3.** Before making a Tier 2 change, exhaust Tier 1 options. Before making a Tier 3 change, exhaust Tier 2 options.

---

## 5. Custom Code Directory Structure

All new code goes in `custom/` subdirectories within the existing project structure. These directories are ours — upstream will never create them, so they never conflict.

```
src/
  lib/
    components/
      chat/                  ← upstream
      common/                ← upstream
      custom/                ← OURS
        branding/            ← logos, footer, theme components
        features/            ← new feature components
        wrappers/            ← wrapper components around upstream
        overrides/           ← copied upstream components (Parallel Component pattern)
        styles/              ← shared custom CSS/Tailwind
    types/
      custom/                ← OURS — TypeScript type definitions
  routes/
    (app)/
      custom/                ← OURS — new pages and routes
        dashboard/
          +page.svelte
        settings/
          +page.svelte

backend/
  apps/
    custom/                  ← OURS
      routers/               ← FastAPI routers
      models/                ← Database models
      utils/                 ← Utility functions
      __init__.py

static/
  custom/                    ← OURS — branding assets
    logo.svg
    favicon.png
    fonts/
```

---

## 6. Frontend Customization Patterns (Svelte)

### Pattern A: New Component (Tier 1)

Create entirely new components in `src/lib/components/custom/`. No upstream files touched.

```svelte
<!-- src/lib/components/custom/features/TenderDashboard.svelte -->
<script>
  // entirely new component
</script>
<div class="tender-dashboard">
  ...
</div>
```

### Pattern B: Wrapper Component (Tier 1 + Tier 2 import swap)

Wrap an upstream component to add/modify behavior around it. The only upstream edit is swapping the import in the parent file.

```svelte
<!-- src/lib/components/custom/wrappers/EnhancedChat.svelte -->
<script>
  import OriginalChat from '$lib/components/chat/Chat.svelte';
</script>
<div class="custom-wrapper">
  <MyCustomSidebar />
  <OriginalChat {...$$restProps} />
</div>
```

**Upstream edit (Tier 2):** In the parent file, change:
```diff
- import Chat from '$lib/components/chat/Chat.svelte';
+ import Chat from '$lib/components/custom/wrappers/EnhancedChat.svelte'; // CUSTOM: custom sidebar
```

### Pattern C: Parallel Component / Copy + Modify (Tier 1 + Tier 2 import swap)

When wrapping isn't enough, copy the upstream component to your overrides directory and modify the copy.

```
src/lib/components/custom/overrides/CustomSidebar.svelte  ← modified copy
```

**Warning:** This copy will NOT receive upstream updates automatically. During every upstream merge, you must manually diff the original against the new version and port relevant changes. Document:
- The upstream commit hash the copy was based on
- Mark as **HIGH** conflict risk in `docs/imperiagent/CUSTOMIZATIONS.md`

### Pattern D: Slot Injection (Tier 2)

If an upstream component has `<slot>` elements, pass custom content through without modifying the component. If it doesn't, adding a `<slot>` is a small, mergeable Tier 2 edit.

### Pattern E: Direct Edit (Tier 3 — Last Resort)

When all other patterns fail:
- Add `<!-- CUSTOM: [reason] -->` above your changes
- Keep additions contiguous (don't scatter edits throughout the file)
- Log in `docs/imperiagent/CUSTOMIZATIONS.md` with conflict risk

### Styling Rules

- Extend `tailwind.config.js` rather than scattering inline overrides
- Use `custom-` prefix for all custom CSS classes to avoid collisions
- Put shared custom styles in `src/lib/components/custom/styles/`

---

## 7. Backend Customization Patterns (Python/FastAPI)

### Adding New Endpoints

Create routers in `backend/apps/custom/routers/`:

```python
# backend/apps/custom/routers/my_feature.py
from fastapi import APIRouter, Depends

router = APIRouter(prefix="/api/custom/my-feature", tags=["custom"])

@router.get("/")
async def get_my_feature():
    ...
```

Register in the main app with a single import line (Tier 2 edit).

### Adding New Models

Create in `backend/apps/custom/models/`. Use foreign keys to reference upstream tables — avoid modifying upstream model definitions.

### Modifying Upstream Endpoints

In order of preference:
1. **Middleware/Hooks** — custom middleware in `backend/apps/custom/` that intercepts requests/responses
2. **New endpoint that wraps upstream** — create a custom endpoint that calls the upstream logic with modifications
3. **Direct edit** — Tier 3, mark with `# CUSTOM: [reason]`, log in `docs/imperiagent/CUSTOMIZATIONS.md`

### Custom Utilities

Place in `backend/apps/custom/utils/`. Import from there rather than adding functions to upstream utility files.

---

## 8. The Strategy Ladder

When customizing existing functionality, work through this decision tree **in order**. Stop at the first strategy that works.

### Frontend Strategy Ladder

| Level | Strategy | Tier Cost | Conflict Risk | Best For |
|-------|----------|-----------|---------------|----------|
| 1 | Admin Settings / Env Vars | None | None | Branding, model config, basic settings |
| 2 | CSS / Tailwind Extension | Tier 1 | None | Visual/styling changes |
| 3 | Wrapper Component | Tier 1 + one Tier 2 | Low | Adding UI around existing components |
| 4 | Parallel Component (copy + modify) | Tier 1 + one Tier 2 | **High** | Extensive component rewrites |
| 5 | Slot Injection | Small Tier 2 | Low-Medium | Injecting content inside upstream components |
| 6 | Direct Edit | Tier 3 | Medium-High | When nothing else works |

### Backend Strategy Ladder

| Level | Strategy | Tier Cost | Conflict Risk | Best For |
|-------|----------|-----------|---------------|----------|
| 1 | Configuration / Env Vars | None | None | Feature flags, connection strings |
| 2 | Custom Middleware | Tier 1 + one Tier 2 | Low | Request/response interception |
| 3 | Wrapper Endpoint | Tier 1 | None | Modified API behavior |
| 4 | Direct Edit | Tier 3 | Medium-High | When nothing else works |

---

## 9. Upstream File Modification Rules

### Before Editing Any Upstream File

1. **Confirm it's upstream.** Files not in `custom/` directories are likely upstream.
2. **Exhaust alternatives.** Can you use a wrapper, new file, config, or Tailwind extension instead?
3. **Determine the minimum edit.** Strip away anything that isn't strictly necessary.

### When Editing Is Unavoidable

1. **Ensure you're on a feature branch** (`custom/feature/*`). Never edit upstream files on `custom/main`.
2. **Add marker comments** at the point of change:
   - Svelte/HTML: `<!-- CUSTOM: [brief reason] -->`
   - Python: `# CUSTOM: [brief reason]`
   - JavaScript/TypeScript: `// CUSTOM: [brief reason]`
3. **Prefer adding lines over modifying lines.** Additions are easier to merge than modifications.
4. **Keep changes contiguous.** Don't scatter edits throughout the file.
5. **Update `docs/imperiagent/CUSTOMIZATIONS.md` immediately** — not later, not "when you get around to it."

### Files That Commonly Need Tier 2 Edits

These are expected and acceptable. Document them but don't over-agonize:

- Main app entry/layout files (route registration, import swaps)
- `tailwind.config.js` (theme extensions)
- Main FastAPI app file (router registration)
- `package.json` / `requirements.txt` (new dependencies)

---

## 10. Upstream Sync Workflow

Perform this workflow when a new upstream release is available, or on a regular cadence (recommended: per release, or at least monthly).

### Step 1: Prepare

1. Read `docs/imperiagent/CUSTOMIZATIONS.md` — review all Tier 2 and Tier 3 entries. These are your expected conflict points.
2. Check upstream release notes — understand what changed.
3. Ensure your working tree is clean — commit or stash all current work.
4. Run the application and verify it works before starting.

### Step 2: Update the Clean Mirror

```bash
git fetch upstream
git checkout main
git merge upstream/main
```

This should always be a fast-forward. If it's not, something was committed to `main` by mistake — investigate before continuing.

### Step 3: Create a Merge Branch

```bash
git checkout custom/main
git checkout -b custom/merge-upstream-vX.Y.Z
git merge main
```

### Step 4: Resolve Conflicts

Work through conflicts in this order:

1. **Tier 1 files (`custom/` directories):** Should have zero conflicts. If they do, investigate.
2. **Tier 2 files (import swaps, registrations):** Quick to resolve. Re-apply your import swap or registration line.
3. **Tier 3 files (direct edits):** Use `docs/imperiagent/CUSTOMIZATIONS.md` as your guide:
   - Accept the upstream version first
   - Re-apply your custom changes on top
   - Update `CUSTOM` markers if surrounding code changed

### Step 5: Test

1. Build the frontend: `npm run build`
2. Run the backend
3. Test all custom features from `docs/imperiagent/CUSTOMIZATIONS.md`
4. Test core Open WebUI functionality (chat, settings, model management)

### Step 6: Finalize

1. Update `docs/imperiagent/CUSTOMIZATIONS.md` baseline section with new upstream version and date
2. Commit and merge into `custom/main` via PR
3. Tag: `git tag baseline/vX.Y.Z`

### Step 7: Post-Merge Review

Check if any Tier 3 changes are now unnecessary because upstream added similar functionality. If so, remove your custom code and update `docs/imperiagent/CUSTOMIZATIONS.md`.

---

## 11. CUSTOMIZATIONS.md — The Tracking Document

`docs/imperiagent/CUSTOMIZATIONS.md` is the **single source of truth** for all changes made to upstream files.

### Purpose

- Maps every non-Tier-1 change for conflict resolution during merges
- Provides a quick audit of your divergence from upstream
- Guides the sync workflow by listing exactly which files will conflict

### Structure

| Section | What it tracks |
|---------|---------------|
| **Baseline** | Current upstream version, commit hash, last merge date |
| **Tier 1 — New Files** | Custom directories and their purpose |
| **Tier 2 — Minimal Edits** | File, change, reason, date |
| **Tier 3 — Direct Modifications** | File, change, reason, conflict risk, date |
| **Removed Customizations** | Previously removed changes and why |

### Rules

- **Update immediately** when making a Tier 2 or Tier 3 change — not later
- **Never delete rows** — mark removed customizations as REMOVED with the date
- **Review before every merge** — this is your conflict resolution guide
- **Update baseline** after every successful upstream merge

### Conflict Risk Ratings

| Rating | Meaning |
|--------|---------|
| **LOW** | Added a single import line or registered a new route |
| **MEDIUM** | Modified a few lines in an upstream component or config |
| **HIGH** | Significant changes to upstream component logic, or a Parallel Component copy |

---

## 12. Cursor Rules (Automated Guardrails)

Rules are `.mdc` files in `.cursor/rules/`. They activate automatically based on their scope and provide guidance to the AI agent during development.

### Always-Active Rules

| Rule | File | What It Does |
|------|------|-------------|
| **Project Conventions** | `open-webui-project.mdc` | Enforces the Tier system, `custom/` directory conventions, and the "before editing" checklist on every interaction |
| **Git Workflow** | `git-workflow.mdc` | Enforces the branching model — remotes, branch roles, and merge direction |
| **Upstream Guard** | `upstream-guard.mdc` | Triggers a checkpoint before any upstream file edit — prompts for justification and alternatives |
| **Override Patterns** | `feature-override-patterns.mdc` | Keeps the Strategy Ladder visible and warns about Parallel Component risks |

### File-Specific Rules

| Rule | File | Activates When |
|------|------|---------------|
| **Svelte Patterns** | `svelte-customization.mdc` | Any `.svelte` file is open — guides wrapper/slot/override patterns |
| **Python Backend** | `python-backend.mdc` | Any `backend/**/*.py` file is open — guides router, model, and utility patterns |
| **Tracking Format** | `customization-tracking.mdc` | `docs/imperiagent/CUSTOMIZATIONS.md` is open — ensures correct format and update discipline |

---

## 13. Cursor Skills (Guided Workflows)

Skills are `SKILL.md` files in `.cursor/skills/`. They act as interactive step-by-step guides ("sub-agents") that you invoke when starting a specific type of work.

### Available Skills

| Skill | Directory | When to Use | Invoke With |
|-------|-----------|-------------|-------------|
| **New Custom Component** | `new-custom-component/` | Adding new features, pages, endpoints | *"Use the `new-custom-component` skill"* |
| **Customize Existing Feature** | `customize-existing-feature/` | Modifying how an existing feature works | *"Use the `customize-existing-feature` skill"* |
| **Modify Upstream** | `modify-upstream/` | Making a necessary Tier 2/3 edit to an upstream file | *"Use the `modify-upstream` skill"* |
| **Sync Upstream** | `sync-upstream/` | Pulling updates from the original Open WebUI repo | *"Use the `sync-upstream` skill"* |

### Skill: New Custom Component

**Steps:** Branch → Determine scope → Plan file locations in `custom/` → Check upstream integration points → Create component → Update tracking → Verify isolation → Push & PR

**Key principle:** Everything lives in `custom/` directories. The only upstream edits should be import swaps to wire your new component in.

### Skill: Customize Existing Feature

**Steps:** Branch → Map the existing implementation (route → components → stores → API → backend) → Define desired vs. current behavior → Walk the Strategy Ladder → Plan implementation → Build → Update tracking → Verify reversibility → Push & PR

**Key principle:** Understand the full chain before choosing where to intervene. Always use the least invasive strategy that works.

### Skill: Modify Upstream

**Steps:** Verify feature branch → Justify the edit → Classify (Tier 2 or 3) → Make minimal change with markers → Update `docs/imperiagent/CUSTOMIZATIONS.md` → Verify

**Key principle:** This skill is usually invoked as a sub-step within the other skills. It focuses purely on the mechanics of safely editing an upstream file.

### Skill: Sync Upstream

**Steps:** Review `docs/imperiagent/CUSTOMIZATIONS.md` → Fast-forward `main` from upstream → Create merge branch → Resolve conflicts by tier → Test → Update baseline and tag → Post-merge review

**Key principle:** Never merge directly into `custom/main`. Use a dedicated merge branch. Resolve Tier 1 first (should be zero conflicts), then Tier 2, then Tier 3.

---

## 14. Development Workflows — End to End

### Workflow A: Adding a Brand-New Feature

> *Example: "I want to add a custom analytics dashboard"*

```
You:     "Add a custom analytics dashboard — use the new-custom-component skill"
AI:      Follows the skill step by step:

Step 1:  git checkout -b custom/feature/analytics-dashboard custom/main
Step 2:  Scope: full-stack (Svelte + FastAPI + new route)
Step 3:  Plan files:
           src/lib/components/custom/analytics/Dashboard.svelte
           src/lib/components/custom/analytics/Chart.svelte
           src/routes/(app)/custom/analytics/+page.svelte
           backend/apps/custom/routers/analytics.py
Step 4:  Integration: needs sidebar link → identify sidebar file → plan Tier 2 import
Step 5:  Build all components
Step 6:  Update docs/imperiagent/CUSTOMIZATIONS.md (sidebar import = Tier 2, LOW risk)
Step 7:  Verify: deleting custom/ + reverting sidebar import = original app works
Step 8:  git push → PR into custom/main
```

### Workflow B: Customizing Existing Functionality

> *Example: "I want to change how the chat input behaves"*

```
You:     "Customize the chat input — use the customize-existing-feature skill"
AI:      Follows the skill step by step:

Step 1:  git checkout -b custom/feature/chat-input-redesign custom/main
Step 2:  Map: route → Chat.svelte → MessageInput.svelte → stores → API
Step 3:  Define: currently does X, should do Y, Z stays the same
Step 4:  Strategy Ladder:
           Level 1 (config)? No.
           Level 2 (CSS)? No, behavior change needed.
           Level 3 (wrapper)? Yes — wrap MessageInput with custom logic.
Step 5:  Plan: 1 new wrapper file (Tier 1), 1 import swap in Chat.svelte (Tier 2)
Step 6:  Build wrapper, swap import
Step 7:  Update docs/imperiagent/CUSTOMIZATIONS.md
Step 8:  Verify reversibility
Step 9:  git push → PR into custom/main
```

### Workflow C: Editing an Upstream File

> *Example: "I need to add a field to the user settings model"*

```
You:     "I need to modify the user model — use the modify-upstream skill"
AI:      Follows the skill step by step:

Step 0:  Confirm on custom/feature/* branch
Step 1:  Justify: Can't use Tier 1 — foreign keys don't work for modifying an existing table
Step 2:  Classify: Tier 3 (modifying upstream model)
Step 3:  Add field with # CUSTOM: custom user preferences marker
Step 4:  Update docs/imperiagent/CUSTOMIZATIONS.md: file, change, reason, MEDIUM risk
Step 5:  Verify: builds, marker present, docs/imperiagent/CUSTOMIZATIONS.md updated
```

### Workflow D: Syncing Upstream Updates

> *Example: "Open WebUI v0.7 is out"*

```
You:     "Sync upstream to v0.7 — use the sync-upstream skill"
AI:      Follows the skill step by step:

Step 1:  Review docs/imperiagent/CUSTOMIZATIONS.md — 3 Tier 2 edits, 1 Tier 3 edit expected
Step 2:  git fetch upstream → git checkout main → git merge upstream/main (fast-forward)
Step 3:  git checkout custom/main → git checkout -b custom/merge-upstream-v0.7 → git merge main
Step 4:  Resolve conflicts:
           Tier 1 (custom/): 0 conflicts ✓
           Tier 2 (import swaps): re-apply 3 import lines ✓
           Tier 3 (user model): accept upstream, re-add custom field ✓
Step 5:  npm run build, test custom features, test core features
Step 6:  Update docs/imperiagent/CUSTOMIZATIONS.md baseline, merge PR, git tag baseline/v0.7
Step 7:  Review: did v0.7 add anything that makes our Tier 3 change unnecessary?
```

---

## 15. Deployment

You deploy from `custom/main` (or from a `custom/release/*` branch if you use a stabilization step).

This branch always contains the complete application: upstream code + all your customizations.

### Docker Deployment

The standard Open WebUI Docker build process applies, run from `custom/main`:

```bash
git checkout custom/main
docker build -t my-custom-openwebui .
docker run -d -p 3000:8080 my-custom-openwebui
```

### Version Tagging

Use baseline tags combined with your own version scheme:

```
baseline/v0.5     ← upstream version you're based on
custom/v1.0.0     ← your release version
custom/v1.1.0     ← your next release
baseline/v0.6     ← after syncing upstream
custom/v1.2.0     ← your release on top of upstream v0.6
```

---

## 16. Quick Reference Cheat Sheet

### Starting New Work

```bash
git checkout custom/main
git pull origin custom/main
git checkout -b custom/feature/{name}
```

### Deciding How to Make a Change

```
Is it a NEW feature?           → Skill: new-custom-component
Is it CHANGING existing?       → Skill: customize-existing-feature
Must you EDIT upstream?        → Skill: modify-upstream
Is it SYNC time?               → Skill: sync-upstream
```

### The Tier Checklist

```
Before any change, ask:
  □ Can I do this with admin settings / env vars?         → No code change needed
  □ Can I do this in a new file in custom/?               → Tier 1
  □ Can I wrap it with a one-line import swap?             → Tier 1 + Tier 2
  □ Must I edit upstream logic?                            → Tier 3 (justify it)
```

### Marker Comments

```
Svelte/HTML:   <!-- CUSTOM: [reason] -->
Python:        # CUSTOM: [reason]
JS/TS:         // CUSTOM: [reason]
```

### Key Files

| File | Purpose |
|------|---------|
| `docs/imperiagent/CUSTOMIZATIONS.md` | Tracks all upstream edits — single source of truth |
| `docs/imperiagent/ARCHITECTURE & RULES.md` | This document — the master reference |
| `.cursor/rules/*.mdc` | Automated guardrails active during development |
| `.cursor/skills/*/SKILL.md` | Step-by-step workflow guides |

---

*Last updated: February 20, 2026*
