<p align="center"><img src="assets/banner.png" alt="Porta HQ home screen" width="100%"></p>

# Porta HQ

**The internal operating system of [Porta Partners](https://porta.partners), the go-to-market studio for global teams entering LATAM.**

Porta HQ is where the team runs its day to day: every company, contact, deal, task, meeting note and Telegram chat lives in one place, and AI agents work on top of it. The source code is private. This page shows what it does and how much work went into it.

---

## What you can do with it

### Run the pipeline
- Track companies and partners with their logos, vertical tags and the people behind them.
- Move deals through funnels with custom stages, and spot the ones that have been stalled for weeks.
- Keep one list of next steps: tasks and deal next steps are the same thing, so nothing falls between two lists.
- Start every day on a home screen that shows overdue tasks, clients waiting for a reply and deals that stopped moving.

### Work where LATAM business happens: Telegram
- A desktop companion links each person's Telegram chats and groups to the right company in the CRM.
- See which clients wrote and are waiting for an answer, and reply from HQ.
- Get follow-up reminders when a conversation goes quiet.
- Requests spotted in chats turn into tasks once a person confirms them.
- Group members are added as contacts of their company.
- A "Porta" folder in Telegram is built automatically with the active client chats.
- Team summaries are shared per company, while personal chats stay out of everything.

### Keep LinkedIn at the center of every contact
- Every person carries their LinkedIn profile next to email, Telegram, X and phone.
- Prospecting agents research the right people on LinkedIn (country managers, BD, partnerships, events) and load each one with their profile and a way to reach them.
- Duplicates are caught by email, Telegram, X or LinkedIn before a new person is created.

### Put AI agents to work
- AI assistants connect to Porta HQ through 61 tools to read and update companies, contacts, deals, tasks, notes and links.
- Agents prospect new companies and contacts, which wait for a person to approve or discard them before they enter sales.
- Meeting notes flow in every night and become a shared knowledge base the team and its agents can read.
- Agents write the shared Telegram summaries and keep next steps up to date.
- Agents propose, people decide: outgoing messages and new prospects always go through a person, and every change is logged.

### Capture inbound and stay safe
- Sign-ups from the website, the Atlas and the newsletter land as people in the CRM and are matched to their company by their work email.
- Daily backups with a guarded, all-or-nothing restore.

## How it is built

| | |
|---|---|
| Stack | TypeScript, Hono, Cloudflare Workers, D1 (SQLite), Python |
| Security first | Every request authenticated, every input validated, every change written to an append-only audit log |
| Quality | 242 automated tests, type checks and dependency audits on every change, secret scanning before every commit |

## The work so far

| | |
|---|---|
| Built | September to December 2026 |
| Commits | 89 |
| Pull requests | 45 |
| Database migrations | 18 |
| Lines of code | about 16,000 (TypeScript, JavaScript, Python, SQL, CSS) |

---

Porta Partners helps global companies land and grow in LATAM. Learn more at [porta.partners](https://porta.partners).
