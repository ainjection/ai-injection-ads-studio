---
name: ugc-video-factory
description: Person photo + product photo (+ short script) -> a vertical 9:16 UGC-style video ad with the product held/worn naturally, on Higgsfield. 3 steps - write the director prompt, fuse person+product into one hero photo, animate it to a 10s UGC clip. Use for "UGC ad", "UGC video factory", "product UGC", "person holding product video". Adapted from the Generative-Media-Skills recipe to run on Higgsfield.
---

# UGC Video Factory (Higgsfield)

Person + product -> 10s vertical UGC ad. Engines: Higgsfield `generate_image` (nano_banana_pro
fuses the two photos) -> `generate_video` (seedance_2_0 animates with native audio).
A person on camera = no separate voiceover: their spoken line is the audio.

## Inputs
- `person` (required) - photo, face + upper body. For a recurring presenter, use their trained character ID (e.g. a Higgsfield Soul character) instead of a one-off photo.
- `product` (required) - clear product photo, logo/text legible.
- `script` (optional) - the ONE line the presenter says, 1-2 sentences (fits 10s). For a real on-camera person there is NO separate voiceover; the dialogue is the audio.
- `environment` (optional) - e.g. "bathroom mirror, morning routine".

## Step 1 - director prompt (Claude, no API)
Write an ultra-realistic lifestyle photo prompt: if the product is wearable the presenter wears it
naturally; if hand-held they hold it; the product is the clear focus with legible logo; modern
minimalist look; scene = the environment.

## Step 2 - fuse to hero photo
`generate_image` model `nano_banana_pro`, pass BOTH images as `medias:[{role:"image",value:person},{role:"image",value:product}]`, aspect_ratio `9:16`, the director prompt from Step 1. Verify the product + face came through cleanly.

## Step 3 - animate to UGC clip
`generate_video` model `seedance_2_0`, the hero photo as `medias:[{role:"start_image",value:<hero>}]`, 9:16, ~10s. Prompt = natural UGC motion + the spoken line (e.g. `she says: "<script>"`) for lip-synced audio. Seedance sometimes false-flags real-person prompts as nsfw: reword and use fast mode, or switch to Kling.

## Rules
- Before any paid generation, send the user the prompt and the cost and wait for an explicit go. Send the Step-3 prompt as text first.
- Preflight cost (get_cost:true). Test at 720p first.
- Seedance filter: keep "impact", "bleeds", "climax", "gritty", "tension" out of the prompt.
- Review the finished ad critically (aim for 7/10 or better on hook, product clarity, realism and audio) before presenting it as done.
- Keep a record of the hero image with its exact prompt. Talking-head line format = `she says: "..."` / `he says: "..."`.
