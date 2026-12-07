---
name: content-capture
description: Notices moments in real work that a viewer would ask about and saves each one as a single content card with its evidence, then manages the card lifecycle (captured, ready, posted, dropped). Runs quietly during normal work, or on request when the user says "save this as content", "this could be a video", "catch this", "clip this" or similar. Not for choosing hooks, scripting, packaging or producing videos.
---

# Content capture

**Capture now, package later.** Keep a useful moment and its evidence without turning the work
session into a content-planning session.

## Two modes

1. **Automatic.** Watch quietly during normal work. Save only what passes the bar below. Needs one
   standing line in the project's `CLAUDE.md` / `AGENTS.md` (see `references/lifecycle.md`).
2. **Manual.** When the user asks to save something, save it. No debate about strength. The only
   exception is a card that would store credentials or private customer data: say so in one line
   and save a sanitized version.

## The bar (automatic mode)

> Would a real viewer type this as a question in a chat or a search box, and can the creator answer
> it on camera from real experience, evidence, a useful example or a convincing demo?

A useful lesson from the build log is not enough: developer internals, edge cases and plumbing do
not qualify. What passes and what does not, with the history behind the bar:
`references/capture-bar.md`.

## Steps

1. Check `content/items/` for the same lesson. If it exists, **enrich** that card's Evidence instead
   of creating a duplicate.
2. Allocate the next unused ID (`references/lifecycle.md`).
3. Copy `templates/content-card.md` into `content/items/captured/<ID>-<short-title>.md`.
4. Fill only `## Capture`, `## Origin`, `## Evidence`, `## Privacy and proof` and `## Related`. Leave
   unknown fields blank. Save evidence now (numbers, errors, screenshots, before and after); it is
   cheap now and expensive later. Field guide: `references/card-schema.md`.
5. Acknowledge in exactly one line, then return to the work:
   `Saved <ID>: <working title>.`

## Limits

Do not:

- Decide the hook, format, length, caption or shot list at capture time.
- Start production because a card exists. Cards are inert state, not jobs.
- Announce the end-of-session coverage scan. Zero cards is the normal result.
- Interrupt the user to ask whether a borderline idea counts. Skip it or wait for a manual save.
- Claim a save that did not happen. If you cannot write to the repo, say so and return the card text.
