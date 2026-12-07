---
version: "<id>-working"           # lock to "<id>-approved" at Gate B
name: "<Brand> - <film title> (frame layer)"
description: >
  Look for ONE film only: <length, aspect, purpose>. Not a general <Brand> style.
unit: "1920x1080 (16:9). Sizes below are px at this canvas."
principle: "atoms are sacred · composition is free · copy and numbers come from the brief"

colors:
  ground: "#000000"        # invariant | treatment | proposed - where it may appear
  surface: "#FFFFFF"
  accent: "#000000"        # accents stay accents except on named frames
  ink: "#000000"

shadows:
  card: "<value>"          # e.g. hard offset, zero blur - or none

radii:
  card: "<px>"
  pill: "9999px"

typography:
  hero:     { fontFamily: "<family>", px: 0, weight: 0, lineHeight: 0, tracking: "0em" }
  headline: { fontFamily: "<family>", px: 0, weight: 0, lineHeight: 0 }
  ui:       { fontFamily: "<family>", px: 0, weight: 0, lineHeight: 0 }
  floor: "<px> - nothing that must be read goes smaller"

spacing:
  frame-pad: "96px"
  title-safe: "inset 96px left/right, 54px top/bottom"

components:
  <component-name>:
    backgroundColor: "{colors.surface}"
    rounded: "{radii.card}"
    shadow: "{shadows.card}"
    description: "What it is, and whether it is real UI or our own mockup."

logo:
  files: "<supplied filenames> - use exactly as supplied"
  allowed-grounds: "<which colours each variant may sit on>"
  rule: "Never redrawn, stretched, rotated, recoloured outside approved colours, or given effects. Overlay-check at rest."
---

# <Brand> - <film> frame layer

## Overview

Two or three sentences: the look, and where its personality comes from.

## Craft bar

- **Squint** - one hero per frame, at least 40 % of height or width.
- **Not a void** - the ground always carries a world.
- **Restraint** - <accent and sticker limits>.
- **Reference** - aim at <feel>. Failure looks like <anti-reference>.

## Motion intent

Named behaviours used, ease family per role, read holds, end hold.

## Banned

- <treatment>
- <treatment>

## Copy and language

<language, currency, demo-name rules, claims rules>
