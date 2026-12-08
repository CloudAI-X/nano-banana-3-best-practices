# Request shapes for Nano Banana 3

Python, `google-genai` SDK, Interactions API. Adapted from Google's "Developer's guide to Nano Banana 3" (2026-12-08) and the Gemini API image generation docs. Existing `generateContent` integrations also work with `gemini-nano-banana-3`; field names differ there (`imageConfig.background`, `imageConfig.task: "UPSCALE"` / `"SVG_LAYERING"`, `Part.image_metadata.reference_type: "BASE_IMAGE"` / `"MASK"`).

```python
import base64
from google import genai
from google.genai import interactions

MODEL_ID = "gemini-nano-banana-3"
client = genai.Client()  # Gemini API key from the environment
# Google Cloud: genai.Client(enterprise=True, project=PROJECT_ID, location="global")
# Transparency, 8K, masks, cutouts and upscaling on the Gemini API need v1beta:
# genai.Client(http_options={"api_version": "v1beta"})

def b64(path):
    with open(path, "rb") as f:
        return base64.b64encode(f.read()).decode("utf-8")

def save(interaction, path):
    if interaction.status != "completed":
        raise ValueError(f"not completed: {interaction.status}")
    with open(path, "wb") as f:
        f.write(base64.b64decode(interaction.output_image.data))
```

## Generate

```python
interaction = client.interactions.create(
    model=MODEL_ID,
    input=prompt,
    response_format=interactions.ImageResponseFormat(
        mime_type="image/png", aspect_ratio="3:2", image_size="2K",
    ),
    generation_config=interactions.GenerationConfig(thinking_level="medium"),
)
```

Pass `[interactions.TextResponseFormat(), interactions.ImageResponseFormat(...)]` to get text with the image. For custom WxH pixels use `generation_config.image_config.image_size` and omit `aspect_ratio`. People controls live in `interactions.ImageConfig`: `person_generation` (`allow_all`, `allow_adult`, `allow_none`) and `prominent_people` (`allow`, `block`).

## Transparent asset

```python
response_format=interactions.ImageResponseFormat(
    background="transparent", mime_type="image/png",
    aspect_ratio="1:1", image_size="1K",
)
```

| `background` | Behaviour | Default type | Allowed `mime_type` |
|---|---|---|---|
| `auto` (default) | Model decides from the prompt and input alpha | PNG if transparent, JPEG if opaque | PNG, JPEG, unset |
| `transparent` | Forces RGBA PNG | PNG | PNG or unset (JPEG returns 400) |
| `opaque` | Forces opaque, even on an RGBA input | JPEG | PNG, JPEG, unset |

## Search grounding

```python
tools=[interactions.GoogleSearch(search_types=["web_search", "image_search"])]
```

Queries, suggestions and `url_citation` annotations are in `interaction.steps`.

## References and video

```python
inputs = [interactions.ImageContent(uri=u, mime_type="image/jpeg") for u in reference_uris]
inputs.append(interactions.TextContent(text=prompt))
# video: interactions.VideoContent(uri=youtube_or_storage_uri, mime_type="video/mp4")
#    or: interactions.VideoContent(data=video_b64, mime_type="video/mp4")
```

## Multi-turn edit

```python
second = client.interactions.create(
    model=MODEL_ID,
    input="Change the tree to an umbrella.",
    previous_interaction_id=first.id,
)
```

## Hard mask edit

```python
interaction = client.interactions.create(
    model=MODEL_ID,
    input=[
        interactions.ImageContent(
            mime_type="image/jpeg", data=b64("bag.jpg"),
            annotations=[interactions.ImageMetadata(reference_type="base_image")],
        ),
        interactions.ImageContent(
            mime_type="image/png", data=b64("bag-mask.png"),
            annotations=[interactions.ImageMetadata(reference_type="mask")],
        ),
        interactions.TextContent(text="Add vertical royal blue leather stripes."),
    ],
    response_format=[interactions.ImageResponseFormat(mime_type="image/png")],
)
```

Mask: lossless PNG, white = edit, black = keep, same pixel size as the base. Base: opaque, 512x512 up to 2K, at most 8:1. One mask and one base per turn, always paired; extra unlabelled references are allowed.

## Layer decomposition (several images come back)

```python
interaction = client.interactions.create(
    model=MODEL_ID,
    input=[
        interactions.ImageContent(data=b64("room.png"), mime_type="image/png"),
        interactions.TextContent(text=(
            "Decompose this image into separate layers: the background, the sofa, "
            "the floor lamp and the title lettering. Keep every foreground layer at "
            "its original position and scale; do not re-centre, enlarge or crop."
        )),
    ],
    response_format=[interactions.ImageResponseFormat(mime_type="image/png", aspect_ratio="16:9")],
    generation_config=interactions.GenerationConfig(thinking_level="high"),
)
i = 0
for step in interaction.steps or []:
    if step.type == "model_output":
        for block in step.content or []:
            if block.type == "image" and block.data:
                with open(f"layer_{i}.png", "wb") as f:
                    f.write(base64.b64decode(block.data))
                i += 1
```

Layer 0 is the background; layers 1 to N are full-canvas transparent foregrounds. Set `aspect_ratio` to the source image's own ratio.

## Layered SVG

```python
generation_config=interactions.GenerationConfig(
    image_config=interactions.ImageConfig(
        aspect_ratio="9:16", image_size="1K", task="svg_layering",
    ),
    thinking_level="high",
)
```

Read blocks by `mime_type`: `image/svg+xml` is the editable file, `image/png` the flattened preview. Single turn only; no tools.

## Upscale

```python
interaction = client.interactions.create(
    model=MODEL_ID,
    input=[interactions.ImageContent(data=b64("fish.png"), mime_type="image/png")],  # no text
    response_format=interactions.ImageResponseFormat(image_size="4K"),               # no aspect_ratio
    generation_config=interactions.GenerationConfig(
        image_config=interactions.ImageConfig(task="upscale"),
    ),
)
```

Input limits: each side 16 to 16,384 px, at most 8192x8192 pixels in total, ratio between 1:8 and 8:1. On Google Cloud, large outputs can go straight to storage with `delivery="uri"` and `gcs_uri="gs://bucket/path"`; the result is at `interaction.output_image.uri`.

## Errors that are really prompt or parameter mistakes

| Symptom | Cause |
|---|---|
| `400` on upscale | Text in the input, or `aspect_ratio` set |
| `400` on a transparent request | `mime_type: "image/jpeg"` with `background: "transparent"` |
| Size rejected | Lowercase `k`, or `8K` without `v1beta` |
| Mask rejected | Lossy mask, size differs from the base, or a transparent base image |
| Grey squares in the pixels | The prompt said "checkerboard" |
| Light or dark fringe on a cutout | The prompt described a background on a transparent request |
| Background layer came back transparent | `background: "transparent"` on a layer decomposition |
| Failed or cut-off request | `max_output_tokens` was set |
| Timeout | Client timeout under 300 s on 4K, 8K, SVG, upscale or a complex split |
