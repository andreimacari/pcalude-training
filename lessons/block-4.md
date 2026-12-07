# Block 4 — Her own project, for business or life
**Planned length:** 2.5–3 hours (can span several sittings).
**Goal:** apply everything learned so far to a real project she chooses, built from scratch to a working prototype online.

## 1. Review of previous projects (20 min)
- Look at her Block 2–3 project together: what works, what could be better, and any typical mistakes (secrets in code, not mobile-friendly, unclear texts, no error handling).
- If something is unfinished, finish it first. A finished small thing beats an unfinished big one.

## 2. Choosing the new project and planning (20 min)
Help her choose something a bit more ambitious that she will actually use, drawing on her ideas in `progress.md`:
- **A business tool:** a calculator, a simple CRM, an order or expense tracker, a dashboard.
- **A website or web app for clients:** booking or order form, portfolio, catalogue.
- **A Telegram bot** wired into a real process (orders, reminders, FAQs).
- **A personal project:** family recipe book, budget, blog, home automation.

Plan it together (write the plan into `projects/<name>/PLAN.md`):
1. **Who is it for, and what problem does it solve?** (one sentence)
2. **Must-have features** (max 3–5) vs nice-to-have (later).
3. **Breakdown into stages:** each stage small and testable, e.g. "1. page with form, 2. save to database, 3. list in admin, 4. Telegram alert, 5. deploy".
4. **Stack:** frontend (website: Vercel), backend (bot or server: Render), database (Supabase): only what's needed.
5. **Prompt plan:** the first 3–5 prompts she will give Claude Code, in order.
Use **Plan mode** to have Claude review her plan and point out what's missing or too big.

## 3. Active development (2–2.5 hours)
- She builds stage by stage in Claude Code. After each stage: test it, commit, short log in `progress.md`.
- Apply everything: a CLAUDE.md for the project, a skill if useful, MCP if relevant, `.env` for secrets, Git, deployment.
- Coach with the hint ladder; resist taking over.
- At the end: commit and publish to production; the link works on a phone.

## Check questions
- Why split the project into small stages?
- Which part of your project runs where (browser, Vercel, Render, Supabase)?

## Homework (Block 4)
- The prototype is online with the must-have features working.
- `PLAN.md` updated: what's done, what's next.
- Prepare a 2–3 minute explanation of the project for the demo day (Block 6).
- Real instructor homework: see `class-notes/block-4.md` and `homework/`.
