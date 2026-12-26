# X-MAN

This file is read at the start of every Claude Code session. Keep it short.

## Token efficiency rules

Goal: minimise unnecessary token use, API cost and context without compromising code quality.

**Before every action, ask: is this necessary to complete the user's request? If not, don't do it.**

1. **Model selection:** Haiku for simple tasks and quick questions. Sonnet for everyday coding, debugging and implementation. Opus only for complex reasoning, architecture and difficult problems.
2. **Context:** Don't scan the entire project unnecessarily; inspect only files relevant to the current task. Don't read generated folders (`node_modules`, `dist`, `build`). Don't reread files already understood. Use `/compact` when a conversation gets lengthy. Start a new conversation for an unrelated task.
3. **Coding:** Identify the relevant files before changing anything. Make targeted changes, not whole-file rewrites. Preserve existing functionality and architecture. Don't modify unrelated components. Avoid unnecessary refactoring or feature additions. Reuse existing components, functions and styles.
4. **Testing:** Run only tests relevant to the change. Don't run the full suite repeatedly, or rerun passing tests unless something changed. Report errors concisely.
5. **Communication:** Keep responses short and factual. No lengthy explanations of straightforward changes. Don't repeat what is established. Summarise what changed, which files were modified and any outstanding issues. Ask questions only when clarification is genuinely necessary.
6. **Documentation:** Keep the project guide below up to date. Update it when a significant architectural change occurs.
7. **Task management:** Break large tasks into small independent stages: understand the requirement, identify relevant files, implement, run targeted tests, report completion. Skip unnecessary planning or investigation for straightforward tasks.

Prioritise efficient execution, minimal context, targeted code changes and reliable results.

## Project guide

**Overview:** A bot that posts one lifestyle-survey question a day to X, with a dashboard to pause, post now and review replies. It makes no AI calls. Live at xmen-eta.vercel.app, behind a password.

**Stack:** Python 3.11+ standard library only. Two versions: `api/index.py` for Vercel (Upstash Redis storage, Vercel Cron) and `local_app.py` for a computer (SQLite).

**Key files**
- `api/index.py`: the cloud dashboard, cron and X calls.
- `local_app.py`: the local dashboard and scheduler.
- `data/questions.json`: the question bank (78 KB; don't read it whole). `build_question_bank.py` rebuilds it.
- `vercel.json`: sends all paths to `api/index`; cron at 10:00 UTC.
- `start-bot.command`, `stop-bot.command`: start and stop it on a Mac.

**Conventions:** Keep it dependency-free. Never reply to people automatically. A posting rule changed in one version usually needs the same change in the other.

**Run and deploy:** Copy `.env.example` to `.env`, keep `DRY_RUN=true`, then `python3 local_app.py` (port 8787). Every push to `main` goes live on Vercel. No tests; check with a dry run.

**Settings (Vercel environment variables):** `X_USER_ACCESS_TOKEN`, `KV_REST_API_URL`, `KV_REST_API_TOKEN`, `CRON_SECRET`, `DASHBOARD_PASSWORD`.

**Limitations:** The README says `app.py`; the file is `local_app.py`. X's access, prices and limits change. This repository is public, so never commit `.env` or the database.
