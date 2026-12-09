---
name: floorplan-3d-render
description: Turn a floor-plan description (or a 2D plan image) into a realistic 3D isometric architectural rendering on Higgsfield. Two phases - generate/approve the clean 2D plan, then convert it to a photoreal 3D cutaway. Use for "floor plan to 3d", "3d floor plan", "architectural rendering", "house render", or a floor-plan service deliverable. Adapted from the Generative-Media-Skills recipe to run on Higgsfield.
---

# Floor Plan -> 3D Render (Higgsfield)

Runs on Higgsfield `generate_image` (nano_banana_pro). The 3D MUST match the plan: verify
fidelity before sending.

## Inputs
- `floor_plan_description` (required if no image) - e.g. "modern 2-bed apartment, balcony, open kitchen".
- `base_plan_image` (optional) - a real 2D floor plan to convert. If the client gave you a plan, USE IT (don't invent dimensions).

## Phase A - clean 2D plan (skip if a real plan was supplied)
`generate_image` model `nano_banana_pro`, aspect_ratio `4:3` (or `1:1`):
> "A professional, clean 2D architectural floor plan of {{description}}. Top-down view, technical
> drawing style, white background, black lines, clearly labelled rooms (Living Room, Kitchen,
> Bedroom, Bathroom), accurate proportions, high contrast, minimalist."
Show the 2D plan, get approval (or just use the client's plan).

## Phase B - 3D isometric render
`generate_image` model `nano_banana_pro`, pass the 2D plan as `medias:[{role:"image", value:<plan id/url>}]`, aspect_ratio `4:3`:
> "A stunning realistic 3D isometric cutaway rendering of THIS exact floor plan - keep every room,
> wall, door and window in the same position and proportion as the 2D plan. Photoreal textures,
> warm wood flooring, modern furniture placed against the walls (never blocking doorways),
> soft natural sunlight from the windows, realistic soft shadows. High-end architectural
> visualization, cinematic, clean white studio background."

## Rules
- **MATCH THE PLAN.** Before sending, put the render next to the source plan and confirm room
  count, layout, door/window positions, and that no furniture blocks a doorway. Looking good is not
  matching. Regenerate from the source plan if it drifts.
- Preflight cost with `get_cost:true`. nano_banana_pro ignores `quality`.
- Keep a record of every generated image with its exact prompt.
- Optional walkthrough video: `generate_video` seedance_2_0 with the 3D render as start_image (see floorplan-walkthrough).
- Before any paid generation, send the user the prompt and the cost and wait for an explicit go.
