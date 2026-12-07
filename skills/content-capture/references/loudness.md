# QA: measure loudness on every final

**Rule: measure every final export before posting. Do not trust how it sounded in the editor.**

## Why

An editor's level meter shows **peaks**, not loudness. A project that sounds loud while editing can
export far below what platforms play back at. On the channel this skill was built for, finals that
were never measured came out at -32 LUFS and -24.3 LUFS, and one that sounded loud in After Effects
exported at -18.1 LUFS. Platforms aim for about -14 LUFS, so those videos played quietly next to
everything around them.

## Measure

Integrated loudness of the whole soundtrack of the final file, with ffmpeg's EBU R128 filter:

```text
ffmpeg -hide_banner -nostats -i final.mp4 -af ebur128 -f null - 2>&1 | grep -A4 "Summary"
```

Read `I:` (integrated loudness, LUFS) and `LRA` from the summary.

## Target

- Short-form social: **-14 LUFS** integrated.
- If the final is off target, make a normalised copy and leave the picture untouched, for example
  with ffmpeg `loudnorm` (two-pass) and `-c:v copy`. Measure the copy again: the channel's -18.1 LUFS
  finals were corrected this way and measured -14.0.
- In After Effects or Media Encoder, Loudness Normalization at -14 LUFS can be switched on at export;
  still measure the file.

## Fix it earlier when you can

- At recording: microphone on the chest rather than far from the mouth, low cut on, light noise
  cancelling, a 32-bit float backup if the recorder has one.
- In post: speech enhancement at a moderate strength, then loudness to -14 LUFS.
- A noise remover removes noise; it does not fix a room that sounds wrong.

## Record it

Write the measured value on the content card's packaging checklist (and in your release tracker, if you keep one).
A final that was not measured is not finished.
