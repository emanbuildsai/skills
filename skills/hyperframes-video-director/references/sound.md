# Sound

Sound enters at Gate C2, after the picture is approved. Build it from a cue sheet, place it against the rendered picture, and measure it. An agent cannot hear; it can only measure. Say so.

## Order of work

1. **Render the silent master first.** Sound is placed against measured events in the real MP4, not against planned times.
2. **Write a cue sheet:** cue, picture cause, planned time, built event time, sound, gain. Re-measure event times on the silent master.
3. **Place each cue so its peak lands about one frame after the picture event.** Measure each file's peak offset; compensate for slow onsets (tonal files can take 0.1-0.4 s to bloom).
4. **Keep sound as editable layers** in the composition (one `<audio>` element per cue, or one mixed track). Keep the build script that generates or mixes them.
5. **Export versions that share one picture:** silent, SFX, SFX + music. Verify the picture is identical across them.
6. **Measure:** integrated LUFS, true peak, clipping, loudness range, onset sync per cue, energy under 120 Hz, music bed level vs SFX.
7. **Report "measured, not listened to"** until the owner has listened.

## Rules learned on real films

- Variety beats repetition. One sound used everywhere (a pop on every landing) reads as cheap; owners have rejected it.
- Avoid hissy recorded typing; use discrete ticks with digital silence between them.
- A heavy bass impact on a domestic action felt wrong; a two-stage mechanical latch fit better.
- Ratchet ticks on a counting number sell the value change.
- Short sounds repeated per object with varied pitch and level (a panel pass per card) beat one long sound.
- A low hum under everything gets tiring. Cut it where the picture is already busy.
- Owner music sits as its own layer at a conservative level (one film used 8 % linear, about -22 dB vs source) with short fades, aligned so downbeats land on cuts.

## Loudness targets

Pick by destination and record it. Web and social uploads usually sit around -14 to -16 LUFS integrated; a review mix can be quieter. If raising the master, use a limiter and re-check the balance of the loudest moment.

## Rights

Record the source and licence of every sound: bundled renderer library (with its credits file), synthesized by a script in the project, owner-generated with a third-party tool (confirm the plan allows commercial use), or owner-supplied music (rights status). Anything unconfirmed blocks public use, not internal review.
