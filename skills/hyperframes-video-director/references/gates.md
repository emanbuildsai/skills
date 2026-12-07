# Gates: the approval contract

Six states, four owner approvals. A gate is passed only by the owner's explicit words about the thing actually shown. Log the words verbatim in `production-record.md`.

```
intake -> brief_approved -> styleframes_approved -> pilot_approved -> preview_approved -> delivered
```

## Gate 0 - Intake

| | |
|---|---|
| Entry | A concrete film was selected or explicitly requested. A saved idea or an inspiration link is not a start signal. |
| Do | Collect inputs (`intake.md`), mark each as verified / proposed / missing, ask only for gaps that change the outcome. |
| Show | A one-screen summary: what you have, what you assume, the 1-2 questions that block the brief. |
| Exit | Enough to write a brief. No approval needed. |

## Gate A - Brief and beats

| | |
|---|---|
| Entry | Intake summary. |
| Do | `creative-brief.md`, `storyboard.md`, draft `frame.md`. Concepts: 1-3 meaningfully different options while exploring, one once chosen. |
| Show | Idea, hook, payoff, beat list with durations, copy, format. Unapproved choices marked as proposed. |
| Ask | "Approve this direction, or which beat changes?" |
| Exit | Owner approves direction. Durations may stay provisional. |

## Gate B - Static styleframes

| | |
|---|---|
| Entry | Approved direction. |
| Do | Real editable HTML/CSS stills: opening, every visually distinct beat, key interaction, end state. Real assets or clearly labelled placeholders. Render to PNG, build a labelled contact sheet (frame ID, time range, beat name). Self-check against `qa-rubric.md` part 1 before showing. |
| Size | Proportional to the job. One still for a title card; a 30-second film with nine beats needs about nine. Never a fixed cap. |
| Show | The contact sheet and the individual stills. Write open questions on the board ("Done beat: OPEN QUESTION"). |
| Ask | "Approve all frames, or which frames change?" |
| Exit | Explicit approval of the set. Record which frame IDs and which open questions were decided. Lock `frame.md`. |
| Not proof | A written storyboard, an AI moodboard, unrendered code, a verbal description. |

## Gate C1 - Motion pilot

| | |
|---|---|
| Entry | Approved stills. |
| Do | Animate in editable source with one seekable timeline. Propose the pilot segment (the most motion-critical 3-5 s), render it, inspect the MP4 as frames (start, every move midpoint, every landing, final hold), fix, re-render. Keep v1 as defect evidence. |
| Show | The pilot MP4, what was wrong in v1 and how it was fixed, what is still untested (often: sound, the rest of the film). |
| Ask | "Approve the pilot as the motion direction?" |
| Exit | Approval of the motion direction. It does not approve unseen scenes. |

## Gate C2 - Full preview

| | |
|---|---|
| Entry | Approved pilot. |
| Do | Extend the approved choreography to every beat. Run the HyperFrames checks, render a full-length review MP4, run a frame-difference scan (frozen or jumped frames), inspect every seam and the end hold. Add sound from a cue sheet (`sound.md`). |
| Show | The full MP4, the defects you found and fixed, measured audio numbers, what is still open. |
| Ask | "Approve this as the finished film, or which sections change?" |
| Loop | Section-level revisions are normal. Each is previewed, approved as a section, then merged into the next full draft. |
| Exit | Approval of the whole film as rendered. |

## Gate D - Delivery

| | |
|---|---|
| Entry | Approved full preview (or an explicit owner override, logged). |
| Do | Delivery-quality render. Verify on the file: codec, resolution, fps, exact frame count, duration, audio stream, loudness, crop, logo at rest vs source file. SHA-256 the exports. Checkpoint the approved source. |
| Show | File path, specs, hash, the open items that still block public use (rights, listening, licences). |
| Exit | `delivered`. Publishing, uploading or deploying needs its own go-ahead. |

## Re-opening a gate

- A change to an approved look re-opens Gate B for the affected frames only.
- A story restructure re-opens Gate A and the storyboard.
- An owner-requested change to an approved section is allowed; log that it alters an approved item.

## Fast mode

A quick job may merge files and shrink the board to one frame. It may not skip the static review unless the owner explicitly changes the policy, and that change is logged.
