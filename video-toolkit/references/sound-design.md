---
name: reference-sound-design
description: "Free sound effect tools for Claude-made videos: Openverse, Real SFX and earshot"
---

Sound effects make a short video feel finished. Checked 2026-11-29. Real SFX and earshot were installed in one local video project and passed a basic test there; elsewhere, use the install steps below.

| Need | Use |
|---|---|
| Find a recorded whoosh, hit or click yourself | Openverse |
| Place sounds on exact frames of a finished video | Real SFX |
| Create a sound that is described in words | earshot |

## Openverse

https://openverse.org searches openly licensed audio and images. Each item has its own license, and Openverse says it does not verify them. Check the license at the source and give credit where required.

## Real SFX

A Claude Code skill by Clipwing that finds the moments in a video, places sounds on those frames, keeps music and voice, and returns a new MP4, a separate effects track and a report.

- Source: https://github.com/Clipwing/skills/tree/main/skills/real-sfx
- Sounds: only 78 interface sounds are included, through uisfx (CC0). **Whooshes, hits, risers and other recorded sounds need your own sound library.** The skill suggests Freesound (CC0 filter), Sonniss GDC bundles, Mixkit and Pixabay; read each license.
- Needs: Python 3.9 or newer, numpy, scipy and FFmpeg.
- License: GitHub detects no license file. The skill's README says the scripts are MIT and the uisfx sounds CC0.
- The agent cannot hear. Listen to the result yourself.
- Install: copy the whole `skills/real-sfx` folder into `.claude/skills/real-sfx/`.

## earshot

Makes sound effects in code from a catalog of 922 designs, on your own computer's processor.

- Source: https://github.com/Leonxlnx/earshot (MIT)
- Needs: Python 3.10 or newer; FFmpeg for some formats. The base install is about 350 MB. The optional listening models add about 2.2 GB on disk.
- Install the agent skills: `npx skills add Leonxlnx/earshot`
- Install the tool: `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"`. The `earshot` package on PyPI is a different project.
- Use: `earshot make "a soft success sound" -o success.wav`
