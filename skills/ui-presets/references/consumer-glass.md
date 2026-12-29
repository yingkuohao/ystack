# Preset: Consumer Liquid Glass

Best for mobile schedules, personal task apps, AI assistants, and landing/feature showcases.

## Tokens

- Canvas: `#F5F5F7` (light) or `#0B0B0F` (dark)
- Primary surface: `#FFFFFF` / high-opacity cards (`rgba(255, 255, 255, 0.92)`) for main lists and text
- Ink: `#1D1D1F` primary, `#6E6E73` secondary, `#86868B` tertiary
- Accent: `#0071E3` (Apple Blue) for primary CTAs and active indicators
- Radii: outer cards `20px-24px`, controls `12px-14px`, pills `9999px`

## Glass Layer Formula

- Light floating chrome: `rgba(255, 255, 255, 0.62)`, `backdrop-filter: blur(20px) saturate(180%)`, border `1px solid rgba(255, 255, 255, 0.72)`, soft highlight shadow
- Dark floating chrome: `rgba(28, 28, 34, 0.58)`, `backdrop-filter: blur(24px) saturate(160%)`, border `1px solid rgba(255, 255, 255, 0.14)`
- Pair with low-saturation ambient orbs behind floating bars/docks only; never put body copy over busy gradients.
