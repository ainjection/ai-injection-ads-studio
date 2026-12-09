---
name: product-ad-cinematic
description: A product photo + a brand brief -> a cinematic 5-10s product ad on Higgsfield. Phase A generates 4 cheap hero-frame variants (you pick one), Phase B animates the chosen hero into the ad. Use for "product ad", "cinematic product video", "make an ad for this product", "commercial from a product photo". Adapted from the Generative-Media-Skills recipe to run on Higgsfield.
---

# Cinematic Product Ad (Higgsfield)

Product photo + brief -> cinematic ad. Two phases so you only pay for video on the winning frame.

## Inputs
- `product_image` (required) - the product photo (used as image conditioning / reference).
- `brand_brief` (required) - mood/style (e.g. "luxury minimal", "playful", "sports hype").
- `duration_sec` (optional, default 6) - 5-10s.

## Phase A - 4 hero-frame variants (cheap)
`generate_image` model `nano_banana_pro`, aspect_ratio `16:9`, FOUR calls, each passing the product as `medias:[{role:"image",value:product}]`:
- Each prompt restyles the product against the brand-brief mood. VARY lighting, palette, framing,
  and lens between the 4. KEEP the product geometry/label intact.
Show the 4, ask the user: "Pick a hero (1/2/3/4)?" and wait.

## Phase B - animate the picked hero (the paid step)
`generate_video` model `seedance_2_0` (or `kling3_0` for cleaner motion), the chosen hero as `medias:[{role:"start_image",value:<hero>}]`, 16:9 (or 9:16 for social), duration 5-10s:
- Prompt = one cinematic camera move + a beat of product motion + a short audio note. Match the
  brand-brief mood. Use timed beats in the prompt ("0-2s ..., 2-4s ...") for a multi-shot feel.

## Rules
- Before any paid generation, send the user the prompt and the cost and wait for an explicit go. Test at 720p first.
- Preflight cost (get_cost:true). Keep a record of the chosen hero image with its exact prompt.
- Lead the ad with MOTION in the first 1-2s, not a static hold.
- For a full premium cut from several raw clips, hand off to a proper edit (beat-matched cuts, grade, sound design).
