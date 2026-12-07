# Per-shot prompt — [SHOT ID]

Fill the camera decision first. Then Part A (first-frame still), review it, then Part B (motion). Write each shot's prompt for that shot: the grammar is reusable, the camera, palette and motion are not.

## Camera decision (from the beat sheet)

- Move: [library name]
- Reveals: [ ]
- Starts on: [ ]
- Lands on: [ ]
- Cut policy: [one take / one cut at t / two clips]

## Reference roles (actual upload order for this job)

```text
@Image 1 = [WHO]   [supplies] / IGNORE [ ]
@Image 2 = [WHAT]  [supplies] / IGNORE [ ]
@Image 3 = [WHERE] [supplies] / IGNORE [ ]
@Image 4 = [HOW]   [supplies] / IGNORE [ ]
TIE-BREAK: [which reference wins which attribute]
```

---

## Part A — First-frame still

```text
[PROJECT] — [SHOT TITLE]
[One sentence: what the frame is and the moment it captures.]

REFERENCE HIERARCHY
[paste role lines above]

IDENTITY AND PERFORMANCE
[locks from the bible: face, markers, wardrobe]
[eyeline, expression, intention; what they are NOT doing]

CAMERA AND COMPOSITION
[rig and position, lens intention, height, distance]
[subject placement and share of frame; what is cropped; what must not be revealed]

MOVEMENT CLUES
[action already underway; directional blur; fabric; light streaks; lean]

LIGHT AND ATMOSPHERE
[motivated practical sources; palette; haze; film texture]

LOCKS / FAIL IF
[no polished ad lighting / no wide reveal / no text / ...]
```

Settings: [model] · [resolution] · [aspect] · [outputs: 1]

Gate: still scored with `references/review-rubric.md` (12+/14, no 0 on identity or wardrobe) and approved.

---

## Part B — Motion (image-to-video)

```text
[PROJECT] — [SHOT ID] — [duration] — [aspect] — [one take / one cut at t]

FIRST FRAME
Use the supplied image as the exact opening frame. Preserve [identity, wardrobe,
product, location atmosphere].

PERFORMANCE
[ongoing ordinary action, eyeline, intention, what changes]

CAMERA & OPTICS
[physical rig or operator position] [lens intention] [one path] [easing]
[how it ends: hold / settle / cut]
No [drone, teleport, digital zoom, orbit, unplanned cuts, slow virtual drift].

TIMED ACTION (approximate)
0.0–1.0s  [already underway]
1.0–2.0s  [decision / anticipation]
2.0–3.5s  [main action + overlapping responses]
3.5–end   [payoff; continued path or motivated cut]

PHYSICS
[contact, weight, joint chain, secondary motion, wind, parallax, materials]

LIGHT / FINISH
[consistent motivated light changes, grade, texture]

CADENCE
Continuous real-time motion at [24] unique frames per second; no frame doubling,
step-printing, repeated frames or freeze.

AUDIO
[diegetic sound / exact dialogue via references/speaking-scenes.md / silence]

LOCKS
[identity, product geometry, wardrobe, location, end composition]

FAIL IF
[most likely inversion, warped product, unstable face, broken action,
 lost end element, camera flying, captions or UI appearing]
```

Settings: [model] · [mode: start frame only / references] · [resolution] · [duration selected in UI] · [outputs: 1] · [sound on/off]

Cost quote: [credits] · Owner go: [ ]

## After the run

Fill one row in `run-log.md`: actual model, settings, reference order, output file, measured duration / resolution / fps, scores, verdict, reason, next single change.
