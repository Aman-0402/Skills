---
name: reference-playwright-cli
description: "playwright-cli (microsoft/playwright-cli) — token-efficient CLI/skill for coding agents to drive Playwright (screenshots, selectors, codegen)"
---

`playwright-cli` (github.com/microsoft/playwright-cli, official Microsoft) — CLI wrapper for common Playwright actions: record/generate Playwright code, inspect selectors, take screenshots. Built specifically for coding agents (Claude Code, GitHub Copilot) that want token-efficient, skill-based browser automation instead of loading large MCP tool schemas + verbose accessibility trees into context.

Headless by default (`--headed` to see the browser). Browser profile stays in-memory per session (cookies/storage lost on close) unless `--persistent` saves it to disk.

Repo: https://github.com/microsoft/playwright-cli
Skill file: https://github.com/microsoft/playwright-cli/blob/main/skills/playwright-cli/SKILL.md
Docs: https://playwright.dev/docs/getting-started-cli

Useful for checking UI work in a real browser before reporting it complete; a lighter alternative to a full Playwright MCP server.
