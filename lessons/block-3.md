# Block 3 — Working professionally with Claude Code + deployment
**Planned length:** 3 hours (split into 2 sittings).
**Goal:** go deeper into Claude Code (settings, skills, subagents, MCP) and learn to commit and deploy projects to production.

## 1. Workspace and interface (30 min)
- **Organise the workspace:** one folder per project; open Cursor on the folder (File → Open Folder), and run the terminal inside Cursor (`` Ctrl + ` ``) so files and terminal sit side by side.
- **Useful commands and keys** (she practises each one):
  - `/help`: list of commands.
  - `/clear`: start a fresh conversation (when switching tasks).
  - `/compact`: shorten a long conversation to save context.
  - `Esc`: stop Claude mid-action. `Esc` twice: go back to an earlier message.
  - `Shift + Tab`: switch modes (normal / accept edits / plan).
  - `@filename`: point Claude at a specific file.
  - `!` at the start of a line: run a terminal command directly.
  - Pasting a screenshot (`Ctrl + V`) to show Claude a problem.
- **Good habits:** plan first for big tasks; small steps; look at the result each time; ask "explain what you changed"; start a new chat for a new topic.

## 2. Skills and subagents (30 min)
- **Skills**: saved, repeatable instructions. A folder `.claude/skills/<skill-name>/SKILL.md` with a description of *when* to use it and *how*. Claude uses it automatically when the task matches.
  *Exercise:* she creates a skill "check-mobile" that, when asked, reviews her page for mobile problems and lists fixes. Then she asks "check my site on mobile" and watches the skill being used.
- **Subagents**: helper AIs that take a sub-task with their own instructions (e.g. a "reviewer" that only checks code and reports). Stored in `.claude/agents/<name>.md`; manage them with `/agents`.
  *Exercise:* create a "copy-editor" subagent that checks texts on her site for typos and tone, then run it.
- *Check:* "What's the difference between CLAUDE.md, a skill and a subagent?" (CLAUDE.md: always-on project rules. Skill: a recipe used when relevant. Subagent: a separate helper for a sub-task.)

## 3. MCP — Model Context Protocol (30 min)
- **Idea:** MCP is like plugging a USB device into the AI. An **MCP server** gives Claude new abilities: talk to a database, GitHub, a browser, a company's service.
- Connecting one: `claude mcp add ...` (each service documents its command). `/mcp` shows connected servers and their status ("connected").
- Her husband's course has its own school MCP she can't access. As a safe practice example she can connect a public, free MCP server suggested in class notes, or skip this step and understand it from the demo.
- **Safety:** an MCP server may need a token. Tokens go into the command or config on her machine, **never into chat**. Only connect servers from trusted sources.
- See `class-notes/block-3.md` for the exact servers the instructor used.

## 4. Git, commits and deployment to production (40 min)
1. **Production** = the real version on the internet that people use. **Local** = her computer, for building and testing. Never test on production first.
2. **The cycle:** code → **Git** (save a version: commit) → **GitHub** (upload: push) → **automatic deploy** (Vercel or Render sees the change and updates the site).
3. **Practice with her Block 2 project:**
   - Ask Claude: *"Initialise git, add a .gitignore suitable for this project (including .env), and make the first commit."* Before committing she runs `git status` and checks that no secret files are listed.
   - Create a repository on GitHub (private is fine) and ask Claude to connect and push (*"connect to my GitHub repo <url> and push"*). The first push may open a browser to log in to GitHub; she does that herself.
   - **Website → Vercel:** vercel.com → Add New → Project → import the repo → Deploy. Open the public link on her phone. 🎉
   - **Bot → Render:** render.com → New → Background Worker (or Web Service, as the class notes say) → connect the repo, set the start command, add `BOT_TOKEN` under **Environment** (not in code), then Deploy. Test the bot in Telegram.
4. Make a change, commit, push, and watch it update online automatically.

## 5. Independent work (50 min)
- She commits and deploys her project to production on her own, using the steps above; you coach only.
- She sets up at least one skill (and an MCP server if available) for her project.
- **Result:** her project works on the internet, and her environment is set up.

## Bypass permissions: why we avoid it
`--dangerously-skip-permissions` lets Claude run anything without asking: delete files, push code, use keys. Fine for experts in throwaway sandboxes, risky for learners and real projects. She should understand it exists and why we don't use it.

## Check questions
- What happens between `git commit` and the site updating on Vercel?
- Where does a secret like a bot token live in production?
- Name one thing a skill is good for, and one for a subagent.

## Homework (Block 3)
- The project is online (link works on a phone) and auto-deploys on push.
- One custom skill created and used.
- Real instructor homework: see `class-notes/block-3.md` and `homework/` (e.g. `homework/N1-site-with-leads-and-admin.md`).
