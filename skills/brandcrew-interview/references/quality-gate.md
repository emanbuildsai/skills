# Quality gate

Every draft is scored before a human sees it. Source: `agents/quality/`,
`agents/quality/references/scoring-rubric.md`, `rules/quality-standards.md`,
`rules/content-boundaries.md`.

## Rubric: five dimensions, 0-10 each, 35/50 to pass

| Dimension | Question | 10 | 4-6 | 0 |
|---|---|---|---|---|
| Voice match | Practitioner or AI? | Unmistakably someone who did the work | Could be anyone in the field | AI-obvious |
| Genuine usefulness | Would the audience act on it? | Reader thinks of something to apply now | Interesting, no takeaway | Pure positioning |
| Specificity | Real numbers, tools, scenarios? | Insider-only detail | Mostly general | Abstractions only |
| Hook quality | Stops the scroll at line 1? | Forces a stop | Fine, forgettable | Active deterrent |
| No slop markers | Free of banned phrases? | Zero | Soft padding | Several hard bans |

Rules: one-line justification per score. Check banned phrases line by line. 34 is a fail; never
round up. When in doubt, fail.

## Boundary check: separate, and it overrides the score

Fail regardless of score if the post targets or blames a job role, exposes an employer, or would
make someone in a named role feel attacked. Rewrite to blame the process, not the person.

## Outcomes

- **Pass:** status `passed`, post plus the five scores to Telegram, bot state set to
  `AWAITING_DRAFT_APPROVAL`.
- **Fail, retry under 2:** specific feedback into `edit_notes`, retry count up, back to the writer.
- **Fail, second retry:** status `failed`, escalated to the owner with the issues listed. The owner
  can still approve.

Feedback format: dimension, exact problem, what to fix; then "Keep" and "Fix" lines; then
"Retry N of 2". Not "improve the hook" but "the hook opens with 'I', which is banned; lead with
the tension".

## Hard-ban list (shipped)

"In today's fast-paced world", "It's no secret that", game-changer, leverage (verb), synergy,
unlock, dive deep / dive into, at the end of the day, move the needle, low-hanging fruit, think
outside the box, best practices without specifics, robust, seamless, empower, transformative, "In
conclusion", opening with "I", closing with "What do you think?". Owners extend it through the
interview (block 1) with their agreement.

## Calibration check (proposed, not in BrandCrew yet)

Run after any change to `config/voice.md` or the rubric, and whenever the Director flags drift:

1. Take the last 5 approved posts and 5 failed drafts.
2. Re-score them blind with the current rubric.
3. Any approved post scoring under 35, or any failed draft scoring 35 or more, is a
   disagreement. Read each one and decide: is the rubric wrong, or was the earlier call wrong?
4. Record the decision in `docs/direction-log.md` with source `calibration`.

The gate is only useful if its scores agree with the owner's own approvals. This check measures
that agreement instead of assuming it.
