# Skills by Eman Builds AI

Directing and content skills for Claude Code and Codex. Each one is a method, not an app: it plans,
gates and checks the work, uses the tools you already have, and stops for your approval before
anything expensive happens.

| Skill | Use it for | Needs | Install name (Claude Code) |
|---|---|---|---|
| [`hyperframes-video-director`](skills/hyperframes-video-director/) | Directing a HyperFrames motion film: stills approved before any animation, then a short pilot, then a verified MP4 | HyperFrames CLI and skills, Node, FFmpeg, a headless browser | `video-director` |
| [`cinematic-shot-director`](skills/cinematic-shot-director/) | Multi-shot AI video where the same character and the same place must hold across shots | An image-to-video tool you run (e.g. Higgsfield) | `shot-director` |
| [`content-capture`](skills/content-capture/) | Saving moments from real work as content cards, only when a real viewer would ask | A repo for the cards | `content-capture` |
| [`brandcrew-interview`](skills/brandcrew-interview/) | Configuring a [BrandCrew](https://github.com/emanbuildsai/brandcrew) marketing team by interview. **Use inside a BrandCrew clone only** | A BrandCrew clone | `brandcrew-interview` |

None of them needs an API key of its own. The BrandCrew interview uses the database credentials
already in your BrandCrew `.env` and never prints them.

## Try it

Once installed, ask in plain words. For example:

- "Direct a 20-second launch film for our app. Styleframes first." (`hyperframes-video-director`)
- "Keep this character consistent across shots." (`cinematic-shot-director`)
- "Save this as content." (`content-capture`)
- "Interview me to set up BrandCrew." (`brandcrew-interview`, inside the clone)

Each skill's README lists more example requests, what it needs and what it does not do.

## Install

### Claude Code

In a Claude Code session, add this repo as a marketplace once, then install what you want:

```text
/plugin marketplace add emanbuildsai/skills
/plugin install video-director@eman-builds-ai
```

Swap `video-director` for any install name in the table, except `brandcrew-interview`, which
installs into a BrandCrew clone only (see below). From a terminal it is one step
(Claude Code v2.1.292 or later):

```bash
claude plugin install video-director --marketplace emanbuildsai/skills
```

### Claude Code, Codex and other agents

With the open [`skills`](https://github.com/vercel-labs/skills) CLI (Node.js 22.20 or later), all the
general-purpose skills for every project, in one line:

```bash
npx --yes skills add emanbuildsai/skills -g -a claude-code -a codex --skill hyperframes-video-director --skill cinematic-shot-director --skill content-capture -y
```

One skill only:

```bash
npx --yes skills add emanbuildsai/skills --skill cinematic-shot-director -g -a claude-code -y
```

### BrandCrew interview: inside a BrandCrew clone only

It reads and writes that repo's `config/` and `rules/` files, so install it into the clone, never
globally. From the clone's folder:

```bash
claude plugin install brandcrew-interview --marketplace emanbuildsai/skills --scope project
```

or `npx --yes skills add emanbuildsai/skills --skill brandcrew-interview -a claude-code -y` (no `-g`).

### By hand

Clone this repo and copy a folder from `skills/` into `~/.claude/skills/` (Claude Code, every
project), `<project>/.claude/skills/` (one project) or `~/.codex/skills/` (Codex). The folder name
must stay the same as the skill name.

Start a new session if a skill does not appear. Ask for the task in plain words; the agent picks the
skill.

## What was removed before publishing

These skills were rewritten from working production files. Before publishing, private project paths,
private repository names, client material, filled-in creator profiles and all credentials were
removed. The worked examples keep only what shows the method. Brand work for third parties is
labelled as an unofficial spec where it was not commissioned. Nothing here pays for, uploads or
publishes anything without your go-ahead.

## Licence

[MIT](LICENSE).
