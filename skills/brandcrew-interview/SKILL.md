---
name: brandcrew-interview
description: >
  Interviews the owner of a BrandCrew install, inside a BrandCrew clone, to configure the agent
  team: voice, niche, audience, content boundaries and a library of their real stories,
  frameworks and opinions. Writes config/voice.md, config/niche.md, config/audience.md,
  rules/content-boundaries.md and ip_library rows, always after showing the owner the change.
  Use when someone says "set up BrandCrew", "interview me", "configure this for my niche",
  or "this doesn't sound like me".
  Not for writing posts, scoring drafts or running the weekly pipeline.
allowed-tools: Read, Write, Edit, Bash
---

# BrandCrew interview

Turn a person into configuration. Every agent in the crew reads these files before it works, so
the interview is the single biggest lever on output quality. Generic config gives generic posts.

## Before you start

1. Check that the current project is a BrandCrew clone: `config/voice.md`, `config/niche.md`,
   `config/audience.md` and `rules/content-boundaries.md` exist. If they do not, stop. Say in one
   line that this skill only runs inside a BrandCrew clone
   (github.com/emanbuildsai/brandcrew), and write nothing.
2. Read `templates/interview-state.json`. If a state file exists at
   `config/.interview-state.json`, resume from it. Otherwise copy the template there.
3. Read the current `config/voice.md`, `config/niche.md`, `config/audience.md` and
   `rules/content-boundaries.md`. Note which still hold the shipped SaaS example.
4. Ask which mode the owner wants:
   - **Full**: all six blocks. First setup.
   - **Voice only**: blocks 1 and 6. "It doesn't sound like me."
   - **Refresh**: one named block. Triggered by the owner, for example when
     drafts drift from their voice. (An automatic voice-refresh signal from the Marketing
     Director is a proposed BrandCrew addition, not built yet: `references/improvement-loop.md`.)

## Rules

- One question at a time. Wait for the answer.
- Questions come from `references/question-bank.md`, in block order. Skip a question when an
  earlier answer already filled its target.
- Apply the follow-up triggers in the question bank: abstract answer, missing number, borrowed
  phrase, contradiction, or a story worth keeping.
- Keep the owner's words. Store the exact phrase they used next to each field in the state file.
- Never invent a story, number or opinion to fill a gap. Leave the field open and say so.
- Update the state file after every answer: block, question id, answer, fields filled, open gaps.

## The six blocks

| # | Block | Writes to |
|---|---|---|
| 1 | Voice: how you talk | `config/voice.md` |
| 2 | Expertise: what you know that others don't | `config/niche.md` (Who You Are, Your Niche) |
| 3 | Topics and keywords | `config/niche.md` (Core Topics, Acceptance Categories, Keyword List) |
| 4 | Audience | `config/audience.md` |
| 5 | Boundaries | `rules/content-boundaries.md` |
| 6 | Stories and opinions | `ip_library` rows, plus Stories / Opinionated sections of `voice.md` |

Field-by-field mapping: `references/config-map.md`.

## Gates

1. **Read-back gate.** At the end of each block, play back what you heard in five lines or fewer.
   The owner corrects or confirms. Nothing is written before confirmation.
2. **Diff gate.** Before writing a file, show the sections that change, old and new. Keep every
   heading exactly as the repo has it; agents read sections by name.
3. **Calibration gate** (voice blocks only). Write two short sample posts from the new
   `voice.md` on topics from block 3. Ask: "Would your colleagues believe you wrote this?"
   Turn every "no" into a concrete edit to `voice.md`, then ask again. Stop after two rounds and
   log what is still off.
4. **Database gate.** Show the `ip_library` rows before inserting. Insert with the credentials in
   `.env` (Supabase REST: `POST $SUPABASE_URL/rest/v1/ip_library` with the secret key as
   `apikey` and bearer token); never print them. If the database is not set up yet, leave the rows in
   `config/ip-library-seed.jsonl` and say so.

## Finish

- Append one entry per changed file to `docs/direction-log.md` (template in
  `templates/direction-log.md`), with source `interview`.
- Mark the state file `complete` and list open gaps.
- Tell the owner what changed, what is still open, and the next step: run the part-time research
  team if `config/niche.md` changed (see `references/setup.md`).

## Limits

It does not write posts, score drafts, change agent SKILL.md files, touch `.env`, or post anywhere.
