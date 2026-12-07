# Config map: where answers go

Agents read these files by section heading. Keep every heading exactly as written below. Replace
the content under a heading; never rename, merge or reorder headings. Remove the "This file is
ready to go" banner and the "How to Personalize" footer only once every section is the owner's.

## `config/voice.md`  (read by Writer, Editor, Repurposer)

| Heading | Filled by | Format |
|---|---|---|
| Tone | V2 | 3 bullets, adjectives plus one qualifier each |
| Perspective | V3, E1 | 2 sentences |
| Vocabulary | V1, V4 | bullets; real terms they use |
| Sentence Structure | V1, V6 | 2-3 lines, include one sentence in their own words |
| Point of View | V9, E3 | 2 sentences |
| What You Are NOT | V5, V10 | bullets; borrowed phrases caught by follow-ups go here too |
| Signature Phrases | V7 | quoted phrases, exactly as said |
| Topics You're Opinionated About | S4, E3 | one line per opinion |
| Stories You Return To | S7 | one line per story, matching an `ip_library` title |
| Your Humor Style | V8 | one line |
| What Annoys You in Your Industry | V5, A6 | bullets |
| Flag for Human Review | keep as shipped | |

Never-use words also go to `rules/quality-standards.md` under Hard Ban only if the owner agrees;
that file is shared by Writer and Editor.

## `config/niche.md`  (read by every agent)

| Heading | Filled by |
|---|---|
| Who You Are (Years of experience, Industry background, Role / expertise, Currently working on, Learning / exploring) | E1-E5 |
| Your Niche | E6, E3 |
| Your Target Audience | A1 (short list; detail lives in audience.md) |
| Core Topics (Research Agent uses these) | T1; 8-10 items |
| Topic Acceptance Categories (Research Agent filter) | T2; 4-6 numbered categories, each "what counts" plus "not this" |
| Content Goals | T4, T5 |
| Keyword List (for Research Agent searches) | T3; comma-separated, specific phrases, at least 8 |

Delete the "Other Example Niches" section once filled.

## `config/audience.md`  (read by Strategist, Writer)

Headings: Primary Audience (A1), Secondary Audience (A2), What They Struggle With (A3), What They
Want to Believe Is Possible (A4), What Content They Engage With (A5), What Content They Scroll Past
(A6), Where They Hang Out Online (A7).

## `rules/content-boundaries.md`  (read by Strategist, Writer, Editor, Designer)

Keep every shipped rule. Add under the existing headings:
- Employer Protection: B1 specifics, without naming anyone the owner wants kept private. Write the
  rule ("never reference the owner's current employer's tools or results"), not the name.
- Never Target Specific Roles or People: B3 specifics.
- The Test: B4 wording if it is sharper than the shipped one.
- Add `## Off-Limits Topics` for B2.

## `ip_library` rows  (queried by Strategist, max 5; Writer, max 3; by tag overlap)

```json
{"category": "case_study|framework|opinion|vocabulary|problem_solved",
 "title": "short, specific",
 "content": "the owner's words, cleaned for grammar only",
 "tags": ["matches", "core", "topics"]}
```

Stage rows in `config/ip-library-seed.jsonl`. After the database gate, insert them into
`ip_library`. Keep the seed file; it is the reviewable copy.

## Not touched by the interview

`config/schedule.md` (ask only if the owner raises timing), `config/watchlist.md` (written by the
research team), `performance-patterns.md` and `rules/brand-guidelines.md` (written by the
Marketing Director), any `SKILL.md`, `.env`.
