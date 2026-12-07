# Card lifecycle

```text
content/items/
  captured/   saved for later; nothing happens yet
  ready/      packaged and recordable
  posted/     published; performance is added to the same file
  dropped/    decided against; kept so the idea is not captured again
```

- **One file per idea.** The filesystem is the queue. No queue file, no database.
- **The file moves, the ID does not.** `captured -> ready -> posted`, or `dropped` from any stage.
- **Same file through the whole life.** Capture, packaging and performance all live in one card.
- **Cards are inert state, not jobs.** `captured/` and `ready/` never start production. Production
  starts only when the creator explicitly selects a card ("let's build <ID>", "make this video").
- **Enrich, do not duplicate.** A near-duplicate becomes new evidence on the existing card.

## IDs

Format: a short namespace prefix, a four-digit sequence, then a readable slug, for example
`CRTR-0012-quiet-agent-drift.md`.

- Before writing, check every ID already used across `content/items/` and the release tracker, then
  take the next unused number. Never allocate from memory.
- If another writer took it first, retry with the next number. Never overwrite or renumber a card.
- No dates in IDs or filenames. The capture time lives in the card.
- A distinct short cut from a parent video takes `-S01`, `-S02`. A separate idea gets its own number.
- Older IDs in other formats stay as they are.

## Releases and the session log

- A one-line-per-video **release tracker** records ID, description, format, intended account,
  approval and publishing status, and the real URL when it exists. An approved cut is not a
  published cut.
- One **session log** keeps the current handoff and the latest three sessions, updated in place.

## Working across projects

The canonical rules live in one repo. Every other Claude Project keeps only this pointer:

> This project participates in the creator's central content-capture system. When a qualifying
> opportunity occurs, or the creator explicitly asks to save something as content, follow the
> canonical capture rules in the content repo and create or update the card there. Do not keep a
> local copy of the rules.

A project that can read the rule but cannot write to the repo says so in one line and returns the
smallest valid card. It never claims a save that did not happen.
