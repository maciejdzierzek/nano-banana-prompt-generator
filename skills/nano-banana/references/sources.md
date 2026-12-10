# Nano Banana - verification and sources

For whoever audits or updates this skill next. Not needed to write a prompt.

## Contents

- [Verification & Sources](#verification--sources)

## Verification & Sources

Every numeric claim, model ID, capability flag, and price in this skill is sourced from Google's official Gemini API docs, verified on **2026-12-10**. Statements marked "our test" come from ten API calls we ran on 2026-12-10; they describe model behaviour, not prices or guarantees.

The docs moved from `ai.google.dev/gemini-api/docs/` to `aistudio.google.com/docs/`; old URLs redirect with a 301. Raw markdown is still served at `ai.google.dev/gemini-api/docs/<page>.md.txt`, and it is the version to read: the rendered deprecations page collapses its model tables, including the Nano Banana one, so a headless-browser dump misses them.

- **Image generation guide**: https://aistudio.google.com/docs/image-generation (add `?generate-content=true` for the generateContent field names)
- **Nano Banana 3 card** (`gemini-nano-banana-3`): https://aistudio.google.com/docs/models/gemini-nano-banana-3
- **Nano Banana 3 launch blog** (C2PA, native 1K/2K, where it is available): https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- **Google DeepMind Nano Banana 3 page** (showcase prompts with coordinate layouts): https://deepmind.google/models/nano-banana/nano-banana-3/
- **Gemini Cookbook** (working notebooks, perception prompt templates and decoders): https://github.com/google-gemini/cookbook - `quickstarts/Get_Started_Nano_Banana.ipynb`, `quickstarts/Promptable_visual_perception.ipynb`
- **Nano Banana 2.1 card** (`gemini-nano-banana-2.1`): https://aistudio.google.com/docs/models/gemini-nano-banana-2.1
- **Nano Banana 2 card** (`gemini-3.1-flash-image`): https://aistudio.google.com/docs/models/gemini-3.1-flash-image
- **Nano Banana 2 Lite card** (`gemini-3.1-flash-lite-image`): https://aistudio.google.com/docs/models/gemini-3.1-flash-lite-image
- **Nano Banana Pro card** (`gemini-3-pro-image`): https://aistudio.google.com/docs/models/gemini-3-pro-image
- **Nano Banana legacy card** (`gemini-2.5-flash-image`): https://aistudio.google.com/docs/models/gemini-2.5-flash-image
- **Pricing page**: https://aistudio.google.com/docs/pricing
- **API release notes** (GA dates, deprecations, sampling params): https://aistudio.google.com/docs/changelog
- **Deprecations and shutdown dates**: https://aistudio.google.com/docs/deprecations
- **SynthID watermark**: https://ai.google.dev/responsible/docs/safeguards/synthid
- **Video generation** (Veo shutdown, Gemini Omni Flash): https://aistudio.google.com/docs/video

Key dates from those sources, worth re-checking on each audit:

| Date | Event |
|---|---|
| 2026-05-28 | `gemini-3.1-flash-image` + `gemini-3-pro-image` GA; video-to-image launched |
| 2026-06-25 | `-preview` image model IDs listed as shut down |
| 2026-06-30 | `gemini-3.1-flash-lite-image` (Nano Banana 2 Lite) GA |
| 2026-07-21 | `temperature` / `top_p` / `top_k` deprecated API-wide |
| 2026-08-17 | Imagen 4 models shut down |
| 2026-10-06 | `gemini-nano-banana-2.1` GA; `gemini-3.1-flash-image` deprecated, no shutdown date |
| 2026-10-22 | Veo 3.1 Preview shut down in the Gemini API |
| 2026-12-08 | `gemini-nano-banana-3` GA; named replacement for `gemini-3.1-flash-image`; 2.1 stays, no shutdown date |
| 2027-03-15 | `gemini-2.5-flash-image` shutdown |

Things this skill **does not** claim because the official docs do not confirm them, or contradict themselves:
- A "100+ languages" count for text rendering. The docs list 15 best-performance locales (Polish not among them) and say nothing about a total.
- C2PA on any model except Nano Banana 2 Lite (named on its card) and Nano Banana 3 (named in the launch blog, not on the card).
- That 4K and 8K on Nano Banana 3 are native renders. The API takes them as `image_size`, the launch blog calls 1K and 2K native and 4K/8K upscaled.
- Interactive editing (tap to select, drag with shadows) through the API - those are app and partner-tool features. Also not claimed: "scene-aware effects" in API SVG output; the blog mentions them, the API docs and our tests show only editable text and groups.
- That hard masks are pixel-exact at any width. Google says unmasked pixels are preserved; in our test a 25 px strip leaked about 15 px. Why (mask resolution, patch grid) is not documented.
- That "identity locked" phrasing is safe or unsafe on Nano Banana 3. One test passed; earlier refusals were on Pro and intermittent.
- That `-preview` IDs fail or work. The deprecations page lists them as shut down, the API model list still returned them on 2026-11-06, and nobody tested a generation call.
- Anything about `nano-banana-pro-preview`. It appears in the API model list and nowhere in the docs.
- Extreme ratios on Lite. Its card headline says "14 aspect ratios" but it lists 10, and the guide's size tables have no Lite tab.
- Tokens per 4K image on Nano Banana 2.1. The pricing page says 3780 ($0.113), the guide's table says 2520. The dollar figures here follow the pricing page.
- Pro's exact high-fidelity count beyond the table. The reference-image table says up to 6 objects, 5 characters and 3 style images; the Limitations list still says "5 images with high fidelity".
- Batch prices for Pro and the deprecated Nano Banana 2. Their pricing sections show only a Standard tab, while their cards list Batch as supported and the Batch API page promises 50% of standard cost in general.
- Default model claims for the consumer Gemini app - this skill targets the API.

If you discover a claim is wrong, fix it where it lives (`SKILL.md` or the reference file) and here, with the corrected fact and its source URL.
