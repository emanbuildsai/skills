# frame.md: the one design spec

HyperFrames reads a lowercase `frame.md` at the project root before building. It is the single source of truth for how this film looks. Approvals and rebuild evidence live in `production-record.md`, never in a second style file.

Format authority: the design-spec reference in the installed HyperFrames skills (upstream: `github.com/heygen-com/hyperframes`, `skills/` folder). Check the installed version before relying on a field name.

## Shape

```
---
YAML frontmatter   machine-readable tokens: colors, shadows, radii, typography,
                   spacing, components, logo rules
---
Markdown body      art direction a human and an agent can both read:
                   overview, craft bar, motion intent, banned treatments
```

## What the frontmatter must pin down

| Block | Contents | Why |
|---|---|---|
| header | `version`, `name`, `description`, `unit` (canvas, e.g. 1920x1080), `principle` | Scopes the spec to ONE film so it is never mistaken for a house style |
| `colors` | Named tokens with hex and a comment on where each may appear | Stops accent colours becoming grounds |
| `shadows`, `radii` | Exact values per component | Hard-shadow vs glow is a brand decision, not a mood |
| `typography` | Family, px at canvas size, weight, line height, tracking, plus a readable floor (e.g. "28 px - nothing that must be read goes smaller") | Small-screen legibility is decided here |
| `spacing` | Frame padding and title-safe insets | Safe area is checked against this at Gate B |
| `components` | Every repeated object (card, phone, pill, sticker, cursor) with its tokens and a one-line description of truth ("our own mockup, not a live capture") | Keeps UI honest and consistent across scenes |
| `logo` | Each supplied file, which grounds it may sit on, and "use exactly as supplied" | Logo integrity is overlay-checked at delivery |

## What the body must say

- **Overview:** the look in two or three sentences, and where its personality comes from.
- **Craft bar:** a short test every frame must pass. A proven set:
  - *Squint* - one hero per frame, filling at least 40 % of height or width.
  - *Not a void* - the ground always carries a world; no small UI floating in empty colour.
  - *Restraint* - accents stay accents; cap stickers or badges per frame.
  - *Reference* - name what it should feel like and what failure looks like.
- **Motion intent:** which named behaviours this film uses (`motion-craft.md`), ease families per role, read holds.
- **Banned:** treatments that are off-brand for this film (glows, gradients, emoji glyphs, stretched logos).
- **Language and copy rules:** e.g. "English only", "always euros", "demo names only, no ratings shown as fact".

## Invariants vs treatment

Mark every decision as one of:

- `invariant` - inherited from the brand. Do not change without the brand owner.
- `treatment` - chosen for this film. Free to change at Gate B.
- `proposed` - not yet approved.

## Lifecycle

1. Draft at Gate A.
2. Revise with the stills at Gate B.
3. Lock when the stills are approved. Record the lock in `production-record.md`.
4. Any later change to a locked token re-opens Gate B for affected frames.

## If the film was built without one

Do not back-date it. If a spec is reconstructed afterwards from real production files (for a breakdown or a teaching video), label it "compiled after production from verified files" everywhere it is shown.
