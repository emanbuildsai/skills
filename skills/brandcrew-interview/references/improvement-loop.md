# The improvement loop

BrandCrew has no model fine-tuning and no agent memory. It improves by rewriting the files its
agents load. Signals are logged as rows, one agent synthesises them on a schedule, and the
synthesis is written back into strategy and rules that every downstream agent reads on its next
run.

Sections marked **In the repo** describe shipped code and prompts. Sections marked **Package
design** are additions specified here.

---

## 1. Signals: what gets captured, and where

**In the repo.** Every human reaction is stored with a distinct `action` tag in `agent_logs`, so
it can be filtered later. Scores live on the draft row.

| Signal | How it arrives | Stored as |
|---|---|---|
| Quality-gate score | Content Editor, every draft | `content_drafts.quality_score`, `quality_breakdown`, `status` |
| Gate failure reason | Content Editor on fail | `content_drafts.edit_notes`, `retry_count` |
| Draft edit notes | Free-text reply to a draft on Telegram | `agent_logs` `edit_requested` + `content_drafts.edit_notes` |
| Idea adjustments | Free-text reply while picking ideas | `agent_logs` `idea_adjustment` |
| Idea picks and rejects | Numbers, `DONE`, `MORE` | `content_ideas.status` |
| Image change request | Free-text reply to an image, or `/regenerate_image` | `agent_logs` `image_feedback` (re-renders now) |
| Image observation | `/image_feedback [notes]` | `agent_logs` `image_quality_feedback` (no re-render) |
| Direction and post metrics | `/marketing_director [message]` | `agent_logs` `operator_feedback` |
| Agent failures | Any runner | `agent_logs` with `status = failed` |

Post metrics are entered by hand through `/marketing_director` (impressions, likes, comments,
reposts), because the LinkedIn API is restrictive. The Analytics agent is a stub.

## 2. Synthesis: the Marketing Director

**In the repo.** Weekly, after research and before ideas (`agents/marketing_director/`). It
loads its own last output first, then queries:

- this week's research topics;
- drafts from the last 30 days with scores, statuses and edit notes;
- ideas from the last 30 days, picked and rejected;
- every `operator_feedback`, `idea_adjustment`, `edit_requested`, `image_feedback` and
  `image_quality_feedback` row;
- failures from the last 7 days.

It then works through fixed steps: parse post metrics and join them back to idea type, hook style
and topic; count the content mix over four weeks and flag any type above 50%; find patterns in
edits and rejections ("patterns, not individual data points"); review image notes; review agent
failures; read the research signal.

## 3. Write-back: where the learning lands

**In the repo.**

| Target | Rule | Read next by |
|---|---|---|
| `performance-patterns.md` | Rewritten weekly inside fixed sections: What's Working, What's Not Working, This Week's Direction, Content Mix, Image Direction, Cross-Niche Format to Try, Operator Preferences. Must be specific ("this week MUST include a how-to"). | Researcher, Strategist, Creator, Designer |
| `rules/brand-guidelines.md` | Updated only when **3 or more** image notes point the same way. **Add or refine, never remove** existing rules. Quote the feedback. | Designer, every render |
| `docs/content-gaps.md` | Only when the gap landscape has meaningfully changed. | Strategist, Director |

Precedence: explicit owner direction outranks the Director's own inference.

## 4. The fast loops (minutes, not weeks)

**In the repo.**

- **Quality gate.** Below 35/50, or any boundary breach, the draft fails with specific feedback.
  Up to two rewrites, then it escalates to the owner with the issues listed. A 34 is a fail.
- **Image notes.** A free-text reply to an image logs the note and re-renders straight away; the
  same note is still counted at the weekly synthesis.
- **Edit notes.** A free-text reply to a draft logs the note, sets the draft back to `draft`, and
  launches the writer.

## 5. Proposed additions (not in BrandCrew yet)

These are proposals, not features. The repo stores the inputs for these steps but does not wire
them, and this skill does not add them. Specified here for anyone who wants to build them:

**5.1 Rewrites read their notes.** When the writer runs and the newest draft has `status = draft`
with `edit_notes` set, the runner injects the existing draft text and the notes as a hard
constraint ("revise this draft; address every note; keep what the notes do not mention") instead
of starting from the next idea. In the repo, edit notes and gate feedback are stored on the draft
and read weekly by the Director, but the writer's runner prompt does not include them.

**5.2 Direction log (versioned decisions).** Every write-back appends one entry to
`docs/direction-log.md`: date, file, section, old rule, new rule, the evidence (row ids or quoted
notes), and the source (`weekly_synthesis`, `interview`, `owner`). The current files hold the
state; the log holds the history. Commit it with the files it describes.

**5.3 Score-driven direction.** In step 2, average each of the five rubric dimensions over the
last 10 scored drafts. Name the weakest dimension in This Week's Direction with one concrete
instruction for the writer. If one failure reason appears in 3 or more gate failures, add it to
What's Not Working.

**5.4 Voice-refresh trigger.** If average Voice match is below 7/10 over the last 10 drafts, or
3 or more edit notes say some form of "doesn't sound like me", the Director's Telegram summary
recommends running the `brandcrew-interview` skill in Refresh mode, block 1. The owner decides.

**5.5 Metrics in a table.** When `/marketing_director` messages carry numbers, the Director also
writes them to `published_posts` against the matching draft, so performance can be queried
rather than re-parsed each week.

## 6. Guardrails

- The Director never edits agent `SKILL.md` files, `.env`, or the quality threshold.
- Rules accumulate; nothing learned from the owner is deleted by an agent.
- Every change is visible: Telegram summary each week, and (proposed) the direction log.
- Humans stay at three points: ideas, draft, image. The loop tunes what reaches them, not whether
  they decide.
