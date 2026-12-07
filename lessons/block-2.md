# Block 2 — First project: a landing page or a Telegram bot
**Planned length:** 2.5 hours.
**Goal:** go through the full cycle once, from idea to a working result, and *feel* how vibe coding works.

## 1. How Claude Code works (30 min)
1. **The screen:** the input box at the bottom (her prompt), the answer area above, and statuses (thinking, reading files, editing, running a command). When it asks permission, she reads what it wants to do, then approves or declines.
2. **Permission modes** (switch with **Shift + Tab**):
   - **Normal**: asks before each edit or command. Best while learning.
   - **Accept edits**: edits files without asking each time, still asks before commands.
   - **Plan mode**: only analyses and proposes a plan, changes nothing. Use it before any bigger task: "plan first, then build".
   - **Bypass permissions**: does everything without asking. Risky; **not used in this course yet** (Block 3 explains why).
   *Check:* "You want Claude to think through a big change without touching files. Which mode?"
3. **CLAUDE.md**: a file in the project folder with standing instructions for the AI (project goal, style, rules). Claude reads it every session. Show her: this whole course runs on a CLAUDE.md! Try `/init` in a project, which drafts one automatically.
4. **Settings and permissions**: `/permissions` shows what Claude may do without asking. Keep the defaults for now.
5. **The work loop:** idea → prompt → code → look → fix → result. Small steps, look after each one.
6. **Demo:** ask her husband to show what the instructor demoed (see `class-notes/block-2.md`), or demo it yourself: a landing page in 5 minutes, then show which files appeared and what each does (`index.html`, `style.css`, etc.).

## 2. Cloud services (20 min, accounts only)
She creates the accounts herself (free tiers). Explain what each will do for her project:
- **GitHub**: create the account if not done. Later: one repository per project.
- **Vercel**: sign up with GitHub. Later: "Import project" from GitHub, and it's online in a minute.
- **Render**: sign up with GitHub. For bots and servers that must run 24/7. Check the current free-tier limits on the official site; free services may "sleep".
- **Supabase**: sign up with GitHub. A database for saving form submissions, users, etc.
Don't connect anything yet: just accounts, and an understanding of what each one does.

## 3. Practice (1 h 40 min): she chooses A or B
Help her pick using her ideas from `progress.md`. Create the folder `projects/<name>`, open a terminal there, run `claude`.

### Option A — landing page (business card site)
Requirements: a heading, a short "about", services or products, contacts (phone, email, messenger button), and it must look good on a phone.
Coaching steps:
1. In **Plan mode**, she writes a detailed prompt: who it's for, sections, colours or mood, language. Example (adapt to her idea): *"Create a one-page website for [business]. Sections: hero with name and tagline, 3 services with short descriptions and prices, about me, contacts with phone, WhatsApp button and email. Modern, warm colours, mobile-first. Plain HTML/CSS, no frameworks. Plan first."*
2. Review the plan together, then switch mode and let it build.
3. Open the page in the browser; check it on a phone-sized window (F12 → device toolbar).
4. Three rounds of improvements by her own prompts: one about text, one about design, one about mobile.
5. Ask Claude to explain the files it created, in simple words.

### Option B — simple Telegram bot
Requirements: a greeting on /start, a menu (buttons), answers to 3–5 common questions.
Coaching steps:
1. She creates a bot with **@BotFather** in Telegram (`/newbot`) and gets the token. **The token is a secret:** it goes into `.env` in the project and never into chat or code. Teach this now.
2. Prompt (Plan mode first): *"Create a Telegram bot in Node.js. On /start it greets the user and shows a menu with buttons: Prices, Address, Contact. Each button answers with text. Read the token from a .env file (BOT_TOKEN). Add .gitignore with .env. Explain how to run it."*
3. Run it locally (`npm install`, `node index.js` or as Claude says), then test it in Telegram.
4. Improve: more answers, nicer wording, an "Ask a question" button that forwards the message to her.

### End of practice
She shows the result (to her husband or to you): what she built, which prompt worked best, and what was hard. Log it in `progress.md`.

## Check questions
- What's the difference between Plan mode and Accept edits?
- What is CLAUDE.md for?
- (Bot) Why must the bot token not be in the code?

## Homework (Block 2)
- Finish her project to a "proud to show" level.
- Write a `CLAUDE.md` for her project (try `/init`, then edit it).
- Accounts ready: GitHub, Vercel, Render, Supabase.
- Real instructor homework, if any: see `class-notes/block-2.md` and `homework/`.
