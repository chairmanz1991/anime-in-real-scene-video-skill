---
name: anime-in-real-scene-video
description: Generate short videos of fixed anime characters inside real photographed locations, with identity locking, style split (anime characters, photorealistic environment), spatial locking to the reference photo, a pre-generation questionnaire flow, and frame-by-frame acceptance checking. Use when a user wants recurring 2D characters to appear in a real place (store, gym, pool, street) across one or many segments without face drift, wardrobe crossover, cartoonized backgrounds, or invented space.
---

# Anime Characters in Real Scenes — Video Generation Skill

A field-tested workflow for putting fixed anime characters into real photographed
locations with an AI video model. Every rule below comes from a real failure:
a face that drifted, a pool that duplicated, a background that turned into a
cartoon. Follow the rules in order; do not skip the pilot.

## The three hard rules (write them into every segment brief)

1. **Style split.** Only the named characters are bright cel-shaded anime with
   clean lines. Everything else — scene, water, buildings, sky, props,
   equipment, signage — stays photorealistic, exactly like the reference
   photo. No cartoonized environment, no anime background, no 3D render look.
2. **Spatial lock — never generate areas outside the reference photo.** The
   geography is exactly what the scene reference shows: one continuous space,
   landmarks in their reference positions. Camera angles only inside reference
   coverage. No reverse angles inventing the unseen side, no duplicated
   landmarks (one pool must not become two pools split by a deck; one boxing
   ring must not become two). If a beat needs a viewpoint the reference does
   not cover (underwater, water-level, inside a room), keep it inside the same
   known space facing known landmarks — or change the beat, or get another
   reference photo first. Changing location means changing segment, with an
   honest cut; never fake a one-take walk through places you have no photo of.
3. **No dialogue (default).** No speech, voiceover, or narration. Only
   laughter, play sounds, environment sound, and music. AI voices drift and
   lip-sync fails; silence plus music is more robust and travels across
   languages. (Drop this rule only if the user explicitly wants dialogue, and
   then pilot the voice separately.)

## Pre-generation flow (every video, no exceptions)

Before generating, offer the user two routes:

- **Route 1 — fast:** you write the brief yourself and generate immediately.
  A request that already says "just generate / don't ask / quick" counts as
  choosing route 1 for that request.
- **Route 2 — questionnaire first:** ask item by item, each question with at
  least three lettered options the user can answer with a single letter
  (e.g. `1B 2A 3A …`). Cover: content/plot, generation scope (pilot one
  segment vs batch), styling/outfit, shot size, pacing/beats, emotion, music,
  camera movement, duration and aspect ratio, transitions, cover frame,
  lighting/color, subtitles, acceptance priority. Skip items the brief already
  fixes and say they are locked instead of re-asking. See
  `templates/questionnaire.md`.

On route 2, show the finished brief **and the actual reference images**
(not a text description of them) and generate only after the user confirms.
On both routes, settle cast and styling before generating.

## Character anchors

- Write one anchor sentence per character and reuse it **verbatim** in every
  segment. Rewriting the anchor is the #1 cause of face drift. Include: adult
  anime character, skin tone, hair (style, color, accessories), eyes,
  signature marks (freckles, mole), build, outfit with its color, footwear,
  art style. Template: `templates/anchor-card.md`.
- For two or more characters, differentiate on every axis at once: hair,
  outfit color, skin-tone depth, eye color. State explicitly: never swap,
  never duplicate, headcount in frame equals the script.
- Outfit changes between episodes are fine (swimsuit → sportswear) if the
  color anchor stays (pink character stays pink, blue stays blue) and
  face/hair/skin anchors do not move.
- If an outfit variant keeps getting blocked by the image tool's safety
  check, keep the last approved version as canonical. Do not reword and retry
  the blocked variant unless the user explicitly asks for a new attempt.

## Reference image strategy (verified, do not improvise)

- **Identity references first and in the majority.** Two characters =
  front + side for each (4 images), then exactly **1 scene photo** per
  segment. Identity must outnumber scene, or the scene dilutes the faces.
- **Upload originals directly.** Crop the original character sheet at native
  pixels if you need front/side/back. Never use a generated identity sheet,
  character sheet, or keyframe as a relay input: generation redraws the face
  into a generic generated face and identity drifts. (Verified failure: a
  relay sheet + 3 scene photos diluted 2 identity photos and the face became
  a generic pretty face; 3 originals first + 1 scene passed face review.)
- Identity references are for face, skin, hair, build, outfit only — write
  "do not copy the T-pose or white background" into the brief.
- The scene photo is for real layout and photorealistic style only. Real
  people visible in the scene photo must not be generated into the video;
  say so explicitly.
- Camera angles only within reference coverage. A missing angle means a
  missing reference: get the photo before shooting that angle.
- Simple filenames (ASCII, digits, underscores) for reference uploads.

## Segment design

- **One segment = one area = one scene photo.** ~10–12 seconds vertical 9:16
  per segment even if the model allows 30s: identity fidelity decays with
  duration and push-ins. Extend only after a pilot at the longer length
  passes review.
- **Five beats per segment**, each with a time range, in fixed order. One
  main action or one camera move per beat. Alternate far/near shot sizes if
  the user wants energy; keep the camera on one axis (the side the reference
  photo was taken from) so the geography cannot flip.
- **Comedy/action beats must read in a still frame.** Prefer in-place,
  direction-unambiguous actions (windmill punch that misses, spinning dizzy,
  sitting down laughing, slipping in place, funny face). Direction-dependent
  gags (running backwards, chasing toward camera) often read wrong — a
  "backwards jog" came back as a forward jog with a peace sign.
- Handheld feel: light shake only. No whip pans; they produce blurred empty
  frames.
- Series structure that works: a recurring contest or ritual across areas
  (each area one round, loser makes a funny face), score carried between
  segments, winner alternates so the same character does not always lose.
  End each segment on a cover-frame pose (peace sign / heart / raised glove)
  in front of a readable landmark or sign.
- Transitions between segments: action-match (end pose of one segment =
  start pose of the next) or honest hard cuts. Music is laid as **one
  continuous track in post**; segments themselves carry ambient/play sound
  only, so music never breaks at joins.

## Brief format (one per segment)

Use `templates/segment-brief.md`. Every brief contains:

1. Duration, aspect, segment number, what it follows from.
2. Reference images in upload order, each with its job.
3. The three hard rules, restated.
4. Anchor sentences verbatim.
5. Spatial lock paragraph: name the landmarks and their positions from the
   reference photo ("single continuous pool on the right extending to the
   background; grey deck and three white loungers in the foreground; glass
   building back-right; skyline beyond"), the camera axis, and the explicit
   bans (no second pool, no reverse angle, no new buildings/areas).
6. Five beats with time ranges, shot sizes, camera movement.
7. Sound: music mood, play sounds, no dialogue.
8. Exclusion list: dialogue/voiceover, anime background, cartoonized water
   or buildings, photorealistic faces, 3D render, wardrobe/face crossover,
   extra people or duplicates, subtitles/watermarks/gibberish text, T-pose,
   white background, duplicated landmarks, areas outside the reference.
9. Acceptance checklist for this segment (below).

Translate adjectives into physical instructions: not "lively and cute" but
camera height, who moves which limb, timing, light direction, final framing.

## Pilot, quota, and iteration discipline

- **Pilot the hardest segment first** (new location type, new outfit, new
  camera axis). One segment, judge it, then continue. Never batch-generate
  an unproven route; a wrong mechanism wastes quota at scale.
- State the planned take count and stop/repair condition before a method
  test. If a take fails in a way that identifies the input route as the
  cause, change that variable before spending another take.
- **Repair one variable at a time.** Spatial confusion → redo with only the
  spatial lock tightened (camera axis pinned to the reference side), keeping
  beats, anchors, and sound identical. If the first redo still shows the
  fault, tighten further and say which second still fails; do not declare
  success early.
- Respect generation quotas. If submission hits a rolling limit (e.g. a
  near-7-day video budget), stop: no retries, no workaround attempts, no
  promised recovery time. Keep the brief and references ready so the segment
  can run unchanged when quota recovers, and tell the user exactly that.
  While waiting, do the zero-quota work: briefs, storyboards, scene
  selection, cover frames, editing.
- Prefer one longer generation over several short ones only when identity
  has already proven stable at that length; otherwise segments protect both
  faces and quota.

## Acceptance checking (before delivery, every time)

Extract frames at least 1 fps (2 fps for action segments) and check against
the brief before claiming anything:

- Five beats present, in order, at roughly the right seconds.
- Characters distinct in every frame: hair, outfit color, skin depth, eye
  color; no crossover, no duplicates, no extra people, no real people from
  the scene photo.
- Style split holds: characters cel-anime, environment photorealistic.
- Spatial lock holds: one continuous space, landmarks in reference
  positions, no duplicated landmark, no area outside the reference, no
  reverse-angle invention. Check the wide frames hardest — duplication
  hides in backgrounds.
- Signage readable where the brief required it; no gibberish text,
  subtitles, or watermarks.
- Comedy/action beats actually read (miss, dizzy spin, slip, funny face).
- Face check is strict and the user is final judge. Any one of these fails
  the take: eye shape/spacing or brow changed; nose tip or lip shape
  changed; jaw outline changed; signature marks (freckles, mole) vanished in
  close-up; face recovers as a different person after occlusion. Matching
  markers (hair accessory, outfit color) never offset feature drift.
- Audio: if you cannot transcribe it, say the no-dialogue requirement is
  unverified and the user should confirm by playing it. Never claim you
  verified audio you cannot hear.

Deliver the finished clip **plus each segment's unedited raw take** (users
often edit their own cuts), state segment count and total duration, and list
approximations honestly with timestamps (weak push-in, gag that read
differently, generic background building). A side-by-side frame sheet helps
the user judge at a glance.

## Known failure modes and fixes

| Failure | Cause | Fix |
|---|---|---|
| Face becomes generic pretty face | Generated sheet/keyframe used as identity relay, or scene photos outnumber identity | Originals direct, identity first and majority, 1 scene photo |
| Background turns anime | Style split not stated as a hard rule | Restate style split in every brief; name what stays photorealistic |
| One pool becomes two / duplicated landmark | Generation invented area beyond the reference, camera crossed the axis | Spatial lock paragraph + camera pinned to reference side; redo changing only that variable |
| Reverse angle shows invented room | Beat needed an angle with no reference | Keep camera inside reference coverage; change beat or get the photo |
| Characters swap outfits/hair | Anchors too similar | Differentiate hair + outfit color + skin depth + eye color; state no-swap explicitly |
| Gag does not read | Direction-dependent action | In-place, still-frame-readable actions |
| Blurred empty frame | Whip pan / aggressive handheld | Light shake only, no whip pans |
| Gibberish signage | Sign too small or moving | End on a static cover pose in front of the sign; require readability in acceptance |
| Music breaks at joins | Each segment generated its own music | Ambient/play sound per segment, one music track in post |
| Quota exhausted mid-series | Batch generation, multi-variable retakes | Pilot first, one variable per repair, stop on limit without retrying |

## Project layout

```
project/
  anchors/            # character anchor cards + original reference crops
  refs-scenes-<place>/  # real location photos, one folder per location
  briefs/             # one segment brief per segment, numbered
  takes/              # unedited raw generations
  frames/             # frame sheets per segment (1fps and 2fps)
  records/            # per-segment generation record: refs used, verdict, faults
```

Keep a per-segment record: reference images and order, brief version, take
count, what was rejected and why, approximations, and the user's verdict.
When a structure proves out, distill it back into this skill: genre, anchor
format, beat skeleton, exclusion list, acceptance checklist, red lines.
