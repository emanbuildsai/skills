# Intake: gather first, ask only for gaps

## 1. Classify the brand situation

| Situation | What to do |
|---|---|
| **Established brand, sources scattered** | Read the selected project's real sources: brand docs, design tokens in code, the live site or app, supplied screenshots, logo files. Record provenance per item. Note contradictions; let the owner decide the ones that matter. Never invent a brand book or pretend sources agree. |
| **Established brand, sources complete** | Link the approved docs. Do not duplicate them. |
| **One-off brand** | No repo needed. Work from the owner's references, palette, logo or mood description. Propose a provisional visual system, label it proposed, refine it with the owner. Never present a one-off identity as an official brand. |

If identity is partial or new, create `video-brand-profile.md` inside this film's folder: approved vs proposed decisions, with source links. It is a production reference, not a brand guideline. Promote decisions to the brand's real docs only after several films, only owner-approved invariants, and only through a separate review.

## 2. Build the input inventory

For every input record: path or URL, owner, role in the film, rights status, verified / proposed / missing, and any "keep unchanged" rule. This becomes `assets.md`.

Give every reference a **role**: motion, layout, colour, type, material, camera or interaction. A reference with no stated role tends to get copied whole.

## 3. Separate invariants from treatment

- **Invariants** (inherit, never re-ask): logo files, approved colours, approved type, product truth, exact copy, legal claims.
- **Treatment** (this film only): cropping, surface, framing, lighting, motion personality, pacing, sound.

"Atoms are sacred, composition is free" is the working summary.

## 4. Interview only for gaps

Infer what you can. Then ask, one or two at a time, only what changes the outcome:

1. What should the viewer remember or do after watching?
2. Which proposed concept or hook is closest?
3. Which brand rules are fixed, and which may be explored?
4. Which 1-3 references define layout vs motion vs finish?
5. Which product, UI or brand files are genuine and available?
6. Where will it play, at what aspect and length, and is there VO or music?

For a one-off brand add only the identity questions that are actually missing (personality, two references). For an established brand, never ask the owner to reconstruct colours or fonts that are already on file.

Fill low-risk gaps with a labelled default ("Proposed: 30 s, 16:9, silent master + SFX version"). Show proposals; let the owner correct.

## 5. Preflight before Gate A

- Renderer present and its version recorded (HyperFrames CLI, Node, FFmpeg, headless browser).
- Fonts actually installed or bundled with a licence. A missing locked font is an owner decision, not a silent fallback.
- Every logo file opens; colour variants match the spec.
- Nothing installed, downloaded or signed into without approval.

## Edge cases from real runs

- A locked display face was missing on the build machine. The owner approved fetching the free OFL font from its official repository; it was stored with its licence in the project.
- Asset filenames in an older spec no longer matched files on disk. The on-disk manifest won; the mismatch was logged.
- A product UI was captured read-only from a local build; real data (agent names, real search results) was used, and fixture banners were excluded.
- A reference clip with unknown rights was trialled in an isolated copy, then dropped when the owner rejected it. Unverified rights never enter a deliverable.
