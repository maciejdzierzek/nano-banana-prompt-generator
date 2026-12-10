---
name: nano-banana
description: Write and improve prompts for Nano Banana - Google's Gemini image generation models - and pick the right model for the job. Covers text-to-image, conversational photo editing, YouTube thumbnails, infographics, storyboards, video-to-image, multi-character consistency, up to 14 reference images, in-image text translation, wide banners up to 8:1, search-grounded imagery, and the Nano Banana 3 production tools - transparent PNG assets, object cutouts, splitting an image into layers, layered SVG with editable text, hard-mask edits, upscaling to 8K, and depth or segmentation maps. Also covers which model to use (Nano Banana 3, 2.1, 2 Lite, Pro, deprecated 2 and legacy Nano Banana), per-image cost, resolutions and aspect ratios.
when_to_use: Use for any request involving Nano Banana, Nano Banana 3, Nano Banana 2.1, Nano Banana 2, Nano Banana 2 Lite, Nano Banana Pro, Gemini image generation, or the model codes gemini-nano-banana-3, gemini-nano-banana-2.1, gemini-3.1-flash-image, gemini-3.1-flash-lite-image, gemini-3-pro-image, gemini-2.5-flash-image. Trigger phrases include "generate an image", "make me a thumbnail", "edit this photo", "transparent background", "cut out this object", "split into layers", "AI-generated SVG", "editable text in an image", "upscale to 4K", "depth map", "mask edit", "infographic", "translate text in this image", "character consistency", "which Nano Banana model", and Polish requests such as "przezroczyste tło", "wytnij postać", "rozbij na warstwy", "miniatura".
---

# Nano Banana Prompting Guide

Write prompts for Google's Gemini image models and pick the right one. Facts verified against Google's docs on **2026-12-10**; model IDs and prices change, so re-verify before quoting them in a deliverable.

**Open a reference file only when the task needs it:**

| File | Open it when |
|---|---|
| `references/nano-banana-3.md` | The job uses transparency, layers, cutouts, SVG, masks, upscaling or depth maps - prompts per capability, API parameters and errors; also **a working REST call** (no SDK), reading the response and `usage`, rate limits and retries |
| `references/use-cases.md` | Thumbnails, infographics, storyboards, video-to-image, search grounding, multi-reference or translation - templates and limits |
| `references/prompt-examples.md` | You want a ready prompt to adapt, by category |
| `references/specs.md` | Setting size or ratio in code, exact pixel sizes, the capability matrix, migrating between model IDs |
| `references/pricing.md` | Cost per image, batch, grounding, budget estimates |
| `references/troubleshooting.md` | A result is wrong and you need the fix |
| `references/sources.md` | Auditing or updating this skill |

## Pick the model

| Model | Code | Use it for |
|---|---|---|
| **Nano Banana 3** (default, GA 2026-12-08) | `gemini-nano-banana-3` | Almost everything, and the only model with transparent PNG, layers, cutouts, layered SVG, hard masks, upscaling, depth/segmentation maps and 8K. Same price as 2.1 up to 4K |
| **Nano Banana 2.1** | `gemini-nano-banana-2.1` | PDF input above 1K, or finishing a series already made on 2.1 (pixel sizes differ from 3) |
| **Nano Banana 2 Lite** | `gemini-3.1-flash-lite-image` | Sub-2-second interactive edit loops. 1K only, no grounding, weak with many references |
| **Nano Banana Pro** | `gemini-3-pro-image` | Flawless text in dense layouts, **style reference images** (up to 3, Pro only), **five** consistent characters (3 holds four), brand or factual precision. About 4x the default at 1K |
| Nano Banana 2 ⚠️ deprecated | `gemini-3.1-flash-image` | Existing code only - Google names Nano Banana 3 as its replacement |
| Nano Banana (legacy) ⚠️ | `gemini-2.5-flash-image` | Nothing new - shuts down 2027-03-15, replacement Lite |

- **Never emit a `-preview` image model ID.** Google lists them all as shut down (2026-06-25). Imagen is shut down too.
- The new IDs (`gemini-nano-banana-3`, `-2.1`) do not follow the old `gemini-<version>-flash-image` pattern - never guess an ID.
- Google's API guide calls Nano Banana 3 its "latest high-efficiency" image model, the launch blog "our best and most precise image model yet". Pro keeps capabilities 3 lacks, so treat them as two tools.
- Migration details (what changes per ID swap): `references/specs.md`.

## Write the prompt

**Language.** Write the prompt in **English**, whatever language the user speaks; talk to the user in theirs. Text that must appear *inside* the image stays in its own language. Polish is not on Google's best-performance list (`EN`, `ar-EG`, `de-DE`, `es-MX`, `fr-FR`, `hi-IN`, `id-ID`, `it-IT`, `ja-JP`, `ko-KR`, `pt-BR`, `ru-RU`, `ua-UA`, `vi-VN`, `zh-CN`): proof-render Polish headlines in raster images. For flat graphics, Nano Banana 3's layered SVG returns text as live `<text>` - in our test (2026-12-10) a Polish title with ą, ę, ć, ń, ó, ś, ź came out right first time, and a wrong letter is fixed in the file. For text-heavy images, Google's own tip: generate the exact copy in one turn, then ask for the image with it.

**Rules:**
1. **Full sentences, not tag lists** - describe the scene like a creative director.
2. **Edit, don't re-roll** - if 80% is right, ask for the change and state what stays.
3. **Say why** - the models think before drawing (thinking is always on); purpose ("for a Brazilian gourmet cookbook") steers the choices.
4. **Positive framing** - "an empty street", not "no cars".
5. **Canvas is a parameter** - set `aspect_ratio` and `image_size` (uppercase `K`) in the request; writing "16:9" in the prompt only helps composition. Without them you get a square or the input's size.
6. **Length follows precision** - Google's own Nano Banana 3 prompts run 200-400 words; every clause pins a position, material or light. A long list of adjectives does not help.

**Six factors** every strong prompt covers: subject, action, setting, composition (angle, framing), lighting/atmosphere, style/medium.

Text-to-image template:
```
[Subject + adjectives] [action] in [setting].
[Composition/camera angle]. [Lighting/atmosphere].
[Style/medium]. [Text to render, in quotes, with font style and placement, if any]
```
```
A stoic robot barista with glowing blue optics preparing an espresso in a minimalist
Scandinavian cafe. Wide shot, rule of thirds. Soft morning light through large windows.
Cinematic 3D, photorealistic, shallow depth of field.
```

Edit template - action verb (Replace, Remove, Add, Change, Transform, Colorize, Translate, Enhance, Restore) + element + result, then what stays:
```
Replace the white top with a black t-shirt.
KEEP UNCHANGED: face, hairstyle, pose, background, lighting.
Photorealistic, natural shadows.
```

**Conversational editing.** Stay in the same conversation (`previous_interaction_id` in the API) and describe only the change: "Change the background to a blurred modern office." → "Add glasses." → "Make the lighting warmer." The model keeps the visual context.

**Layout-precise prompts** - the pattern of every showcase prompt on Google DeepMind's Nano Banana 3 page. Use it when positions matter (storyboard frames, thumbnails with a text zone, diagrams):
- open with ratio and shot: `16:9 widescreen 0-degree tabletop-level photograph captured on an 85mm lens...`
- `Follow this exact spatial layout:` then a box per element in percent of the frame: `a tall glass anchored off-center left across x=18-50%, y=10-86%`, `linen tabletop (y=72-100%)`
- light with direction and clock position, plus where shadows fall: `sunlight from upper-left at 10 o'clock, crisp shadows rightward across x=68-100%`
- optics: focal length, aperture, shutter
- close with exclusions stated as facts: `Zero hands, zero text, full-bleed, no borders.`

**Exact colours and fonts.** Use HEX codes ("background #0066CC"); Nano Banana 3 also takes named fonts ("headline in a condensed grotesque like Bebas Neue").

**Same person or product across images.** Give reference images roles (Image 1 = identity, Image 2 = setting, Image 3 = lighting) and name what stays: "the same woman as in the reference image - same face, same hairstyle, same navy blazer". Phrasing like "identity locked" / "100% identical" has triggered empty `IMAGE_OTHER` responses on Pro; describe the same person instead. Limits per model and the storyboard workflow: `references/use-cases.md`.

## Nano Banana 3: production assets and precision edits

Only on `gemini-nano-banana-3`, only through the `v1beta` API. Most are switched on by a parameter, and **the prompt must agree with it**. Full prompts, parameters, limits and 400 errors: `references/nano-banana-3.md`.

| You need | Capability and parameter | Prompt rule | Our test, 2026-12-10 |
|---|---|---|---|
| Sticker, icon, logo, character to composite | Transparent background - `background: "transparent"` | Describe the subject only. **Never mention a background** ("white", "checkerboard", "green screen" leave fringes or paint the checkerboard). For icons add `crisp silhouette edges, zero white outline, zero outer glow, and zero drop shadow` | Curly flyaway hair came out clean on any background |
| Pieces of an existing image; "the same room, empty" | Layer decomposition - no parameter; PNG, `high` thinking | Number and name every layer; `keep every element at its EXACT original pixel coordinates and scale`. Layer 0 = background with removed objects painted in | Kitchen split into empty room, tall units, base units, sockets; recomposed with zero offset |
| A new scene as parallax layers | Same, without an input image | `Generate ... directly as 3 separate full-canvas registered layers aligned to the same horizon: (1) ... as an opaque background, (2) ... on a transparent background, ...` | not tested |
| Objects lifted out of a photo or sheet | Object segmentation - `background: "transparent"` | Name each object; say *original position* (to composite back) or *centered with even transparent margins* (sticker). Look-alikes: clean original as Image 1 + copy with a red box as Image 2 | Five figures from one sheet, one PNG each, in order, one call |
| Poster, infographic, character whose text and parts stay editable | Layered SVG - `task: "svg_layering"` | Quote every piece of copy (each becomes `<text>`); **list the parts you want as groups** - the `<g>` groups are named after them | Pure vector, correct Polish diacritics, groups named as listed. Fonts referenced by name only; groups flat, not nested; single turn only |
| Change one region, keep the rest | Hard mask edit - `base_image` + `mask` | Describe what fills the white area, not a change to the scene around it | Rest untouched, but a 25 px mask leaked ~15 px; would not grow a cabinet over a socket (erased the socket) - partial occlusion stays a compositing job |
| A bigger version of an approved image | Direct upscaling - `task: "upscale"` | **No prompt at all** - images only. Draft at 1K, upscale the keeper | not tested |
| Depth, normals, per-object masks | Dense perception - no parameter; PNG | Use Google's colour-code templates verbatim (in the reference file) | Plausible kitchen depth map |

Not available through the API: tap-to-select and drag-with-shadow editing (Gemini app, Flow, Adobe, Figma). The blog's "scene-aware effects" in SVG are not documented for the API and did not show up in our tests - don't promise them.

## Use cases at a glance

Details, templates and limits for each: `references/use-cases.md`.

- **YouTube thumbnail** - 1K is enough (1280x720 spec). Face on one side, 3-5 word bold headline, high contrast, keep the bottom-right corner clear (timestamp). From a finished video: pass the YouTube URL or file and ask for a specific moment - Nano Banana 3, 2.1 and Lite take video, Pro does not.
- **Infographic** - Pro for dense raster text; Nano Banana 3 layered SVG when labels must stay editable or be translated. Give structure, HEX palette and typography explicitly.
- **Factual or current visuals** (weather, places, products the model may not know) - enable the `google_search` tool in the request (Nano Banana 3, 2.1 or Pro); a phrase in the prompt does not switch grounding on. No grounded likenesses of real people. Show `search_suggestions` to end users.
- **Storyboard / keyframes for video** - first frame fully specified, then conversational edits per frame with the same character description; export frames as references for the video model.
- **Many references** - up to 14 images: on Nano Banana 3 up to 10 objects and 4 characters; Pro 6 objects, 5 characters and 3 style references.
- **In-image translation** - "Update this image to [language]. Do not change any other elements. Match the original font style and weight."
- **Wide banners** - `4:1`, `8:1`, `1:4`, `1:8` exist on Nano Banana 3 and 2.1 (and the deprecated 2), not on Pro or Lite.

## Quick facts

- Sizes: Nano Banana 3 1K (default) to 8K, 2.1 and Pro up to 4K, Lite 1K. 8K and the new capabilities need `v1beta`; 4K/8K, layers and SVG can take minutes - client timeout 300 s+.
- Output: Nano Banana 3 returns JPEG for opaque images unless you ask for `mime_type: "image/png"`.
- Thinking levels (Nano Banana 3, 2.1): `minimal`, `medium` (default), `high` - `high` for dense layouts, many objects, layer splits.
- Cost: Nano Banana 3 and 2.1 cost $0.0336 / $0.0504 / $0.113 per image at 1K / 2K / 4K, Nano Banana 3 $0.3402 at 8K; Pro $0.134 at 1K-2K. No free tier for image models. Details and batch rates: `references/pricing.md`.
- Every image carries SynthID; Google's blog adds C2PA for Nano Banana 3.

## Don't

- Tag soup (`dog, park, 4k, realistic`) or cliché boosts (`masterpiece, trending on artstation`)
- Re-rolling from scratch when 80% is right, or editing without saying what stays
- Celebrity names - describe attributes instead
- Background words on a transparent request; text prompts on an upscale request
- Promising transparency, layers, SVG, masks, upscaling or 8K on any model other than Nano Banana 3
- `-preview` IDs, new work on `gemini-3.1-flash-image`, Lite for hard jobs, Pro for plain thumbnails

More symptoms and fixes: `references/troubleshooting.md`. Sources and what this skill deliberately does not claim: `references/sources.md`.
