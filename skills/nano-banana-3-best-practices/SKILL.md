---
name: nano-banana-3-best-practices
description: Write better prompts and requests for Google's Nano Banana 3 image model (gemini-nano-banana-3). Use whenever you are about to generate or edit an image with Nano Banana 3 or the Gemini image API - text-to-image, multi-reference composition, transparent PNG assets and stickers, mask edits, multi-turn edits, layer decomposition, object cutouts, layered SVG, upscaling to 4K/8K, text in images, or search-grounded images - and when a Nano Banana result came back wrong (fringed edges, drifted layout, garbled text, a 400 error).
license: MIT
metadata:
  version: "1.0.0"
  verified: "2026-12-09"
---

# Nano Banana 3 best practices

Nano Banana 3 (`gemini-nano-banana-3`, GA 2026-12-08) is an image generation and editing model. Most bad results come from two mistakes: describing in the prompt what a request parameter should set, and using one generic prompt style for every task. Pick the task first, set the parameters, then write the prompt.

Everything here comes from Google's own pages, read on 2026-12-09 (listed under Sources). When a page and this file disagree, the page wins.

## 1. Pick the task, then the lever

| You want | Lever | Prompt carries |
|---|---|---|
| New image from text | `aspect_ratio`, `image_size`, `thinking_level` | The scene, as prose |
| Sticker, icon, logo, cutout asset | `background: "transparent"` | The subject only; no background words |
| Scene from several references | Up to 14 input images | Which image supplies what, then the new scene |
| Change one detail, keep the rest | `previous_interaction_id` (multi-turn) | Only the change, plus what must stay |
| Change one exact region | Binary mask (`reference_type: "mask"` + `"base_image"`) | What appears inside the mask |
| Change a rough region, blended | The image with a doodle, arrow or box drawn on it | What to do at the mark |
| Editable pieces from a flat image | No parameter; prompt-driven decomposition | The named layers |
| One object out of a scene | `background: "transparent"` | The object, and where to place it |
| Editable text and layout | `task: "svg_layering"` | The design and the exact copy |
| Sharper version of an existing image | `task: "upscale"` | Nothing: text is rejected |
| Real, current or factual subject | `tools: [GoogleSearch]` | What to look up, then how to draw it |

Request shapes for each row: `references/requests.md`.

## 2. Parameters do the mechanical work

Never spend prompt words on these; set the field.

- **Aspect ratio:** `1:1`, `3:2`, `2:3`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, `1:4`, `4:1`, `1:8`, `8:1`. Unset: the model matches the input image, else 1:1.
- **Size:** `1K` (default), `2K`, `4K`, `8K`. Uppercase K; `1k` is rejected. Use `2K` for dense text or fine texture. `8K` needs API version `v1beta`.
- **Thinking:** `minimal` for simple fast images, `medium` (default), `high` for dense layouts, multi-object segmentation, layer splits and multi-step prompts. Thinking cannot be turned off and its tokens are billed.
- **Format:** set `mime_type: "image/png"` when you need lossless output. With an opaque input and no transparency request the default is JPEG.
- **Timeout:** 300 s or more for 4K, 8K, layered SVG, upscaling and complex layer splits.
- **Never send `max_output_tokens`.** It does not cap image tokens and can cause failed or incomplete requests.

## 3. Writing a generation prompt

1. **Describe a scene in sentences, not keywords.** Formula: subject + action + location or context + composition + style.
2. **Start with a strong verb** that names the operation: Generate, Replace, Remove, Decompose, Extract.
3. **Be specific** about subject, lighting and composition. Name materials ("navy blue tweed", not "a jacket").
4. **Direct it like a photographer:** lens and angle ("35mm lens at chest height", "low-angle, f/1.8", "macro"), lighting ("three-point softbox", "golden hour backlighting"), colour grade or film stock.
5. **Say what you want, not what you don't:** "an empty, deserted street", not "no cars".
6. **Many elements: give steps.** "First the background…, then in the foreground…, finally place…".

## 4. Text in the image

- Put the exact words in quotes and name the font or its style ("bold white sans-serif", a named typeface).
- Bound the copy: "Include only the title, dates and location, without any additional text, logos or graphics."
- Write the copy first, in an earlier turn or yourself, then ask for the image that contains it.
- Use `2K` or larger for dense text.
- Localising: prompt in one language and name the target language for the rendered text.
- If the copy must stay editable afterwards, use layered SVG instead of a flat image.

## 5. Transparent assets

- Set `background: "transparent"` (PNG only; asking for JPEG with it returns `400`).
- **Describe only the subject.** Do not write "checkerboard" (the model can paint the squares into the pixels) and do not write "white background", "black background" or "solid background" (mixed cues leave light or dark fringes on the edge).
- Checking the result: treat `alpha < 16` as empty when measuring bounds or slicing sprites, and read the minimum and maximum alpha. An RGBA file with 255 in every pixel is not transparent.

## 6. References

- Up to 14 images in one request: up to 10 objects at high fidelity, and likeness for up to 4 characters.
- Formula: references + relationship + new scenario. Say what each image is for: "Using the attached sketch as the structure and the attached fabric sample as the texture, …".
- A video (YouTube URL, storage URI or base64) can be an input for thumbnails, storyboards and infographics. Audio cannot.

## 7. Editing

- **Multi-turn first.** Chain with `previous_interaction_id` and send a short change: "Change the tree to an umbrella." For anything subtle, add what must stay: "Keep everything else the same."
- **Hard mask** when pixels outside a region must not change. White = edit, black = keep. The mask is a lossless PNG with the base image's exact pixel size. The base image is opaque, between 512x512 and 2K. One mask and one base image per turn, always together. Pixels along the mask edge may still shift for blending, so put every detail you want changed inside the mask. Edit at 2K or under, upscale afterwards.
- **Soft mask** when natural blending matters more than lockdown: send the image with a sketch, arrow or box drawn on it, plus the instruction.

## 8. Layers, cutouts and SVG

- **Layer decomposition** returns 3 to 6 full-canvas PNG layers (background plus transparent foregrounds). Name every layer you want ("background, main character, midground prop, title lettering"); that gives cleaner edges than "split into layers". Pass the source's exact `aspect_ratio`, use `high` thinking, and tell it not to re-centre, enlarge or crop foreground layers. Leave `background` unset or `auto` here: `transparent` would also clear the background layer. Layer 0 is regenerated across the whole frame, so if untouched pixels must stay exact, keep the original and blend Layer 0 only inside the foreground masks.
- **Object cutout:** set `background: "transparent"` and say whether the object stays at its original canvas position or is centred with even margins. In a crowded scene send two images, the clean original and a copy with a bold red box around the target, and ask for the marked object from image 1 without the markup.
- **Layered SVG** (`task: "svg_layering"`) returns an SVG with live text and named groups plus a PNG preview. Single turn only, no tools.

## 9. Upscaling

`task: "upscale"` with 1 to 14 images and **no text**: any prompt text returns `400`, and so does `aspect_ratio`. Target `2K` (default), `4K` or `8K`. For 8K start from about 2K: upscale smaller inputs to 2K first. Tools are unsupported and thinking has no effect.

## 10. Grounding

Add Google Search when the image depends on facts the model may not hold. `web_search` for current or factual content, `image_search` for fidelity to a specific landmark, building or object; both can be on together. Prompt formula: what to look up + what to derive from it + how to visualise it. Search does not use real-world images of people, and each search query is billed.

## 11. Before you send

- Is the task set by a parameter rather than by prose (transparency, size, ratio, upscale, SVG)?
- Does the prompt contradict a parameter (a background described on a transparent request, text on an upscale)?
- Is every word that must appear in the image quoted, with a font?
- For an edit: does it say what changes and what stays?
- Is thinking `high` for dense layouts, layer splits and crowded segmentation, and the timeout 300 s or more for heavy jobs?

## 12. Known limits

- It will not always return the exact number of images you ask for.
- Every output carries a SynthID watermark and C2PA Content Credentials.
- No function calling, structured output, code execution or context caching on this model.
- Paid tier only. Listed price on 2026-12-09: $0.0336 per 1K image, $0.0504 per 2K, $0.113 per 4K, $0.3402 per 8K, half that on Batch.

## Sources

- Developer's guide to Nano Banana 3, Google Cloud Blog, 2026-12-08: https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3
- Nano Banana image generation, Gemini API docs: https://aistudio.google.com/docs/image-generation
- Gemini Nano Banana 3 model page (limits, price): https://aistudio.google.com/docs/models/gemini-nano-banana-3
- The ultimate Nano Banana prompting guide, Google Cloud Blog, 2026-03-05: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana (written for Nano Banana 2 and Pro; Google's Nano Banana 3 guide links to it as the prompting guide. Sections 3 and 4 and the formulas in 6 and 10 draw on it.)
