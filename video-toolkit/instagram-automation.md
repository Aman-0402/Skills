# Instagram videos: create, edit, post, automate

Status: planned, not yet started.

## The flow

| Step | What happens | Tools | Automation |
|---|---|---|---|
| 1. Plan | Pick topics for the week | `ig-plan`, `ig-viral` | Drafted for you |
| 2. Script | Hook, script, on-screen text, beats | `ig-reel` | Drafted for you, you approve |
| 3. Create | Record, or generate footage and voiceover | Your camera, `hyperframes`, `media-use`, Speechma, Higgsfield (paid) | Partly |
| 4. Edit | Cuts, captions, titles, music, 9:16 export | `hyperframes`, `hyperframes-registry` | Mostly, you check the result |
| 4b. Sound effects | Whooshes, hits and clicks on the right frames | [Real SFX, earshot, Openverse](references/sound-design.md) | Mostly, you listen and check |
| 5. Caption | Post text and hashtags | `ig-caption` | Drafted for you |
| 6. Post | Schedule the finished video | Meta Business Suite or the Instagram app; PostZen optional | Automated once scheduled |
| 7. Review | Learn from the results | `ig-audit` | Analyzed for you |

See [GUIDE.md](GUIDE.md) and [tools.md](tools.md) for the video tools.

## Decisions (2026-11-29)

- **Video style:** AI voiceover over visuals.
- **Posting:** the account owner schedules each video. No third-party publishing tool.
- **First step:** take one short test video through the whole flow before automating more.
- **Still needed:** topic or niche.

Drafting, scheduling and some replies can be automated safely. **Do not use bots that auto-follow, like or comment**, or tools that log in as you outside Instagram's official sign-in. They can get the account restricted.

## What can be automated

| Task | How | Result |
|---|---|---|
| Weekly plan | `ig-plan` | Drafted for you |
| Scripts and captions | `ig-reel`, `ig-caption`, `ig-carousel`, `ig-story` | Drafted for you |
| Publishing | Schedule in Meta Business Suite or the Instagram app | Automated |
| Comment-to-DM replies | A Meta-approved tool such as ManyChat, or PostZen | Automated once set up |
| Comment and DM replies | `ig-reply` and `ig-dm` draft, you send | Partly |
| Results review | Copy your insights into `ig-audit` | Analyzed for you |

## Weekly routine

About 1 to 2 hours of planning, drafting and scheduling, not counting recording and editing.

1. Ask `/ig-plan` for the week.
2. Ask `/ig-reel` (or `/ig-carousel`) for each post.
3. Record or generate the content, then edit it.
4. Run `/ig-caption` for the captions.
5. Schedule everything in Meta Business Suite.
6. Reply to comments daily, using `/ig-reply` for drafts.
7. At the end of the week, run `/ig-audit` on your insights.

Publishing stays in the account owner's hands.

## Before starting

- [ ] Decide the niche
- [ ] Describe the audience
- [ ] Choose how many posts a week are realistic
- [ ] Choose the goal: followers, leads or sales
- [ ] Set up a Business or Creator account, which scheduling generally needs. Check the effect on a private account first
- [ ] Fill in the voice file the skills read, or give Claude three of your own reels to build it from
- [ ] Decide whether comment-to-DM automation is needed

## Check before relying on this

Details about Meta Business Suite and ManyChat come from general knowledge and were not verified. Check current features and prices. The `ig-*` skills come from https://github.com/Jakeschincariol/instagram-agent-skill.

PostZen (https://www.postzen.dev) is a fork's optional publishing service. Its README says the connect page takes the Instagram password directly, so confirm how that is handled first.
