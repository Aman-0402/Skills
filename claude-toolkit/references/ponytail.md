---
name: reference-ponytail
description: "Ponytail: plugin that makes the agent write only the code a task needs, to cut code size, cost and time"
---

Ponytail is a prompt-based skill that tells the agent to write less code, while keeping validation, error handling, security, accessibility and anything explicitly requested.

Repo: https://github.com/DietrichGebert/ponytail (MIT). Other repos share the name, so check the owner.

Install in Claude Code, as two separate prompts:

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

Use: `/ponytail [lite | full | ultra | off]`, `/ponytail-review`, `/ponytail-audit`. Active in every session by default.

Savings:
- Author's own benchmark: 53% less code, 45% fewer tokens, 26% lower cost, 41% less time (39 tasks, 5 runs each).
- A search summary reports a JetBrains test of 80 paired tasks with smaller gains: about 15% less code, 10% lower cost, 11% less time. The article itself could not be opened to confirm this: https://blog.jetbrains.com/ai/2026/07/ponytail-skill-claude-tested/

Check before installing: it uses hooks, and the hook scripts have not been reviewed here. The cost, time and token band needs Claude Code 2.1.290 or later and does not show in the VS Code chat panel.
