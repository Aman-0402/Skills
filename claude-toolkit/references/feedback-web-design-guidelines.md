---
name: feedback-web-design-guidelines
description: "Apply design-taste skill's rules on every web design task — typography, color, motion, interaction states, anti-slop"
---

Always apply the [[reference-design-taste-skill]] guidelines when building or reviewing any web UI (landing pages, dashboards, components, forms):

- **Typography**: scale ratio ≥1.25 between steps, body line length 65-75ch, max 3 font families, avoid reflex Inter/serif defaults, `text-wrap: balance` on headings.
- **Color**: contrast ≥4.5:1 body / ≥3:1 large text, one locked accent color, no pure black/white, avoid AI-purple-glow and beige/brass reflex palettes.
- **Layout**: 4/8px spacing scale, cards only when elevation is meaningful (never nested), one corner-radius system, semantic z-index tokens (no magic `9999`).
- **Motion**: every animation needs a purpose, <300ms, ease-out only, animate transform/opacity only, mandatory `prefers-reduced-motion` fallback.
- **Interaction**: design all 8 states (default/hover/focus/active/disabled/loading/error/success), labels above inputs, 44px+ touch targets.
- **Copy**: no em dashes, no marketing buzzwords, no placeholder names (Acme/John Doe).
- **Anti-slop test**: if it reads as "AI made this," rework it.
- **Iron law**: never ship the first draft — build → critique → refine → pre-flight → ship.

**Why:** standing rule for UI work.

**How to apply:** treat this as the default lens for any UI work, alongside [[feedback-website-seo-aeo-geo]] for full-page/website builds. Load the actual `design-taste` skill (Skill tool) for full depth (reference files: pre-flight, anti-slop, motion, interaction-states, design-systems) rather than relying on this summary alone when doing real design work.
