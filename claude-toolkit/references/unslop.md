---
name: reference-unslop
description: "Unslop (heydamir/unslop): skill that finds AI-looking UI patterns and redesigns them in passes"
---

Unslop audits a screen for AI-looking UI patterns, proposes a direction, then fixes spacing, color, icons, copy, type, layout, details, visuals and motion.

Repo: https://github.com/heydamir/unslop (CC BY 4.0, attribution and a link back are required). Several other projects are named "unslop" or "anti-slop"; this note covers only this one.

Install in a terminal:

```
claude plugin install unslop --marketplace heydamir/unslop
```

On older Claude Code:

```
claude plugin marketplace add heydamir/unslop
claude plugin install unslop@heydamir
```

Use: `/unslop this dashboard`, or `/unslop the hero of <url>`.

Optional: Playwright with Chromium for snapshots of live sites (`npm install -D playwright`, then `npx playwright install chromium`). ffmpeg for its short story videos. Image generation through a connected service, which it asks about before each paid generation.

It overlaps with [design-taste](design-taste-skill.md). "Better design" is the project's own aim; no independent comparison was checked.
