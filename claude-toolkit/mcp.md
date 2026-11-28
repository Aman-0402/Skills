# MCP servers and connectors

Snapshot dated 2026-11-28.

## Local MCP servers

Each was configured for a single project on the source machine, so a new project does not get them automatically.

| Server | What it does | Source | Install | Use when |
|---|---|---|---|---|
| caveman-shrink | Shortens MCP output (inferred from its name) | npm package `caveman-shrink` | stdio, run with `npx caveman-shrink`; full arguments `unverified` | MCP results are using too many tokens |
| 21st-dev-magic | UI components from 21st.dev | https://21st.dev/ | `unverified` (reached over a personal proxy address, not copied) | Generating UI components |
| asana | Asana tasks and projects | `unverified` | `unverified` (reached over a personal proxy address, not copied) | Working with Asana |

## claude.ai connectors

These belong to a claude.ai account. Connect them in claude.ai connector settings. Copying files does not install them.

| Connector | Use when |
|---|---|
| Brightdeck | Building slide presentations |
| Canva | Creating and editing designs |
| Claude Docs | Writing living documents |
| Gamma | Slides, documents, webpages and social posts |
| Gmail | Reading and drafting email |
| Google Drive | Finding and managing files |
| Higgsfield | Generating images, video and audio |
| Indeed | Searching jobs and companies |
| SlidesGPT | Generating slides |
| Three.js 3D Viewer | Showing 3D scenes |
| Vercel | Deployments, logs, domains and project settings |

## Needs authorization

Servers from the `design` plugin set that were listed but not signed in: Atlassian, Figma, Intercom, Linear, Notion, Slack.

## Not configured

Context7 gives current library documentation. See [references/context7.md](references/context7.md) for how to add it.
