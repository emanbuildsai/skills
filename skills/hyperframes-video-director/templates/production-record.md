---
# STATE BLOCK - the single source of truth for where this film stands.
# Update it at every gate. Agents read this first and resume the next open gate.
film_id: "<ID>"
title: "<working title>"
state: intake            # intake | brief_approved | styleframes_approved | pilot_approved | preview_approved | delivered
current_source: "src/<project>/"
current_render: null     # path of the newest render shown to the owner
approved:
  brief: null            # { version, owner_words, date }
  styleframes: null      # { frame_ids: [F01..F09], owner_words, date, frame_md_locked: true }
  pilot: null            # { file, segment, owner_words, date }
  sections: []           # [{ name, file, owner_words, date }]  section-level approvals during C2
  preview: null          # { file, owner_words, date }
  delivery: null         # { files: [], sha256: [], date }
open_items: []           # decisions, placeholders, provisional copy, unlistened audio
rights_open: []          # anything blocking public use
published: false         # never true without a real URL
---

# Production record - <ID>

The one approval and rebuild ledger for this film. Facts only. Never write a future result as done.

## Toolchain (recorded at preflight)

| Tool | Version | Path or source |
|---|---|---|
| HyperFrames CLI | | |
| Node | | |
| FFmpeg / FFprobe | | |
| Headless browser | | |
| Fonts | | licence |

## Gate log

Append one entry per event. Newest last.

### <date time> - <Gate> - <event>
- **Shown:** <files, frame IDs, render path>
- **Owner words:** "<verbatim>"
- **Approves:** <exactly what>
- **Does not approve:** <what stays open>
- **Defects found / fixed:** <list>
- **Checks:** <check result, frame-difference scan, overlay check>
- **Next:** <next action>

## Revision log

| Version | Source | Render | What changed | Verdict |
|---|---|---|---|---|
| draft-v1 | | | | |

## Rebuild

Exact commands, run from the project root:

```
<render command with flags as actually run>
```

## Exports

| File | Codec / size / fps | Frames / duration | Audio | Loudness | SHA-256 |
|---|---|---|---|---|---|

## Audio status

- Measured: <LUFS, true peak, sync offsets>
- Listened to by owner: yes / no

## Publishing

Not published. Publishing needs a separate instruction and a real URL.
