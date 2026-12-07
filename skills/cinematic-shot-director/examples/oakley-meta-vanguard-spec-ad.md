# Worked example: Oakley Meta Vanguard — unofficial spec ad

**Status label (use everywhere):** an unofficial, self-initiated spec ad. Not commissioned, endorsed or reviewed by Oakley or Meta. The owner describes the ad itself as a work in progress.

**Kind of film:** character-led product spec ad. One explorer, one pair of red-lens sport glasses, a cold alpine tundra world.

## What exists

| Piece | What it is | Where (owner's archive) |
|---|---|---|
| Lo-fi storyboard V2.2 | 25 frames over 3 sheets, 50 s, 16:9. Each frame has an ID (S = story, B = b-roll, T = terrain graphic), timing, job label (STILL, PAN, LIFT, HOLD, VOICE, PRODUCT, MATCH, TRACK, SCALE, PAYOFF...) and audio note. Footer: "approved still plates, sketched for review, no video/audio generated". | `Oakley Meta/Approved/Oakley-V2.2-LoFi-Storyboard-Complete.png` |
| B-roll editorial map | How b-roll frames join the story frames | `Oakley Meta/Oakley-V2_1-Broll-Editorial-Map.png` |
| Approved stills | Higgsfield still plates, v1 and v2 rounds | `Oakley Meta/Approved/v1/`, `Approved/v2/` |
| Approved clips | Higgsfield and Seedance 2.5 clips | `Oakley Meta/Approved/Video/v1/`, `Video/v2/` |
| Voice takes | Explorer (male) and assistant (female) lines | `Oakley Meta/Approved/Audio/` |
| 26.4 s cut, 12 shots | POV lift → activation → explorer reveal → terrain graphic → mirror lake → uphill scramble → overcast ridge → storm ridge → tiny figure in snow → senses heighten → floating glasses → wildflower rest | `Oakley.mp4` in the showcase project folder (shot list in `CanvasRenderer/assets/timeline.json`) |
| Flicker frames | Colour-treatment edits of exact frames (high-key, X-ray, chrome negative, xerox, teal glow, heat map, pixel sort) swapped in for 2–3 frames on the beat | stills in `CanvasRenderer/assets/Flicker-f*.png` |
| 3-split showcase | 9:16: the cut with flicker frames on top, a rendered pan across the production canvas in the middle, a prompt panel and the director at the desk below. Music only. | `EMAN-0011-OAKLEY-3-SPLIT-CANVAS-FINAL-4K-14LUFS.mp4` and `-INSTAGRAM-TIKTOK-14LUFS.mp4` in the same folder |

## How the method shows up

1. **Storyboard first, every frame given a job.** The V2.2 sheets decide shot purpose, camera behaviour label and sound before generation. The camera move is chosen on paper.
2. **One identity, one product, one world.** The explorer (face, red mirrored glasses, dark navy technical jacket, olive backpack) and the tundra are reused across every shot.
3. **Matched framing across shots.** B04A/B/C keep the runner at the same screen position while the weather changes (overcast → storm → daylight). Camera move 8 in the library.
4. **Edits, not transformations, for stylised frames.** Flicker frames were made by prompting GPT Image 2.6 to edit the exact frame and change only the colour treatment. A "transform into" prompt with another model redrew a different man and was rejected. First-round frames that changed face, glasses or pose were rejected.

## The speaking shot (Scene 02, mountain question)

The one generated dialogue shot. Used as the reference case in `references/speaking-scenes.md`.

- **Camera decision:** motivated handheld follow-pan. Reveals the peak he asks about. Starts close beside and slightly behind him, face visible. Lands on his dark-sleeved pointing arm in the lower-right foreground against the distant peak, face out of frame.
- **References (Seedance 2.5, ElevenLabs References mode):** `@Image1` candid opening still = identity, glasses, wardrobe, opening camera axis. `@Image2` end still = destination composition, arm anatomy, fingertip-to-peak alignment. `@Video1` a 7.3 s movement reference = gesture choreography and handheld pan only, no actor, mask, wardrobe or location. `@Audio1` an approved TTS line = exact words and delivery.
- **Line:** "Oh, hey Meta, how far is that peak?" with the delivery tag `[slightly winded, suddenly noticing something, casually curious]`; about 2.85 s after trimming silence. The assistant's reply stays a voice-over in post.
- **Timed action:** 0.0–0.3 s opening · 0.3–3.0 s spoken question · 3.0–4.1 s shoulder → elbow → wrist → finger · 4.1–6.2 s camera follows the gesture · 6.2–7.0 s settle on the arm and peak.
- **Result:** 5.056 s, 1280×720, 24 fps, owner-accepted ("that worked"). 7 s were requested; do not trust prompt duration. Phoneme-level lip sync was not separately measured.
- **What failed first:** a static prompt that over-weighted frontal identity made a staged portrait; an over-literal rear camera hid the lips; the first end-frame prompt forbade the arm and produced an empty landscape.
- **Prompt status:** chat-authored. The text submitted in the tool was not exported.

Full prompt (source repo): `content/docs/video-playbooks/prompts/oakley-scene02-pointing-accepted-chat-prompt-2026-11-19.md`. Pilot notes: `content/docs/audio/oakley-seedance25-pointing-voice-pilot-2026-11-19.md`.

## Not finished

- The 50 s storyboard is not fully produced. The 26.4 s cut is the working edit used for the showcase.
- The planned S04 pull-back clip is not verified as made.
- The original opening still for Scene 02 is not separately archived.
- Credits per shot were not captured.

## Studied, not ours

The method was sharpened by studying another creator's published Oakley × Meta prompt guide (reference sheets, tagged reference roles, first-frame / timed-action / locks grammar). That creator's shots, prompts and look are theirs and are not part of this example. The 3-split layout and the flicker-frame idea came from two other creators' reels, studied as references.
