# Motion craft

Renderer-independent standard, plus the HyperFrames authoring contract. Read at Gate C1. The target: **dynamic, silky, continuous choreography** - authored, never chaotic.

## Doctrine

1. **Motion follows attention.** Each move reveals the next important object, explains a relationship, shows an action or its response, or carries the eye to the next beat. Nothing moves just because it exists.
2. **Action -> response -> handoff.** Focus target -> action -> immediate visual response -> secondary response -> hand the eye on. A cursor tap must visibly cause a UI change.
3. **Overlap beats.** The next action starts while the last one settles (roughly 80-170 ms). No animate-stop-animate-stop.
4. **Long-tail deceleration by default.** Entrances ease out, exits ease in, moves between established positions ease in-out. Never one curve for everything.
5. **Overshoot is an accent.** Tactile pops only where meaning calls for it. The house feel is controlled, not elastic.
6. **Distance and duration agree.** Large moves get time; small UI responses are quick. Avoid giving everything 0.4-0.5 s.
7. **Stillness is choreography.** After a reveal, hold long enough to read. Do not keep a composition breathing to prove it is animated.

## Density

At any instant: one primary action, zero to two supporting actions, everything else stable.

## Named behaviours (vocabulary, not presets)

| Behaviour | Use for |
|---|---|
| `focus-grow` | An element grows in scale or prominence to become the focal object |
| `camera-glide-to-target` | A purposeful push or reframe toward a field, button or result, then settle |
| `click-and-respond` | Pointer action -> immediate state change -> optional secondary response |
| `type-and-respond` | Field activates, text types at a readable rhythm, the system responds |
| `highlight-target` | Line, fill or mask directs attention, then resolves |
| `panel-materialize` | A card or window enters as one coherent object |
| `object-handoff` | An existing object becomes the bridge into the next composition |
| `velocity-carry` | Outgoing and incoming motion keep compatible direction and energy across a cut |
| `soft-settle` | Controlled final deceleration with no visible stop |
| `micro-pop` | Short scale response for a click or badge; settles at once |

Promote a behaviour to a reusable preset only after a rendered test passes the rubric.

## Starting values (hypotheses to test on the render, not rules)

| Role | Window | Ease family |
|---|---|---|
| Massive type entrance | 300-540 ms | strong ease-out (`power4.out`, tuned `expo.out`) |
| Wide stage handoff | 420-700 ms | `power3.inOut` |
| Phone or heavy object move | 500-820 ms | `power3.out`, minimal scale overshoot |
| Sticker or avatar reaction | 220-380 ms | optional restrained `back.out(1.15)` |
| Button press | 80-130 ms compress, 150-240 ms restore | cause before effect |
| Count or state change | 220-500 ms | readable, not buried in an effect |
| Wordmark build | 550-850 ms with overlap, then hold | no closing bounce loop |

Holds: at least about 1 s of stable reading on the product; at least 1.2 s on the final brand.

## Typography

Type is part of the composition, not subtitles. Use masked line reveals, short word cascades, tracking changes, keyword emphasis, type becoming a spatial handoff. Avoid fade-only entrances as default, identical offsets for every line, and animating every word of a sentence the viewer must read.

When the owner supplies a type-motion reference, study it frame by frame and write the measured behaviour down (offset in em, rest beats, frame stagger, exit order) before building. One real run took three passes to match a reference because the first two approximated it.

## HyperFrames authoring contract

- HTML/CSS for layout and readable UI; SVG for marks, icons and stickers; GSAP for primary motion. Three.js or WebGL only when the shot earns it, driven from the same clock.
- Build the hero end state first, then animate toward it.
- One paused, seekable master timeline. Every state derives from timeline time. No wall clock, no autoplaying CSS keyframes, no unseeded randomness, no unbounded `requestAnimationFrame`.
- Explicit hidden or start states for every delayed element.
- One transform owner per element. Use wrapper elements to separate rotation from translate/scale.
- Do not tween `visibility`, `display` or `autoAlpha` on timed clips; animate nested elements as the installed contract requires.
- Preload local fonts and SVGs. No runtime network dependency.
- Live product renderers (e.g. a site's WebGL hero) can be driven deterministically by adding a single `renderAt(seconds)` method to an unmodified vendor copy. Never edit the live product to make the film.

## Advanced techniques (researched, validate before relying on them)

SVG shape morphing, spring follow-through and shader motion are documented techniques, not validated defaults. If used: inspect intermediate topology and winding (not just endpoints), test every morph midpoint and landing, and report "recipe, not tested" until a render proves it.

## Quality gate (ask before showing any motion)

1. Continuous rather than stop-start?
2. Every action has a reason?
3. The eye is handed clearly from one focal object to the next?
4. Entrances, responses and exits varied?
5. Distance, speed and weight agree?
6. Landings soft and controlled?
7. UI actions visibly cause responses?
8. Camera moves serve attention, not drift?
9. Enough stable reading time?
10. Dynamic and effortless at once?

A "no" on 1, 6 or 10 fails the benchmark.
