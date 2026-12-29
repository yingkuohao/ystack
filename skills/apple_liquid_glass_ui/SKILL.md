---
name: apple-liquid-glass-ui
description: Design and build polished web pages, mobile app prototypes, dashboards, and UI components combining Apple refined minimalism with Liquid Glass (translucent frosted glass with subtle refraction and soft specular borders). Use whenever the user asks to design, generate, refine, or review web apps, landing pages, mobile interfaces, UI prototypes, HTML/CSS/React layouts, or visual components.
---

# Apple Liquid Glass UI Design System

This skill enforces a high-craft design standard that pairs Apple-inspired refined minimalism (warm neutral canvas, generous whitespace, soft geometry, clear typography) with restrained Liquid Glass accents (frosted translucency, delicate inner highlights, fluid depth) for modern, production-grade web and app interfaces.

## When to Use

- Designing or coding web pages, SaaS interfaces, dashboards, or landing pages
- Building mobile app prototypes or responsive web apps (HTML/CSS/JS, React, Tailwind)
- Refactoring existing UI code to look more polished, modern, and cohesive
- Providing UI/UX critique, layout specs, or design tokens

## Design Tokens & Rules

### 1. Spatial Rhythm & Canvas (Apple Refined Base)

- Use a calm, neutral base canvas: `#F5F5F7` (light mode) or `#0B0B0F` (dark mode) so cards and glass surfaces naturally stand out without heavy borders.
- Follow a strict **4px / 8px spacing grid** (8, 12, 16, 20, 24, 32, 48).
- Maintain generous breathing room inside cards (minimum `20px-24px` padding) and between sections (`24px-32px`).
- Use consistent soft corner radii: outer cards `20px-24px`, inner controls/inputs `12px-14px`, pill buttons/badges `9999px`.

### 2. Liquid Glass Surfaces (Restrained Accent Layer)

- Apply Liquid Glass selectively to floating layers: sticky navigation bars, segmented controls, floating action docks, modals, and featured highlight cards. Keep dense text and primary content on crisp solid or high-opacity surfaces to preserve readability.
- Light mode glass formula:
  - Background: `rgba(255, 255, 255, 0.62)`
  - Backdrop filter: `blur(20px) saturate(180%)`
  - Border: `1px solid rgba(255, 255, 255, 0.72)`
  - Highlight shadow: `0 8px 32px rgba(0, 0, 0, 0.06), inset 0 1px 0 rgba(255, 255, 255, 0.9)`
- Dark mode glass formula:
  - Background: `rgba(28, 28, 34, 0.58)`
  - Backdrop filter: `blur(24px) saturate(160%)`
  - Border: `1px solid rgba(255, 255, 255, 0.14)`
  - Highlight shadow: `0 12px 36px rgba(0, 0, 0, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.18)`
- Place subtle, low-saturation ambient gradient orbs behind glass layers so the translucency has gentle color depth without looking loud.

### 3. Color Palette (60-30-10 Rule)

- 60% neutral canvas (`#F5F5F7` / `#0B0B0F`)
- 30% elevated white/frosted cards and structured grays (`#FFFFFF`, `#1D1D1F` primary ink, `#6E6E73` secondary ink, `#86868B` tertiary ink)
- 10% purposeful accent: crisp Apple Blue (`#0071E3`) or refined Indigo/Cyan, reserved strictly for primary CTAs, active indicators, and key metrics. Avoid gratuitous rainbow or neon purple gradients.

### 4. Typography & Hierarchy

- Font stack: `-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif`
- Large, confident headings with tight tracking (`-0.02em` to `-0.03em`) and semibold/bold weight (`600-700`).
- Body copy at `14px-16px` with line-height `1.5-1.6`.
- Use `font-variant-numeric: tabular-nums` for KPIs, counters, prices, and tables so digits align cleanly.

### 5. Interaction & Ergonomics

- Every interactive control must include smooth transitions (`cubic-bezier(0.22, 1, 0.36, 1)`, `200ms-300ms`), subtle hover elevation or sheen, and crisp active/pressed feedback (`scale(0.98)`).
- Respect a minimum `44px x 44px` touch target for primary mobile controls.
- Use clean icon strokes (`1.5px-1.75px`) paired with concise labels rather than cluttered text walls.

## Gotchas

- Never place body text over high-contrast busy gradients with low blur; legibility always beats visual flair.
- Do not make every single element frosted glass. Pair solid high-opacity cards (`rgba(255,255,255,0.92)` or `#FFFFFF`) with a few floating Liquid Glass layers to maintain visual hierarchy.
- Always test both light and contrast balance so primary CTAs pop clearly against the glass chrome.