# Setup

Order matters: run it on the shipped example first, then make it yours, then let it operate.
Opening the repo in Claude Code and saying "help me set this up" walks through the same steps
(the repo's `CLAUDE.md` is written as a setup assistant).

## What you need

- An Anthropic API key, a Supabase project (free tier is enough), a Telegram account.
- A small Ubuntu 22.04 or 24.04 VPS. The repo recommends a 2 vCPU / 4 GB plan at roughly
  EUR 4-6 a month. A laptop works for testing, but agents only fire while it is on.

## Phase A: run it on the defaults

1. **Server.** SSH in, `apt update && apt upgrade -y`, install git, clone the repo into
   `/projects/brandcrew`.
2. **Install.** As root, once: `bash scripts/setup.sh`. It installs Node.js, Claude Code, Python
   and Playwright, and creates the `brandcrew` user. From here on, `su - brandcrew`. Claude Code
   will not run unattended as root, so cron jobs under root fail silently.
3. **Environment.** `cp .env.example .env` and fill in `ANTHROPIC_API_KEY`, `SUPABASE_URL`,
   `SUPABASE_SECRET_KEY`, `TELEGRAM_BOT_TOKEN`, `APPROVED_TELEGRAM_IDS`, `PROJECT_DIR`, and
   optionally `GITHUB_PAT` (only for the snapshot script that commits VPS outputs). Each
   variable is explained in the example file. `.env` is git-ignored; never commit or share it.
4. **Database.** Paste `supabase/schema.sql` into the Supabase SQL editor and run it.
5. **Bot.** `cd telegram && pip install -r requirements.txt`, then start `bot.py` in the
   background. Send `/start`. Add your Telegram id to `APPROVED_TELEGRAM_IDS`; every other id is
   ignored.
6. **Schedule.** `bash scripts/cron-setup.sh` as `brandcrew`.
7. **Check.** `bash scripts/health-check.sh`, then `/team_status` on Telegram.

The crew now runs on the shipped B2B SaaS example.

## Phase B: make it yours

1. **Interview.** Install this package's skill (`.claude/skills/brandcrew-interview/`) and say
   "interview me to set up BrandCrew". It writes niche, voice, audience, boundaries and the
   expertise library, with a read-back and a diff before each write.
2. **Research team, once.** Four sessions from `agents/part-time/HOW_TO_RUN.md`: creators,
   cross-market formats, performance analysis, then the lead agent. Re-run when the niche shifts
   or performance drops.
3. **Brand.** Colours and fonts in the clone's `templates/themes/default.json`; design rules in
   `rules/brand-guidelines.md`. Test a render:
   `python3 scripts/render_template.py --template editorial_data_card --test`.
4. **Schedule.** Timezone, days, times and volumes in `config/schedule.md`; re-run
   `scripts/cron-setup.sh`.

## Phase C: operate

| When | You | The crew |
|---|---|---|
| Planning day | Pick ideas by number, `DONE` to lock | Research, direction, 10 ideas |
| Each posting day | `APPROVE`, `REJECT` or edit notes on the draft | Write, score, send |
| After draft approval | `APPROVE`, `REJECT` or notes on the image | Render, send |
| After posting | `/get_post` before; `/repurpose` after | X thread, Substack draft, TikTok slides |
| Any time | `/marketing_director` with direction or post numbers | Logged for the next synthesis |

## Troubleshooting

| Symptom | Check |
|---|---|
| Agents never run | `whoami` should be `brandcrew`; `crontab -l` as that user |
| Bot silent | Your id in `APPROVED_TELEGRAM_IDS`; `pgrep -fa bot.py` |
| No drafts | `/team_status`: zero approved ideas means pick some or run `/ideate_now` |
| Images fail | `playwright install chromium`; theme JSON valid |
| Weak topics | At least 8 specific keywords in `config/niche.md` |
| Doesn't sound like you | Run the interview in Voice only mode |
