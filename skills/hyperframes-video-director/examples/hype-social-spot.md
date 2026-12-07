# Example run: HYPE (social app spot, 10 s, 16:9)

A ten-second social spot for a friend-group app. Identity built from the owner's references, with original art.

## Kit

Copy: LINK UP. / YOUR PEOPLE. / MAKE MOVES TOGETHER. / HYPE. A three-colour palette taken from an owner-supplied reference image (colour role only), a logo-motion screen recording studied for type energy only, 10.00 s at 1920x1080, 30 fps. No real screenshots, maps, names or claims.

## The run

The build started from a structured handoff: execution brief, beat map, UI spec, motion QA sheet with ease starting values, and a deterministic authoring contract.

- Six key hold states snapshotted before motion; two fixes.
- A 2.7 s motion pilot (shorter than the usual 3-5 s because the whole film is 10 s) found an abrupt landing and an invisible circular flood.
- Full v1 defect: the flood did not animate because GSAP did not interpolate a `clip-path: circle()` string. Fixed by tweening the radius as a CSS variable. v2 rendered; owner did not approve.
- v3 (owner creative notes): original sticker SVGs, OFL fonts, a phone UI with one real cause-and-effect beat (tap I'M IN -> YOU'RE IN, 3 GOING -> 4 GOING). Owner: "perfect".
- Sound added on request; the owner disliked a repeated pop, so r2 removed it. r2 is the final film.

## The pass that did not ship

After approval, three motion-refinement previews were built in separate copies. The first was "almost identical", the second made the phone and paper-plane motion less convincing; neither was approved, and the approved film stayed untouched. The gate protected the approved film from its own "improvements".

## What this run proves

Motion written as code: every move can be changed in a line. The ease starting table and the deterministic authoring contract in `references/motion-craft.md` come from this run's motion QA sheet; the `clip-path` defect is in the QA catalogue.
