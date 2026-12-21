# Video Recreation Kit

This package is a production/reverse-engineering brief for the two supplied vertical videos. It is designed to be used with Claude (or another capable assistant) as a planning and production aid.

## Important expectation setting

A guaranteed **100% identical** recreation cannot be promised. The supplied MP4s are flattened final renders: they do not contain the original editable 3D/2D scenes, rigs, project files, font files, camera data, animation curves, original stems, or effect settings. A visually close recreation is possible, but exact frame-for-frame identity also depends on access to the original assets and production project.

The kit deliberately distinguishes:
- **Reference A — The Spike Effect:** the first uploaded video; stylized 3D/cartoon urban/action visual language.
- **Reference B — Cashiers/Lottery:** the second uploaded video; stylized 2D/2.5D explainer/cartoon visual language.

These are not the same visual style. Do not blend them accidentally. If the goal is to reproduce one specific clip, select that clip as the master reference and use the other only if explicitly requested.

## What's included

- `references/`: both original MP4s, unchanged.
- `analysis/`: contact sheets sampled from each clip for quick visual review.
- `CLAUDE.md`: project-wide operating instructions.
- `SKILL.md`: reusable skill specification for analyzing and rebuilding a short-form video.
- `analysis/REFERENCE_BREAKDOWN.md`: observed technical and visual breakdown.
- `prompts/`: prompts for analysis, storyboard, asset generation, animation, sound, and final QC.

## How to use

1. Open this folder in Claude or attach the two MP4s and `CLAUDE.md`.
2. Tell Claude which reference is the **master target** (A or B).
3. Ask it to perform the analysis prompt in `prompts/01_reference_analysis.md`.
4. Require a timestamped shot list and a list of unknowns before generating assets.
5. Build the video in passes: script/shot map → assets → animation → edit → sound → QC.
6. Compare the render against the source at the same timestamps, not from memory.

## Fidelity checklist

- [ ] Correct master reference chosen.
- [ ] Runtime, aspect ratio, frame rate, and resolution matched.
- [ ] Every shot and cut accounted for.
- [ ] Character silhouettes, proportions, colors, props, and environments consistent.
- [ ] Camera framing, lens feel, movement, and perspective matched.
- [ ] Caption wording, line breaks, font treatment, placement, and timing checked.
- [ ] Voiceover timing and delivery matched (if recreating with authorized voice/audio).
- [ ] Music and SFX timing/levels checked.
- [ ] Transitions and motion blur checked.
- [ ] Final render watched full-screen and compared frame-by-frame.

## Rights and responsible use

Only recreate or reuse material you own or have permission to use. Do not clone a real person's voice without consent. If the source uses copyrighted music, use a licensed track or create a new track with similar broad mood/tempo rather than copying the recording.
