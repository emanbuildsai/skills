# Workflow: stage by stage

The standard operating procedure behind `SKILL.md`. Each stage ends in a gate. Do not skip a gate because the next stage "might fix it": a weak still never becomes strong motion.

Recommended project folder (used in the After Hours production):

```text
PROJECT/
  START-HERE.md            current checkpoint, what is accepted, what is pending
  01_CHARACTERS/           face plate, wardrobe, sheet, prompts, generation records
  02_LOCATIONS/            location plates (v01, v02...), refinement prompts, records
  03_SHOTS/                storyboards, composition references, first-frame stills
  04_VIDEO/                motion prompts, clips, motion reviews
  05_PRESENTATION/         walkthrough, reusable template
  production-state.md      the state file (templates/production-state.md)
  run-log.md               one row per generation (templates/run-log.md)
```

File suffixes carry status, so the folder itself is the decision record: `-DRAFT`, `-UNTESTED`, `-AUTHORED` (written in chat, submitted text not exported), `-TESTED`, `-ACCEPTED`, `-ALTERNATE`, `-REJECTED`. Never overwrite a version; add `v02`.

## 0. Brief

Fill `templates/creative-brief.md`. Name the kind of film first:

- **Product hero / tactile spot:** product geometry, surfaces, light. Often no character sheet needed.
- **Character-led lifestyle or spec ad:** actor identity and wardrobe, product anchor, location sheets, camera and action choreography.
- **Original character scene:** identity, world, mood; no product.
- **Hybrid:** each shot may use a different engine. Do not force one model or one long prompt across all shots.

For a first test use **three controlled shots**, not ten complex scenes. Real brands without a commission are labelled *unofficial spec ad* everywhere.

Gather inspiration by role (face, clothing, atmosphere, framing, motion) and record provenance. Third-party images and clips are inspiration only. They do not go into the generator as identity sources.

## 1. Cast the actor

1. **Face plate.** Text-only, original adult character. Describe facial structure, eyes, brows, nose, lips, skin, hair, distinctive markers, neutral expression. Chest-up, straight-on, eye-level, 50mm feel, uniform 18% grey background, flat directionless light, no grade, no bokeh. Plain top so nothing competes with the face.
2. **Wardrobe.** Attach the approved face plate. Generate full body in the outfit. Check the face for drift.
3. **Three-panel sheet.** Front full body, rear full body, tight face close-up. Same grey, same flat light, aligned head and foot heights. Bind `@face = identity only`, `@outfit = clothing, body, silhouette only; ignore its face`. State the tie-break: face plate wins identity, outfit wins wardrobe.
4. **Gate.** If the sheet's face softens, keep the original face plate as the identity authority and use the sheet only for wardrobe, body and rear view. Note that unseen garment backs are inferred, not observed.

Why grey and flat: the sheet's own lighting otherwise leaks into every scene and the character looks pasted in. Light should come from the location.

## 2. Build the world

1. Generate an **empty** location plate: geometry and landmarks, materials and age, time and weather, motivated practical lights, atmosphere, camera viewpoint and lens. No people or vehicles unless they belong to the place.
2. Review **geography first**. Is it a place a camera could move through?
3. To change mood, attach the approved plate and prompt a refinement that preserves architecture and viewpoint and changes only atmosphere, texture and light. Do not restart from scratch.
4. A real landscape photo is a valid location plate.
5. **Gate.** Archive v01 and the selected v02 side by side.

## 3. Bible

Fill `templates/character-location-bible.md`: invariants (never change), allowed changes (per shot), and the axis or eyeline landmarks that join shots. This is the single source of truth every prompt pulls from.

## 4. Beats and camera

Fill `templates/beat-sheet.md`. Each shot gets one **job** (establish, hero product, physical action, contrast, reveal, payoff, lockup) and one camera move from `references/camera-move-library.md`, written as:

- **Reveals:** what the move shows that a locked frame would not.
- **Starts on:** the first frame.
- **Lands on:** the end frame or edit point.
- **Cut policy:** one continuous take, or one motivated hard cut.

Plan transitions before generating: matched action or shape, shared prop, continuous eyeline, contrast, purposeful hard cut. Rough sketches are enough; the board does not need to be polished.

## 5. First frame

One still per shot, using `templates/per-shot-prompt.md` Part A. Bind references by role (see `reference-roles.md`). Bake movement clues into the still: lean, fabric direction, light streaks, motion blur. A static portrait animates like a static portrait.

Gate: compare against the storyboard frame. If it reads like an ad when the brief says intimate (or the reverse), fix the still, not the motion prompt.

## 6. Motion

One image-to-video test per shot with `templates/per-shot-prompt.md` Part B and `motion-and-cadence.md`. The approved still owns the first frame. Ordinary image references are not guaranteed start or end frames; describe the target end composition in words as well.

Quote the cost, get the go, render one output.

## 7. Review

Score with `review-rubric.md` and run `templates/continuity-checklist.md`. Accepted creative direction is not the same as final delivery: a clip can be accepted for choreography and still carry a cadence defect.

Fix with one targeted change at a time when practical. If a shot drifts, regenerate before adding words. If a combined in-shot transition fails, generate two clips and cut in the edit.

## 8. Archive and teach

Fill one row in `run-log.md` per generation and update `production-state.md`. Store the exact submitted prompt where it can be exported, otherwise label the file `-AUTHORED`. Keep rejected takes as learning evidence, not as templates. Precise brand text, logos, product specs and music go on editable layers in the edit, never as generated video text.
