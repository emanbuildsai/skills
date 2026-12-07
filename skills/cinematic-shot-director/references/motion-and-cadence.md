# Motion, beats and cadence

## Beat compression

A five-second generation holds one readable causal arc. The arc used in the accepted After Hours shot:

| Beat | Timing (guide) | Content |
|---|---|---|
| Already moving | 0.0–1.0 s | Action is underway in the first frame. No warm-up. |
| Decision | 1.0–2.0 s | A visible change of intention: eyes narrow, jaw sets, grip tightens. |
| Action + response | 2.0–3.5 s | The main physical event and everything it causes: lean, fabric, light, camera lag. |
| Payoff | 3.5–5.0 s | The visual result. Either a continued physical camera path, or one motivated cut. |

Rules:

- Use only the beats the story needs. Do not stretch one weak action across five seconds.
- Overlap beats where a body would: the shoulder prepares before the arm extends.
- Write **cause and response**, not adjectives. "He twists the throttle and leans forward; the collar flaps harder; the light streaks faster" beats "dynamic and cinematic".
- Specify the actor's **intention** and observable changes, not just the face. A prompt that only described appearance produced a frozen expression in After Hours motion test v01.
- Timecodes are approximate. The accepted After Hours cut landed at about 3.29 s against a requested 3.5 s.

## Body mechanics clause

For any limb action, write the chain in order: "The movement originates at the shoulder. The upper arm moves first, the elbow extends, the wrist aligns, the index finger extends, the other fingers curl." Then: "Preserve correct joints, anatomy, hand proportions and sleeve continuity. The arm never snaps into position."

## Cut policy

Decide per shot:

- **One continuous take** when the move itself is the story (follow-pan, pull-back).
- **One motivated hard cut** when the payoff needs a new viewpoint. State the time and that the second angle carries the same speed.
- **Two separate generations cut in the edit** when an in-shot transition fails. This is often cheaper than retrying.

Do not ban cuts universally and do not prescribe them universally.

## Cadence lock

**Known failure:** the accepted After Hours clip advances at 24 unique frames per second before the cut, then repeats near-duplicate frames after it (about 12 distinct images per second in a 24 fps file). This was measured on the file, not a player stutter. The cause is not proven; expressive wording such as "shutter drag" and "imperfect camera movement" is a suspect.

Add this block when stutter is unwanted (drafted for After Hours v07, not yet tested):

```text
CADENCE LOCK — ALL CAMERA ANGLES
Maintain continuous real-time motion at 24 unique temporal frames per second
throughout every angle. Each frame advances the subject, wheels, reflections and
camera position. Carry the same speed and momentum across the cut. Normal
continuous photographic motion blur; no step-printing, frame doubling, repeated
frames, frame skipping, stop-motion cadence or simulated low frame rate.
No freeze frames.
```

Shutter smear (motion blur) is not frame repetition. Ask for continuous motion blur rather than "shutter drag" when you want smooth motion.

**How to check cadence:** extract every frame and compare neighbours. In the After Hours review, near-duplicates showed a mean greyscale difference of about 0.04–0.24 on a 320×180 analysis, against clearly larger differences for real motion.

```bash
ffmpeg -i clip.mp4 -vf "scale=320:180,format=gray" frames/%04d.png
# compare consecutive frames; long runs of near-zero difference = repeated frames
```

## Settings card

Record these for every run. Values below are what the worked examples actually used or observed; they are a starting point, not guarantees.

| Setting | Stills | Motion |
|---|---|---|
| Model | Seedream 5.0 Pro in Higgsfield (both productions; Nano Banana named as an alternative) | Seedance 2.5 in ElevenLabs References mode (Oakley Scene 02). After Hours: model not confirmed. |
| Resolution | 2K | 720p (Oakley Scene 02); 854×480 file observed (After Hours) |
| Aspect | 16:9 | 16:9 |
| Outputs | 1 | 1 |
| Requested vs actual duration | — | Requested 7 s, got 5.056 s (Oakley). Do not trust prompt duration; check the UI selector and the file. |
| Frame rate | — | 24 fps observed in both |
| Inputs | References with roles | Approved still as first frame; optional end-composition, motion and audio references |

## Look edits that keep identity

For stylised variants of an approved frame (the Oakley flicker frames), prompt an **edit**, not a transformation:

```text
Edit this exact photo. Do not redraw or reimagine it. The same man, same face,
same pose, same [product], same jacket, backpack straps, mountains and framing
must stay in exactly the same place. Only change the colour treatment: [look].
```

GPT Image 2.6 at 2K, high quality, with the original frame as reference, held identity. A "Transform into [style]" prompt with Nano Banana redrew a different man. Check every output against the original; reject any that change the face, product or pose.

## Finish

Grain, halation and bloom only when motivated by the brief. Brand text, logos, product specs and music are editable layers in the edit. Measure loudness on the final export (the Oakley showcase exported at -18.1 LUFS and needed a -14 LUFS copy).
