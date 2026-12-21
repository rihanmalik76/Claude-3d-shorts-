---
name: short-form-video-reconstruction
description: Analyze a supplied short-form video and create a timestamped, production-ready recreation plan covering visuals, camera, captions, editing, voice, music, and sound effects.
---

# Short-Form Video Reconstruction Skill

## Trigger
Use when the user supplies a reference video and asks to recreate its style, pacing, visuals, edit, or sound.

## Required inputs
- Reference video file(s).
- Which file is the master target if more than one is supplied.
- Desired output duration/resolution only when it differs from the reference.
- Confirmation that the user has rights/permission to reproduce protected assets where relevant.

## Workflow

### Phase 1 — Technical inspection
Extract:
- duration
- width/height and aspect ratio
- frame rate and variable/constant frame-rate status
- video/audio codecs
- audio sample rate, channels, and peak/loudness if tools permit

### Phase 2 — Visual analysis
Inspect the entire video at:
- every cut
- regular intervals (e.g. 1–2 seconds)
- caption changes
- character entrances/exits
- major motion or effects

Build a shot table with:
`shot_id | start | end | duration | framing | angle | camera_motion | subject_action | environment | caption | transition | confidence`

### Phase 3 — Art direction
Document:
- character proportions and silhouette
- face/eye/mouth design
- line weight or 3D material treatment
- palette and lighting
- environment geometry and recurring props
- depth of field, shadows, reflections, texture
- caption font category, outline, placement, scale, and timing

Do not identify a specific font or software unless evidence supports it.

### Phase 4 — Audio analysis
Create separate cue categories:
- dialogue / narration
- music bed
- spot SFX
- ambience
- transition sounds

If only a mixed stereo track is available, mark stems as unavailable. Estimate cue timing and character, but do not pretend to have extracted isolated stems. Use licensed or original replacement audio.

### Phase 5 — Build plan
Generate:
- script/transcript with timestamps
- storyboard
- asset list
- character sheets
- background/environment list
- camera plan
- animation notes
- caption plan
- audio cue sheet
- render settings

### Phase 6 — Iterative recreation
Work in passes:
1. block timing and cuts
2. rough layout and camera
3. character animation
4. captions and graphic elements
5. lighting/compositing
6. voice/music/SFX
7. final render and QC

### Phase 7 — QC
Compare original and render at the same timestamps. Classify each mismatch:
- critical: wrong shot, missing beat, wrong character/action, caption error
- major: camera/framing/color/timing mismatch
- minor: small texture, easing, or sound-level difference

## Output principles
- Separate measured facts from visual inference.
- Use exact timestamps when available.
- Mark uncertainty explicitly.
- Never promise pixel-perfect identity from a flattened MP4 alone.
- Preserve the user's selected reference's visual language; do not merge different references accidentally.
