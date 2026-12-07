# Content capture

A Claude Code / Codex skill that notices moments in real work worth a video and saves each one as a
single content card. It has one hard bar: *would a real viewer ask this?* Most sessions produce no
card, and that is the point.

## Example requests

- "Save this as content."
- "This could be a video: catch it."
- "Clip this: the build only passed after we pinned the version."

## Install

Claude Code (in a session):

```text
/plugin marketplace add emanbuildsai/skills
/plugin install content-capture@eman-builds-ai
```

Claude Code, Codex and other agents, with the open `skills` CLI (Node.js 22.20 or later):

```bash
npx --yes skills add emanbuildsai/skills --skill content-capture -g -a claude-code -a codex -y
```

Or copy this folder by hand to `.claude/skills/content-capture/` in the repo that will hold your
cards (or `~/.claude/skills/content-capture/` for every project, `~/.codex/skills/content-capture/`
for Codex).

Then create `content/items/captured/`, `ready/`, `posted/` and `dropped/` in the repo that holds your
cards. In other projects keep only the one-paragraph pointer from
[`references/lifecycle.md`](references/lifecycle.md) ("Working across projects"). Do not copy the rules.

## Needs

- A repo where the cards live, with the four `content/items/` folders.
- No API keys, accounts or other tools.

## Use

- For automatic capture, add one line to your project's `CLAUDE.md` / `AGENTS.md` (the line is in
  [`references/lifecycle.md`](references/lifecycle.md#automatic-mode-and-other-projects)); then it
  watches for qualifying moments while you work.
- Say "save this as content", "this could be a video" or "catch this" to force a save.
- Cards move through `captured -> ready -> posted | dropped`. A card is state, not a job: nothing is
  produced, rendered or posted because a card exists.
- Before posting a finished video, measure its loudness: [`references/loudness.md`](references/loudness.md).

## Folder map

```text
content-capture/
  SKILL.md                    trigger, two modes, the card lifecycle
  README.md                   this file
  references/
    capture-bar.md            the viewer-question bar: what qualifies, what does not
    card-schema.md            every card field and when it is filled
    lifecycle.md              captured -> ready -> posted | dropped, IDs, working across projects
    loudness.md               measure every final; why the editor's meter is not enough
  templates/
    content-card.md           the card to copy
```

## Limits

The skill never scripts, produces, renders or publishes a video. It saves the moment and its
evidence, then gets out of the way.
