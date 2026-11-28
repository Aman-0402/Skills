# Agent rules and work log

Any agent working in this repository reads this file first and keeps it up to date.

## Rules

### Commit and push

- After every update or change, commit it and push it to `origin/main` without waiting to be asked.
- Commit directly on `main`.
- Do not add a `Co-Authored-By` line or any other co-author or tool attribution to commit messages.
- Stage only the files changed for the task. Never commit secrets.
- Do not commit `.vscode/settings.json` or `saved-prompt-dan*.txt` unless the user asks.

### Work log

- With every change, add an entry to the log below, in the same commit.
- Add newest entries at the top, under the date. Say what changed and why, in short lines.
- Record work that changed nothing in the repository too, if it affects later work (a decision, a finding).
- This file is pushed to GitHub: no secrets, email addresses, personal paths or private data.

## Folders

| Folder | Contents |
|---|---|
| `claude-toolkit/` | Plugins, skills, MCP servers, tool notes, website checklist |
| `video-toolkit/` | Video guide and tools |
| `website-list/` | Useful websites and when to use them |
| `web-dev-skills/` | Earlier custom and installed skills and notes |
| `docs/` | Design and plan for the first version of the Claude toolkit |
| `AI-E-Commerce-Media-Studio/`, `video-shotcraft/` | Git submodules |

## Open items

- Collecting phase: the user is still gathering tools and ideas. Save what they share; do not start building or ask for test video details until they say so.
- Instagram automation: to be worked on. Needs the user's niche, audience, posts per week and goal. Goal: create, edit, post and automate videos. See `video-toolkit/instagram-automation.md`.
- `docs/` does not cover anything added after the first version of the Claude toolkit.

## Log

### 2026-11-29

- Installed earshot, Real SFX and a pinned edge-tts in the local video project, in their own Python environment. Tested voice, sound generation, sound placement and a video render. Listening models were not installed.
- Reviewed the user's separate local video project. It already has approved Hinglish voices, so the recommended voiceover is now `edge-tts` (Swara, Madhur). Added a copy of the video toolkit to that project.
- Saved the video language preference (Hinglish first) and a recommended video setup in the video toolkit.
- Decision: collect all tools and ideas first, then start the work.
- Added a sound design note (Openverse, Real SFX, earshot) to the video toolkit and the Instagram flow. This identifies the "realSFX" project: `Clipwing/skills`. Nothing was installed.
- Added Openverse (openly licensed images and audio) to the website list and video toolkit.
- Searched for a "realSFX" GitHub project and found none by that name. Waiting for a link.
- Instagram videos: chose AI voiceover over visuals, with the user scheduling posts. Topic still needed.
- Moved the Instagram guide to the video toolkit and extended it to the full flow: create, edit, post, automate.
- Saved the Instagram automation guide in the Claude toolkit and listed it as an open item.

### 2026-11-28

- Added a "Legal and privacy before launch" section to the website checklist: age check, Google Fonts, session replay and email unsubscribe.
- Marked the Instagram skills' source as confirmed (`Jakeschincariol/instagram-agent-skill`) in the Claude and video toolkits, with the user's approval.
- Added this file with the repository rules and work log. `CLAUDE.md` now imports it.
- Compared the installed Instagram skills with `Jakeschincariol/instagram-agent-skill`: all 22 files under `skills/` are identical. A GitHub search showed it had the most stars among the results.
- Added a note on `postzen-dev/instagram-agent-skill`. The user posts, replies and messages by hand; PostZen is not set up. (`31fb03c`)
- Looked at an Instagram post link. Only its caption could be read; no download tool was installed.
- Checked the Higgsfield `/secret-offer` command: it is a limited-time paid plan offer. Nothing was bought.
- Combined two saved prompt files into one local file holding the longer version. It is not in git.
- Added repository commit rules. (`a8d84d5`)
- Created `website-list/` with Speechma and a "when to use" guide; added Speechma to the video toolkit as a voiceover option. (`a8d84d5`)
- Moved the work from a feature branch to `main`.
- Created `video-toolkit/` and moved the video notes into it. (`a63a072`)
- Added a note on the `awesome-claude-video-skills` list. (`a63a072`)
- Added a 107-item website checklist, taken from screenshots, with a reminder rule in the toolkit and in the user's global instructions. (`a63a072`)
- Added notes on Ponytail, Unslop, Agent Reach, Claude Code Setup and PentAGI. None were installed. (`a63a072`)
- Built `claude-toolkit/`: plugin, skill and MCP catalogs, task index, tool notes and three custom skills. Session details were removed from the copied notes. (`a63a072`)
- Wrote the design and plan in `docs/`. (`a63a072`)
