# Skills

Snapshot dated 2026-11-28 of the global skills folder on the source machine. Plugin skills are listed in [plugins.md](plugins.md).

Install a skill that has a recorded source:

```
npx skills add <owner/repo>
```

This may offer every skill in the repository; pick the ones you need. Third-party skills run with full agent permissions, so review them first.

## Video

Video skills (HyperFrames, video-shotcraft, brag) are listed in the separate `video-toolkit/` folder.

## Design

| Skill | What it does and when to use it | Install |
|---|---|---|
| design-taste | Build, critique and polish web interfaces ([note](references/design-taste-skill.md)) | `npx skills add h3nryprod01/design-taste` |

## Token saving

Source: https://github.com/JuliusBrussee/caveman. Install with the caveman plugin or `npx skills add JuliusBrussee/caveman`.

| Skill | What it does and when to use it |
|---|---|
| caveman | Terse reply mode |
| cavecrew | Decide when to hand work to compact subagents |
| caveman-commit | Short commit messages |
| caveman-compress | Compress memory files such as `CLAUDE.md`. Overwrites the file and keeps a backup |
| caveman-help | Quick reference for caveman modes |
| caveman-review | One-line code review comments |
| caveman-stats | Token usage and estimated savings for a session |

## Codebase

| Skill | What it does and when to use it | Source | Install |
|---|---|---|---|
| graphify | Turns code and documents into a queryable knowledge graph | https://github.com/safishamsi/graphify | `unverified` |

## Instagram content

Source: https://github.com/Jakeschincariol/instagram-agent-skill (MIT). Confirmed 2026-11-28: the 22 files under its `skills/` folder were identical to the installed copies. Post, reply and send messages by hand. See the [note](references/instagram-agent-skill.md).

Install: `/plugin marketplace add Jakeschincariol/instagram-agent-skill` then `/plugin install instagram-agent`

| Skill | What it does and when to use it |
|---|---|
| ig-audit | Review past posts to see what worked |
| ig-caption | Write a caption |
| ig-carousel | Build a carousel with slide copy and files |
| ig-comment | Write comments on other people's posts |
| ig-dm | Write direct messages and follow-ups |
| ig-human | Remove signs of machine-written text from a draft |
| ig-plan | Plan a week of posts |
| ig-profile | Score and rewrite a profile |
| ig-reel | Script a reel |
| ig-reply | Reply to comments on your own posts |
| ig-repurpose | Turn one long asset into a week of posts |
| ig-story | Plan a day of Stories |
| ig-viral | Find reels that are working in a niche |

## Bundled in this folder

Copy the skill folder into `.claude/skills/` to activate it.

| Skill | What it does and when to use it |
|---|---|
| [react-frontend](skills/react-frontend/SKILL.md) | React and TypeScript with Wouter, TanStack Query, react-hook-form and Tailwind. Written around one project's file layout, so adjust paths before reuse |
| [express-api](skills/express-api/SKILL.md) | Express, Passport and Drizzle backend. Written around one project's file layout and roles, so adjust before reuse |
| [innolance-lms-fullstack](skills/innolance-lms-fullstack/SKILL.md) | Database to UI workflow. Specific to the Innolance LMS stack |

## Seen in sessions, source unverified

These appeared in sessions but are not in the global skills folder: `remotion:*` (Remotion video), `design:*` (design reviews and UX writing), `anthropic-skills:*` (documents, spreadsheets, slides, PDFs and more).

`find-skills` (`vercel-labs/skills`) is recorded in the skill lock file but is not in the global skills folder.
