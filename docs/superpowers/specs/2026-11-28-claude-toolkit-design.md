# Claude Toolkit: Design

Date: 2026-11-28
Status: design approved in conversation, spec awaiting review

## Goal

One portable folder that can be copied into any project. It tells Claude (and the person using it) which plugins, skills, MCP servers and tools exist, how to install them, and when to use each.

Success: after copying the folder and adding one line to the project's `CLAUDE.md`, Claude can name a suitable tool for a task and give its install step.

## Scope

In scope:
- Catalog of what is installed on this machine: plugins, global skills, MCP servers, and claude.ai connectors.
- The existing tool notes from `web-dev-skills/references/`.
- File copies of the three custom skills.

Out of scope:
- Copies of third-party skill files.
- Install scripts.
- Packaging the toolkit as a plugin.
- Changes to `web-dev-skills/` or the submodules.

## Layout

```
claude-toolkit/
├── README.md        how to copy and use the folder
├── CLAUDE.md        instructions for Claude: read INDEX.md, suggest a tool per task
├── INDEX.md         table mapping task to tool
├── plugins.md       each plugin: source, install command, when to use
├── skills.md        global skills grouped by purpose, with source
├── mcp.md           MCP servers and connectors
├── references/      tool notes copied from web-dev-skills/references/
└── skills/
    ├── react-frontend/
    ├── express-api/
    └── innolance-lms-fullstack/
```

Location in this repository: `claude-toolkit/` at the root.

## Content rules

- Each catalog entry has: name, what it does, source, install step, when to use.
- A source or install step that cannot be confirmed from local files or the project's own page is marked `unverified`. Nothing is guessed.
- Plugins record whether they are enabled or disabled here.
- claude.ai connectors are listed as account-level: they are connected in claude.ai settings and cannot be installed by copying files.
- `innolance-lms-fullstack` is labelled as specific to the Innolance LMS stack.
- `claude-red` stays a note with its authorized-use warning. It is not installed or copied.

## Use in another project

1. Copy `claude-toolkit/` into the project root.
2. Add to that project's `CLAUDE.md`: `Read claude-toolkit/CLAUDE.md`.
3. To activate a bundled custom skill, copy its folder into `.claude/skills/`.

## Safety

No API keys, tokens, environment values, settings files, email addresses or personal file paths go into the folder. Only plugin, skill and server names, public sources and install steps are taken from local configuration.

## Known trade-offs

- The catalog is a snapshot and needs manual updates.
- Tool notes exist both here and in `web-dev-skills/`, so edits must be made in both places or one copy goes stale.

## Verification

- Every relative link in the folder resolves.
- Every installed plugin and global skill appears in the catalog.
- A scan of the folder finds no secrets, email addresses or user-profile paths.
