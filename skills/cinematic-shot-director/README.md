# Cinematic Shot Director

A skill for directing multi-shot cinematic AI video the way a film crew works: cast the actor, build the world, storyboard the camera, then generate one approved shot at a time. Built for Higgsfield-style image-to-video work (Seedream for stills, Seedance-class models for motion), but the method is model-agnostic.

## Example requests

- "Keep this character consistent across shots."
- "Plan a 6-shot spec ad for these sunglasses, beat by beat."
- "Which camera move should shot 4 use?"
- "Write the Seedance prompt for shot 3."
- "Why does this clip stutter?"

## Why it exists

AI video looks fake for three predictable reasons: the character changes between shots, the place changes between shots, and the camera does something nobody chose. Describing the person and the place from scratch in every prompt guarantees drift. Letting the model pick the camera move turns every render into a lottery.

This skill fixes that with structure rather than longer prompts:

- **Lock the who and the where once** as approved reference plates, then prompt only what changes.
- **Give every reference one job** and say what to ignore.
- **Decide the camera move before generating:** what it reveals, where it starts, where it lands.
- **Fit one readable action arc into five seconds,** beat by beat.
- **Review the actual file** with a rubric, including frame cadence, and log every run.

It is distilled from two real productions (see `examples/`) and the prompting playbooks they produced.

## Install

Claude Code (in a session):

```text
/plugin marketplace add emanbuildsai/skills
/plugin install shot-director@eman-builds-ai
```

Claude Code, Codex and other agents, with the open `skills` CLI (Node.js 22.20 or later):

```bash
npx --yes skills add emanbuildsai/skills --skill cinematic-shot-director -g -a claude-code -a codex -y
```

Or copy this folder by hand to `~/.claude/skills/cinematic-shot-director/` (Claude Code, every project), `<project>/.claude/skills/cinematic-shot-director/` (one project) or `~/.codex/skills/cinematic-shot-director/` (Codex). Claude apps: zip the folder and upload it as a custom skill in settings.

Start a new session if the skill does not appear.

## Needs

- An image and image-to-video tool you run yourself (built around Higgsfield with Seedream and Seedance-class models; the method is model-agnostic).
- No API keys: the skill writes prompts, settings and logs; you run, or approve, each generation.

## Use

1. Copy `templates/production-state.md`, `templates/run-log.md`, `templates/creative-brief.md` into your project folder.
2. Ask the agent to start at stage 0. It works one stage at a time and stops for your approval at each gate.
3. For each shot it returns: the camera decision, the reference role table, the prompt, the settings, the likely failures, and the log line to fill after you run it.
4. You run the generation yourself (or approve a paid run). Paste back the result; it scores it and proposes one targeted fix.

## Folder map

```text
cinematic-shot-director/
  README.md                         this file
  SKILL.md                          trigger, operating rules, stage table, what to load
  references/
    workflow.md                     the stage-by-stage SOP, project folder layout, file status suffixes
    reference-roles.md              WHO / WHAT / WHERE / HOW binding, conflict rules, asset registry
    camera-move-library.md          15 moves: reveals / starts / lands / prompt clause / evidence level
    motion-and-cadence.md           beat compression, body mechanics, cut policy, cadence lock, settings card, identity-safe look edits
    speaking-scenes.md              voice preflight and voice block for on-camera dialogue
    review-rubric.md                0–2 scoring for stills and clips; creative vs delivery acceptance
  templates/
    creative-brief.md               concept, brand status, deliverable, inspiration by role
    beat-sheet.md                   one row per shot with the camera decision; beats inside each shot
    character-location-bible.md     the single source of truth for identity, product and location locks
    per-shot-prompt.md              Part A first-frame still, Part B image-to-video motion
    continuity-checklist.md         pre-run and post-run checks, per shot and across the sequence
    run-log.md                      one row per generation, with example rows from real runs
    production-state.md             the state file: stage gates, shot status, versioned decisions
  examples/
    oakley-meta-vanguard-spec-ad.md unofficial spec ad: storyboard, flicker frames, speaking shot
    after-hours.md                  original character film: face plate to motion with a motivated cut
```

## Principles it encodes

- **Context engineering and progressive disclosure:** `SKILL.md` is short; the agent loads one reference or template per stage.
- **SOPs as code:** each stage has an output, a gate and a file.
- **Single source of truth:** the character and location bible feeds every prompt.
- **State tracking and run logs:** `production-state.md` and `run-log.md` make every session resumable.
- **Human-in-the-loop gates:** nothing paid runs without a go; nothing advances without approval.
- **Evaluation loops:** a rubric with two acceptance levels, and one change at a time.
- **Versioned decisions:** file suffixes and a decision table; nothing is overwritten.

## Limits

No model guarantees identity or frame-exact endpoints. Prompt duration is not output duration. Treat every accepted shot as evidence that the method works for that shot, not as proof the model will comply next time. Real brands without a commission are always labelled unofficial spec ads.
