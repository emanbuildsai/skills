# Reference roles: binding assets to jobs

Most identity drift comes from references with no stated job. The model averages everything it is given. Give each upload one job, say what to ignore, and say who wins a conflict.

## The four roles

| Role | Typical asset | Supplies | Must not transfer |
|---|---|---|---|
| **WHO** (identity) | Approved face plate | Face structure, skin, hair, markers (piercings, scars) | Its grey background, flat light, plain top |
| **WHAT** (wardrobe, product, prop) | Character sheet, product photo, approved product still | Clothing, body, silhouette, product geometry, colour, surface | The sheet's face if it drifted, background, competing labels |
| **WHERE** (world) | Location plate or real landscape photo | Geography, materials, weather, practical light, palette | People, props or camera pose you did not choose |
| **HOW** (composition or motion) | Storyboard crop, composition still, motion reference clip | Framing, camera height and distance, blocking, choreography, camera physics | Identity, wardrobe, palette, location of the reference |

## Binding format

Write one line per upload, in the **actual upload order of the current job**. Tags such as `@Image 1` are only valid for that job; re-check them every time.

```text
@Image 1 = WHO: facial identity only. Ignore background and lighting.
@Image 2 = WHAT: wardrobe, body proportions, silhouette. Ignore the face.
@Image 3 = WHERE: tunnel architecture, practical lights, haze, palette.
@Image 4 = HOW: framing, camera proximity, low angle, mood. Do not copy any facial features.
TIE-BREAK: @Image 1 wins identity, @Image 2 wins wardrobe.
```

The four-reference stack above is the one used for the After Hours Shot 01 still (face, sheet, tunnel, storyboard crop).

## Rules learned in production

- **Composition references control camera and pose only.** Character references control identity, eyewear and wardrobe only. Mixing these jobs produced staged frontal portraits in the Oakley speaking shot before the roles were separated.
- **Describe the target in words as well.** A reference image is not a promise. The Oakley pointing shot only worked once the prompt said in prose that the pointing arm stays in the lower-right foreground; an earlier end-frame prompt forbade the arm and produced an empty landscape.
- **Reference slots are not start and end frame controls.** In the ElevenLabs Seedance 2.5 References mode, four upload slots (two images, one video, one audio) are references, not dedicated Start Frame and End Frame fields. Never promise pixel-exact endpoints.
- **Motion references transfer motion only.** `@Video1 = gesture choreography, handheld pan, acceleration and deceleration, camera physics ONLY. Do not transfer actor, mask, wardrobe or location.`
- **Coloured construction marks need a legend.** If a composition sketch marks a red figure and a green ridge, define the markers so they do not appear in the frame.
- **Inspiration images are not inputs.** Third-party photos used for casting or mood stay in a reference folder and are never uploaded as identity sources.
- **One sheet per look.** A new outfit is a new sheet.

## Asset registry (fill before prompting)

| Slot | File | Status | Allowed contribution | Excluded |
|---|---|---|---|---|
| PERSON | | | | |
| WARDROBE | | | | |
| PRODUCT | | | | |
| LOCATION | | | | |
| COMPOSITION | | | | |
| MOTION REF | | | | |
| AUDIO | | | | |
| FINISH | | | | |

Leave unused slots out.
