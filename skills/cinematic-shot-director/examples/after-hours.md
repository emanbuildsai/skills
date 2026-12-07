# Worked example: After Hours

**Kind of film:** original character scene. A young man, NOA, rides a motorcycle through a humid road tunnel at night, then ends up alone in a bar. Visual language: late-1990s Hong Kong nocturnal arthouse cinema (studied as a film culture, not copied). No brand, no product.

**Project folder:** one local folder for the film (start with `START-HERE.md`). Folder layout `01_CHARACTERS · 02_LOCATIONS · 03_SHOTS · 04_VIDEO · 05_PRESENTATION` is the one recommended in `references/workflow.md`.

## Stage by stage

| Stage | What was done | Files |
|---|---|---|
| Brief | One original adult male, buzz cut, angular face, silver ear piercings, underground streetwear. Musical culture named as character flavour, not likeness. External photos used as inspiration only, never as generation inputs. | `01_CHARACTERS/CHARACTER-BRIEF.md`, `REF-CHAR-*.webp` |
| Cast: face | Text-only casting portrait. 18% grey, flat frontal light, 50mm, black tank top so only the face is established. | `NOA-01-Face-Lock-Prompt-v02.txt` → `NOA-01-Face-Lock-v01.png` |
| Cast: wardrobe | Face plate attached; full body in the outfit. | `NOA-02-Outfit-Prompt-v01.txt` → `NOA-02-Outfit-v01.png` |
| Cast: sheet | Front / rear / face close-up. `@Image1` sole identity authority, `@Image2` wardrobe and body only. Seedream 5.0 Pro, 2K, 16:9, 1 output (settings screenshot kept). | `NOA-03-Character-Sheet-Prompt-v01-TESTED.txt` → `NOA-03-Character-Sheet-v01.png`, `NOA-03-Generation-Record.md` |
| World | Empty curved tunnel: weathered tiles, green-yellow fluorescents, amber maintenance lights, damp asphalt. Then a refinement pass that preserved architecture and changed only haze, halation, grain and diffusion. A diner was built as an alternate. | `02_LOCATIONS/LOCATION-02-Generation-Record.md`, `LOCATION-02-Tunnel-Refinement-Prompt-v02-AUTHORED.txt`, `LOCATION-02-Tunnel-v02.png` |
| Beats + camera | A two-shot board (Shot 01 "The Ride", Shot 02 "The Exit") and a sketch-style acceleration study: Shot 01 Accelerate, 0–5 s (0 s already moving · 2 s decision · 5 s surge, cut on speed); Shot 02 Pull away, 5–10 s (cut to rear · 7 s camera rises · 10 s disappear). | `03_SHOTS/STORYBOARD-01-Tunnel-Ride.png`, `STORYBOARD-02-Acceleration-Study.png` |
| First frame | Four-reference still: `@Image1` face · `@Image2` sheet · `@Image3` tunnel · `@Image4` storyboard crop (framing and mood, not identity). v01 read like a motorcycle ad and was rejected; v02 is intimate (14mm, under the chin, face upper right, jacket filling the foreground, bike barely visible) and was selected. | `SHOT-01-The-Ride-v02-Prompt-AUTHORED.txt`, `SHOT-01-The-Ride-v01.png`, `SHOT-01-The-Ride-v02.png` |
| Motion | v01: fixed mouth and gaze, rejected. v03 (prompt archived as v06): already moving → decision → throttle and lean with wind response → hard cut to low rear three-quarter and pull-away. Owner: "there we go that worked". | `04_VIDEO/SHOT-01-Motion-Review-v01.md`, `SHOT-01-Motion-Prompt-v06-ACCEPTED-CHAT.txt`, `SHOT-01-The-Ride-v03.mp4`, `SHOT-01-Motion-Review-v03.md` |
| Review | 854×480, 24 fps, 121 frames, 5.04 s. Cut at frame 79 (~3.29 s; 3.5 s requested). After the cut, alternate frames are near-duplicates: ~12 distinct images per second. Accepted for choreography, not for delivery. | `SHOT-01-Motion-Review-v03.md`, `SHOT-01-v03-Review-Frames.jpg` |
| Fix drafted | v07 keeps the choreography, swaps "expressive shutter drag" for "continuous photographic motion blur" and adds a cadence lock. Not tested. | `SHOT-01-Motion-Prompt-v07-CADENCE-DRAFT.txt` |
| Teach | A no-slides walkthrough that shows the result first, then cast → world → still → motion, with honest caveats. A compact reusable template and a project-level skill draft. | `05_PRESENTATION/MEETUP-WALKTHROUGH.md`, `REUSABLE-PROMPT-TEMPLATE.md`, `SKILL.md`, `STATUS.md` |

## Later files in the folder (not covered by the project's status notes)

These clips and stills sit in the folder but are not described in `STATUS.md` or `START-HERE.md`. Treat their model, prompt and approval status as unknown.

- `04_VIDEO/SHOT 02 — THE RUSH.mp4` and `04_VIDEO/hf_20261126_004701_...mp4`: rear tracking through the tunnel, then the exit onto a night overpass.
- `03_SHOTS/SHOT-02-Rear-Pursuit-v01.png`: tunnel mouth and city overpass still.
- `02_LOCATIONS/LOCATION-04-Aftermath-Bar-v01.png`, `03_SHOTS/SHOT-03-The-Aftermath-v01.png`, `03_SHOTS/hf_20261126_130243_...mp4`: a bar under red lanterns; NOA alone with a drink and a phone.
- `03_SHOTS/SHOT-04-The-Interruption-v02.png`, `SHOT-04-The-Interruption-v01.mp4`: NOA at a table in profile; a hand enters frame.

The same character holds across tunnel, overpass and bar in these files, which is the point of the face-plate-first method. It has not been scored.

## Lessons carried into the skill

- Face plate stays the identity authority even after the sheet exists (sheet face came out softer).
- Refine a location's atmosphere on top of the approved plate instead of starting over.
- A composition reference must be told to ignore its face.
- Motion needs an intention, not only an appearance.
- One motivated hard cut can carry a payoff; measure where it actually lands.
- "Accepted" has two levels: creative direction and delivery.

## Unverified

The video model and settings for the motion tests, and the exact text submitted in each tool, were not captured. Prompts are labelled `-AUTHORED` or `-ACCEPTED-CHAT` for that reason. The walkthrough references `LOCATION-02-Tunnel-v01.png`, which is not in the local folder (a cloud copy is recorded in the generation record).

## Studied, not ours

Mood, composition and motion references in `03_SHOTS/REF-*` and `02_LOCATIONS/REF-MOOD-*` are third-party inspiration kept privately for analysis. The character-sheet and location-first methods were sharpened by studying other creators' published approaches. None of their images or prompts are used as this project's assets.
