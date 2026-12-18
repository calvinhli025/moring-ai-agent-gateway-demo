# Agent Tool Gateway: solo online build

You build a backend service **from scratch**, on your own, in one online session of about 3½–4 hours. We stay on the Google Meet call with you the whole time. There's no starter code. You get this brief, three empty templates, and an empty repo.

**In numbers:** 13 features worth 100 points. Points count only for features a test proves. Nobody is expected to reach 100, and in this time frame that's even more true.

Use AI coding tools as much as you like. We're testing how you direct and check them, and whether what you ship is correct and proven.

## What's in this folder

| File | What it is | Time |
|---|---|---|
| `brief/1-overview.md` | What you're building, the schedule, the rules | 10 min |
| `brief/2-build-spec.md` | What the service must do, and how we'll check it | 15 min |
| `brief/3-session.md` | How the online session works: the call, the chat, check-ins | 5 min |
| `docs/DESIGN.md` | Template for your design note, due at T+0:45 | — |
| `docs/API.md` | Template for your API reference. We use it to run our checks. | — |
| `docs/AI-LOG.md` | Template for your AI log. Fill it in as you go. | — |

Copy the `docs/` folder into your repo and fill the templates in there.

Times are given as **T+h:mm** from the moment we start the call.

## Your first 45 minutes

| Time | Do this |
|---|---|
| T+0:00–0:30 | Read the three brief files in order. Post questions in the Meet chat as they come up. |
| T+0:30–0:45 | Write `docs/DESIGN.md`: one page of bullets, not polished prose. Commit it and say "design in" in the chat. |
| T+0:45 | Short check-in: you walk us through the design note on screen share, 5–10 minutes. |
| After the check-in | Set up the project and build. |

Design first, code second. Don't start the project setup before your design note is in.

## What you need on your machine

- A stable connection, Google Meet in a browser, and a working mic and camera
- Screen sharing allowed for your browser (check this before the session)
- Docker Desktop, running
- Git, and access to the repo we share with you
- Your editor, plus Python 3.11 or later if you want to run code outside Docker
- Your AI coding tool, for example Claude Code. Use it freely, but not in the final live session.

## What your first working setup should have

Before you start on features, get to this point and commit it:

- **One command starts everything:** your gateway, Postgres and your stub tools.
- **A health endpoint**, so you can see it's up.
- **One command runs your tests.**
- **Settings come from environment variables:** database address, timeouts, retry count, rate limit.

Keep this to about 20–30 minutes. Time is tight.

## What you hand in at the end

- Your repo, pushed, with its full git history
- Everything starts with one command
- Tests pass with one command
- `docs/DESIGN.md`, `docs/API.md` and `docs/AI-LOG.md`, filled in
- A `README.md` of your own, with these sections:
  - **How to run**
  - **How to test**
  - **Decisions and trade-offs**
  - **What I cut, and why**
  - **Performance numbers:** what you measured and how (or why you skipped it)
  - **What I'd do before production**

Short bullets are fine for every section.

Start with [`brief/1-overview.md`](brief/1-overview.md).
