# Nano Banana - troubleshooting

Symptom → fix, and the full list of habits that make results worse. Error codes of the Nano Banana 3 capabilities are in `nano-banana-3.md`.

## Contents

- [Common Issues and Fixes](#common-issues-and-fixes)
- [What not to do (full list)](#what-not-to-do-full-list)

## Common Issues and Fixes

| Problem | Solution |
|---|---|
| Text blurry or misspelled | Switch to Nano Banana 3 or Pro (Lite is not a text model). For flat graphics, ask Nano Banana 3 for a layered SVG and fix the `<text>` in the file. Generate the copy in a first turn, then ask for the image. Add: "All text ultra-sharp, perfectly spelled, high resolution" |
| Polish/other off-list diacritics render wrong | Language is outside Google's best-performance list. Proof-render first; if broken, generate without text and add the headline as a real text layer in post, or use layered SVG on Nano Banana 3 |
| SVG text renders in the wrong typeface | The SVG names fonts (`font-family`) but does not embed them. Install the font, swap the family, or convert text to paths |
| Cutout has a light fringe or a painted checkerboard | The prompt mentioned a background. Remove every background word and keep `background: "transparent"` |
| Only one of several layers or cutouts saved | Iterate over all `steps` and image blocks; `output_image` holds only the last |
| `400` with `background: "transparent"` | `mime_type` is `image/jpeg`. Use PNG or leave it unset |
| `400` on upscaling | Remove the text prompt and `aspect_ratio`; for 8K start from a 2K-tier image |
| Layers, SVG or 8K time out | Client timeout below 300 s |
| `429` or `503` | `429`: rate limit for your tier - slow down or use Batch. `503` at peak: wait ~40 s, resend unchanged. Details: `nano-banana-3.md`, "Rate limits and retries" |
| Response has text but no image | The model declined or misread the request - read the returned text, rephrase, resend once |
| Mask edit changed nothing, or removed the object instead of covering it | Describe what fills the white area, not a change to the scene around it; partial occlusion of one object by another is still a compositing job |
| `404 model not found` on an image call | The `-preview` IDs are listed as shut down 2026-06-25. Use `gemini-nano-banana-3` / `gemini-3-pro-image` |
| `image_size` rejected | Lowercase `1k` is rejected, use `1K`. `0.5K` is not available on Nano Banana 3 or 2.1; `8K` needs Nano Banana 3 and `v1beta` |
| Tiling on a wide banner at 2K or 4K | Move from `gemini-3.1-flash-image` to `gemini-nano-banana-3`, which handles `1:4`, `4:1`, `1:8`, `8:1` at every size |
| Lite output looks flat vs. expectations | Lite is a speed specialist at 1K with no grounding and weak multi-reference handling. Move the job to Nano Banana 3, which costs the same per image at 1K |
| Face changes during edit | Name what stays: "the same woman as in the reference image - same face, same hairstyle, same navy blazer". Some teams saw `IMAGE_OTHER` refusals on "identity locked" / "100% identical" phrasing with Nano Banana Pro; one test on Nano Banana 3 (2026-12-10) passed. If you get an empty response, rephrase as a description of the same person |
| Colors don't match brand | Use HEX codes: "background color: #0066CC" |
| Composition shifts | Add: "Preserve exact composition, framing, and layout" |
| Inconsistent style | Specify one dominant style: "Professional photography ONLY. No filters." |
| Character drifts across images | Supply reference image + "Character appearance is LOCKED to Image 1" |
| Translation looks wrong | Add: "Match original font weight, match text box size, do not rearrange layout" |
| Need accurate factual visual | Use Nano Banana 3 or Pro with the `google_search` tool enabled in the request; the prompt alone does not trigger grounding |
| 4K image too expensive | Iterate at 1K and upscale only the approved image; or use Nano Banana 3 Batch at $0.0567 per 4K image |
| Need PNG output | Nano Banana 3 returns JPEG for opaque images unless you set `mime_type: "image/png"`; renaming a JPEG to `.png` does not make it lossless |

## What not to do (full list)

- **Tag soup**: `dog, park, 4k, realistic, sunny, professional`
- **Vague descriptions**: "nice image", "good quality", "make it better"
- **Cliche boosts**: "trending on artstation, masterpiece, 8k ultra" - the model ignores these
- **Re-rolling from scratch** when 80% is already right - edit conversationally instead
- **Missing preservation instructions** during edits
- **Mixing conflicting styles** in one prompt
- **Vague long prompts** - length is fine when every clause pins down a position, material or light (Google's own Nano Banana 3 prompts run 200-400 words); a long list of adjectives is not
- **Celebrity names** - use descriptive attributes instead ("woman with sharp cheekbones and red hair")
- **Picking Pro for thumbnails** - Pro is for high-fidelity work; thumbnails don't need it and pay about 4x more per image at 1K
- **Emitting `-preview` model IDs** - Google lists all of them as shut down. For new work use `gemini-nano-banana-3`, `gemini-3.1-flash-lite-image` or `gemini-3-pro-image`. `gemini-3.1-flash-image` and `gemini-2.5-flash-image` still run but are deprecated
- **Building anything new on `gemini-3.1-flash-image`** - it is deprecated, and Google names Nano Banana 3 as its replacement
- **Describing a background on a transparent request** - "white background", "checkerboard" or "green screen" degrade the alpha edge
- **Promising interactive editing through the API** - tap-to-select and drag-with-shadow live in the Gemini app, Flow, Adobe and Figma, not in the API
- **Expecting a raster capability on an older model** - transparency, layers, SVG, masks, upscaling and 8K exist only on `gemini-nano-banana-3`
- **Reaching for Lite on a hard job** - many references, long edit chains, grounded facts, or anything above 1K all rule it out
- **Setting the canvas in prose only** - "make it 16:9" without `aspect_ratio` gives you a square or an input-matched size
