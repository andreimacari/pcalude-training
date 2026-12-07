# Vibe Coding Course — personal tutor (for learning together)

A folder that turns **Claude Code into a personal tutor** for the 6-block Vibe Coding course (programming with AI). It's for a beginner taking the course at home, lecture by lecture, with her husband, who takes the course live on Wednesdays.

## How it works
- `CLAUDE.md` tells Claude to act as her tutor. The first time, it interviews her (language, Mac/Windows, experience, goals, pace, budget), then teaches step by step. She types her own prompts; it explains, checks and coaches.
- `lessons/` holds the 6 blocks of the course program, written as lesson plans.
- `class-notes/` is where her husband adds what the instructor actually showed after each class. With "sync" pace, this is also what **unlocks** the next block.
- `homework/` holds the assignments, with checklists (Homework N1 is already in).
- `progress.md` is where the tutor tracks her profile and progress between sessions.
- `projects/` is for her practice projects (each one is its own git repo, ignored here).

## Setup on her MacBook (one time)
1. Install **Claude Code**: open Terminal and run `curl -fsSL https://claude.ai/install.sh | bash`. Then open a **new** Terminal window and check with `claude --version`. She needs a Claude subscription (Pro or higher); she chooses and pays herself on claude.ai.
2. Get this folder, with either:
   - **Git:** `git clone https://github.com/andreimacari/pcalude-training.git vibe-course` (Mac asks to install developer tools the first time: accept); or
   - **ZIP:** on the GitHub page → **Code** → **Download ZIP**, then unzip it.
3. Start the course:
   ```
   cd vibe-course
   claude
   ```
   and type: **«Привет, давай начнём курс»** / **"Hi, let's start the course"**. The tutor takes it from there.

(Block 1 of the course then installs the rest: Cursor, Node.js, Git, etc., with the tutor's help.)

## For the helper (after each Wednesday class)
In this folder, run `claude` and say:
- **"Add class notes for block 2"**, then paste or dictate what the instructor showed, the prompts, and the homework. This creates `class-notes/block-2.md` and unlocks Block 2 for her.
- **"Add homework"** + the text creates a checklist in `homework/`.
- **"Status report"** gives a short summary of her progress and what to help with.
- **"Unlock block N"** opens a block manually.

Then commit and push, so she gets the update with `git pull` (or by downloading the ZIP again):
```
git add -A
git commit -m "Class notes block N"
git push
```
Her progress lives only in her copy (`progress.md`). **This repository is public, so she should not push her `progress.md`** (it contains her personal profile). To get your updates she runs `git pull`. If git complains about her local changes, she runs `git stash`, then `git pull`, then `git stash pop`.

## Privacy
- **This repository is public.** Never commit personal data or secrets to it: no filled-in `progress.md`, no keys, no passwords.
- No passwords, API keys or tokens ever go into these files or into the chat. The tutor is instructed to refuse them and to explain where they belong (`.env.local` and the hosting provider's settings).
