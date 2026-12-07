# Speaking scenes: voice preflight

Use only when a generated character speaks on camera. Off-camera voice-over is just an editable audio track; do not generate lip-sync video for it.

## Pick the audio method

| Need | Method | Note |
|---|---|---|
| Exact scripted line on camera | **A. Performance anchor:** generate and approve the line in a TTS tool, upload it as an audio reference if the video model supports one | Keeps the take you chose. Does not guarantee timing or lip sync. |
| Same speaker, many new lines | **B. Identity anchor (experimental):** saved voice plus prompted words | Compare against method A before trusting. |
| Real person explaining | Record the real voice | No generative voice needed. |

Only use a voice you have the right to use. Never imitate a real person without consent.

## Eight checks before credits

1. **Audio job chosen** (A, B, or plain VO).
2. **Identity separate from acting.** Reuse the saved voice; give this line a short, human, scene-specific delivery tag. The accepted Oakley take used `[slightly winded, suddenly noticing something, casually curious]`. That tag fitted that scene; it is not a magic setting.
3. **Source files kept.** Dry original, exact duration, and a separate trimmed copy if trailing silence is removed. Never cut audible syllables.
4. **Reference roles written in the job's actual order.** Image = identity and opening; image = end composition; video = motion only; audio = exact line.
5. **Voice placed in the scene.** Close, medium or distant perspective matching the camera; light outdoor ambience; no studio booth sound, no indoor reverb.
6. **Recording timing respected.** "Follow the actual audible word timing and pauses rather than stretching the dialogue." No added pauses.
7. **Full shot physics still written.** The voice block sits inside a complete shot prompt, not instead of it.
8. **One low-cost export reviewed** for words, lip sync, loudness, acoustic distance, body and camera physics, actual duration and cost.

## Voice block (paste inside the shot prompt)

```text
@Audio1 — EXACT APPROVED SPEAKING PERFORMANCE
VOICE IDENTITY: [saved voice name]
EXACT SPOKEN LINE: "[words in the approved file]"
ACTING / MOTIVATION: [what the character notices, feels and does while speaking]
TIMING / LIP-SYNC: Follow the actual audio's word timing, breaths and pauses.
  Do not stretch a [n.nn]-second recording to fill a [n]-second shot.
  Lips, jaw and cheeks follow the audible syllables while the mouth is visible.
  After the line ends, the speaker is silent.
VOICE PERSPECTIVE: Natural [close/medium/distant] outdoor vocal perspective.
  Words stay intelligible over subtle [wind/fabric/terrain] ambience.
  No indoor reverb, no music, no additional voices.
FAIL IF: voice drift, announcer delivery, wrong or extra words, added pauses,
  stretched speech, lips moving without speech, wind masking the line.
```

**Release gate:** if voice identity, motivation, exact line and length, timing rule, lip-sync condition, acoustic placement, reference roles or fail conditions are missing, the prompt is not ready.
