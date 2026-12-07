# QA rubric and evaluation loop

Self-review before every owner gate. Score on the real artefact (rendered PNG or MP4), never on code. Each criterion scores 0 (fails), 1 (acceptable, note it) or 2 (strong). Any 0 blocks the gate: fix and re-score. Report the scores and every 1 to the owner with the artefact.

The loop at every stage: **render -> inspect -> score -> fix only what failed -> re-render -> re-inspect -> show.** Keep the failing version as evidence.

## Part 1 - Styleframes (Gate B)

| # | Criterion | How to check |
|---|---|---|
| S1 | Copy exact: spelling, numbers, currency, product claims | Read every string against the brief |
| S2 | Logo used as supplied, on an allowed ground | Overlay-check the composed mark against the source file at 2x |
| S3 | Tokens match `frame.md` (colour, type, radii, shadows) | Spot-check computed styles |
| S4 | One clear hero per frame; hierarchy readable at a squint | Downscale to thumbnail |
| S5 | Title-safe margins respected | Overlay the safe-area guide |
| S6 | Small-screen legibility | View at the delivery's smallest likely size (e.g. 384 px wide) |
| S7 | UI is real or clearly illustrative; demo names, no fake ratings or endorsements | Compare with real screens |
| S8 | Assets consistent (lighting, edge, style) across frames | Contact sheet side by side |

## Part 2 - Motion pilot and full preview (Gates C1, C2)

| # | Criterion | How to check |
|---|---|---|
| M1 | Continuity: no stop-start, beats overlap | Frame strips across every seam |
| M2 | Landings soft; no velocity death | Frames around each landing |
| M3 | Cause precedes effect (tap -> response) | Frame-by-frame at each interaction |
| M4 | Opacity, masks and clipping clean mid-move | Mid-move frames, not just endpoints |
| M5 | Text readable at every hold; holds long enough | Measure hold duration in frames |
| M6 | Ease and duration vary by role | Read the timeline; compare move profiles |
| M7 | No frozen or jumped frames | Frame-difference scan of the whole MP4 |
| M8 | Deterministic: seeking any frame gives the same image | Re-render a sample range and compare |
| M9 | Final hold stable and on-brand | Last 1-2 s of frames |
| M10 | Passes the motion quality gate in `motion-craft.md` | The ten questions |

## Part 3 - Delivery (Gate D)

| # | Check | Pass condition |
|---|---|---|
| D1 | Container and stream | Expected codec, pixel format, resolution, fps (ffprobe) |
| D2 | Length | Exact frame count and duration (e.g. 900 frames = 30.000 s at 30 fps) |
| D3 | Audio stream present or absent as intended | ffprobe |
| D4 | Loudness | Measured integrated LUFS and true peak against the target for the platform; no clipping |
| D5 | Logo at rest | Pixel difference vs source files is zero or explained |
| D6 | Version parity | Silent, SFX and music versions share the same picture (stream hash or PSNR) |
| D7 | Listening | Owner has listened, or the record says "measured, not listened to" |
| D8 | Rights | Every font, SFX, music bed and reference has a recorded licence status |
| D9 | Hashes | SHA-256 recorded for every export and the frozen source |

## Defect catalogue (all found in real renders by this loop)

| Symptom | Cause | Fix |
|---|---|---|
| Cards see-through for most of a spring slide-in | Opacity shared the long `back.out` ease | Split opacity into its own ~0.12 s fade; keep the spring on position and scale |
| Logo mark a few px off at rest (7.8 % of lockup pixels) | Landing tween scaled around an `svgOrigin`, leaving a residual offset | Land with translate and bounce only; overlay-check to 0 px |
| Circular flood popped to full colour at the end of its tween | GSAP did not interpolate a `clip-path: circle()` string | Tween the radius as a CSS variable |
| Card shadows trailing ~500 px behind cards | Shadow elements animated on a separate, slower path | Bind shadows to their card's transform |
| Iris transition showed ~0.2 s of near-empty frame | Started too small with a slow ease | Larger start radius, faster initial ease |
| Cards appeared to stop, sit, then drop | Carousel froze while cards started slowly, then fell out of frame | Keep the ring moving and slowing evenly; cards ease out from frame one; dissolve in place |
| Covers vanished too early | Fade began at 20 % of the move | Hold content until about 62 % of the move |
| One-frame gap at a handoff | Incoming object appeared one frame late | Show the incoming object one frame early |
| Corners too round in the large card state | One radius used for all size states | Measure radius per size state from the reference |
| Two headline lines drifting apart during a hold | Existing opposite drift became visible once sizes matched | Note it, ask before changing approved motion |
| Typing sound with audible hiss between keys | Recorded typing burst with a room-noise floor | Discrete synthesized key ticks; digital silence between them |

## Known false positives

Automated checks can flag deliberate choices: an intentional overlap of a lifted card, a sparse frame that is a planned wipe, a contrast probe reading the wrong background, a short-read warning on a 2 s beat. Inspect the frame, then record "inspected, intentional" with the reason. Never silence a warning without looking.
