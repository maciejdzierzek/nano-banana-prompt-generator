# Nano Banana - use cases in depth

Read the section for the job at hand. `SKILL.md` gives the one-line rule for each; this file has the templates, limits and examples. Facts verified 2026-12-10 - sources in `sources.md`.

## Contents

- [Language of prompts and Polish text](#language-of-prompts-and-polish-text)
- [Reference Images (Multi-Image Composition)](#reference-images-multi-image-composition)
- [Multi-Character and Object Consistency](#multi-character-and-object-consistency)
- [Text Rendering and In-Image Translation](#text-rendering-and-in-image-translation)
- [Image Search Grounding (Nano Banana 3, 2.1, 2 and Pro)](#image-search-grounding-nano-banana-3-21-2-and-pro)
- [Video-to-Image (Nano Banana 3, 2.1, 2, Lite)](#video-to-image-nano-banana-3-21-2-lite)
- [Storyboards for Video Workflows](#storyboards-for-video-workflows)
- [YouTube Thumbnails](#youtube-thumbnails)
- [Infographics](#infographics)


## Language of prompts and Polish text

Always write Nano Banana prompts in **English**, regardless of the language the user is writing in. The model was trained predominantly on English and produces noticeably better results with English prompts.

Workflow:
- Talk to the user in their language (Polish, German, French, etc.).
- Write the final prompt in English.
- If the user describes what they want in another language, translate to English before presenting the prompt.

Exception: text that should appear **inside the image** (e.g., a Polish poster headline, a Japanese label) stays in the target language. The surrounding prompt instructions stay in English.

**Official best-performance language list** ([source](https://aistudio.google.com/docs/image-generation#limitations)): `EN`, `ar-EG`, `de-DE`, `es-MX`, `fr-FR`, `hi-IN`, `id-ID`, `it-IT`, `ja-JP`, `ko-KR`, `pt-BR`, `ru-RU`, `ua-UA`, `vi-VN`, `zh-CN`.

**Polish is not on that list.** Practical consequence: Polish prompt text is a bad idea (write English), and Polish text *rendered inside* an image is not a guaranteed-quality path. It usually works - Nano Banana 2 advertised "improved i18n text rendering" ([card](https://aistudio.google.com/docs/models/gemini-3.1-flash-image)), 2.1 adds further text-rendering improvements, and Polish diacritics are Latin - but for a deliverable, treat it as needing a proof render. If the diacritics come out wrong (ą, ę, ś, ż, ź, ć, ń, ł), the reliable fallback is: generate the image without text, then set the headline as a real text layer in post. The same applies to any language outside the list.

**For flat graphics, Nano Banana 3's layered SVG removes the problem.** The text comes back as live `<text>` elements, so a wrong letter is fixed in the file, not by regenerating. In our test (2026-12-10) a Polish poster title and subtitle with ą, ę, ć, ń, ó, ś, ź all came out correct on the first try. See `nano-banana-3.md`, "Prompting: Layered SVG with editable text".

**Two-step trick for text-heavy images** (straight from the official docs): *"When generating text for an image, Gemini works best if you first generate the text and then ask for an image with the text."* So write the exact copy in a first turn, then ask for the image in a second turn - don't make the model invent the copy and lay it out in one shot.

## Reference Images (Multi-Image Composition)

The Gemini 3 image models accept up to **14 reference images** in a single generation ([source](https://aistudio.google.com/docs/image-generation#use-14-images)). Capacity per model, per the official table:

| Capacity | Nano Banana 3, 2.1 and 2 | Nano Banana Pro (`gemini-3-pro-image`) |
|---|---|---|
| Objects with high fidelity | up to 10 | up to 6 |
| Characters with consistency | up to 4 | up to 5 |
| Style references | - | up to 3 |
| Total reference images | 14 | 14 |

**Nano Banana 2 Lite is not the model for this.** The guide states it is "not optimized for multiple reference inputs or multi-turn sequential editing" - if the job needs several references or a long edit chain, use Nano Banana 3.

Legacy **Nano Banana** (`gemini-2.5-flash-image`) works best with up to **3 input images** ([limitations](https://aistudio.google.com/docs/image-generation#limitations)).

### Role-assignment pattern (works for any model):

```
Image 1 [CHARACTER/IDENTITY]: Keep this person's face exactly
Image 2 [POSE/COMPOSITION]: Use this framing and body position
Image 3 [STYLE/AESTHETIC]: Match this color palette and mood
Image 4 [LIGHTING]: Replicate this lighting setup
Image 5 [ENVIRONMENT/BACKGROUND]: Use this setting
```

**Example multi-reference prompt:**
```
Combine the subject from Image 1 (keep face identical) with the setting
from Image 2. Apply the lighting style from Image 3.
Seamlessly blend all elements, match perspective and shadows.
Photorealistic. 2K, 3:2 aspect ratio.
```

## Multi-Character and Object Consistency

To maintain visual consistency across multiple characters in a single image (group photo, comic panel, storyboard):

```
Scene features [CHARACTER A] (tall woman, red coat, short dark hair)
and [CHARACTER B] (older man, grey beard, blue jacket).
Keep both characters visually identical to the reference images.
[Scene description, action, setting, composition]
```

### Sequential consistency (storyboarding):

Use conversational editing - stay in the same chat and reference earlier images:
```
Continue this story from the previous image. The main character -
same as Image 1 - is now doing [new action] in [new location].
KEEP IDENTICAL: character appearance, clothing, hair, distinguishing features.
CHANGE: [what is different in this scene].
```

### 360-degree character view:

Documented in the official guide ([source](https://aistudio.google.com/docs/image-generation#7-character-consistency-360-view)): iteratively prompt for additional angles, including previously generated images in later prompts to maintain consistency. For complex poses, include a reference image of the desired pose.

## Text Rendering and In-Image Translation

### Text rendering:

Specify text in quotes, with font style and placement:
```
Create a poster. Main headline: "AUTUMN SPECIAL" in bold gold serif at top.
Subtitle: "Limited Time Only" in clean modern badge style, right side.
Footer: "Offer ends Oct 31" in small clean text at bottom.
Ensure all text is perfectly spelled, ultra-sharp, high contrast.
```

Pro, Nano Banana 3 and 2.1 produce noticeably sharper, more reliable text than the original Nano Banana. The guide points to Pro for professional asset production, so for dense raster layouts (menus, infographics, multi-language posters) prefer **Pro**. When the text must stay editable after generation, use Nano Banana 3's layered SVG instead.

Nano Banana 3 also takes **exact colours and named fonts**: "recolor the mug to #C2410C", "set the headline in a condensed grotesque like Bebas Neue" ([blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)).

### In-image translation:

The official docs demonstrate translating an existing image's text into another language while preserving the design ([source](https://aistudio.google.com/docs/image-generation#multi-turn-image-editing), Spanish infographic example):
```
Update this image to [TARGET LANGUAGE]. Do not change any other
elements of the image. Match the original font style and weight.
All translated text must be perfectly legible.
```

The docs do not enumerate a supported language list - verify against the current docs if a specific script matters.

## Image Search Grounding (Nano Banana 3, 2.1, 2 and Pro)

Nano Banana 3, 2.1, 2 and Pro can ground generations on Google Search results for factually accurate visuals ([source](https://aistudio.google.com/docs/image-generation#use-with-grounding)). Plain web grounding does **not** pass image results to the model. **Google Image Search** grounding does, and it exists on Nano Banana 3, 2.1 and 2 only: set the `google_search` tool with `search_types` including `image_search` ([source](https://aistudio.google.com/docs/image-generation#image-search)).

Not supported by **Nano Banana 2 Lite** or legacy **Nano Banana** (2.5) - if grounding matters, those two are out.

**Documented limitation:** on Nano Banana 3, 2.1 and 2, Search grounding "does not support using real-world images of people from web search at this time" ([limitations](https://aistudio.google.com/docs/image-generation#limitations)). Don't promise a grounded likeness of a real person.

**Display requirement:** when you use Image Search grounding you must display the `search_suggestions` from the `google_search_result` step. That matters for anything shipped to end users.

Use cases:
- Weather charts with current data
- Diagrams of real-world places (floor plans, maps, building layouts)
- Reference visuals for products, vehicles, or landmarks the model may not have seen

```
Visualize the current weather forecast for Tokyo for the next 5 days
as a modern weather chart with temperature values, condition icons,
and day labels. Clean professional style, 16:9, 1920x1080px.
```

Grounding is billed per search query on top of the image price (5,000/month free across Gemini 3 and newer models, then $14 / 1,000 requests, default cap 1,500 requests per day) - see `references/pricing.md`.

## Video-to-Image (Nano Banana 3, 2.1, 2, Lite)

Nano Banana 3, 2.1, 2 and Nano Banana 2 Lite accept a **video** as multimodal context - either a public YouTube URL or a file uploaded via the Files API - and generate a still from it ([source](https://aistudio.google.com/docs/image-generation#video-to-image)). The model reads the frames for visual themes and key events, then combines them with your text prompt.

This is the single best fit for the YouTube workflow: thumbnail straight from the finished video, instead of describing the video from memory. Use Nano Banana 3 for it.

**Not supported on Pro or legacy 2.5.**

**Prompt patterns:**
```
Generate a YouTube thumbnail from this video.
Pick the single most dramatic moment as the base composition.
Add the headline "[3-4 WORDS]" in bold sans-serif, white with a heavy black outline, top-left.
Keep the presenter's face large, sharp and unobstructed. High saturation, mobile-readable contrast.
16:9, 1K.
```

```
Generate a cinematic poster that captures the key themes of this video.
No text. Leave clean negative space in the lower third for a title added later.
```

```
Generate a summary infographic of what this video covers: 4 numbered sections,
short labels only, flat design, generous whitespace. 4:5, 2K.
```

Practical notes: ask for one specific frame-moment rather than "the best moment" when you know what you want; the model does not guarantee a frame-accurate crop - it synthesizes a new image informed by the video, so treat it as art direction, not extraction. If you need the literal frame, pull it with ffmpeg and use it as a reference image instead.

## Storyboards for Video Workflows

Sequential art is a documented Nano Banana use case ([source](https://aistudio.google.com/docs/image-generation#6-sequential-art-comic-panel-storyboard)); the guide says it works best on Gemini 3 Pro Image and Gemini 3.1 Flash Image (the deprecated Nano Banana 2). It does not name Nano Banana 3 there; as the direct replacement for 3.1 Flash Image it is the natural pick.

**Storyboard workflow:**
1. Generate the first key frame with full character/scene specification.
2. Use conversational editing to produce subsequent frames - reference the previous frame for consistency.
3. Export the frames and use them as image inputs to your video model.

**Frame prompt template:**
```
Storyboard frame [N of total]. [Subject description with all consistency details]
doing [specific action] in [setting].
[Precise camera angle and framing - e.g. "low angle, wide shot"].
[Lighting suitable for video, e.g. "soft even diffuse light"].
Style: [art direction consistent with other frames].
Clear foreground/background separation.
```

Video generation is out of scope for this skill. Veo 3.1 Preview was shut down in the Gemini API on 2026-10-22, and Gemini Omni Flash (`gemini-omni-1.2-flash`, video model, GA 2026-11-05) now takes that role there ([source](https://aistudio.google.com/docs/video)).

## YouTube Thumbnails

### Structure:
```
[Subject positioning] + [Expression/action] + [Text overlay specs]
+ [Background treatment] + [Contrast/color requirements] + [Technical specs]
```

### Key principles:
- **High contrast** - mobile-readable, minimum 30% contrast between elements.
- **Bold text** - 3-5 words max, large bold sans-serif with outline or shadow. Use Nano Banana 3 or Pro for text accuracy.
- **Strong emotion** - excited/surprised expressions tend to increase CTR.
- **Rule of thirds** - face on one side, product/text on the other.
- **Avoid bottom-right** - YouTube timestamp overlay covers this area.

### Example:
```
YouTube thumbnail for a tech review video.

SUBJECT: Person with excited expression, eyes wide, positioned left 2/3 of frame
PRODUCT: [PRODUCT NAME] on right side, subtle glow effect, ~30% of frame
TEXT: "[HEADLINE 3 WORDS]" in bold sans-serif, white with black outline, top center
BACKGROUND: Blurred tech-themed, high contrast with subject
COMPOSITION: Rule of thirds, visual flow from face to product to text

TECHNICAL: 1280x720px, 16:9, high saturation, mobile-optimized
```

Set output to **1K** for thumbnails - 2K/4K is overkill for YouTube's 1280x720 spec and costs more. 1K on Nano Banana 3 ($0.0336) is also cheaper than 0.5K on the deprecated Nano Banana 2 ($0.045), so there is no reason to stay on the old model for drafts.

## Infographics

Pro is best for dense infographics because of text accuracy and Search Grounding for factual data. Nano Banana 3 is the cheaper option. For a flat infographic that will be corrected or translated later, ask Nano Banana 3 for a **layered SVG**: every label stays editable.

### Best types:
- Timeline infographics
- Comparison charts (side-by-side)
- Process / How-to diagrams
- Statistical KPI cards
- Educational concept diagrams

### Framework:
```
[Type] infographic: "[TITLE]"

STRUCTURE:
- [Section 1 description]
- [Section 2 description]
- [Section 3 description]

DESIGN:
- Colors: Primary [HEX], Secondary [HEX], Text [HEX], Background [HEX]
- Typography: [font style], headlines [size]pt, body [size]pt
- Layout: generous whitespace, [padding]px padding

TECHNICAL: [resolution], [aspect ratio], high contrast, all text ultra-sharp

STYLE NOTE: Flat design, clean lines. Avoid drop shadows, 3D effects, and gradients on charts.
```

For data-grounded infographics (e.g., "show GDP growth of top-5 economies last quarter"), enable Search Grounding on Nano Banana 3 or Pro by adding the `google_search` tool to the request (`tools=[{"type": "google_search"}]`) - a phrase in the prompt does not switch it on.

