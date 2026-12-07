# Interview walkthrough (illustrative)

**Illustrative only.** A made-up owner built on the B2B SaaS example the repo ships with. It shows
the follow-up triggers, the gates and the files written. It is not a record of a real run.

---

## Block 1, voice

> **Q (V2).** How would a colleague describe the way you talk in a meeting?
> **A.** Direct. I try to be helpful and add value.

*Trigger: borrowed phrase ("add value").*

> **Q.** How would you say "add value" to a colleague over coffee?
> **A.** I'd just tell them the number that changed and what we did about it.

State file: `owner_phrases: ["tell them the number that changed and what we did about it"]`,
`never_use_words: ["add value"]`, fills `voice.md#Tone`, `voice.md#Point of View`.

> **Q (V9).** When you disagree with the consensus, how do you say it?
> **A.** I say most teams over-invest in acquisition and starve activation. Then I show our cohort chart.

*Trigger: story spotted.* Queued for block 6 as an `opinion` row.

### Read-back gate

> Here's what I heard. Tone: direct, numbers first, no motivational language. Perspective:
> operator who ran the experiment. Point of view: activation over acquisition. Never use: "add
> value", "game-changer". Signature: "tell them the number that changed and what we did about it". Right?
> **A.** Yes, but I do use "game-changer" ironically sometimes.

Corrected before writing: "game-changer" moves from never-use to a note under Your Humor Style.

### Diff gate (excerpt)

```diff
 ## Tone
-- Direct and practical
-- Conversational but substantive
+- Direct: leads with the number that changed
+- Plain: says it the way they would over coffee
+- Dry: irony allowed, never hype
```

### Calibration gate

Two sample posts written from the new `voice.md`. Owner: "The second one opens with a question. I
never do that." Edit: add "Never opens with a question" to Sentence Structure. Round two
accepted. `calibration_rounds: 2`.

## Block 6, stories

Row staged in `config/ip-library-seed.jsonl` and shown before insert:

```json
{"category": "opinion",
 "title": "Activation before acquisition",
 "content": "Most teams over-invest in acquisition and starve activation. I show the cohort chart before I argue.",
 "tags": ["activation", "onboarding", "product-led growth", "retention"]}
```

Tags match `config/niche.md` Core Topics, so the Strategist and Writer find it by overlap.

## Finish

Direction log entries appended for `config/voice.md`, `config/niche.md`, `config/audience.md`,
with source `interview`. Open gaps: "What They Want to Believe Is Possible" (owner unsure). Next
step offered: run the part-time research team, because `config/niche.md` changed.
