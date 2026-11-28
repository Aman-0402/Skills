# Video tools

Snapshot dated 2026-11-28. Install commands have not been run for this note. Third-party skills run with full agent permissions, so review them first.

## HyperFrames skills

Video made from HTML. Source: https://github.com/heygen-com/hyperframes

Install: `npx skills add heygen-com/hyperframes`

| Skill | Use when |
|---|---|
| hyperframes | Making, editing or rendering video. Read first |
| hyperframes-cli | Scaffolding, checking, previewing and rendering |
| hyperframes-registry | Adding ready-made transitions, captions, titles and charts |
| media-use | Getting or making music, sound, images, voiceover and transcripts. Some options may use paid services |
| reverse-any-video | Rebuilding an existing video as an editable project |
| style-sampling | Making a new episode in a proven video style |

## video-shotcraft

Product videos from shot recipe cards, with Remotion, real page screenshots and sound design. Includes the Ink Press promo template.

- Source: https://github.com/Vincentwei1021/video-shotcraft (Apache 2.0; audio files have their own terms)
- Install: `npx skills add Vincentwei1021/video-shotcraft`
- Use: "Use video-shotcraft to make a promo for my product with the Ink Press template."
- Gallery of shots: https://vincentwei1021.github.io/video-shotcraft/
- Remotion has its own license: free for individuals and small teams, while companies may need a paid one.

## brag

Short launch video made from a finished project's code. See [note](references/brag-skill.md).

Install: `npx skills add latent-spaces/brag`

## Remotion skills

Video written as React code. `remotion:*` skills appeared in sessions on the source machine; their source and install step are `unverified`. Remotion itself: https://www.remotion.dev/

## Higgsfield (paid)

AI generation of images, video and audio. It is a claude.ai connector: connect it in claude.ai connector settings. It uses account credits, so check the cost before generating.

## Speechma (website)

AI voiceover in a browser, with free core tools and no account: https://speechma.com. By the site's own terms, commercial use is allowed if you have the rights to your input. Text to speech takes up to 2,000 characters per conversion. Clone only your own voice or one you have clear permission to use, and do not submit private text. Not tested.

## Openverse (website)

Search for openly licensed images and audio to use as visuals, music or sound effects: https://openverse.org. Check each file's license at its source, give credit where required, and confirm commercial use and editing are allowed. Openverse says it does not verify licenses.

## Sound effects

Real SFX places sounds on exact frames, and earshot creates them in code. See [sound design](references/sound-design.md) for licenses, requirements and install steps.

## Script and social help

`ig-reel`, `ig-caption` and `ig-repurpose` write reel scripts, captions and clip plans. Source: https://github.com/Jakeschincariol/instagram-agent-skill. Install: `/plugin marketplace add Jakeschincariol/instagram-agent-skill` then `/plugin install instagram-agent`.

## More options

[awesome-claude-video-skills](references/awesome-claude-video-skills.md) lists many more open-source video skills.
