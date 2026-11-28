---
name: reference-agent-reach
description: "Agent Reach: CLI that lets an agent read and search web platforms such as YouTube, GitHub, Reddit and X without paid APIs"
---

Agent Reach is a read-only command line tool for reading and searching platforms. It does not post, comment or message.

Repo: https://github.com/Panniantong/Agent-Reach (MIT)
Install guide: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md

Install (needs `uv` and Python 3.10 or later):

```
uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip
agent-reach setup
```

The PyPI package named `agent-reach` is not this project.

Use: `agent-reach channels`, `agent-reach read <url>`, `agent-reach youtube search "<query>"`.

Channels:
- Default: github, youtube, web, v2ex, bilibili.
- Optional: reddit, linkedin, xiaohongshu, xueqiu, boss, xiaoyuzhou.
- Experimental: twitter, facebook, instagram.

**Risks, read before using logged-in channels:**
- On first use of a site, your login is copied from Chrome into a separate background browser. That login is usually your main account. The project recommends a secondary account.
- The project warns that platforms may restrict accounts used for automation.
- Scraping may break a platform's terms of service. Check them first.
- `setup` installs further third-party tools. Review them first.

"Free" means no API fees. Speech-to-text needs a Groq or OpenAI key.
