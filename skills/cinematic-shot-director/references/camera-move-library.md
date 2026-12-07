# Camera-move library

Pick the move before writing the prompt. Each move is a decision about **what it reveals**, **where it starts** and **where it lands**. One primary move per shot. If you need two, you probably need two shots.

**Evidence column:** `Proven` = used in an accepted generated shot in the worked examples. `Storyboarded` = planned in a worked example's storyboard but not confirmed as generated. `Vocabulary` = standard film grammar added to complete the library, not yet tested in this system.

## How to write any move into a prompt

```text
CAMERA & OPTICS: [rig and position] + [lens intention] + [one path] + [speed and easing]
                 + [how it ends: hold, settle, or edit point]
BANS: [the moves the model likes to add that this shot must not have]
```

Default bans for physically grounded shots: no drone movement, no teleporting, no digital zoom, no artificial push-in, no orbit, no unplanned cuts, no slow virtual drift, no final freeze. Remove only the ban the shot actually needs.

## Moves

### 1. Motivated handheld follow-pan
- **Reveals:** what the subject is looking at or pointing to.
- **Starts:** close beside and slightly behind the subject, eye level, 28–35mm feel, face visible.
- **Lands:** the subject's foreground arm or shoulder against the target; face now out of frame.
- **Prompt clause:** "A real handheld operator stays in place and turns the camera to follow his pointing gesture, with slight acceleration, deceleration and small physical corrections. Settle with a tiny handheld correction and hold."
- **Watch for:** the arm vanishing at the end, the camera flying forward, the mountain jumping.
- **Evidence:** Proven. Oakley Scene 02 pointing shot.

### 2. Vehicle-mounted close tracking
- **Reveals:** speed and the rider's inner state at the same time.
- **Starts:** ultra-wide, low, very close to the subject's upper body, moving with the vehicle, subject already in motion.
- **Lands:** a change in the subject (decision, lean, surge) or a motivated cut.
- **Prompt clause:** "Intimate low-angle ultra-wide close-up from a camera tracking immediately alongside the motorcycle. Lights streak past. Organic engine vibration and slight camera instability. The camera momentarily lags as the bike surges."
- **Watch for:** a static face over moving background, fabric that does not react, arbitrary road bumps.
- **Evidence:** Proven. After Hours Shot 01, front section.

### 3. Low rear three-quarter chase
- **Reveals:** the payoff of acceleration: distance opening up.
- **Starts:** low behind and to one side, matched speed, tail light and wet road in frame.
- **Lands:** subject pulling away toward a vanishing point.
- **Prompt clause:** "Low rear three-quarter tracking view, already carrying the increased speed. Red tail light reflects across damp asphalt. The rider pulls away toward the hazy curve."
- **Watch for:** frame doubling after a cut (see cadence lock), the vehicle changing design.
- **Evidence:** Proven as the second angle of After Hours Shot 01 (choreography accepted, cadence defect). A separate rear clip exists in the After Hours folder.

### 4. First-person lift (POV)
- **Reveals:** the product entering the character's view.
- **Starts:** hands holding the product in front of the landscape.
- **Lands:** product raised to the eyes, world seen through it.
- **Evidence:** Storyboarded and present in the Oakley cut (S03 POV lift).

### 5. Locked hero hold
- **Reveals:** identity and product together, nothing else competing.
- **Starts and lands:** the same centred frame; only performance and environment move (wind, breath, a smile).
- **Use when:** the shot's job is recognition. Stillness is part of choreography.
- **Evidence:** Storyboarded and present in the Oakley cut (S04 glasses on / explorer reveal).

### 6. Pull-back reveal
- **Reveals:** context: the product is on a person, the person is in a vast place.
- **Starts:** tight on a detail.
- **Lands:** wider frame with the full subject.
- **Watch for:** the background re-generating as the frame widens.
- **Evidence:** Planned for Oakley S04 ("animate from the S04 still"); not verified as made.

### 7. Product suspension / time-freeze
- **Reveals:** the product as an object, debris or particles hanging around it.
- **Starts:** product in the air with fractured stone in depth.
- **Lands:** a slow drift or hold; the product's geometry must not change.
- **Evidence:** Present in the Oakley cut (B09 floating glasses).

### 8. Side-on silhouette track and matched sequence
- **Reveals:** effort and scale; with matched framing across shots, weather or time changing around a fixed figure.
- **Starts and lands:** runner profile fixed in the same screen position across two or three shots.
- **Use when:** you want a match cut where only the world changes (overcast → storm → daylight).
- **Evidence:** Storyboarded (B04A/B/C) and present in the Oakley cut (overcast and storm ridges).

### 9. Extreme scale wide
- **Reveals:** how small the person is.
- **Starts and lands:** tiny figure in a vast landscape, near-static camera.
- **Evidence:** Present in the Oakley cut (S11 tiny figure in snow, B07 mirror lake).

### 10. Push-in (dolly in)
- **Reveals:** a thought or decision; isolates a detail.
- **Prompt clause:** "Slow physical dolly forward on a fixed line; parallax in the foreground."
- **Watch for:** models faking it with a digital zoom (no parallax). Ban "digital zoom" explicitly.
- **Evidence:** Vocabulary.

### 11. Lateral truck with foreground occlusion
- **Reveals:** depth and a voyeur's view; foreground posts or figures slide past.
- **Prompt clause:** "Camera trucks sideways; dark foreground elements pass close to the lens with strong parallax."
- **Evidence:** Vocabulary, studied from a third-party motion reference in the After Hours reference folder (principle only).

### 12. Over-the-shoulder to reverse
- **Reveals:** the other side of a look; joins two characters or a character and a place.
- **Watch for:** generated reverse angles changing doors, windows and props. Inspect any reverse plate before animating.
- **Evidence:** Vocabulary.

### 13. Motivated hard cut inside one generation
- **Reveals:** a payoff that needs a new viewpoint.
- **Use when:** one angle cannot show both the cause and the result.
- **Prompt clause:** "One deliberate hard cut at [t]s. The second angle carries the same speed and momentum."
- **Watch for:** the cut landing early (After Hours: requested 3.5 s, landed about 3.29 s) and cadence dropping after the cut.
- **Evidence:** Proven in After Hours Shot 01.

### 14. Overhead / top-down
- **Reveals:** layout, a map, a table of objects.
- **Evidence:** Vocabulary (also a shot family in studied third-party material).

### 15. Orbit
- **Reveals:** an object or hero from all sides.
- **Watch for:** identity and product geometry breaking on the far side. Often banned in grounded shots.
- **Evidence:** Vocabulary.

## Choosing quickly

| The shot's job | First choice | Second choice |
|---|---|---|
| Show what the character notices | 1. Follow-pan | 10. Push-in |
| Speed and emotion together | 2. Vehicle tracking | 3. Rear chase |
| Product enters the story | 4. POV lift | 7. Suspension |
| Recognition of face + product | 5. Locked hold | 6. Pull-back |
| Scale and loneliness | 9. Extreme wide | 8. Silhouette track |
| Payoff needs a new angle | 13. Motivated cut | two separate clips cut in the edit |
