---
name: reference-claude-code-setup
description: "Claude Code Setup: Anthropic's plugin that scans a project and recommends MCP servers, skills, hooks, subagents and slash commands"
---

Claude Code Setup scans a codebase and recommends the top one or two automations in each category: MCP servers, skills, hooks, subagents and slash commands. It is read-only: it analyzes and does not modify files.

Source: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup
Page: https://claude.com/plugins/claude-code-setup

Install (`unverified`: neither page showed the command; this uses the standard form with the folder name):

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install claude-code-setup@claude-plugins-official
```

Use: ask "recommend automations for this project", "help me set up Claude Code" or "what hooks should I use?".

Good first step after copying this toolkit into a new project.
