---
name: fashion-tryon
description: Virtual try-on - a person photo + a clothing-item photo -> a realistic fashion shot of that person wearing that exact item, then optionally a 9:16 fashion-model video. Runs on Higgsfield. Use for "virtual try on", "try on this outfit", "put this dress on her", "fashion model shot", "clothing try-on". Adapted from the Generative-Media-Skills recipe to run on Higgsfield.
---

# Fashion Try-On (Higgsfield)

Person + clothing -> realistic try-on photo -> optional fashion video. Engine: Higgsfield
`generate_image` (nano_banana_pro fuses person + garment) -> `generate_video` (seedance_2_0/kling).
Good for influencer/affiliate UGC and recurring AI-presenter content.

## Inputs
- `person_image` (required) - the model/person.
- `clothing_image` (required) - the garment to put on them.

## Phase A - try-on photo
`generate_image` model `nano_banana_pro`, pass BOTH as `medias:[{role:"image",value:person},{role:"image",value:clothing}]`, aspect_ratio `4:5` (or `9:16`):
> "A high-quality fashion photograph of the person from the first reference wearing the EXACT
> clothing item from the second reference - keep the person's face and pose, and keep the
> garment's real texture, colour and pattern. Natural realistic fit. Soft studio lighting,
> neutral background, professional fashion photography."
Verify the face is held AND the garment matches before showing it. For a recurring model, use their trained character ID (e.g. a Higgsfield Soul character), not a one-off photo.

## Phase B - fashion video (optional, paid)
Ask the user first. `generate_video` model `seedance_2_0` (or `kling3_0`), the try-on photo as `medias:[{role:"start_image"}]`, 9:16 or 4:5:
> "Three-quarter shot, slow push-in as the model places a hand on her hip, shifts weight, tilts
> her head with a soft smile and gently adjusts her hair - elegant, confident movement."

## Rules
- Before any paid generation, send the user the prompt and the cost and wait for an explicit go. 720p test first.
- Preflight cost (get_cost:true). Keep a record of the try-on image with its exact prompt.
- If a person is on camera in the video, NO separate voiceover.
