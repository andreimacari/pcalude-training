# Block 1 — AI theory + setting up your computer
**Planned length:** 2.5–3 hours (split into 2–3 sittings).
**Goal:** she understands what AI and vibe coding are, and leaves with a fully working setup. Her first prompt in Claude Code gets a result.

## 1. Why this course (10 min)
- Vibe coding means building real software (websites, bots, tools) by **describing what you want** to an AI, which writes the code. You guide it, test the result and correct it.
- People without an IT background now build business sites, bots and automations this way. Her husband is building a real dealer website with a lead form, an admin panel and Telegram notifications.
- Ask her: "What would you like to have built by the end of the course?" Note the answer in `progress.md`.

## 2. Theory in plain language (40–50 min, interactive)
Explain each idea in turn, then ask one check question.
1. **What is AI / an LLM.** A large language model learned from a huge amount of text to predict the next words very well. It doesn't "know" things like a database; it generates likely answers. Its strengths are writing, explaining and coding. It can also be confidently wrong, so we always check.
   *Check:* "Why should we test what the AI builds?"
2. **Prompt and context.** A prompt is your instruction. The AI only knows what is in the conversation and the files it can see (the context). Clear and specific beats short and vague. Show a bad prompt ("make a site") next to a good one ("make a one-page site for a home bakery in Chișinău: name, 3 cakes with prices, phone button, mobile-friendly").
3. **Vibe coding.** You talk, the AI codes, you look at the result and give feedback. The loop: **idea → prompt → code → look → fix → result**.
4. **The tools:**
   - **Claude** (chat in the browser/app): for questions and ideas.
   - **Claude Code**: an AI that works *inside your project folder*. It reads and writes files and runs commands, always asking permission.
   - **Cursor**: a code editor (like Word, but for code) with AI built in. We use it to see files.
5. **Where projects live online:**
   - **GitHub**: storage and history of code ("Google Drive for code, with every version saved").
   - **Vercel**: puts websites on the internet with a public link.
   - **Render**: runs programs that must stay on 24/7, like Telegram bots and servers.
   - **Supabase**: a database (tables of data, like a smart Excel) plus logins.
   *Check:* "Your bakery site takes orders. Where do the orders get saved? Where does the site live?"

## 3. Installing the software (80 min, step by step)
Give commands **only for her OS** (see `progress.md`). After each install, verify it and log it.

| Tool | What it's for | Windows | Mac | Verify |
|---|---|---|---|---|
| **Cursor** | code editor with AI | cursor.com → Download → install | same (.dmg) | opens; sign in |
| **Node.js (LTS)** | runs JavaScript projects; includes npm | nodejs.org → LTS installer, all defaults | same (.pkg) | `node -v` and `npm -v` print versions |
| **Git** | saves versions of code | git-scm.com → installer, defaults | `xcode-select --install` or git-scm.com | `git --version` |
| **Claude Code** | the AI that builds in your folder | PowerShell: `irm https://claude.ai/install.ps1 \| iex` | Terminal: `curl -fsSL https://claude.ai/install.sh \| bash` | `claude --version` |

Notes:
- The course mentions installing Claude Code with npm: `npm install -g @anthropic-ai/claude-code`. Either way works; the native installer above is simpler on Windows.
- **Claude subscription:** Claude Code needs a paid Claude plan (Pro or higher), or API credits. She chooses and pays herself, on claude.ai. Check the current prices together on the official page; **don't quote prices from memory**. Get her OK before any purchase.
- First run: open a terminal in a project folder and type `claude`. It opens a browser to log in with her Claude account; she does the login herself.
- **Git identity** (once): `git config --global user.name "Her Name"` and `git config --global user.email "her@email"`. Use the same email as her GitHub account later.

**Extra utilities** (optional but recommended in the course):
- **Screenshots:** Windows: `Win + Shift + S` (built-in) or ShareX. Mac: `Cmd + Shift + 4` or Shottr. She'll send screenshots to the AI and to you a lot.
- **Voice dictation:** Windows: `Win + H` (built-in). Mac: press Fn twice, or SuperWhisper. Speaking prompts is often faster than typing.
- **Browser:** Chrome or Edge. Claude's browser extension is optional.

## 4. Readiness check (20 min)
1. Make a folder `projects/hello` (in this course folder), open a terminal there, run `claude`.
2. She types her first prompt, e.g. *"Create a file hello.html with a big greeting 'Hello, I'm learning vibe coding!' and a nice background color."*
3. Claude asks permission to create the file; she approves. She opens `hello.html` in the browser by double-clicking it. 🎉
4. Test a screenshot (she takes one of the page) and voice dictation (she dictates a change: "make the text purple").
5. Log the evidence in `progress.md`.

## Check questions (end of block)
- What is the difference between Claude (chat) and Claude Code?
- What are GitHub, Vercel and Supabase each for, in one sentence?
- What does `node -v` tell you?

## Troubleshooting (common on Windows)
- **"The term 'claude' is not recognized" right after installing:** the terminal was open before the install. Close the terminal (or the whole Cursor/app) and open a new one. If it still fails, the install folder (`C:\Users\<name>\.local\bin`) may be missing from PATH. Add it under System Properties → Environment Variables → User `Path` → New, then reopen the terminal.
- **PowerShell vs Bash:** many online tutorials use Bash. In Windows PowerShell 5.1, `&&` doesn't work (use `;`), `curl` is not real curl (use `curl.exe`), and env vars are set with `$env:NAME = "value"`. Know which terminal you're in.
- **"running scripts is disabled on this system"** (npm or npx in PowerShell): run `npx.cmd` / `npm.cmd`, or, with her OK, `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
- **Don't reinstall because "command not found".** Check whether it's installed first (reopen the terminal, check PATH).

## Homework (Block 1)
- All tools installed and verified (`node -v`, `npm -v`, `git --version`, `claude --version`).
- First prompt done; `hello.html` opened in the browser.
- Accounts created by her: **GitHub** (free). Optional now, needed in Blocks 2–3: Vercel (sign up with GitHub), Supabase (sign up with GitHub), Telegram.
- Write 3 project ideas in `progress.md`.
- If the instructor gave real homework in class, it's in `class-notes/block-1.md` and `homework/`. Do that one.
