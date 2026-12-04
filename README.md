# Opie Animated Shorts

A free skill by **FX Dove** for making 55–70 second vertical animated story Shorts: flat 2D cartoon characters with ink outlines, living in a colourful painted 3D world — gliding cameras, depth-of-field backgrounds, synthesized sound effects and music, and a narrated true story.

Everything renders locally with three.js inside Remotion. **No AI video generator, no per-clip credits** — you write the story, the skill builds the world.

## What it makes
- 1080×1920 vertical Shorts (final export 2K, 1440×2560)
- 2D bean-head cartoon characters as camera-facing cards inside a real 3D town/world with ink outlines
- A proven beat formula: absurd-fact hook → setting → escalation → snap → deadpan double line → one physics idea explained by analogy → consequence → callback twist
- Synthesized SFX + original score ducked under narration, loudness-matched mix

## Install

### With Gemini Task
1. Open Gemini and switch to **Task** mode.
2. Paste: *"Install the Opie Animated Shorts skill from https://github.com/FX-DOVE/opie-animated-shorts and make a 60-second animated Short about [your story]."*
3. Gemini follows `SKILL.md`: facts → script → voice → shot plan → stills → render. You download the finished MP4 and upload it to YouTube yourself (Gemini cannot post to YouTube).

### With Muse
1. Copy this folder to `~/.claude/skills/opie-animated-shorts/` (clone it there, or download the ZIP).
2. You need [Remotion](https://www.remotion.dev/) with `@remotion/three`, plus Node, Python 3 and ffmpeg.
3. Say: *"Use the Opie Animated Shorts skill and make a short about …"*.

## What's inside
| Path | What it is |
|---|---|
| `SKILL.md` | The skill: full pipeline, every rule, final look values |
| `templates/bridge/` | Full source of the proven example short (world, characters, ink, lens blur, grade, story/camera) |
| `templates/audio/` | Synthesized sound: SFX, music, mix with ducking and loudness |
| `templates/scripts/` | Stills, side-by-side sheets, shot merge and frame-by-frame QA helpers |
| `references/STYLE_BIBLE.md` | Script and visual formula measured from 20 reference shorts |
| `references/reports/` | Seven measured reports: motion, depth, textures, characters, lighting, outlines, grade |
| `references/frames/` | 38 full-size reference frames for style comparison |
| `references/sheets/` | 20 contact sheets (1,200 frames) |

## Notes
- Set `REMOTION_TMP` to a folder on a big drive — every Remotion bundle copies `public/` (~1.3 GB) into temp.
- Story, characters and voice should always be your own. Use the references for the look, not the content.
- Disclose AI involvement on upload where YouTube requires it.

## Credits & license
Opie Animated Shorts is an FX Dove rebrand of **claude-animated-shorts** by Mr omi, used under the MIT License. The original copyright notice is preserved in `LICENSE`; see `NOTICE.md` for attribution. Reference frames are included for style study only.
