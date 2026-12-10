# Nano Banana - model specs and migration

Resolutions, aspect ratios, pixel sizes, the capability matrix and what changes when you move between model IDs. Read it when you set parameters in code or migrate an integration. Facts verified 2026-12-10 - sources in `sources.md`.

## Contents

- [Full model lineup](#full-model-lineup)
- [Migration notes (state as of 2026-12-10)](#migration-notes-state-as-of-2026-12-10)
- [Technical specs](#technical-specs)


## Full model lineup

Nano Banana is Google's marketing name for Gemini's native image generation. **Six** models are exposed via the Gemini API, all on Stable IDs, two of them deprecated:

| Marketing name | Model code | Status | Updated | Best for |
|---|---|---|---|---|
| **Nano Banana 3** | `gemini-nano-banana-3` | Stable (GA 2026-12-08) | Dec 2026 | **Default, Google's pick for new projects.** 1K-8K, transparent PNG, layers, cutouts, layered SVG with editable text, hard masks, upscaling, depth and segmentation maps, web + image search grounding, video input. Same price as 2.1 up to 4K |
| **Nano Banana 2.1** | `gemini-nano-banana-2.1` | Stable (GA 2026-10-06) | Oct 2026 | Still supported, no shutdown date. Pick it for PDF input above 1K or to keep an existing series pixel-identical. 1K-4K, 14 aspect ratios, up to 14 reference images |
| **Nano Banana 2 Lite** | `gemini-3.1-flash-lite-image` | Stable (GA 2026-06-30) | Jun 2026 | Latency: sub-2s, lowest input and thinking cost, fast local edits. 1K only |
| **Nano Banana Pro** | `gemini-3-pro-image` | Stable (GA 2026-05-28) | Nov 2025 | Studio-quality precision, dense/accurate text, complex graphic design, factual data visualizations, brand consistency |
| **Nano Banana 2** | `gemini-3.1-flash-image` | ⚠️ **Deprecated 2026-10-06, no shutdown date announced** | Feb 2026 | Existing code only. Migrate to Nano Banana 3 |
| **Nano Banana** (legacy) | `gemini-2.5-flash-image` | ⚠️ **Deprecated - shutdown 2027-03-15** | Oct 2025 | Nothing new. Migrate to Nano Banana 2 Lite |

Note the naming: `gemini-nano-banana-3` and `gemini-nano-banana-2.1` drop the `gemini-<version>-flash-image` pattern, so do not guess an ID from the old scheme. Google's API guide calls Nano Banana 3 its "latest high-efficiency image generation and editing model", while the launch blog calls it "our best and most precise image model yet". Pro keeps capabilities Nano Banana 3 lacks (style references, a fifth consistent character), so this skill treats them as two tools, not as old and new.

**Defaults - pick in this order:**
1. **Nano Banana 3** (`gemini-nano-banana-3`) - the right default for almost everything: thumbnails, product shots, multi-reference composition, infographics, wide banners, and every job that ends in a production asset (transparent PNG, separate layers, an SVG with editable text, a masked fix, an 8K print). Google's launch blog stresses better multi-turn and subject consistency and edits that touch one object while the rest of the scene stays intact ([blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)). Up to 4K it costs exactly what 2.1 costs.
2. **Nano Banana 2 Lite** (`gemini-3.1-flash-lite-image`) - when latency is the constraint: a snappy interactive edit loop or real-time use. At 1K it costs the same per image as the default; it is cheaper on input and on text/thinking tokens only.
3. **Nano Banana Pro** (`gemini-3-pro-image`) - when text must be flawless in a dense layout, when you need **style reference images** (up to 3, Pro only) or **five consistent characters** (Nano Banana 3 holds four), or when brand/factual accuracy is the point. About 4x the default per image at 1K, about 2x at 4K.

Keep **Nano Banana 2.1** for PDF input above 1K (Nano Banana 3 takes text, image and video, not PDF; Lite takes PDF but only outputs 1K) or to finish a series whose existing images must match.

## Migration notes (state as of 2026-12-10)

- **Moving from `gemini-nano-banana-2.1` to `gemini-nano-banana-3`:** same prices up to 4K, same 14 aspect ratios, same reference-image limits, same thinking levels. What changes: **pixel sizes differ** (16:9 at 1K is 1344x756 instead of 1376x768, 4:5 is 895x1120 instead of 928x1152), **no PDF input**, output token limit doubles to 65,536, and 8K plus the new capabilities become available. The new capabilities need the `v1beta` API version and a current SDK - see `references/nano-banana-3.md`. An old SDK still runs plain generation with the new ID through `generateContent` (we checked `google-genai` 1.72 on 2026-12-10), but has no fields for the new features.
- **`gemini-3.1-flash-image` is deprecated** since 2026-10-06, no shutdown date announced ([changelog](https://aistudio.google.com/docs/changelog), [deprecations](https://aistudio.google.com/docs/deprecations)). The deprecations page now names **Nano Banana 3** as its replacement. What changes when you swap the ID: **0.5K output is gone**, default Thinking goes from `minimal` to `medium`, image output gets cheaper at every resolution, but input ($0.50 → $1.50 per 1M tokens) and text/thinking output ($3 → $7.50 per 1M) get dearer. Reference-image limits and aspect ratios stay the same.
- **`gemini-2.5-flash-image` is deprecated**, shutdown **2027-03-15**, later than the 2026-10-02 date published earlier. Google's recommended replacement is **Nano Banana 2 Lite** (`gemini-3.1-flash-lite-image`). If a user's code or notes reference it, flag this.
- **Treat the `-preview` IDs as dead.** The deprecations page lists `gemini-3.1-flash-image-preview` and `gemini-3-pro-image-preview` under deprecated models, shutdown **2026-06-25**, with replacements `gemini-nano-banana-3` and `gemini-3-pro-image`. The API's model list still returned both on 2026-11-06, along with an undocumented `nano-banana-pro-preview`, so a listing proves nothing either way. Never emit a `-preview` image model ID.
- **Imagen is shut down** - `imagen-4.0-*` went on **2026-08-17**. Use Nano Banana models for all image generation.
- Shutdown dates on the deprecations page are the *earliest possible* dates; Google says it will give advance notice of the exact date. Re-check before planning around one.

## Technical specs

### How resolution and ratio are requested

Output size is not something you write in prose - it is a parameter. In the current docs it lives in `response_format` on the Interactions API:

```json
{
  "model": "gemini-nano-banana-3",
  "input": "...prompt...",
  "response_format": { "type": "image", "aspect_ratio": "16:9", "image_size": "2K" }
}
```

Default behaviour: the model matches the output size to the input image, or generates a 1:1 square if there is no input image. Stating "16:9" in the prompt text helps composition but does not set the canvas - set `aspect_ratio`. `image_size` needs an uppercase K: `1k` is rejected.

Note: the sampling parameters `temperature`, `top_p` and `top_k` were **deprecated across the Gemini API on 2026-07-21** ([changelog](https://aistudio.google.com/docs/changelog)). Don't hand users prompt-tuning advice built on them.

### Resolutions (output)

| Model | 0.5K (512px) | 1K | 2K | 4K | 8K |
|---|---|---|---|---|---|
| `gemini-nano-banana-3` | - | ✅ (default) | ✅ | ✅ | ✅ (`v1beta`) |
| `gemini-nano-banana-2.1` | - | ✅ (default) | ✅ | ✅ | - |
| `gemini-3.1-flash-lite-image` | - | ✅ **only** | - | - | - |
| `gemini-3-pro-image` | - | ✅ | ✅ | ✅ | - |
| `gemini-3.1-flash-image` (deprecated) | ✅ | ✅ (default) | ✅ | ✅ | - |
| `gemini-2.5-flash-image` (legacy) | - | ✅ (up to 1024x1024) | - | - | - |

0.5K exists only on the deprecated `gemini-3.1-flash-image`. On Nano Banana 3 the tiers are defined by pixel area, so 16:9 at 8K is 10880x6120. Google's launch blog calls 1K and 2K the native outputs and 4K/8K upscaled, so for fine detail don't expect 8K to add information a 2K render lacks. 4K and 8K requests can take minutes - set a client timeout of 300 s or more.

Sources: [Nano Banana 3 card](https://aistudio.google.com/docs/models/gemini-nano-banana-3), [2.1 card](https://aistudio.google.com/docs/models/gemini-nano-banana-2.1), [3.1 Flash Lite card](https://aistudio.google.com/docs/models/gemini-3.1-flash-lite-image), [aspect-ratio tables](https://aistudio.google.com/docs/image-generation#aspect-ratios-and-image-size).

### Aspect ratios

- **Nano Banana 3** - the same 14 ratios as 2.1, at 1K, 2K, 4K and 8K.
- **Nano Banana 2.1** - 14 ratios: `1:1`, `1:4`, `1:8`, `2:3`, `3:2`, `3:4`, `4:1`, `4:3`, `4:5`, `5:4`, `8:1`, `9:16`, `16:9`, `21:9`. The extreme banner ratios (`4:1`, `8:1` and their verticals) work at 1K, 2K and 4K, and 2.1 fixes the tiling artifacts those ratios could show at 2K and 4K.
- **Nano Banana 2** (deprecated) - the same 14. If a banner at 2K or 4K shows tiling, that is the reason to migrate.
- **Nano Banana 2 Lite** - the card lists 10 ratios: `1:1`, `3:2`, `2:3`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`.
- **Nano Banana Pro** - the same 10 as Lite (no extreme banner ratios).
- **Legacy 2.5** - the same 10, single resolution.

Handy exact pixel sizes at 1K on **Nano Banana 3**: `16:9` = 1344x756, `9:16` = 756x1344, `4:5` = 895x1120, `3:4` = 864x1152, `1:1` = 1024x1024, `21:9` = 1493x640, `4:1` = 2048x512, `8:1` = 2816x352. At 2K: `16:9` = 2720x1530; at 4K: 5440x3060.

Handy exact pixel sizes at 1K on Nano Banana 2.1: `16:9` = 1376x768, `9:16` = 768x1376, `4:5` = 928x1152, `1:1` = 1024x1024, `4:1` = 2048x512, `1:4` = 512x2048, `8:1` = 3072x384, `1:8` = 384x3072. At 2K and 4K these scale x2 and x4, so `8:1` at 4K is 12288x1536.

### Watermarking

All generated images carry a **SynthID** watermark ([source](https://ai.google.dev/responsible/docs/safeguards/synthid)). **Nano Banana 2 Lite additionally states "SynthID (Always On) + C2PA"** watermarking on its model card - Google's launch blog says every image generated or edited with **Nano Banana 3** carries SynthID **and C2PA Content Credentials** ([blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)); the model card itself does not mention C2PA. For the remaining models, don't promise C2PA.

### Capabilities matrix

| Capability | NB 3 | NB 2.1 | NB 2 (deprecated) | NB 2 Lite | NB Pro | Legacy 2.5 |
|---|---|---|---|---|---|---|
| Image generation + editing | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Conversational / multi-turn editing | ✅ | ✅ | ✅ | ⚠️ fast local edits only | ✅ | ✅ |
| Multiple reference images | ✅ up to 14 | ✅ up to 14 | ✅ up to 14 | ⚠️ not optimised | ✅ up to 14, incl. 3 style refs | up to 3 |
| Transparent PNG, layers, cutouts, layered SVG, hard masks, upscaling, perception maps | ✅ (`v1beta`) | ❌ | ❌ | ❌ | ❌ | ❌ |
| Video input (video-to-image) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| PDF input | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Thinking levels | `minimal`, `medium` (default), `high` | `minimal`, `medium` (default), `high` | `minimal` (default), `high` | `minimal` (default), `high` | on by default, levels not listed | ❌ |
| Search grounding (web) | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| Search grounding (image) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Batch API | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Function calling, context caching, structured outputs | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Flex / Priority inference | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ on the card, rates still on the pricing page |
| Input token limit | 131,072 | 131,072 | 131,072 | 65,536 | 65,536 | 65,536 |
| Output token limit | 65,536 | 32,768 | 32,768 | 4,096 | 32,768 | 32,768 |

Sources: per-model card pages linked at the end.

### Access points

- **Gemini API** (`generativelanguage.googleapis.com`) - direct programmatic access. The image docs are now written against the **Interactions API** (`client.interactions.create(...)`, `response_format`). A command-line client, `gemini-api`, has been in beta since 2026-10-27 ([source](https://aistudio.google.com/docs/cli)).
- **Google AI Studio** (aistudio.google.com) - free interactive playground; the right place to iterate on a prompt before spending API budget.
- **Vertex AI** - enterprise deployment.

Consumer surfaces (Gemini app) are out of scope for prompt-writing here but use the same underlying models.
