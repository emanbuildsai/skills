# HyperFrames Video Director

A Claude Code / Codex skill that directs one motion film from scattered inputs to a verified MP4, with the human owner approving at every gate.

HyperFrames renders HTML, CSS and GSAP to video. It does not decide what a film should look like, when it is good enough, or who signs it off. This skill does that part: it is the creative-director and production-coordinator layer around the renderer.

## Example requests

- "Direct a 20-second launch film for our app. Styleframes first."
- "Turn these brand files into a kinetic-type promo, and show me stills before you animate."
- "The pilot looks right except the logo lands late. Fix only that and re-render the pilot."

## Why it exists

A single prompt can produce a decent animated film. It cannot produce a film the owner has agreed to at each step. This skill makes sure motion is never built on a look nobody approved, and moves every expensive decision to the cheapest place it can be made:

| Decision | Made on | Cost of changing it there |
|---|---|---|
| Story and beats | a brief | a paragraph |
| Look, copy, layout | static HTML/CSS stills | one frame |
| Motion feel | a 3-5 s pilot render | a few seconds of render |
| The finished film | a full review MP4 | only the failing sections |

## The loop

```
gather inputs -> interview only for gaps -> brief -> static styleframes (approve)
  -> motion pilot (approve) -> full preview (approve) -> verified final render
```

Every step writes to files: a lowercase `frame.md` design spec, a storyboard, an asset manifest with rights status, and a `production-record.md` whose state block says exactly which gate the film is at. A new session reads that block and resumes; it never rebuilds approved work.

## What it demonstrates

- **Context engineering and progressive disclosure.** `SKILL.md` is the short procedure. Gates, intake, spec format, motion craft, QA, sound, revisions and A/B rules load only when that stage needs them.
- **SOPs as code.** The method is files and templates, not tribal knowledge. Any agent can pick it up mid-film.
- **State tracking and run logs.** One ledger per film: gate state, the owner's exact words, what each approval covers, rebuild commands, file hashes.
- **Human-in-the-loop gates.** Four explicit approvals. Silence is not approval; "good, move on" approves the section shown.
- **Evaluation loops with rubric scoring.** Render, inspect frames, score, fix only what failed, re-render. A catalogue of real defects found this way ships with it.
- **Single source of truth.** One design spec, one ledger. No competing style files.
- **Versioned decisions.** Every render is kept; experiments run in copies; approvals name versions.

## Install

Claude Code (in a session):

```text
/plugin marketplace add emanbuildsai/skills
/plugin install video-director@eman-builds-ai
```

Claude Code, Codex and other agents, with the open `skills` CLI (Node.js 22.20 or later):

```bash
npx --yes skills add emanbuildsai/skills --skill hyperframes-video-director -g -a claude-code -a codex -y
```

Or copy this folder by hand:

```text
<project>/.claude/skills/hyperframes-video-director/     # Claude Code, one project
~/.claude/skills/hyperframes-video-director/             # Claude Code, every project
~/.codex/skills/hyperframes-video-director/              # Codex
```

Start a new session if the skill does not appear.

## Needs

- The HyperFrames CLI and its official skills (they own exact commands and flags), Node, FFmpeg/FFprobe, and a headless browser as HyperFrames requires. The skill installs nothing itself.
- No API keys or accounts of its own.

## Use

Ask naturally: "Direct a 20-second launch film for <product>. Styleframes first."

The agent will summarise what it found, ask one or two questions, propose a brief, then show you stills before it animates anything. Answer each gate with a clear yes or with notes.

## Folder map

```
hyperframes-video-director/
  SKILL.md                      The procedure: loop, steps, hard rules, file list
  README.md                     This file
  references/
    gates.md                    Entry evidence, question and exit state for each gate
    intake.md                   Gathering inputs, brand routes, interview-only-for-gaps
    frame-spec.md               How to write the one frame.md design spec
    motion-craft.md             Motion doctrine, named behaviours, ease starting values, HyperFrames authoring contract
    qa-rubric.md                Scored self-review for stills, motion and delivery; defect catalogue from real renders
    sound.md                    Cue-sheet placement, measurement, loudness, rights
    revision-protocol.md        LOCK / CHANGE / DO NOT / CHECK, experiments in copies, version discipline
  templates/
    production-record.md        State block + gate log + rebuild + exports (the single ledger)
    creative-brief.md           Brief fields
    storyboard.md               Timecoded beat table
    frame.md                    Design-spec skeleton with YAML tokens
    assets.md                   Asset manifest with rights and status
    video-brand-profile.md      Only when brand sources are scattered or thin
    review-request.md           What to send the owner at each gate
    build-handoff.md            Delegating one bounded build task to another agent
  examples/
    hype-social-spot.md         Social app spot: stills, proof clip, three versions to the approved film
```

## Limits

No paid generation, installs, sign-ins, uploads or publishing without a separate go-ahead. Approving a film is not permission to publish it. Reference films are studied for a named role and never copied.
