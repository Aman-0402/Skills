# Claude Toolkit Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build `claude-toolkit/`, a portable folder that catalogs plugins, skills, MCP servers and tool notes for use in any project.

**Architecture:** Plain markdown, no code. `CLAUDE.md` points to `INDEX.md`, which maps tasks to entries in three catalog files. Tool notes and three custom skills are file copies from `web-dev-skills/`.

**Tech Stack:** Markdown, Python 3 for a one-off verification script kept outside the repository.

**Spec:** `docs/superpowers/specs/2026-11-28-claude-toolkit-design.md`

## Global Constraints

- Do not modify `web-dev-skills/` or either submodule.
- No API keys, tokens, environment values, settings files, email addresses, personal file paths or personal proxy URLs in the folder.
- Mark any source or install step that cannot be confirmed as `unverified`.
- Do not commit unless the user asks. This replaces the usual commit step.
- Catalog entries carry: name, what it does, source, install step, when to use.

---

### Task 1: Copy notes and custom skills

**Files:**
- Create: `claude-toolkit/references/*.md` (copies of `web-dev-skills/references/*.md`)
- Create: `claude-toolkit/skills/{react-frontend,express-api,innolance-lms-fullstack}/SKILL.md`

- [ ] **Step 1: Copy**

```bash
mkdir -p claude-toolkit/references claude-toolkit/skills
cp web-dev-skills/references/*.md claude-toolkit/references/
cp -r web-dev-skills/react-frontend web-dev-skills/express-api web-dev-skills/innolance-lms-fullstack claude-toolkit/skills/
```

- [ ] **Step 2: Read every copied file**

Check for personal data and for statements that are only true on this machine ("installed", local paths). Edit the copies only.

- [ ] **Step 3: Confirm counts**

Run: `ls claude-toolkit/references | wc -l; ls claude-toolkit/skills`
Expected: `23`, then the three skill folder names.

### Task 2: Plugin and MCP catalogs

**Files:**
- Create: `claude-toolkit/plugins.md`
- Create: `claude-toolkit/mcp.md`

- [ ] **Step 1: Write `plugins.md`**

One section per plugin. Install form: `/plugin marketplace add <repo>`, then `/plugin install <plugin>@<marketplace>`.

| Plugin | Marketplace | Repo | State | Use when |
|---|---|---|---|---|
| superpowers | superpowers-marketplace | obra/superpowers-marketplace | enabled | planning, TDD, debugging, review workflows |
| claude-mem | thedotmack | thedotmack/claude-mem | enabled | memory across sessions, codebase exploration |
| caveman | caveman | JuliusBrussee/caveman | enabled | shorter replies to save tokens |
| frontend-design | claude-code-plugins | anthropics/claude-code | enabled | distinctive UI design |
| chief-of-staff | my-plugins | omarshahine/chief-of-staff-template | disabled | inbox triage, reminders, package tracking |

List each plugin's skills under its section, taken from its installed `skills/` folder. Also note the configured marketplace `anthropics/claude-plugins-official`, with no plugin installed from it.

- [ ] **Step 2: Write `mcp.md`**

Local MCP servers, all configured per project:

| Server | Transport | Install | Use when |
|---|---|---|---|
| caveman-shrink | stdio via `npx caveman-shrink` | full arguments `unverified` | compressing MCP output |
| 21st-dev-magic | http | `unverified` (personal proxy URL, not copied) | generating UI components |
| asana | http | `unverified` (personal proxy URL, not copied) | Asana tasks and projects |

Account-level connectors, connected in claude.ai settings and not installable by copying files: Brightdeck, Canva, Claude Docs, Gamma, Gmail, Google Drive, Higgsfield, Indeed, SlidesGPT, Three.js 3D Viewer, Vercel. Add one line of use for each.

Needing authorization when checked: design plugin servers for Atlassian, Figma, Intercom, Linear, Notion, Slack.

Mentioned in tool notes but not configured: Context7 (`references/context7.md`).

### Task 3: Skill catalog

**Files:**
- Create: `claude-toolkit/skills.md`

- [ ] **Step 1: Write `skills.md`**

Install form for skills with a recorded source: `npx skills add <owner/repo>`.

| Group | Skills | Source |
|---|---|---|
| Video | hyperframes, hyperframes-cli, hyperframes-registry, media-use, reverse-any-video, style-sampling | heygen-com/hyperframes |
| Video | video-shotcraft | Vincentwei1021/video-shotcraft |
| Video | brag | latent-spaces/brag |
| Design | design-taste | h3nryprod01/design-taste |
| Token saving | caveman, cavecrew, caveman-commit, caveman-compress, caveman-help, caveman-review, caveman-stats | JuliusBrussee/caveman |
| Codebase | graphify | Graphify-Labs/graphify; install `unverified` |
| Instagram | ig-audit, ig-caption, ig-carousel, ig-comment, ig-dm, ig-human, ig-plan, ig-profile, ig-reel, ig-reply, ig-repurpose, ig-story, ig-viral | `unverified` |
| Bundled | react-frontend, express-api, innolance-lms-fullstack (Innolance LMS stack only) | `skills/` in this folder |

Each skill gets one row with a short use line condensed from its `SKILL.md` description.

Add a section "Seen in sessions, source unverified": `remotion:*`, `design:*`, `anthropic-skills:*`. Record `find-skills` (vercel-labs/skills) as listed in the skill lock file but absent from the global skills folder.

### Task 4: Entry files

**Files:**
- Create: `claude-toolkit/README.md`
- Create: `claude-toolkit/CLAUDE.md`
- Create: `claude-toolkit/INDEX.md`

- [ ] **Step 1: Write `README.md`**

```markdown
# Claude Toolkit

Reference for the plugins, skills, MCP servers and tools that help Claude on a project.

## Use in a project

1. Copy this folder into the project root as `claude-toolkit/`.
2. Add this line to the project's `CLAUDE.md`: `Read claude-toolkit/CLAUDE.md`.
3. To activate a bundled skill, copy its folder from `claude-toolkit/skills/` into `.claude/skills/`.

## Files

- [INDEX.md](INDEX.md): task to tool
- [plugins.md](plugins.md): plugins
- [skills.md](skills.md): skills
- [mcp.md](mcp.md): MCP servers and connectors
- [references/](references/): notes on component libraries and tools
- [skills/](skills/): bundled custom skills

## Keeping it current

This is a snapshot dated 2026-11-28. Update the catalog when you add or remove a tool.
```

- [ ] **Step 2: Write `CLAUDE.md`**

```markdown
# Toolkit instructions

- Before starting a task, check [INDEX.md](INDEX.md) for a tool that fits.
- Use a listed tool only if it is available in this session. If it is not, tell the user its install step and let them decide.
- Never install plugins, skills or packages without the user's approval. Third-party skills run with full agent permissions.
- Entries marked `unverified` must be checked at their source before use.
- Notes in `references/` are a snapshot. A statement there that something is installed may not hold in this project.
- The project's own `CLAUDE.md` and the user's instructions take precedence over this folder.
```

- [ ] **Step 3: Write `INDEX.md`**

A table with columns Task, Tool, Details (link). Rows: plan a feature; debug; test-first work; code review; explore a codebase; memory across sessions; UI design; UI components; React frontend; Express backend; check library docs; browser testing; page speed and SEO; screenshot to code; make a video; Instagram content; slides and graphics; deploy; email and files; security testing (authorized only); save tokens. Every tool named must exist in a catalog file or in `references/`.

### Task 5: Verify

**Files:**
- Create (scratchpad, not the repository): `verify_toolkit.py`

- [ ] **Step 1: Write the script**

```python
import glob, os, re, sys

root = os.path.abspath(sys.argv[1])
home = os.path.expanduser("~/.claude")
problems = []
text = {}
for f in glob.glob(root + "/**/*", recursive=True):
    if os.path.isfile(f):
        text[f] = open(f, encoding="utf-8").read()

for f, body in text.items():
    rel = os.path.relpath(f, root)
    for target in re.findall(r"\]\(([^)#\s]+)(?:#[^)]*)?\)", body):
        if re.match(r"[a-z]+:", target):
            continue
        if not os.path.exists(os.path.join(os.path.dirname(f), target)):
            problems.append(f"{rel}: broken link {target}")
    secret = r"[\w.+-]+@[\w-]+\.(?:com|org|net|io|in)\b|[A-Za-z]:[\\/]+Users|[A-Za-z]:[\\/]+code|mcpmarket\.com/|aman|sk-[A-Za-z0-9_-]{16,}|gh[pousr]_[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16}"
    for hit in re.findall(secret, body, re.I):
        problems.append(f"{rel}: sensitive text {hit!r}")

catalog = "".join(text.get(os.path.join(root, n), "") for n in ("skills.md", "plugins.md"))
for d in glob.glob(home + "/skills/*/SKILL.md"):
    name = os.path.basename(os.path.dirname(d))
    if not re.search(rf"(?<![\w-]){re.escape(name)}(?![\w-])", catalog):
        problems.append(f"missing skill {name}")
for name in ("superpowers", "claude-mem", "caveman", "frontend-design", "chief-of-staff"):
    if name not in catalog:
        problems.append(f"missing plugin {name}")

print("\n".join(problems) or f"OK: {len(text)} files checked")
sys.exit(1 if problems else 0)
```

- [ ] **Step 2: Run**

Run: `python -I -X utf8 <scratchpad>/verify_toolkit.py claude-toolkit`
Expected: `OK: 32 files checked`

- [ ] **Step 3: Confirm nothing else changed**

Run: `git status --short`
Expected: `.vscode/settings.json` (changed before this work), `claude-toolkit/`, `docs/`. Nothing under `web-dev-skills/` or the submodules.
