---
name: copy-video-from-frames
description: Reproduce an existing video with your own cast by taking still frames from it, editing only the people (swap, remove or restyle them) and animating those frames into long continuous clips. Use whenever the user says "copy this video", "remake this", "reproduce this", "do our version of this", drops a video or link to remake, or wants a person swapped into or removed from a shot. Works with Higgsfield (gpt_image_2_6 + Kling 4.0) and with Google Flow.
---

# Copy a video from its own frames

Take a still frame of the original video and edit only the person in it: swap in your cast, remove someone, or restyle them.
Do not regenerate the scene from a description.

The original frame already holds the camera distance, lens, light, shadows and who stands where. A written description loses
all of it (a first attempt built from text descriptions cost 150 credits and came out "nowhere near the original"). Start from
the frame, change only what must change.

Keep every stage visible to the user (a simple storyboard page or table works): the breakdown, the edited start pictures, each
clip, the cut. Ask for one go-ahead covering the whole film's total cost.
Target: a 90% match to the original (a first Flow copy scored about 85%; tighter shot descriptions closed the gap).

## 1. Break it down and name what makes it work
- If you have an automated video-breakdown tool, run it FIRST, then do the hand breakdown on top of it. Take from it the cut
  times, the spoken words (better than reading captions) and the sound notes (music tempo and beats, sound effects). Still do
  the scene-change pass and the overview sheet yourself: machine passes miss black flashes and every beat inside a long take.
  Never copy a machine verdict on "how it was made" (one called filmed footage a 3D render) or its on-screen-text column.
  What happens, who is in frame and the one line on what makes it work are always yours. Say in the summary which parts
  came from the machine and that its sound notes were not checked by ear.
- Download or take the dropped file (`yt-dlp -o media/source.%(ext)s --merge-output-format mp4 <url>`), `ffprobe`, find cuts
  (`select='gt(scene,0.15)'`), overview sheet at 2 fps, then 5 key frames per beat at 270 px or more.
- Write a breakdown with a row per beat. Count who is in frame at once, how each person enters and leaves, whether it is one
  take, and where the camera moves.
- Write ONE line: what makes this video work (for example: the queue of people, the overlap between them, one unbroken take).
  Every later choice must keep it. If the method cannot keep it, change the method. A departure from the original is a
  yes/no question to the user on its own before anything is made, never a paragraph inside a long message.

## 2. Start pictures: edit the original frame, do not regenerate the scene
- Pull the frame where each clip starts: `ffmpeg -ss T -i media/source.mp4 -frames:v 1 frame.jpg` (full size).
- Upload it and the cast reference (Higgsfield `media_upload` -> curl PUT with `-H "If-None-Match: *"` -> `media_confirm`).
- `gpt_image_2_6`, role `image_references`, medium, 1k, the film's aspect, 0.5 credits. Prompt shape that worked:
  "Image 1 is the scene to keep. Image 2 is <cast>. Edit Image 1 and change ONLY the people and the lettering; keep the
  camera position, framing, <vehicle/set>, light, shadows, reflections and colours exactly. Changes: 1. the <person, pose,
  outfit> becomes <cast> from Image 2: exact face and hair, same pose, same outfit. 2. ... N. Remove <lettering / plates /
  registration / logos>, leaving clean <surface>. Exactly <count> people. No text anywhere."
- The same edit removes a person ("remove the man, rebuild the door behind him") or restyles one. One change list per picture.
- ALWAYS swap out: every real person (including bystanders and reflections), company names, number plates, aircraft
  registrations, logos. Never keep their music. The output must contain none of the original's people or marks.
- Put the result BESIDE the original frame and look at both full size before spending on a clip.
- A filter block on a tight shot: reframe to waist-up from one of your own earlier pictures. Do not push the same prompt.

## 3. Clips: long, continuous, everyone named
- Kling 4.0 image-to-video, 720p, `start_image` = the edited picture, 10 to 14 s each (2.25 credits a second). Not one clip
  per person: the overlap between people is the point.
- Prompt: settings line; "one continuous take, no cuts"; camera; SCENE; CHARACTER LOCK naming every person and full outfit
  ("Attendant A (already stepping out in the start image) wears ..."); EXACTLY N of each; timed beats covering every second;
  "WHILE she walks, attendant B slides to the doorway and steps down" for overlaps; AUDIO; "No dialogue. No subtitles. No
  background music."
- WORLD LOCK in every prompt (a review caught drift without it): same vehicle and wheels, same bystander face and tie,
  "blank unmarked surfaces, no lettering anywhere".
- To make an opening run into the next clip with no cut, give Kling `start_image` AND `end_image` (the next clip's first
  picture). Proven: a 3 s door-opening landed exactly on the long take's first frame.
- To carry on a take, start the next clip from the last frame of the one before
  (`ffmpeg -sseof -0.08 -i prev.mp4 -frames:v 1 -update 1 last.png`, upload, `start_image`). Joins are invisible, BUT drift
  piles up: chain at most two deep, then re-anchor from a freshly edited original frame.
- Kling walks people faster than written and paces a queue slower than a real one: budget about 3.3 s a person and expect
  to play the take 1.1 to 1.2x in the edit to match the original's length.

## 4. Check at full size, every clip, before building on it
Small thumbnail strips (2 fps, 150-230 px) passed a film that a full review then scored 5.4/10: a bystander lost his tie and
became another man, the vehicle changed model, lettering appeared on the aircraft. So for each clip, before the next:
- First and last frame at FULL size beside clip 1's first frame: same bystander face and clothes, same vehicle and wheels,
  no new lettering, right number of people, cast face the same.
- A 4 fps strip at 250 px or more for the action and the overlap.
- If any of it has drifted, redo that clip. Do not chain on from a drifted frame.

## 5. Cut and sound
- One ffmpeg concat-filter pass (`-profile:v high -level:v 4.1 -pix_fmt yuv420p -movflags +faststart`, any H.264 encoder your
  machine has). Parts that were chained play straight through; speed only the long take if the length must match.
- Kling audio is 96 kHz and steps in level at joins: `aresample=48000`, 200 ms crossfades, one ambience bed under the lot,
  two-pass loudnorm to -14 LUFS, true peak -1.5.
- Music: your own track, or a library sound added INSIDE TikTok (TikTok Studio on desktop has a Sounds editor and its
  library; set the video's own sound to about -14 dB under it). Never bake a commercial track into the file.
- Deliver YOUR cut as its own video; show the original beside it for comparison. No merged split-screen files.
- Review the finished video critically (or run a video-review skill) before calling it done: aim for 7/10 or better on every
  score, otherwise report the scores and what is missing.

## When the look itself changes (new set, new cast, new background)
Editing the frame is for keeping the scene. If the scene is yours (for example a lookbook film with your model on your own
magazine pages) there is no frame to keep, so:
- Describe each shot FROM the original frame: how much of the frame height the subject fills and where head and feet sit,
  which hand does what as frame-left / frame-right, expression, exact outfit, background layout by position, timings in
  seconds. Put your start picture beside the original frame and redo it (free in Flow) until it matches.
- Flow recipe that worked: start picture (subject on a plain wall, cast reference attached) -> end picture made from it by
  changing only the background -> clip in frames mode from start to end. For a push-in the end frame is a tighter crop of
  the same end picture, uploaded once, then picked by its file name.
- Fast-cut originals: break down at 8 frames a second per shot and write the camera (orbit, tilt, push-in speed). If yours
  looks calmer than theirs, use the original as a motion reference (Kling 4.0 `reference-to-video` with the clip as a
  `video_references` input matched the movement on one 4 s test, 11 credits) instead of animating posed stills.
- References hold only what they show: full-length outfit sheet for the cast, and the outfit written into every shot.

## Costs measured (Higgsfield Plus plan)
Edited start picture 0.5. Kling 4.0 720p 2.25 a second (3 s 6.75, 10 s 22.5, 14 s 31.5). A 50 s film done this way:
141 credits, about 9 minutes of render per 10-14 s clip, clips made one after another when chained.
Before any paid generation, send the user the prompt and the cost and wait for an explicit go.

## Same method in Google Flow
Edit the frame in Flow image mode with the original frame uploaded as a reference (free), then frames-mode video from that
picture (10 s = 30 Flow credits). Pace the jobs: an account was flagged after 30 back to back.

## Record of the proof
v1 (posed start pictures, one clip per person) = wrong structure; v2 (this method) = right structure, but scored 5.4/10
because of drift across five chained parts. The fixes in sections 3 and 4 come from that review.
