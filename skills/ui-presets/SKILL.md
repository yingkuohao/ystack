---
name: ui-presets
description: Design and build polished web pages, mobile app prototypes, dashboards, and UI components using a shared Apple-refined base plus scenario-specific presets (Consumer Liquid Glass, Coaching Editorial, Ops Workbench, Training Arena). Use whenever the user asks to design, generate, refine, or review web apps, mobile interfaces, prototypes, HTML/CSS/React layouts, or UI components.
---

# Multi-Scenario UI Design System

This skill pairs a shared Apple-inspired craftsmanship baseline (4px/8px spacing, crisp typography, restrained semantics, responsive ergonomics) with scenario-specific visual presets so one skill can serve multiple product domains without forcing a single look everywhere.

## When to Use

- Designing or coding web pages, mobile prototypes, dashboards, training/review sandboxes, or internal workbenches
- Refactoring existing UI code to look more cohesive, legible, and domain-appropriate
- Providing UI/UX critique, layout specs, or design tokens

## Preset Routing (Pick One Default First)

Choose the primary preset based on the user's product context before writing code or specs:

1. **Consumer Liquid Glass** (`references/consumer-glass.md`): Personal apps, schedules, lifestyle tools, AI companions, and showcase pages. Uses `#F5F5F7` / `#0B0B0F` canvas and selective translucent glass on floating bars, docks, and modals.
2. **Coaching Editorial** (`references/coaching-editorial.md`): Training camps, case studies, sparring/roleplay sandboxes, assessments, and structured learning reports. Uses cool slate-blue canvas, warm amber/gold merit badges, teal primary CTAs, and role-colored dialogue bubbles.
3. **Ops Workbench** (`references/ops-workbench.md`): High-density consoles, triage queues, analytics tables, and multi-panel tools. Uses crisp 1px hairline borders, tight spacing, `tabular-nums`, and semantic status pills.
4. **Training Arena** (`references/training-arena.md`): Mobile training arenas, roleplay sparring, scored practice modules, and learner course maps. The finalized house style for training products: light gray-blue canvas `#EEF1F6`, white rounded cards as containers with clean list rows as content, teal `#0891B2` full-width CTAs, four-color pastel icon tiles, and status pills (not-started gray, in-progress amber, done green).

If the user does not specify a scenario, default to **Consumer Liquid Glass** for mobile/personal flows, **Training Arena** for learner-facing training/practice flows, and **Coaching Editorial** for case-study review/evaluation flows, then note the active preset briefly.

## Shared Baseline Rules

- Follow a **4px / 8px spacing grid** (8, 12, 16, 20, 24, 32, 48) and keep a minimum **44px x 44px** touch target on primary mobile controls.
- Use system sans with CJK support (`-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif`) and `font-variant-numeric: tabular-nums` for scores, timers, counters, and tables.
- Keep body text at **14px-16px** (or **13px-14px** only inside dense tables/sidebars) with clear line height (`1.5-1.6`).
- Attach smooth transitions (`cubic-bezier(0.22, 1, 0.36, 1)`, `200ms-300ms`) and pressed feedback (`scale(0.98)`).
- Avoid neon rainbow gradients, cluttered icon walls, and unrequested glass overlays behind long-form reading blocks.

## Refinement Workflow

1. Identify the scenario preset and read its matching file under `references/`.
2. Lock layout skeleton, card hierarchy, and semantic colors first; add motion and polish second.
3. Verify contrast on primary CTAs, badges, and long-form text before finishing.
