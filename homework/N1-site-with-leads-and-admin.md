# Homework N1 — Website with a lead form and an admin panel
**Given:** after class 1 (her husband's Wednesday class). It uses skills from Blocks 2–3 (website, database, deployment). Work on it step by step as those blocks are covered; the tutor helps her learn each missing piece just-in-time.
**Her husband's own solution** (for reference only; she builds her own): a dealer landing page on Vercel with Supabase, an admin panel and Telegram alerts.

## The task (summary)
Build a website where a customer leaves a request (lead). The owner sees and handles the requests in a private admin panel and gets a Telegram message about each new one immediately.

- **Website:** any (her business, a fictional project, or her Block 2 landing page). Public link on **Vercel**, looks good on a phone.
- **Form:** at least **name, phone, comment**. After sending, the customer sees a confirmation. Empty or invalid requests can't be sent.
- **Database:** all requests stored in **Supabase**, each with a **creation date** and a **status**: «новая / в работе / закрыта» (new / in progress / closed).
- **Admin panel:** a separate section behind a **login**; without logging in, nobody sees any requests. List of requests, **newest first**. She can open a request and **change its status**, and **filter by status**.
- **Telegram:** right after a new request, the owner gets a message with **all the data**. It must work on the deployed site (Vercel), not just locally.
- **Security:** keys and tokens (Supabase, Telegram bot) live only in **Vercel settings** (and `.env.local` locally). None in the code or on GitHub.

## What to submit
- The link to the site.
- Screenshots proving a test request arrived: the **same** request shown in Telegram **and** in the admin panel (name and time must match).
- A couple of sentences on what was hardest.
- Optional bonus (doesn't affect the grade): the school's MCP, which she doesn't have access to, so she skips it, or connects another MCP and screenshots the agent's answer.

## Suggested build order (one stage per session)
1. A page with the form (validation + confirmation), local.
2. A Supabase project + `leads` table (id, created_at, name, phone, comment, status default 'new'); the form saves into it through the server. RLS on.
3. Admin: Supabase Auth login (email + password; she creates the admin user herself in the Supabase dashboard), list newest first, status dropdown, filter.
4. Telegram bot via @BotFather; send a message after each saved request (token + chat id in `.env.local`).
5. Git + GitHub (check `git status`: no `.env*` files!), Vercel deploy, add all keys in Vercel → Settings → Environment Variables, redeploy.
6. End-to-end test on the live site, then screenshots.

## Checklist (tick only with evidence)
| # | Point | Evidence (screenshot) | Done |
|---|---|---|---|
| 1 | Deployed on Vercel, form works, mobile OK, empty form shows an error, confirmation after send | phone view; empty-form error; confirmation | ☐ |
| 2 | Requests saved in Supabase with date + status | Supabase Table Editor with the row | ☐ |
| 3 | Admin: login, list newest first, status change, filter; incognito shows nothing | login page in incognito; list; status change + filter | ☐ |
| 4 | Telegram message with all data, from the live site | Telegram message + the same request in admin (same name and time) | ☐ |
| 5 | No keys in code or on GitHub; keys in Vercel settings | Vercel env vars (values hidden); GitHub search shows no keys | ☐ |

## Comment drafts
The tutor writes one short comment per point **in her language**, describing what she actually built. Never paste key values into comments: a screenshot with hidden values is enough.
