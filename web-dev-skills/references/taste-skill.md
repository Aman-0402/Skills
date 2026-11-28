---
name: reference-taste-skill
description: "Taste Skill (tasteskill.dev): open-source SKILL.md design-rule pack for AI coding agents by Leon Lin, 13 skills, MIT; one of the three sources merged into the installed design-taste skill"
metadata:
  type: reference
  modified: 2026-10-14
---

Taste Skill is an MIT-licensed set of SKILL.md files that push AI coding agents (Claude Code, Cursor, Codex, Gemini CLI, v0, Lovable, OpenCode) away from generic template UI. It covers typography, spacing, colour, layout and motion. Made by Leon Lin and blueemi.

Install all: `npx skills add Leonxlnx/taste-skill`
Default v2 only: `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend`

13 skills: the default taste-skill (v2, experimental), a legacy v1, a GPT/Codex-tuned variant, a redesign-audit skill, image-to-code, style variants (soft, minimalist, brutalist), a Stitch-compatible export, and image-generation skills for web, mobile and brand kits. Related: TasteCode, a desktop app with a built-in design agent (free beta).

Site: https://www.tasteskill.dev/
Repo: https://github.com/Leonxlnx/taste-skill

Relation: the `design-taste/` skill already in this folder merges emilkowalski/skill, pbakaus/impeccable and this repo ([[reference-design-taste-skill]]). Use `design-taste/` for day-to-day work. Reach for the redesign-audit or a style-variant skill here only when that specific mode is wanted.
