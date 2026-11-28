---
name: reference-webflow-scroll-animation
description: "Made in Webflow, scroll animation tag: gallery of cloneable Webflow sites showing scroll patterns (sticky, horizontal, snap, text reveal, zoom)"
metadata:
  type: reference
  modified: 2026-10-14
---

The Webflow Marketplace page "Best Scroll Animation Websites" lists community-built Webflow sites tagged for scroll animation. Many can be cloned into a Webflow account to inspect.

Patterns seen (from the site titles): snap scrolling, sticky or pinned sections, sticky plus horizontal scroll, Apple-style text gradient on scroll, scroll-into-view reveals, zoom or scale type on scroll, split-screen scroll, scroll-driven product showcases.

Page: https://webflow.com/made-in-webflow/scroll-animation

Use: pattern reference only. Rebuild a pattern in React with `motion/react` (`useScroll`, `useTransform`), animate transform and opacity only, and honour `prefers-reduced-motion`. Scroll-jacking (snap, forced horizontal) hurts usability and accessibility, so prefer pinned or reveal patterns.
