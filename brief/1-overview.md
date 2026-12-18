# 1. Overview

Part 1 of 3, about 10 minutes.

## The short version

AI agents call tools: they look up a customer, create a ticket, search documents. You're building the **gateway** that sits between the agents and those tools, so every tool call goes through your service first. It checks that the call is allowed, makes sure it never runs twice, retries it when the tool fails, and records it in an audit log that shows if anyone has tampered with it.

There's no UI. All of the work is backend, and what we care about most is **correctness under pressure**: many requests arriving at once, a slow or broken tool, hostile input and output, and a crash partway through a call.

```
                 ┌─────────────┐
   Agents ──────►│ YOUR GATEWAY├──────►  Tools
                 └──────┬──────┘        (small stub HTTP
                        │                services you write)
                        ▼
                     Postgres
              (state + audit log)
```

For every call, your gateway:

- checks the input against the tool's JSON Schema
- runs **safety filters** on the input, such as size limits, blocking internal URLs and spotting injection
- checks that the agent may use the tool and is under its rate limit
- checks that the tool isn't overloaded or failing, using a concurrency cap and a circuit breaker
- makes sure the same call never runs twice
- calls the tool, retrying when it fails
- runs **safety filters** on the output, such as masking personal data and flagging prompt injection
- writes an audit record that shows if anyone later edits or deletes it

You decide the order.

Beyond that come background calls with webhooks, human approval for risky tools, tool credentials, an audit log that scales, and a performance target.

**In numbers:** 13 features worth 100 points, in about 3½ hours of build time. Points count only for features a test proves. Nobody is expected to reach 100, and that's on purpose. The build spec has the points table.

## You work alone

You build everything: the gateway, its database, the **stub tools** it calls, its tests, your load and performance tests, the design note and the README. [`2-build-spec.md`](2-build-spec.md) lists the five stub tools you need.

We're on the call with you the whole time. Ask us anything in the Meet chat. [`3-session.md`](3-session.md) explains how that works.

## Schedule

Times are from the moment the call starts.

| Time | What happens | What you hand over |
|---|---|---|
| T+0:00 | Kickoff, 5 minutes. Then read the brief and post questions in the chat. | |
| T+0:45 | **Design note due.** Short walk-through on screen share. | `docs/DESIGN.md`, committed |
| T+0:55 onward | Build, committing small and often | |
| T+1:15 | **API reference due** | `docs/API.md`, committed |
| ~T+1:45 | **Change request.** We post a new requirement in the chat. | Your plan in the chat, then the code |
| ~T+2:30 | Quick check-in: share your screen and show where you are, 5 minutes | |
| T+3:15 | **Stop building.** Push, finish the README and `docs/` | Repo pushed |
| T+3:25 | **Demo**, 10 minutes. Show how far you got and your points total. | Running system |
| T+3:35 | **Live session**, 25–30 minutes, no AI tools. We talk through your code and you make one small change live. | |

Total: about 4 hours.

## Tech stack

You start from an empty repo. Our suggested stack is **Python, FastAPI, Postgres and Docker Compose**, with Redis optional. If you're stronger in Java or Node, use that instead and tell us at kickoff. The requirements stay the same.

Add any library you like, as long as you can explain why you picked it. The only fixed requirement is that one command starts your gateway, Postgres and your stub tools.

## Rules

- **Use AI as much as you like.** Writing all the code with Claude Code or a similar tool is fine, and we expect it. What we're testing is how you direct it, check it and catch its mistakes. **You own whether the code is correct**, not the AI.
- **Keep an AI log** in `docs/AI-LOG.md`: each time the AI got something wrong, write down how you caught it and what you changed. A few honest entries tell us more than a long list.
- **Prove it.** A feature counts only when a test shows it works. Untested code counts as not done, however much of it there is.
- **The live session has no AI.** You'll explain and change your own code without it, so understand everything you commit.
- **Commit early and often.** We read your git history. Twenty small commits tell us more than one big push at the end. Push at least every 30 minutes so we can follow along.
- **Cutting scope is fine if you say so.** Short on time? Drop something on purpose and write down what you dropped and why. That counts in your favour; running out of time without saying anything doesn't.
- **Where the spec is vague, that's deliberate.** Make a decision, write it in `docs/DESIGN.md` and keep going. If you're truly blocked, ask in the chat.

## What you hand in at the end

There's no fixed finish line. We want to see how far you get, and how well it works.

1. Your repo, pushed, with its full git history.
2. One command starts your gateway, Postgres and your stub tools.
3. One command runs your tests, and they pass.
4. `docs/DESIGN.md`: your design note, updated with anything that changed, plus a list of which features you think you've proven.
5. `docs/API.md`: your gateway's endpoints, clear enough for us to run our checks from it.
6. `docs/AI-LOG.md`: where the AI went wrong and how you caught it.
7. `README.md` with the sections it asks for, including **"What I'd do before production"**.

## What we look at

We'd rather be open about it:

- **Proof over features:** how much is *proven* to work, not how much code exists.
- **Correctness:** does it hold up with 50 requests at once, against hostile input, and after a crash?
- **How you work with AI:** what you caught, what you changed, and whether the code you shipped is code you understand.
- **Decisions:** can you explain why you built it this way and what you traded off?
- **Communication:** how clear your questions in the chat were, how you handled the change request, and how clearly you explain your work at the check-ins.
- **Ownership:** in the live session, can you change your own code with confidence?

Next: [`2-build-spec.md`](2-build-spec.md).
