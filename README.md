---
translations:
  zh-CN: README.zh-CN.md
---
# EchoStack Image Generations

Creates EchoStack asynchronous image generation tasks through New API. Text-to-image and image-to-image requests use the same endpoint; sending one or more reference images switches the task to image editing.

## Channel setup

1. Install this plugin under **Task Plugins**.
2. Create a channel of type **Task Plugin (61)** and bind `EchoStack Image Generations`.
3. Enter the Base URL and key shown in the EchoStack gateway console.
4. Enable the models you want to serve and set a price for `image_count` on each of them.

If the upstream is another New API gateway, choose the **New API (60)** channel type and enter that gateway's address and token instead. The upstream gateway must also have this plugin installed.

## Models

| Model | Notes |
| --- | --- |
| `ais-image-generations-test` | Test model with a fixed example image |
| `62-gpt-image-2-sisr` | GPT Image 2, upscaled output |
| `62-gpt-image-2.5-flare-sisr` | GPT Image 2.5 Flare, upscaled output |
| `62-gpt-image-2.5-sunburst-sisr` | GPT Image 2.5 Sunburst, upscaled output |
| `62-gpt-image-2.6-flare-sisr` | GPT Image 2.6 Flare, upscaled output |
| `62-gpt-image-2.6-sunburst-sisr` | GPT Image 2.6 Sunburst, upscaled output |
| `68-gemini-nano-banana-2-as` | Gemini Nano Banana 2 |
| `68-gemini-nano-banana-pro-as` | Gemini Nano Banana Pro |
| `68-gemini-nano-banana-2.1-as` | Gemini Nano Banana 2.1 |
| `68-gemini-nano-banana-3-as` | Gemini Nano Banana 3 |
| `69-gpt-image-2-sisr` | GPT Image 2, upscaled output |
| `69-gpt-image-2.5-flare-sisr` | GPT Image 2.5 Flare, upscaled output |
| `69-gpt-image-2.5-sunburst-sisr` | GPT Image 2.5 Sunburst, upscaled output |
| `69-gpt-image-2.6-flare-sisr` | GPT Image 2.6 Flare, upscaled output |
| `69-gpt-image-2.6-sunburst-sisr` | GPT Image 2.6 Sunburst, upscaled output |
| `82-gemini-nano-banana-2-as` | Gemini Nano Banana 2 |
| `82-gemini-nano-banana-pro-as` | Gemini Nano Banana Pro |
| `82-gemini-nano-banana-2.1-as` | Gemini Nano Banana 2.1 |
| `82-gemini-nano-banana-3-as` | Gemini Nano Banana 3 |

The numeric prefix identifies the upstream account. Models outside this list are rejected by the plugin.

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /ais-image-generations/v1/jobs` | Create a generation or edit task |
| `GET /ais-image-generations/v1/jobs/{task_id}` | Query task status and results |

Submit a task, keep the returned `id`, then poll the query endpoint until `status` is `succeeded` or `failed`. Polling every 5 to 10 seconds is recommended.

## Request body

| Field | Required | Description |
| --- | --- | --- |
| `model` | Yes | One of the model IDs above |
| `prompt` | Yes | Image description or edit instruction |
| `image` | No | One image URL or Base64 data URL |
| `images` | No | Array of image URLs or Base64 data URLs |
| `size` | No | For example `1024x1024`, `1920x1080` or `auto`; the upstream may map it to a nearby size |
| `quality` | No | For example `high` or `medium` |
| `output_format` | No | `png`, `jpeg`, `webp`, `gif` or `svg` |
| `background` | No | `transparent`, `opaque` or `auto` |
| `frame_count` | No | GIF frame count from 2 to 16, default `9` |
| `frame_duration_ms` | No | GIF frame delay in milliseconds, default `200` |
| `response_format` | No | `url` is recommended and is the default |
| `n` | No | Fixed at one image per task |

At least one non-empty `image` or `images` value turns the task into an image edit. Local files are not uploaded as `multipart/form-data`; convert them to a public URL or a Base64 data URL first.

## Billing

`image_count` is the number of images produced by the task. Set a price per image for every enabled model. A successful task reports its actual image count; a failed task reports no image usage.

## Example

Create a text-to-image task:

    curl https://gateway.example.com/ais-image-generations/v1/jobs \
      -H "Authorization: Bearer sk-..." \
      -H "Content-Type: application/json" \
      -d '{"model": "68-gemini-nano-banana-3-as", "prompt": "A misty valley at sunrise", "size": "1024x1024"}'

Create an image edit task:

    curl https://gateway.example.com/ais-image-generations/v1/jobs \
      -H "Authorization: Bearer sk-..." \
      -H "Content-Type: application/json" \
      -d '{"model": "82-gemini-nano-banana-3-as", "prompt": "Turn this into a watercolor illustration", "images": ["https://example.com/reference.png"]}'

Query the task:

    curl https://gateway.example.com/ais-image-generations/v1/jobs/task_0123456789abcdef \
      -H "Authorization: Bearer sk-..."

A completed task returns image URLs in `result.images[].url`. These links may be time-limited; download any image you need to keep.

## Limits

- One task produces one image; `n` values other than `1` are ignored.
- The `operation` field is not supported. Provide `image` or `images` instead.
- Reference images must be reachable public URLs or valid Base64 data URLs.
- Image URLs must use `http` or `https`.

## Client documentation

See: https://ais-docs.6os.net/archives/7/
