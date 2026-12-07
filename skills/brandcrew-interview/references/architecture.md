# Architecture

Everything here is in the public repo unless marked **package design** (proposed, not built in
BrandCrew yet). Paths are repo paths.

## Shape

- **Runtime:** each agent is a `SKILL.md` (instructions) plus a `run.sh` (runner) that launches a
  headless Claude Code session. No agent framework, no vector database.
- **State:** Supabase Postgres for the content queue and logs; markdown files on disk for strategy,
  rules and configuration.
- **Human interface:** a Telegram bot (`telegram/bot.py`) with a whitelist and a per-user state
  machine.
- **Images:** six HTML/CSS templates rendered to 1080x1350 JPG by Playwright
  (`scripts/render_template.py`). No image-model calls.
- **Host:** a small Ubuntu VPS. Agents run as a dedicated non-root `brandcrew` user, because
  Claude Code refuses its unattended permission flag as root.

## Coordination: scheduled plus event-driven

Agents never message each other. Each reads what earlier agents left, does one job, writes, exits.
One failure never blocks another agent's run, and any agent can be re-run alone.

Two things decide what runs:

1. **Cron** (`scripts/cron-setup.sh`) drives the weekly cycle.
2. **Events** trigger the next step at once:
   - the writer's runner chains into the editor when a draft was saved;
   - the bot launches the designer when you approve a draft, the writer when you send edit notes,
     and the designer again when you send image notes;
   - `/research_now`, `/ideate_now`, `/write_now`, `/quality_now`, `/repurpose` run agents on demand.

Lock files in `/tmp` stop overlapping runs of the same agent; stale locks expire after an hour.

## Default schedule (UTC, from `scripts/cron-setup.sh`)

| When | What |
|---|---|
| Sunday 14:00 | Niche Content Researcher |
| Sunday 14:30 | Marketing Director (after research, before ideas) |
| Sunday 15:00 | Content Strategist, 10 ideas to Telegram |
| Mon-Fri 10:00 | Content Creator, auto-chains to Content Editor |
| Every 6 hours | `scripts/health-check.sh` |

Owners set timezone, days, times and volumes in `config/schedule.md`.

## Who reads and writes what

| Agent | Loads | Writes |
|---|---|---|
| FT.01 Researcher | `config/niche.md`, `performance-patterns.md` | `research_topics` |
| FT.02 Marketing Director | everything below, plus all feedback logs | `performance-patterns.md`, `docs/content-gaps.md`, `rules/brand-guidelines.md` |
| FT.03 Strategist | niche, rules, gaps, cross-niche formats, `performance-patterns.md`, `ip_library`, last 30 days of hooks | `content_ideas` (10), Telegram |
| FT.04 Creator | voice, niche, quality and boundary rules, LinkedIn playbook, post formats, `performance-patterns.md`, `ip_library` (max 3) | `content_drafts` |
| FT.05 Editor | quality rules, voice, boundaries, scoring rubric | score, breakdown, status, Telegram |
| FT.06 Designer | `rules/brand-guidelines.md`, boundaries, `performance-patterns.md` | template, variables, image |
| FT.07 Repurposer | the posted draft, X and Substack playbooks, voice | `repurposed_content` |

Context engineering in practice: each `SKILL.md` lists what to load, what to query and what
**not** to load, so every session carries only the context its one job needs. Optional files are
skipped while they still say PLACEHOLDER.

The writer's runner pulls the approved idea and the last five hooks from the database **before**
Claude starts, and injects them as hard constraints. That stops topic drift and repeats.

## Part-time research team

Four part-time agents run once, in separate sessions, after the niche is defined
(`agents/part-time/HOW_TO_RUN.md`): creator research -> `config/watchlist.md`; cross-market
formats -> `docs/cross-niche-formats.md`; performance analysis ->
`agents/writer/references/post-examples.md`; a lead agent -> `docs/content-gaps.md`.

## Database (`supabase/schema.sql`)

Core: `research_topics`, `content_ideas`, `content_drafts` (score, breakdown, status, edit notes,
retry count, template, image), `agent_logs` (every run and every piece of human feedback, tagged by
`action`). Extended: `ip_library` (case_study, framework, opinion, vocabulary, problem_solved),
`published_posts`, `repurposed_content`, `analytics_insights`.

Draft status flow: `draft -> passed | failed -> approved -> finalized`, plus `rejected`.

## Telegram state machine

`logs/bot_state.json` holds one state per approved user: `IDLE`, `AWAITING_IDEA_SELECTION`,
`AWAITING_DRAFT_APPROVAL`, `AWAITING_IMAGE_APPROVAL`, with the idea or draft ids in context. The
agent that sends a message sets the state, so a plain reply like `APPROVE` or `1,3,5` routes to the
right handler. Unknown Telegram ids are ignored silently.

Twelve commands: `/start`, `/team_status`, `/content_analytics`, `/research_now`, `/ideate_now`,
`/write_now`, `/quality_now`, `/get_post`, `/repurpose [x|substack|tiktok]`,
`/regenerate_image [notes]`, `/image_feedback [notes]`, `/marketing_director [message]`.

## The three human decision points

1. **Ideas:** ten arrive; reply with numbers, `MORE` for a new batch, `DONE` to lock the week.
2. **Draft:** `APPROVE`, `REJECT`, or free-text edit notes (triggers a rewrite).
3. **Image:** `APPROVE`, `REJECT`, or free-text notes (triggers a re-render).

Posting stays manual on every platform. `/get_post` hands over the final text and image.

## Dashboard

`dashboard/index.html` is a static, self-contained explainer of the system: overview,
architecture graph, pipeline, agents, data flow, feedback loops, stack and files. It shows design,
not live data. Some labels on it predate the code (for example `/design_feedback`, now
`/image_feedback`); the code is the reference.
