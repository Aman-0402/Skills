# Plugins

Snapshot dated 2026-11-28. "State" is the state on the source machine, not in your project.

Install a plugin inside Claude Code:

```
/plugin marketplace add <repo>
/plugin install <plugin>@<marketplace>
```

Plugins run with agent permissions. Review the source before installing.

## superpowers

- **What it does:** skills for planning, test-driven development, debugging and collaboration.
- **Source:** https://github.com/obra/superpowers (marketplace repo `obra/superpowers-marketplace`)
- **Install:** `/plugin marketplace add obra/superpowers-marketplace` then `/plugin install superpowers@superpowers-marketplace`
- **State:** enabled (version 5.1.0)
- **Use when:** designing a feature, writing or executing a plan, fixing a bug, reviewing work.
- **Skills:** brainstorming, dispatching-parallel-agents, executing-plans, finishing-a-development-branch, receiving-code-review, requesting-code-review, subagent-driven-development, systematic-debugging, test-driven-development, using-git-worktrees, using-superpowers, verification-before-completion, writing-plans, writing-skills

## claude-mem

- **What it does:** keeps context across sessions and explores codebases.
- **Source:** https://github.com/thedotmack/claude-mem
- **Install:** `/plugin marketplace add thedotmack/claude-mem` then `/plugin install claude-mem@thedotmack`
- **State:** enabled (version 13.2.0). Its search MCP server failed to connect when this snapshot was taken.
- **Use when:** recalling earlier work, learning a new codebase, planning in phases.
- **Skills:** babysit, do, how-it-works, knowledge-agent, learn-codebase, make-plan, mem-search, pathfinder, smart-explore, timeline-report, version-bump, wowerpoint

## caveman

- **What it does:** shortens replies to save tokens while keeping technical detail.
- **Source:** https://github.com/JuliusBrussee/caveman
- **Install:** `/plugin marketplace add JuliusBrussee/caveman` then `/plugin install caveman@caveman`
- **State:** enabled
- **Use when:** you want terse replies, short commit messages or one-line review comments.
- **Skills:** cavecrew, caveman, caveman-commit, caveman-compress, caveman-help, caveman-review, caveman-stats
- **Agents:** cavecrew-builder, cavecrew-investigator, cavecrew-reviewer

## frontend-design

- **What it does:** guidance for distinctive UI design.
- **Source:** https://github.com/anthropics/claude-code
- **Install:** `/plugin marketplace add anthropics/claude-code` then `/plugin install frontend-design@claude-code-plugins`
- **State:** enabled (version 1.1.1)
- **Use when:** building or reshaping a user interface.
- **Skills:** frontend-design

## chief-of-staff

- **What it does:** personal productivity: inbox triage, package tracking, reminders, newsletters.
- **Source:** https://github.com/omarshahine/chief-of-staff-template
- **Install:** `/plugin marketplace add omarshahine/chief-of-staff-template` then `/plugin install chief-of-staff@my-plugins`
- **State:** disabled (version 2.0.2)
- **Use when:** managing email and personal tasks, not for software work.
- **Skills:** chief-of-staff, flight-radar, package-pause

## Not installed on the source machine

| Plugin | Use when | Details |
|---|---|---|
| claude-code-setup (Anthropic) | Starting in a new project and choosing automations | [note](references/claude-code-setup.md) |
| ponytail | You want less code and lower cost per task | [note](references/ponytail.md) |
| unslop | A UI looks machine-made and needs a redesign | [note](references/unslop.md) |

## Also configured

The marketplace `anthropics/claude-plugins-official` is added, with no plugin installed from it.
