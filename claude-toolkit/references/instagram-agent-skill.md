---
name: reference-instagram-agent-skill
description: "Instagram agent skill (postzen-dev): 14 skills for Instagram content; writing works on its own, publishing needs a PostZen account"
---

A set of 14 skills for running an Instagram account.

Repo: https://github.com/postzen-dev/instagram-agent-skill (MIT, a fork of `Jakeschincariol/instagram-agent-skill`)

## Preferred way of working here

Use the skills for writing and research. **The account owner posts, replies and sends messages by hand.** Do not connect PostZen or publish anything unless the owner asks.

## Without PostZen

Reel scripts, captions, carousel and story copy, viral research, profile review, comment and DM drafts, and removing signs of machine-written text.

## With PostZen (optional)

Publishing, scheduling, replies, comment-to-DM automations and analytics.

- Pricing seen 2026-11-28: free plan with 2 accounts, 20 posts and 100 automation runs per month; paid plans from $29 per month. Check https://www.postzen.dev/pricing.
- The README says the connect page takes the Instagram username and password directly. Confirm how the password is handled before entering it.
- Setup asks for read and write access.
- It needs a Business or Creator account. Switching makes a private account public.
- Approval before posting is the project's claim and was not checked.

## Install

```
git clone https://github.com/postzen-dev/instagram-agent-skill.git
cp -r instagram-agent-skill/skills/ig-* ~/.claude/skills/
```

The copy command is for a bash shell. It also copies `ig-publish`, which is only useful with PostZen. Review the skills before installing, and check for existing `ig-*` folders, which this would overwrite.
