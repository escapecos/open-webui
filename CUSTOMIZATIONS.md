# Customizations Tracker

> **This file is the single source of truth for all changes made to upstream Open WebUI files.**
> Review this document before every upstream merge. Update it the moment you make a Tier 2 or Tier 3 change.

## Baseline

| Field | Value |
|-------|-------|
| Upstream repo | https://github.com/open-webui/open-webui |
| Upstream version | v0.8.3 |
| Upstream commit | b8112d72b95e480f946f0688bed29321b61e65af |
| Last merged | 2026-02-20 (initial fork) |

---

## Tier 1 — New Files (no conflict risk)

These directories contain only custom code. Upstream will never touch them.

| Directory | Purpose |
|-----------|---------|
| `src/lib/components/custom/` | Custom Svelte components (branding, features, wrappers) |
| `src/routes/(app)/custom/` | Custom pages and routes |
| `backend/apps/custom/` | Custom Python backend modules (routers, models, utils) |
| `static/custom/` | Custom branding assets (logos, fonts, icons) |
| `src/lib/types/custom/` | Custom TypeScript type definitions |

---

## Tier 2 — Minimal Upstream Edits

Small, contained changes to upstream files (import swaps, route registrations, config extensions).

| File | Change | Why | Date |
|------|--------|-----|------|
| *(no entries yet)* | | | |

---

## Tier 3 — Direct Upstream Modifications

Significant edits to upstream component logic or templates. These are the primary conflict risk during merges.

| File | Change | Why | Conflict Risk | Date |
|------|--------|-----|---------------|------|
| *(no entries yet)* | | | | |

---

## Removed Customizations

Track customizations that were removed (e.g., upstream added equivalent functionality).

| File | Original Change | Reason for Removal | Date Removed |
|------|----------------|---------------------|--------------|
| *(no entries yet)* | | | |
