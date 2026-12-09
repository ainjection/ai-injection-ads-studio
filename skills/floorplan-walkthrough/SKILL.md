---
name: floorplan-walkthrough
description: The full floor-plan service in one skill - 2D plan -> photoreal 3D render -> a cinematic walkthrough VIDEO, all on Higgsfield Seedance. Use for "floorplan walkthrough", "floorplan video", "3d apartment tour", "walk through the floor plan", or the floor-plan service video deliverable. Stage 2 of /floorplan-3d-render. Camera language borrowed from the one-shot-video + drone-style recipes.
---

# Floor Plan -> Walkthrough Video (Higgsfield Seedance)

The 2-step floor-plan SERVICE product: 2D plan -> 3D render -> walkthrough video. Builds on
the floorplan-3d-render skill. Seedance 2.0 is INSTRUCTIONAL - feed
it precise camera grammar, not vibes.

## Step 1 - 3D render
Run /floorplan-3d-render first (2D plan -> photoreal 3D isometric cutaway via nano_banana_pro,
plan as the strict reference, VERIFIED to match). That render is the start frame for the video.

## Step 2 - walkthrough video (the paid step)

### Mode C - FULL PROPERTY TOUR IN ONE CLIP (proven best)
The strongest single-clip result. Feed Seedance ALL the assets at once and let one 15s take do the
whole story: 2D plan -> 3D transform -> orbit -> room-to-room glide -> aerial finale. Keeping the plan +
3D + room renders together as references is what kept it on the REAL apartment instead of inventing
rooms. `generate_video` model `seedance_2_0`, duration `15` (max), 16:9 (or 9:16 social), ~67cr @720p:
- `medias`: `start_image` = the 2D floor plan, then `image` refs = the 3D render + each eye-level room
  render (living/kitchen/master...), up to 9 total.
- Prompt (proven - adapt room names to the plan):
  > "Premium luxury real-estate showcase. Begin with the architectural 2D floor plan (first image),
  > slow cinematic zoom. It transforms into the furnished 3D floor model (second image); warm lights
  > appear; camera slowly orbits the home. The camera approaches and enters the living room: slow
  > luxury walkthrough - furniture, windows, lighting, depth, warm sunlight. Smooth transition into
  > the kitchen: cabinetry, countertops, appliances, textures. Slow cinematic bedroom reveal, soft
  > lighting, premium materials. Finale: return to an elevated view of the whole home showing the
  > full layout, like a high-end architectural commercial. Ultra realistic, cinematic gimbal motion,
  > warm natural light, photoreal materials, 4K. Preserve all architectural details exactly; no
  > layout changes, no furniture movement, no warped walls, no morphing, no fisheye."
- Honest caveat: in the fast interior beats there's minor softening/detail drift at 720p - go
  1080p/high for delivery. Generates an audio bed automatically. This is the default to reach for.

### Mode D - BLUEPRINT-TO-REALITY 2D->3D transform (proven, best "wow" hero clip)
For the exterior 2D->3D build-up reveal (a glowing blueprint rising into the finished house). The
trick that makes it hold: **first->last frame with BOTH ends locked to real images.** If you have a
stacked before/after render (blueprint on top, finished 3D home below - e.g. from GPT Image 2 /
Dreamina), split it in half: blueprint = `start_image`, finished home = `end_image`. Seedance then
morphs from the exact blueprint to the exact house and the layout/pool/garage stay consistent.
`seedance_2_0`, duration 12, aspect `auto`, ~54cr@720p. Prompt (proven):
  > "Blueprint to Reality - hyper-realistic architectural visualization, luxury real-estate
  > cinematic, ultra-smooth timelapse transformation, perfect top-front aerial angle, one continuous
  > seamless shot. Start on the glowing navy/gold blueprint; lines illuminate; walls extrude upward
  > from the floor plan; wireframe geometry rises; pool and deck appear; garage and roof form
  > precisely; wireframe develops into a white massing model; concrete walls, glass windows, porch,
  > garage door materialize; textures become photoreal - stone, wood, glass, landscape lighting -
  > ending on the finished luxury home at sunset. Blueprint and final house MUST match EXACTLY:
  > same layout, rooms, roof, garage, windows, pool, proportions. No camera cuts, no layout morphing."
Heads-up: the navy blueprint trips the "IN THE DARK" preset notice -> resend with
`declined_preset_id`. Verified live.

The other two modes (per-leg control / cheap reveal):

### Mode A - aerial cutaway reveal (1 Seedance clip, cheapest)
`generate_video` model `seedance_2_0`, the 3D render as `medias:[{role:"start_image"}]`, 16:9, ~10s:
> "One continuous uncut shot, no transitions. The camera starts on a wide aerial cutaway view of
> the apartment interior, then slowly DESCENDS and pushes in while gently ORBITING, gliding closer
> to reveal the rooms and furniture in soft natural light. Smooth cinematic drone motion, slow and
> elegant, realistic architectural visualization. No text."
(Drone reveal+orbit grammar from the drone-style recipe.)

### Mode B - accurate interior walkthrough (the SELLABLE one, proven)
**THE ROOT-CAUSE FIX: start from a real EYE-LEVEL ROOM photo, NOT the top-down 3D cutaway.**
Proven live: animating the top-down 3D render made Seedance invent a fake skyline kitchen; but
generating plan-accurate eye-level room renders first (nano_banana_pro, 2D plan + 3D render as
refs) and starting the video FROM one of those kept it fully grounded - it glided living->the REAL
kitchen with no hallucination. The top-down model has no interior to move through, so it guesses;
a real room photo gives it real geometry. THIS is the fix, more than any prompt wording.

Then constrain the motion. Three routes, best first (routes 1 & 2 both verified live):

1. **First->Last frame (BEST on this stack).** Seedance 2.0 accepts BOTH `start_image` AND
   `end_image`. Generate plan-accurate eye-level renders of each REAL room, then for each leg set
   `medias:[{role:"start_image",value:roomA},{role:"end_image",value:roomB_doorway}]` - the model
   can only MOVE between two real views, it can't invent a new room. Stitch legs -> accurate tour.
   ~45cr per 10s leg.
   **ROOM RENDERS MUST MATCH THE PLAN - CROP + VERIFY (caught in review).** A loose
   "render the living room from this plan" prompt makes nano_banana MIRROR walls/windows and wander
   (got all 4 rooms wrong: fridge on the wrong wall, windows mirrored, bed on the wrong wall). THE
   FIX: (a) CROP each room straight out of the 2D plan (PIL) and pass that crop as the FIRST/dominant
   `image` reference (+ full plan + 3D render as extra refs); (b) in the prompt name the EXACT wall
   each key feature sits on ("bed headboard against the LEFT wall", "fridge + pantry on the RIGHT
   wall", "window on the LEFT wall", "do NOT mirror"); (c) then actually READ each render next to the
   plan crop and confirm wall/window/door/furniture positions BEFORE using it. Looking nice ≠ matching
   This crop+pin+verify loop fixed all 4 rooms on the retry.
2. **Guide-image route (verified).** Pass the start room as `start_image` AND the
   flight-path-annotated 2D plan as a second `image` reference, prompt: "start in image 1, follow
   the route drawn on the floor plan in image 2." Held the real rooms living->kitchen. Useful when
   there's no clean end frame. (Seedance also accepts a `video` reference for a literal motion-guide
   clip if you ever animate the path.)
3. **True 3D (architect-grade, zero AI guessing).** Build real geometry from the plan (Blender or a
   floorplan->3D app) and animate a camera. 100% accurate, heavier pipeline, off-Higgsfield.

Mode A (aerial cutaway off one still) is fine as an establishing reveal - it stays on the model so
it drifts less - but for the actual room-by-room TOUR use route 1.

## Rules
- **BANNED WORDS (auto-flag the content filter):** never use "dollhouse", "doll", "toy", "child",
  "children", "kid", "nursery", "playroom" or any child-related wording in a Seedance/image prompt -
  even for a kid's bedroom, describe it neutrally ("small bedroom with a single bed"). Use "aerial
  cutaway view" / "miniature architectural model", never "dollhouse".
- Before any paid generation, send the user the prompt and the cost and wait for an explicit go. Test 720p first.
- Preflight cost with get_cost:true. Seedance false-flags nsfw sometimes: reword + fast mode, or use kling3_0.
- Keep a record of the 3D render with its exact prompt; check the video frames before sending.
- This is the sellable floor-plan SERVICE deliverable - keep it premium and plan-accurate.
