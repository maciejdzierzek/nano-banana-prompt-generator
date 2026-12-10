# Nano Banana Prompt Generator - Claude Skill

> A Claude skill for generating professional Nano Banana / Gemini image prompts.
> Works with Claude.ai, Claude Desktop, and Claude Code.
> Supports Image Generation, Photo Editing, YouTube Thumbnails, Infographics, Storyboards - and the Nano Banana 3 production tools: transparent PNGs, layers, cutouts, layered SVG with editable text, mask edits, 8K upscaling.

[![Live Generator](https://img.shields.io/badge/Live_Generator-maciejdzierzek.com-blue)](https://maciejdzierzek.com/narzedzia/generator-promptow/?model=nano-banana)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-orange)](https://claude.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## What is this?

A skill for Claude that helps you write effective prompts for Nano Banana - Google's family of AI image generation models in the Gemini API. Unlike most AI image tools that expect tag lists, Nano Banana works like a creative director: it understands intent, context, and full-sentence descriptions.

Works with **Claude.ai** (web), **Claude Desktop**, and **Claude Code** - all three support the same skill format.

The skill covers all six Gemini image models:

| Marketing name | Model code | Status | Niche |
|---|---|---|---|
| **Nano Banana 3** | `gemini-nano-banana-3` | Stable (GA 2026-12-08) | **Default.** The only model with transparent PNG, layer decomposition, cutouts, layered SVG with editable text, hard masks, upscaling and 8K. Same price as 2.1 up to 4K |
| **Nano Banana 2.1** | `gemini-nano-banana-2.1` | Stable (GA 2026-10-06) | PDF input above 1K, finishing a series made on 2.1 |
| **Nano Banana 2 Lite** | `gemini-3.1-flash-lite-image` | Stable (GA 2026-06-30) | Sub-2s latency, lowest input cost, 1K only |
| **Nano Banana Pro** | `gemini-3-pro-image` | Stable (GA 2026-05-28) | Dense accurate text, style reference images, five consistent characters |
| **Nano Banana 2** | `gemini-3.1-flash-image` | Deprecated, no shutdown date | Migrate to Nano Banana 3 |
| **Nano Banana** (legacy) | `gemini-2.5-flash-image` | ⚠️ Shutdown 2027-03-15 | Migrate to Lite |

Every model spec, capability, and price in this skill is verified against Google's Gemini API docs ([aistudio.google.com/docs](https://aistudio.google.com/docs)), the Nano Banana 3 launch materials and our own test calls (2026-12-10). The full source list is in `skills/nano-banana/references/sources.md`.

**Try the interactive web generator (no install):** [maciejdzierzek.com/narzedzia/generator-promptow](https://maciejdzierzek.com/narzedzia/generator-promptow/?model=nano-banana)

## Features

- **Nano Banana 3 production tools** - how to prompt each one and how to call it: transparent RGBA PNGs, splitting an image into 3-6 layers (or generating straight into layers), object cutouts, layered SVG with live `<text>` and named groups, hard-mask edits, direct upscaling to 2K/4K/8K, depth and segmentation maps
- **A tested REST call** with no SDK, reading the response and the `usage` block, rate limits and retries
- Layout-precise prompts - the coordinate-based style Google uses in its own Nano Banana 3 showcase
- Image generation, photo editing, YouTube thumbnails, infographics, storyboards, video-to-image
- Conversational editing, multi-character consistency and up to 14 reference images, with per-model limits
- In-image translation, search grounding (web and image) and the official language list for in-image text (Polish is not on it - layered SVG is the workaround)
- Verified pricing reference, troubleshooting table and a trigger-accuracy eval suite
- Built the way Anthropic recommends: a short `SKILL.md` (~130 lines) with the rules that matter most, details in `references/` loaded only when needed

## Installation

### Claude.ai and Claude Desktop (all plans, including free)

1. Download **[nano-banana-prompt-generator-skill.zip](nano-banana-prompt-generator-skill.zip)** from this repository (click → Download raw file)
2. In Claude.ai or Claude Desktop: go to **Customize > Skills** → click **"+"** → **"Upload a skill"**
3. Upload the ZIP file and toggle the skill on

Claude will automatically use the skill when you describe a Nano Banana image task. Available on Free, Pro, Max, Team, and Enterprise plans.

> **Note:** Skills require code execution to be enabled. If you don't see the Skills section, go to **Settings > Capabilities** and enable "Code execution and file creation" first.

### Claude Code (CLI) - via plugin marketplace

```bash
/plugin marketplace add maciejdzierzek/claude-plugins
/plugin install nano-banana-prompt-generator@maciejdzierzek
```

One marketplace, all my skills - see [maciejdzierzek/claude-plugins](https://github.com/maciejdzierzek/claude-plugins). No download needed.

> **If you added this repository as a marketplace before August 2026**, switch to the command above. Claude Code registers one marketplace per name, so the old per-repo catalogues (which all used the same name) replaced each other when you installed more than one skill. This repo's catalogue still resolves, under the name `maciejdzierzek-nano`, but it is no longer the recommended path.

### Claude Code (CLI) - manual install

```bash
mkdir -p ~/.claude/skills/nano-banana
cp -r skills/nano-banana/* ~/.claude/skills/nano-banana/
```

For project-specific use:
```bash
mkdir -p /your-project/.claude/skills/nano-banana
cp -r skills/nano-banana/* /your-project/.claude/skills/nano-banana/
```

Reload Claude Code. The skill activates automatically.

### Interactive web generator (no installation)

Use directly at: [maciejdzierzek.com/narzedzia/generator-promptow](https://maciejdzierzek.com/narzedzia/generator-promptow/?model=nano-banana)
No API key, no registration, no data sent to servers. Works in your browser.

## Usage

Describe what you want - the skill picks the right model and template:

**Image Generation:**
```
Generate a Nano Banana prompt for a product photo of my coffee grinder.
Minimalist studio look, white background, space for text on the right.
```

**Photo Editing:**
```
I have a photo of a storefront in summer. Write a Nano Banana prompt
to transform it into winter while keeping the building exactly the same.
```

**YouTube Thumbnail:**
```
I need a thumbnail for my iPhone review video. Excited-person-on-left,
product-on-right layout. Help me write it.
```

**Infographic with current data:**
```
Create a Nano Banana Pro prompt for an infographic showing this quarter's
top-5 economies' GDP growth. Use real, current data via search grounding.
```

**Transparent asset (Nano Banana 3):**
```
I need a sticker of an owl in a hard hat on a transparent background
for my app. Write the Nano Banana prompt and the API settings.
```

**Editable poster (Nano Banana 3):**
```
Make me a poster with a Polish headline that I can still edit afterwards.
```

**Storyboard for Veo:**
```
Write Nano Banana prompts for 6 storyboard frames showing the same character
walking through a forest as the seasons change. Keyframes for Veo handoff.
```

## Model Selection (verified against per-model spec pages)

| Use case | Recommended model | Why |
|---|---|---|
| Anything, unless a reason says otherwise | Nano Banana 3 | Google's pick for new projects: 1K-8K, grounding, 14 ratios, 14 references, same price as 2.1 up to 4K |
| Transparent asset, layers, cutouts, editable SVG, masked fix, 8K | Nano Banana 3 | The only model with these |
| Thumbnail or poster from a finished video | Nano Banana 3 | Accepts video input (Pro does not) |
| Interactive edit loops, tightest latency | Nano Banana 2 Lite | Sub-2s, 1K only, no grounding |
| Dense accurate text, style references, five characters | Nano Banana Pro | Highest text fidelity, about 4x the default at 1K |
| PDF input above 1K, or a series already made on 2.1 | Nano Banana 2.1 | Still supported, no shutdown date |

Pricing details: see `skills/nano-banana/references/pricing.md`.

## Prompt Structures

### Image Generation

```
[Subject + adjectives] doing [action] in [setting].
[Composition/camera angle]. [Lighting/atmosphere].
[Style/medium]. [Technical specs: resolution, aspect ratio].
[Constraints or text to render if any]
```

### Photo Editing

```
[Action verb] + [specific element] + [desired result].
KEEP UNCHANGED: [list of what must stay the same].
[Style/quality requirements].
```

### YouTube Thumbnail

```
YouTube thumbnail for [TOPIC]:

SUBJECT: [person + expression + position in frame]
PRODUCT/VISUAL: [what to show on the other side]
TEXT: "[HEADLINE]" [font style, size, color, position]
BACKGROUND: [treatment]

TECHNICAL: 1280x720px, 16:9, [contrast/color notes]
```

### Infographic

```
[Type] infographic: "[TITLE]"

STRUCTURE:
- [Section 1 description]
- [Section 2 description]

DESIGN:
- Colors: Primary [HEX], Secondary [HEX], Background [HEX]
- Typography: [font style], headlines [size]pt

TECHNICAL: [resolution], [aspect ratio], all text ultra-sharp
AVOID: Drop shadows, 3D effects, gradients on charts
```

## Examples

See [examples/](examples/) for ready-to-use prompts:

- [generation.md](examples/generation.md) - product photography, portraits, cinematic scenes
- [editing.md](examples/editing.md) - object removal, season/style changes, text localization
- [youtube-thumbnails.md](examples/youtube-thumbnails.md) - tech review, before/after, tutorial layouts
- [infographics.md](examples/infographics.md) - timeline, comparison, statistical dashboard

Complete template library: [skills/nano-banana/references/prompt-examples.md](skills/nano-banana/references/prompt-examples.md).

## Golden Rules

1. **Creative Director, not keyword vomit** - Write full sentences, not tag lists like `dog, park, 4k, realistic, sunny`
2. **Edit, don't re-roll** - If an image is 80% right, ask for specific changes instead of regenerating
3. **Explain the logic** - The model understands intent. Say *why*, not just *what*
4. **Specify preservation explicitly** - Always state what must not change during edits
5. **Provide context and purpose** - "For a Brazilian gourmet cookbook" helps the model make better artistic decisions
6. **Use positive framing** - Describe what you want, not what you don't want
7. **Specify HEX codes for brand colors** - "background color: #0066CC" is more reliable than "dark blue"
8. **Match model to task** - thumbnails on Pro = wasted money; many references or grounded facts on Lite = wrong tool
9. **Never paste a `-preview` model ID** - all of them are shut down
10. **On a transparent request, never describe a background** - "white background" or "checkerboard" ruin the alpha edge

## About the Author

Built by [Maciej Dzierżek](https://maciejdzierzek.com) - consultant, trainer and creator from Poland. Specializes in helping businesses implement AI in day-to-day workflows.

- Website: [maciejdzierzek.com](https://maciejdzierzek.com)
- All AI tools: [maciejdzierzek.com/narzedzia](https://maciejdzierzek.com/narzedzia/)
- Companion skill (AI video): [kling-ai-prompt-generator](https://github.com/maciejdzierzek/kling-ai-prompt-generator)

## License

MIT - use freely, attribution appreciated.
