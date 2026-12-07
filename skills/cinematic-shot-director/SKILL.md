---
name: cinematic-shot-director
description: Directs multi-shot cinematic AI video made with image-to-video tools (Higgsfield, Seedream, Seedance or similar) like a film crew: locked character and location plates, a camera move chosen before each prompt, one approved shot at a time. Use when the same character and place must hold across shots, when planning a spec ad or short scene beat by beat, when writing a per-shot image or motion prompt, or when reviewing a generated shot for identity drift, a wrong camera path, stutter or a lost end frame. Not for a single throwaway text-to-video idea, motion graphics or UI animation, or editing real filmed footage.
---

# Cinematic Shot Director

Separate **who**, **where**, **how it is framed** and **how it moves**. Lock each one as an approved asset, then prompt only what changes. Approve every stage before spending on the next.

## Before you start

Read `templates/production-state.md` (or the project's copy) to see which stage the project is at, and resume there. The user runs generations in their own image or video tool; this skill needs no API keys. Quote the cost and get a go before any paid run.

## Rules

1. **One stage at a time, with a human gate.** Never generate motion from an unapproved still, or a still from an unapproved character or location.
2. **Decide the camera move before the prompt.** Every shot names what the move reveals, where it starts and where it lands. The prompt describes a decision already made.
3. **Every reference gets one job.** Write `@tag = what it supplies / what to ignore`, in the tool's actual upload order. If two references conflict, say which one wins.
4. **Plates are neutral; light comes from the location.** Character plates on flat 18% grey with even light. The scene's light comes from the location plate.
5. **Fit one readable action arc into the runtime.** Already moving → decision → action plus response → payoff. Timecodes are guidance, not keyframes.
6. **Review the real file, not the prompt.** Check identity, path, physics, end frame and frame cadence at normal speed. A good still does not promise good motion.
7. **Log everything, keep every version.** Model, settings, reference order, prompt, output metadata, cost if known, verdict and reason. Rejected takes stay as evidence.
8. **Never claim more than the evidence.** Chat-authored prompts are labelled as such until the submitted job text is exported. Unofficial spec ads are labelled unofficial.
9. **No paid generation without the owner's go.** Quote the cost first and start with one low-cost test shot.

## Workflow

| Stage | Output | Gate | Detail |
|---|---|---|---|
| 0. Brief | `creative-brief.md` filled | Owner approves concept, shot count, runtime, aspect | [templates/creative-brief.md](templates/creative-brief.md) |
| 1. Cast | Face plate → wardrobe → 3-panel sheet | Identity approved | [references/workflow.md](references/workflow.md#1-cast-the-actor) |
| 2. World | Empty location plate, then atmosphere refinement | Geography approved | [references/workflow.md](references/workflow.md#2-build-the-world) |
| 3. Bible | Character and location bible filled | Locks agreed | [templates/character-location-bible.md](templates/character-location-bible.md) |
| 4. Beats + camera | Beat sheet with one camera move per shot | Shot list approved | [templates/beat-sheet.md](templates/beat-sheet.md), [references/camera-move-library.md](references/camera-move-library.md) |
| 5. First frame | One still per shot from bound references | Still approved | [templates/per-shot-prompt.md](templates/per-shot-prompt.md) Part A |
| 6. Motion | One image-to-video test per shot | Choreography accepted | [templates/per-shot-prompt.md](templates/per-shot-prompt.md) Part B, [references/motion-and-cadence.md](references/motion-and-cadence.md) |
| 7. Review | Scored rubric + continuity check | Pass, or one targeted fix | [references/review-rubric.md](references/review-rubric.md), [templates/continuity-checklist.md](templates/continuity-checklist.md) |
| 8. Archive | Run log + production state updated | Nothing unlogged | [templates/run-log.md](templates/run-log.md), [templates/production-state.md](templates/production-state.md) |

Speaking characters: run [references/speaking-scenes.md](references/speaking-scenes.md) before any paid talking shot.

## What to load

Load only what the current stage needs. Read [references/reference-roles.md](references/reference-roles.md) before any job with uploads. Read an example only when a worked case helps:

- [examples/oakley-meta-vanguard-spec-ad.md](examples/oakley-meta-vanguard-spec-ad.md): product-led unofficial spec ad, alpine explorer, flicker frames, one speaking shot.
- [examples/after-hours.md](examples/after-hours.md): original character film, face-to-sheet casting, tunnel plate, motorcycle shot with a motivated hard cut.

## Output for each shot

When asked for a prompt, return: the shot's camera decision (reveal / start / land), the reference role table, the prompt, the recommended settings, the three most likely failures to check, and the log line to fill after the run.

## Limits

It does not run paid generations on its own, guarantee identity or frame-exact endpoints (no model does), or present a spec ad for a real brand as commissioned. Unofficial spec ads are always labelled unofficial.
