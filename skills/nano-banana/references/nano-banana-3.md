# Nano Banana 3 - prompting and API reference for the new capabilities

How to prompt each Nano Banana 3 capability, then the parameters, rules and errors to use it in code. `SKILL.md` has the summary table. Source: Google's Gemini API docs, verified **2026-12-10** - the image generation guide (https://aistudio.google.com/docs/image-generation), the model card (https://aistudio.google.com/docs/models/gemini-nano-banana-3) and the Gemini Cookbook notebooks `quickstarts/Get_Started_Nano_Banana.ipynb` and `quickstarts/Promptable_visual_perception.ipynb`. Statements marked "our test" come from our API calls on 2026-12-10.

## Contents

- [Prompting: Transparent background](#prompting-transparent-background)
- [Prompting: Layer decomposition (and generating straight into layers)](#prompting-layer-decomposition-and-generating-straight-into-layers)
- [Prompting: Object segmentation (cutouts)](#prompting-object-segmentation-cutouts)
- [Prompting: Layered SVG with editable text](#prompting-layered-svg-with-editable-text)
- [Prompting: Hard mask edit](#prompting-hard-mask-edit)
- [Prompting: Direct upscaling](#prompting-direct-upscaling)
- [Prompting: Dense visual perception (depth, normals, masks)](#prompting-dense-visual-perception-depth-normals-masks)
- [What the API does not do](#what-the-api-does-not-do)
- [Prerequisites that apply to every capability below](#prerequisites-that-apply-to-every-capability-below)
- [Minimal working call (REST, no SDK)](#minimal-working-call-rest-no-sdk)
- [Rate limits and retries](#rate-limits-and-retries)
- [Field names: Interactions API vs generateContent](#field-names-interactions-api-vs-generatecontent)
- [Native alpha transparency](#native-alpha-transparency)
- [Layer decomposition (3-6 layers in one call)](#layer-decomposition-3-6-layers-in-one-call)
- [Object segmentation (cutouts)](#object-segmentation-cutouts)
- [Promptable dense visual perception](#promptable-dense-visual-perception)
- [Direct upscaling](#direct-upscaling)
- [Layered SVG](#layered-svg)
- [Hard mask editing](#hard-mask-editing)
- [Limits that differ from Nano Banana 2.1](#limits-that-differ-from-nano-banana-21)
- [Errors you will meet](#errors-you-will-meet)

## Prompting: Transparent background

Describe the subject only. **Do not mention any background** - not "white background", "solid background", "checkerboard" or "green screen"; the model can paint the checkerboard into the pixels or leave a light or dark fringe. If you must say something, say `isolated on a transparent background`. For game and UI assets add the edge clauses Google uses: `crisp silhouette edges, zero white outline, zero outer glow, and zero drop shadow`. For glass, smoke and soft shadows state the alpha behaviour: `a crystal goblet, semi-transparent in the alpha channel`.

```
Studio portrait of a smiling woman TV presenter in her 30s with voluminous curly auburn hair and
loose flyaway strands, navy blazer, waist-up, three-quarter view, soft key light from upper-left.
Isolated subject, crisp hair edges, zero outer glow, zero drop shadow.
```

Edits to a transparent PNG keep its alpha ("Turn the brass into weathered verdigris copper. Keep the original silhouette and transparency intact."). To put the asset into a scene, edit it with `background: "opaque"` and describe the scene.

## Prompting: Layer decomposition (and generating straight into layers)

Name every layer and number them; "split this into layers" gives worse boundaries. Pin the geometry in words:

```
Decompose this image into 4 separate full-canvas registered layers, keeping every element at its
EXACT original pixel coordinates and scale (do not re-center, enlarge, or crop any layer):
(1) the clean, fully inpainted empty room - walls, window, door frame and floor - with all furniture removed,
(2) the tall cabinets on the left isolated at their exact original position and size on a transparent background,
(3) the base cabinets with the countertop, sink and hob isolated at their exact original position on a transparent background, and
(4) the wall sockets and the light switch isolated at their exact original position on a transparent background.
```

The first returned image (Layer 0) is always the background with the removed objects painted in - this is how you get "the same room, empty". The same wording without an input image generates a **new** scene directly as layers, for example a parallax backdrop: `Generate a stylized 16:9 side-scroller forest scene directly as 3 separate full-canvas registered layers aligned to the exact same horizon and scale: (1) the distant sky and mountains as an opaque background, (2) midground trees and a bridge isolated on a transparent background, and (3) foreground mushrooms and grass along the bottom edge on a transparent background.`

Layers are raster. Text inside a layer is still pixels - leave text out and add it as real text, or use layered SVG.

## Prompting: Object segmentation (cutouts)

Name the object precisely and say where it should sit: `Keep the object at its original canvas position, scale, lighting, and edge detail` (to composite back) or `Center the isolated object on the canvas with even transparent margins` (sticker, catalogue). Say what goes away: `Remove all other objects, shadows on the counter, and background.` Several objects: number them, one image comes back per object. Look-alike objects: draw a red box on a copy, send the clean original as Image 1 and the marked copy as Image 2, and ask for the object marked in Image 2 extracted from Image 1 "with zero red outline".

## Prompting: Layered SVG with editable text

Prompt it like a flat graphic and **list the parts you want as separate groups** - the model names its `<g>` groups after them. Asked for "head, each eye, beak, hard hat, body, left wing, right wing, each foot, blueprint", it returned groups `head`, `eye-left`, `eye-right`, `beak`, `hard-hat`, `body`, `wing-left`, `wing-right`, `foot-left`, `foot-right`, `blueprint` - a character ready to rig in code. Put every piece of copy in quotes; each becomes a `<text>` element you can rewrite, restyle or translate in the file.

```
A friendly cartoon mascot for an animation rig: a small round owl architect wearing a yellow hard hat
and holding a rolled blueprint, full body, front view, standing. Flat vector style with 2-3 tones per
part, closed shapes, clearly separated parts: head, each eye, beak, hard hat, body, left wing, right
wing, each foot, blueprint. Palette: #6B7F6E body, #F2C14E hat, #FFFFFF eyes, #2B2B2B outlines.
```

What to expect (our test, 2026-12-10):
- The SVG matches the PNG preview shape for shape. It is real vector (paths, circles, rects), no embedded bitmap. Detail is that of a clean flat illustration - photographic texture does not survive.
- **Fonts are referenced by name, not embedded** (`'Montserrat', sans-serif`). Without the font installed, a renderer substitutes another one. Install the font, convert text to paths, or swap the `font-family`.
- Groups come back **flat, in drawing order** - the eyes are not nested inside the head. Nest them in code before rigging, or ask in the prompt (`nest the eyes and beak inside the head group`).
- One turn only: you cannot refine the SVG conversationally. Edit the file, or generate again.

## Prompting: Hard mask edit

The mask decides *where*, the prompt decides *what*. Describe the result inside the white area and how it should blend with the untouched pixels around it: `Replace the cracked blue mug inside the masked area with a matte terracotta ceramic mug with a carved leaf pattern, matching the soft workshop lighting.` Use it when a prompt-only edit keeps "improving" parts of the image you needed untouched, or when a change has to stay inside a region.

Limits we hit (2026-12-10): describe what fills the white area, not a change to the scene around it - asked to "extend the cabinet so it covers half of the socket", the model left everything as it was; asked to "fill the masked area with the cabinet's side panel", it erased the whole socket, including the half outside the mask, and did not widen the cabinet. Treat a mask a few dozen pixels wide as approximate. Making one object partly cover another is still a job for compositing in code (or for layers: cut the object out, then place it).

## Prompting: Direct upscaling

No prompt at all - the request carries only images; any text is an error. Iterate at 1K, upscale the approved image to 2K, 4K or 8K. Going straight to 4K in one generation is cheaper than generating 2K and upscaling it; upscaling pays off when you threw away several drafts first.

## Prompting: Dense visual perception (depth, normals, masks)

The prompt *is* the specification: it defines the colour code, and the model returns a map in that code. Use Google's templates verbatim (`references/nano-banana-3.md` and the Cookbook notebook) and ask for PNG. Steer ambiguous geometry in plain words - depth of the glass or of what is behind it; normals of the person in a photo or of the paper it is printed on.

## What the API does not do

Google's launch pages show interactive editing - tapping or scribbling on an object, dragging it while its shadow follows. Those are features of the Gemini app, Google Flow, Adobe and Figma built on the model. The blog also promises "scene-aware effects" in SVG output "in the API or Google Flow" (shadows that shift, labels that follow curved surfaces), but the API docs document only live `<text>` and `<g>` groups, and our SVG tests returned exactly that. Through the API, promise the seven capabilities above and nothing more until you have seen it in a real response.

## Prerequisites that apply to every capability below

- **Model:** `gemini-nano-banana-3` only. None of these work on Nano Banana 2.1, Lite, Pro or 2.
- **API version `v1beta`.** Python: `genai.Client(http_options={"api_version": "v1beta"})`. JavaScript:
  `{ httpOptions: { apiVersion: "v1beta" } }`. REST: `POST https://generativelanguage.googleapis.com/v1beta/interactions`
  (Interactions API) or `/v1beta/models/gemini-nano-banana-3:generateContent`. `8K` output also needs `v1beta`.
- **SDK version.** The Cookbook requires `google-genai >= 3.8.0` for the Nano Banana 3 Interactions fields.
  Older SDKs can still run plain generation with the new model ID through `generateContent`, but their
  `ImageConfig` has no `background` field, so new capabilities need a current SDK or a raw REST call.
- **Timeouts.** Layer decomposition, layered SVG, mask edits, upscaling to 4K/8K and 4K/8K generation at
  `high` thinking can take several minutes. Set a client timeout of **300 s or more**.
- **Output format.** With no `mime_type`, an opaque result comes back as **JPEG**. Ask for
  `"mime_type": "image/png"` whenever you need lossless output (layers, masks, perception maps).
- **Multiple images in one response** (layers, several cutouts, SVG + preview): iterate over
  `interaction.steps`, take every `model_output` step and every content block of `type == "image"`.
  `interaction.output_image` returns only the last one.
- **Do not send** `max_output_tokens` (can make image requests fail) or `temperature` / `top_p` (they only
  affect the text model). Control speed and quality with `thinking_level` and `image_size`.

## Minimal working call (REST, no SDK)

The pattern our test calls used on 2026-12-10 - plain Python, no SDK, so it works whatever `google-genai` version is installed.
The body takes the same snake_case fields as the SDK examples in this file.

```python
import base64, json, os, urllib.request

body = {
    "model": "gemini-nano-banana-3",
    "input": "A brass steampunk compass game icon, crisp silhouette edges, zero outer glow, zero drop shadow.",
    # with images: "input": [{"type": "text", "text": "..."},
    #                        {"type": "image", "mime_type": "image/png", "data": "<base64>"}]
    # with a video: {"type": "video", "uri": "https://www.youtube.com/watch?v=...", "mime_type": "video/mp4"}
    #               (public YouTube URL, or the uri of a file uploaded through the Files API)
    "response_format": {"type": "image", "background": "transparent", "mime_type": "image/png",
                        "aspect_ratio": "1:1", "image_size": "2K"},
    # optional: "generation_config": {"thinking_level": "high"}            # or {"image_config": {"task": "svg_layering"}}
    # optional: "previous_interaction_id": "<id of the previous response>"  # conversational edit
    # optional: "tools": [{"type": "google_search", "search_types": ["web_search", "image_search"]}]
}
req = urllib.request.Request(
    "https://generativelanguage.googleapis.com/v1beta/interactions",
    data=json.dumps(body).encode(), method="POST",
    headers={"Content-Type": "application/json", "x-goog-api-key": os.environ["GEMINI_API_KEY"]})
with urllib.request.urlopen(req, timeout=300) as r:
    resp = json.load(r)

images = []
for step in resp["steps"]:
    if step["type"] == "model_output":
        for block in step.get("content", []):
            if block["type"] == "image":
                images.append((block["mime_type"], base64.b64decode(block["data"])))
            elif block["type"] == "text":
                print(block["text"])            # explanations - or the reason no image came back
for i, (mime, data) in enumerate(images):
    ext = {"image/png": "png", "image/jpeg": "jpg", "image/svg+xml": "svg"}.get(mime, "bin")
    open(f"out-{i}.{ext}", "wb").write(data)
print(resp["id"], resp["usage"])                 # keep the id for the next turn
```

What the response looks like (our calls): top-level `id`, `status`, `model`, `usage` and `steps`. `steps` mixes
`thought`, `processing_call` / `processing_result` and `model_output` entries; only `model_output` carries
content. A layer split returns one `model_output` per layer; layered SVG returns the `image/svg+xml` block and
then the `image/png` preview.

**Read the cost from `usage`, don't estimate it.** Fields we saw: `total_input_tokens`, `input_tokens_by_modality`
(an input image counted 1,120 tokens), `total_output_tokens`, `output_tokens_by_modality` (image tokens: 1,120 at 1K,
1,680 at 2K), `total_thought_tokens` (billed at the text rate, often as large as the image itself). Multiply by the
rates in `pricing.md`. On layered SVG the response reported no image tokens at all - the whole output counted as
text/thinking.

## Rate limits and retries

- **No free tier** for `gemini-nano-banana-3` - requests need a billed project. Standard limits per usage tier
  ([rate limits](https://aistudio.google.com/docs/rate-limits#gemini-nano-banana-3), 2026-12-10): Tier 1 - 100
  requests/min, 500,000 tokens/min, 1,000 requests/day; Tier 2 - 1,000 / 1,000,000 / 15,000; Tier 3 - 5,000 /
  10,000,000 / unlimited. Google notes the limits are not guaranteed.
- `429` = a limit hit: slow down, batch the rest (Batch API halves the price, up to 24 h turnaround).
- `503` at peak times: wait about 40 s and resend the same request unchanged (our practice, not documented).
- A `model_output` with text and no image: the model declined or misunderstood. Read the text, rephrase the
  prompt (describe the person or object instead of instructing "identity locked"), resend. Do not loop
  blindly - each try is billed for its thinking tokens.

## Field names: Interactions API vs generateContent

| What | Interactions API | generateContent |
|---|---|---|
| Background | `response_format.background`: `"auto"` / `"transparent"` / `"opaque"` | `imageConfig.background`: `"AUTO"` / `"TRANSPARENT"` / `"OPAQUE"` |
| Size and ratio | `response_format.image_size`, `response_format.aspect_ratio` | `imageConfig.imageSize`, `imageConfig.aspectRatio` |
| Task | `generation_config.image_config.task`: `"upscale"` / `"svg_layering"` | `imageConfig.task`: `"UPSCALE"` / `"SVG_LAYERING"` |
| Thinking | `generation_config.thinking_level`: `"minimal"` / `"medium"` / `"high"` | `thinkingConfig.thinkingLevel` |
| Mask roles | `annotations: [{"type": "image_metadata", "reference_type": "base_image" \| "mask"}]` on an image block | `Part.image_metadata.reference_type`: `"BASE_IMAGE"` / `"MASK"` |
| Follow-up turn | `previous_interaction_id` | chat history |

The examples below use the Interactions API, which is what Google's current docs are written against.

## Native alpha transparency

```python
client.interactions.create(
    model="gemini-nano-banana-3",
    input="A brass steampunk compass game icon with crisp silhouette edges, zero white outline, zero outer glow, and zero drop shadow.",
    response_format={"type": "image", "background": "transparent", "mime_type": "image/png",
                     "aspect_ratio": "1:1", "image_size": "2K"},
)
```

| `background` | Behaviour | Default MIME | Allowed `mime_type` |
|---|---|---|---|
| `auto` (default) | Model decides from the prompt and the input's alpha | PNG if transparent, JPEG if opaque | png, jpeg, unset |
| `transparent` | Forces an RGBA PNG | PNG | png or unset - **`image/jpeg` returns 400** |
| `opaque` | Forces an opaque image, even when editing an RGBA input | JPEG | png, jpeg, unset |

- Editing an RGBA PNG keeps its alpha through material, colour, lighting and style edits. Keep
  `transparent` to stay transparent, switch to `opaque` to drop the asset into a new background.
- `transparent` applies to **every** image in the response.
- Post-processing: empty areas can hold trace pixels with alpha 1-5, so treat `alpha < 16` as empty when
  cropping or slicing sprite sheets. Check the min/max of the alpha channel, not the PNG mode - an opaque
  image can still be RGBA with 255 everywhere.

## Layer decomposition (3-6 layers in one call)

Input: the source image plus a prompt that **names every layer**. Output: Layer 0 = the background with
the removed subjects painted in; Layers 1-N = each named element on a full-canvas transparent RGBA PNG at
its original position and scale. Stack 0 at the bottom.

```python
client.interactions.create(
    model="gemini-nano-banana-3",
    input=[{"type": "image", "mime_type": "image/png", "data": b64},
           {"type": "text", "text": "Decompose this image into 4 separate full-canvas registered layers, keeping every element at its EXACT original pixel coordinates and scale (do not re-center, enlarge, or crop any layer): (1) the clean, fully inpainted background with all foreground subjects and text removed, (2) ... isolated at its exact original position and size on a transparent background, (3) ..., and (4) ..."}],
    generation_config={"thinking_level": "high"},
    response_format={"type": "image", "aspect_ratio": "3:4", "mime_type": "image/png", "image_size": "2K"},
)
```

Rules:
- **Omit `background` or set `auto`.** `transparent` would make Layer 0 transparent too.
- Set `mime_type: image/png`, or Layer 0 comes back as JPEG.
- Pass the source's exact `aspect_ratio`. Use `high` thinking for dense layouts; prototype at `minimal` or
  `medium` and 2K.
- Layer 0 is regenerated across the whole frame, so pixels outside the removed objects can shift. If they
  must stay byte-exact, keep the original and blend Layer 0 only inside a dilated mask of the foreground layers.
- Layers are raster. For editable typography, leave text out of the layers and set it as real text, or use
  layered SVG instead.
- **Generating a new scene directly as layers** works the same way without an input image (Cookbook
  example: a 16:9 side-scroller forest as sky, midground and foreground layers for parallax).

## Object segmentation (cutouts)

Prompt + `background: "transparent"`. Say whether the cutout keeps its **original canvas position** (for
re-compositing) or is **centered with even transparent margins** (stickers, catalogue, UI icons).

- Several objects in one call: number them; one image per object comes back, in order. Use `high` thinking.
- Crowded scene with look-alike objects: send the clean original as Image 1 and a copy with a bold red box,
  circle or arrow around the target as Image 2; ask to extract the marked object from Image 1 "with zero red
  outline". The clean Image 1 keeps red pixels off the cutout's edges.
- Preserves fine edges: hair, fur, foliage, glass.

## Promptable dense visual perception

No special parameter or endpoint: a plain prompt that defines a colour encoding, with
`mime_type: "image/png"` (JPEG compression corrupts flat colour IDs and depth values). Outputs decode
deterministically:

- **Instance segmentation:** "Segment each [object] in a distinct solid color, the other pixels will be
  solid black. No gradients, no borders, just solid colors." Handles hundreds of small repeating objects.
- **Semantic, referring and reasoning segmentation, box and point prompts** (boxes as `[ymin, xmin, ymax, xmax]`
  in 0-1000, points as `y, x`) - templates in the Cookbook notebook.
- **Metric depth:** rainbow ramp from black (0 m) through red, yellow, green, cyan, blue, magenta to white
  (infinity), with the metre value of each stop written into the prompt. Decode with nearest-neighbour
  resizing only. A sentence at the end steers glass: depth of what is behind it, or of the glass itself.
- **Surface normals:** camera-space, +x right, +y up, +z toward viewer, RGB = ((1-nx)/2, (1+ny)/2, (1+nz)/2) x 255,
  with the named colours of the main directions in the prompt. A closing sentence picks what to describe
  (the person in a photo vs the crumpled paper it is printed on).

The full prompts and NumPy decoders are in `quickstarts/Promptable_visual_perception.ipynb`. Uses for us:
depth for parallax and 2.5D camera moves, normals for relighting, masks for compositing.

## Direct upscaling

```python
client.interactions.create(
    model="gemini-nano-banana-3",
    input=[{"type": "image", "mime_type": "image/jpeg", "data": b64}],   # images only, no text
    generation_config={"image_config": {"task": "upscale"}},
    response_format={"type": "image", "image_size": "4K", "mime_type": "image/png"},
)
```

- **Image-only input**, 1-14 images (one output per input, in order), or `previous_interaction_id` to
  upscale the previous turn's image. **Any text block returns 400.** The upscaler writes its own detail prompt.
- **No `aspect_ratio`** (400). The input ratio is kept, and must be between 1:8 and 8:1.
- Input sides 16-16,384 px, at most 8192x8192 pixels in total.
- Target `2K` (default), `4K` or `8K`. **8K needs at least a 2K-tier input** - go 1K → 2K → 8K.
  4K means 4x scaling up to 2,048 patches of 32x32 px and 2x above that (512x512 → 2048x2048).
- No tools, `thinking_level` has no effect.
- Billing: 1,120 input tokens per image, output billed at the tier actually produced, capped at the
  requested one (512x512 asked at 4K produces 2048x2048 and bills as 2K).

Workflow from the Cookbook: draft and iterate at 1K, then upscale only the approved image.

## Layered SVG

```python
client = genai.Client(http_options={"api_version": "v1beta", "timeout": 300_000})
client.interactions.create(
    model="gemini-nano-banana-3",
    input="A minimalist mid-century modern poster for a jazz festival in Paris, bold geometric saxophone silhouette, warm terracotta, navy, and cream palette, clean title 'PARIS JAZZ 2026'.",
    response_modalities=["text", "image"],
    generation_config={"image_config": {"task": "svg_layering"}, "thinking_level": "medium"},
    response_format={"type": "image", "aspect_ratio": "3:4", "image_size": "2K"},
)
```

- Returns a self-contained `image/svg+xml` file with live `<text>` elements and `<g>` groups **plus** a
  flattened PNG preview, both as image blocks in `steps`. Tell them apart by MIME type (or by the bytes
  starting with `<svg` / `<?xml`).
- **Single turn only** - no `previous_interaction_id`. To change the design, edit the SVG or generate again.
- No tools (no Search grounding). Timeout 300 s or more.
- Billed at the normal text and image output token rates - no separate tier.

## Hard mask editing

```python
input=[
    {"type": "image", "mime_type": "image/png", "data": base_b64,
     "annotations": [{"type": "image_metadata", "reference_type": "base_image"}]},
    {"type": "image", "mime_type": "image/png", "data": mask_b64,
     "annotations": [{"type": "image_metadata", "reference_type": "mask"}]},
    {"type": "text", "text": "Replace the cracked blue mug inside the masked area with ..."},
]
```

- Mask: **PNG only** (`image/jpeg` returns 400), exactly the base image's width and height after EXIF
  rotation (apply `ImageOps.exif_transpose` to camera JPEGs before drawing the mask).
- White (> 127) = editable, black (<= 127) = untouched. At least one white pixel.
- Base image between 512x512 and "the 2K patch budget", ratio at most 8:1. The docs give no pixel figure for
  that budget; the upscaling rules count the 2K tier as up to 2,048 patches of 32x32 px (about 2.1 MP), while
  also calling 2048x2048 "a standard square 2K input". A 1920x1072 base worked in our test (2026-12-10); if a
  larger photo is rejected, downscale it and the mask together.

## Limits that differ from Nano Banana 2.1

| | Nano Banana 3 | Nano Banana 2.1 |
|---|---|---|
| Inputs | text, image, video | text, image, video, PDF |
| Output token limit | 65,536 | 32,768 |
| Sizes | 1K, 2K, 4K, 8K | 1K, 2K, 4K |
| 16:9 at 1K | 1344x756 | 1376x768 |
| 4:5 at 1K | 895x1120 | 928x1152 |

Pixel tables for every ratio: https://aistudio.google.com/docs/image-generation#aspect-ratios-and-image-size.
Sizes are defined by pixel area, so 16:9 at 8K is 10880x6120. Google's launch blog describes 1K and 2K as
the native outputs, with 4K and 8K reached through upscaling.

## Errors you will meet

| Error | Cause |
|---|---|
| `400 INVALID_ARGUMENT` with `background: transparent` | `mime_type: image/jpeg` in the same request |
| `400` on `task: upscale` | A text block in `input`, or `aspect_ratio` set, or 8K from a sub-2K input |
| `400` on a mask edit | JPEG mask, mask size differs from the base image, mask all black, base image above the 2K budget |
| Request times out | Client timeout below 300 s on layers, SVG, masks or 4K/8K |
| Only one of several layers saved | Code read `output_image` instead of iterating `steps` |
| Fringes or a checkerboard painted into a cutout | Prompt mentions a background colour or "checkerboard" |
