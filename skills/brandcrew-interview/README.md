# BrandCrew interview

> **Use inside a BrandCrew clone only.** This skill configures a BrandCrew install. It reads and
> writes `config/` and `rules/` files in that repo, so install it into the clone (project scope),
> never globally. Outside a BrandCrew clone it stops and says so. See [Install and use](#install-and-use).

**A self-improving AI marketing team you configure by being interviewed.**

Seven agents research a niche, set the week's direction, pitch ideas, write, score, design and
repurpose. You decide at three points, all on Telegram: which ideas, which drafts, which images.
Every score, every image note and every
line of direction you give is logged, read by a Marketing Director agent, and written back into
the files the other agents load on their next run. The system gets its instructions from files,
and those files change with use.

Source: the public MIT repo [github.com/emanbuildsai/brandcrew](https://github.com/emanbuildsai/brandcrew). This skill sits
alongside it: the interview that configures it, plus notes on the architecture, the improvement
loop and setup. It does not copy the repo.

---

## Example requests

- "Interview me to set up BrandCrew."
- "Configure this for my niche."
- "This doesn't sound like me. Redo my voice."
- "Refresh just the audience block."

## Why it exists

Personal-brand content fails in two predictable ways. It sounds like nobody, because the system
never learned how the owner talks. Or it stops improving, because nothing connects what happened
last week to what gets written next week.

BrandCrew answers both with files:

- **The interview** turns a person into configuration: voice, niche, audience, boundaries, and a
  library of their real stories and opinions. Agents load these before every draft.
- **The improvement loop** turns use into configuration: quality-gate scores, edit notes, image
  reviews and direction are logged, synthesised weekly, and written back into strategy and
  design rules.

## How it works, in one screen

```
Sunday     Research -> Marketing Director sets direction -> Strategist pitches 10 ideas -> you pick
Mon-Fri    Writer drafts -> Editor scores (35/50 to pass) -> you approve -> Designer renders -> you approve
Any time   /marketing_director, edit notes, image notes -> logged -> read at the next synthesis
```

| Code | Agent | Job |
|---|---|---|
| FT.01 | Niche Content Researcher | Finds this week's topics from the niche keywords |
| FT.02 | Marketing Director | Reads every signal, rewrites the week's direction and the design rules |
| FT.03 | Content Strategist | Turns research plus direction into 10 ideas |
| FT.04 | Content Creator | Writes one post per posting day in the owner's voice |
| FT.05 | Content Editor | Scores five dimensions, 35/50 to pass; fails go back for rewrite |
| FT.06 | Social Media Designer | Picks one of six HTML templates and renders a 1080x1350 image |
| FT.07 | Content Repurposer | Adapts a published post for X, Substack and TikTok slides |

Agents never message each other. Each reads shared files and database rows, does one job, writes
its output and exits. Scheduled work runs on cron; your Telegram replies trigger the right agent
immediately. Nothing is ever posted automatically.

Full detail: [references/architecture.md](references/architecture.md).

## What is in this package

```
brandcrew-interview/
├── README.md                     this file: pitch, install, folder map
├── SKILL.md                      the interview skill (brandcrew-interview)
├── references/
│   ├── architecture.md           agents, handoffs, schedule, tables, Telegram state machine
│   ├── improvement-loop.md       the self-improving loop: signals, thresholds, write-backs
│   ├── question-bank.md          interview questions by block, with follow-up triggers
│   ├── config-map.md             which answer writes which file and heading
│   ├── quality-gate.md           the 35/50 rubric, banned patterns, calibration check
│   └── setup.md                  install, personalise, operate, troubleshoot
├── templates/
│   ├── interview-state.json      run state for a resumable interview
│   ├── voice.md                  blank voice profile (repo headings)
│   ├── niche.md                  blank niche definition (repo headings)
│   ├── audience.md               blank audience profile (repo headings)
│   ├── ip-library-seed.jsonl     row format for the expertise library
│   └── direction-log.md          versioned log of every rule the system changes
└── examples/
    └── interview-walkthrough.md  an illustrative interview and the config it writes
```

## Install and use

1. Clone the repo and follow [references/setup.md](references/setup.md) to get the crew running on
   its shipped example niche.
2. Install this skill **into the clone only**. In a terminal, from the clone's folder, use one of:

   ```bash
   # Claude Code plugin, project scope (Claude Code v2.1.292 or later)
   claude plugin install brandcrew-interview --marketplace emanbuildsai/skills --scope project

   # or the open skills CLI (Node.js 22.20 or later); no -g, so it stays in this project
   npx --yes skills add emanbuildsai/skills --skill brandcrew-interview -a claude-code -y
   ```

   Or copy this folder by hand into the clone as `.claude/skills/brandcrew-interview/`.
   Do not install it globally: it is only useful inside a BrandCrew clone.
3. Open the clone in Claude Code and say **"interview me to set up BrandCrew"**. The skill runs
   the interview, shows you every change before writing it, and writes `config/voice.md`,
   `config/niche.md`, `config/audience.md`, `rules/content-boundaries.md` and the expertise
   library.
4. Run the part-time research team, then let the weekly cycle start.

## Needs

- A BrandCrew clone set up as in [references/setup.md](references/setup.md).
- No new keys. To insert library rows it uses the database credentials already in the clone's
  `.env` and never prints them; without a database it leaves the rows in a seed file.

## Limits

It does not write posts, score drafts, change agent SKILL.md files, edit `.env` or post anywhere.
Nothing is written before the owner confirms the read-back and sees the diff.

## What is built and what this package adds

Built in the repo: the seven agents, the quality gate, the Telegram bot and its state machine, the
feedback logging, the Marketing Director's weekly write-back to `performance-patterns.md` and
`rules/brand-guidelines.md`, the HTML template renderer, the database schema including the
`ip_library` table, and the dashboard.

Added by this skill: the full interview (the repo offers an ad-hoc interview and reserves an
`ip_extractor` slot, but ships no interview agent) and the direction log it writes. Proposed only,
not built in BrandCrew yet: the edit-notes-into-rewrite step and the voice-refresh trigger. Each is
marked in the references.

## Licence

The repo is MIT. This package documents and extends it under the same terms.
