# Revision protocol

Revisions are where films drift. This protocol keeps approved work safe while one thing changes.

## The revision command

Write every revision request (to yourself or to a delegated agent) in four parts:

- **LOCK** - approved material: wording, shot order, working transitions, brand cues, approved sections by name and version.
- **CHANGE** - a short numbered list of differences, each with an exact scene or time range and a visible success criterion.
- **DO NOT** - known failure modes: style drift, restyling unrelated scenes, desync, cropped captions, unlicensed likenesses.
- **CHECK** - every frame region and audio section that could have been affected. Ask for the render, not a description.

## Experiment in a copy

1. Checkpoint the current source (`_checkpoints/<source>_<label>/`) before any change.
2. Build the experiment in a separate copy of the source. The approved baseline is never edited.
3. Render a short section preview (with a frame strip), not the whole film.
4. If approved: the experiment copy becomes the current source, and the next full draft is rendered from it. If rejected: delete the copy; the baseline stands.

## Version discipline

- Never overwrite a render. Increment: `draft-v1 ... draft-v14`, `pilot_v1`, `pilot_v2`.
- Keep rejected versions as evidence of what was tried.
- Say exactly what an approval covers: "approves the opening only", "approves the carousel only; the montage, copy and sound remain open".
- When the owner gives an ambiguous instruction, write down your interpretation as an assumption to confirm, build it, and ask.
- When a requested change alters something already approved, say so in the log.

## Consolidated notes

Ask for notes in one batch per review. Fix only the failing beats. Re-check the whole film after the fix, because a timing change ripples into everything after it.

## Delegating a build

Hand another agent a concise executable task, not a giant prompt: the approved files and frame IDs, the source path, the pilot segment, required outputs, LOCK / CHANGE / DO NOT / CHECK, and the stop gate. Template: `templates/build-handoff.md`.
