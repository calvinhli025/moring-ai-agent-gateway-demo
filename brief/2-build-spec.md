# 2. Build spec

Part 2 of 3, about 15 minutes.

This file says **what** the service must do. **How** it does it is up to you, and that's the part we're testing. When something isn't specified, decide, write the decision in `docs/DESIGN.md` and keep going.

## Words used in this spec

| Word | Meaning |
|---|---|
| **Agent** | A caller of your gateway, identified by an `agent_id`. A header is enough; you don't need real authentication. |
| **Tool** | An HTTP service your gateway calls on an agent's behalf. You write five small stub tools yourself. |
| **Call** | One request from an agent to run one tool with some input. |
| **Idempotency key** | A unique string the agent sends with a call. Same key, same call. |

## Scope and points

There are **13 features worth 100 points**. That's far more than one person can finish in one session, **on purpose**. We want to see how far you get, and how well it works.

| # | Feature | Points |
|---|---|---|
| 1 | Tool registry | 4 |
| 2 | Policy engine | 10 |
| 3 | Idempotency | 10 |
| 4 | Retries | 6 |
| 5 | Crash safety | 10 |
| 6 | Tamper-evident audit log | 10 |
| 7 | Concurrency controls | 10 |
| 8 | Safety filters | 12 |
| 9 | Background calls and webhooks | 8 |
| 10 | Human approval for risky tools | 5 |
| 11 | Tool credentials | 5 |
| 12 | Audit log at scale | 5 |
| 13 | Performance target | 5 |
| | **Total** | **100** |

- **Points count only when a test proves the feature.** A feature with no test showing it works, or one you can't explain, scores zero. Partly working features get partial points.
- **Features 1–6 (50 points) come first.** They're the foundation everything else stands on.
- After that, pick the order yourself and write down why in `docs/DESIGN.md`.
- **Nobody is expected to reach 100.** Sixty proven points beat ninety untested ones.

## The features

### 1. Tool registry

- Register a tool with a **name**, the **URL** your gateway calls, and a **JSON Schema** for its input.
- Reject any call whose input doesn't match the schema, without calling the tool. Return a clear 4xx that says which field is wrong.
- List the registered tools.

### 2. Policy engine

- **Permissions:** each agent has a list of tools it may call. Reject anything else with a 403.
- **Rate limit:** at most **10 calls per minute per agent per tool**. Reject extra calls with a 429.
- The rate limit must stay exact when many requests arrive at the same moment, and it must still be right after the gateway restarts.
- You choose the window type (fixed, sliding or token bucket) and say why.
- How policies get set up, through an endpoint or a seed file, is your call.

### 3. Idempotency

- When a call arrives with an idempotency key you've already seen, return the **original result** and **don't run the tool again**.
- That must hold when the duplicate arrives after the first call finished, and **while the first call is still running**.
- Decide what happens when the same key comes back with *different* input, and write the decision down.

### 4. Retries

- When a tool fails (5xx, timeout or connection error), retry with **exponential backoff**: a growing wait between tries.
- After **N** failed attempts (you pick N and make it configurable), mark the call **failed** and tell the agent.
- Don't retry errors a retry won't fix, such as a 4xx from the tool.
- Every tool call needs a **timeout**, so a slow tool can't hang your gateway.

### 5. Crash safety

- Every call moves through clear states, for example `pending → running → succeeded | failed`. You define the exact states.
- If the gateway **crashes partway through a call** and restarts, the call must still reach a final state, and it must **not run twice** unless you decided that on purpose.
- Write down what your gateway does with a call stuck in `running` after a crash, and why. There's no single right answer; we want your reasoning.

### 6. Tamper-evident audit log

- Write an audit record for every call: who called, which tool, the input, the outcome, timestamps and the attempt count.
- Chain the records, so each one stores a hash of the record before it.
- **`GET /audit/verify`** walks the chain and reports `ok` if nothing has changed, or which record is broken if any record was **edited** or **deleted** directly in the database.
- Many requests write to the chain at the same time. Make sure two records can never claim the same previous record.
- One of the mock tools returns fake personal data (names, emails, phone numbers). Decide what goes into the audit log in that case and write the decision down.

### 7. Concurrency controls

The rate limit caps calls **per minute**. These controls cap calls **running at the same time**, and protect the gateway when a tool is slow or broken.

- **Per-tool cap:** each tool has a maximum number of calls in flight, for example 5. When it's full, reject the extra call with a 503, or queue it for a short time. Choose one and say why.
- **A crash must not leak slots.** If the gateway crashes while a call holds a slot, that slot must not stay taken after the restart.
- **Circuit breaker:** when a tool keeps failing, stop calling it for a cooldown period and reject calls straight away. After the cooldown, let one test call through. If it succeeds, go back to normal.
- **Retries count too.** A retry uses a slot and respects the circuit breaker, just like a first attempt.

### 8. Safety filters

Agents and tools can't be trusted. Every call passes through **filters**: some check the input before the tool is called, and some check the output before it goes back to the agent. Each filter maps to a risk from the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) or the [OWASP API Security Top 10](https://owasp.org/API-Security/).

| Filter | When | What it does | OWASP risk |
|---|---|---|---|
| **Size limit** | Before the call | Rejects bodies that are too big or nested too deep, before doing any other work | Unbounded resource consumption |
| **URL guard** | Before the call | When an input holds a URL, blocks internal addresses: localhost, private networks, cloud metadata addresses and non-web schemes | Server-side request forgery (SSRF) |
| **Injection check** | Before the call | Flags or blocks inputs with path traversal, shell or SQL injection patterns | Injection |
| **Personal-data masking** | After the call | Masks emails and phone numbers in the result **and** in the audit log | Sensitive information disclosure |
| **Untrusted output** | After the call | Checks the tool's output against an expected shape and size, and flags text such as "ignore previous instructions" | Prompt injection, unsafe consumption of APIs |

Rules for the filters as a group:

- **Configurable per tool:** each tool says which filters apply to it. Changing that shouldn't need a code change.
- **Fail closed:** if a filter errors, the call is denied, not allowed through.
- **Audited:** every block or change a filter makes goes into the audit log, with the filter's name and the reason.
- **Easy to add to:** adding a new filter should be a small, contained change. In the live session we'll ask you to add one.
- **Be honest about the limits:** pattern-matching filters are easy to get around. Note what each one misses.

### 9. Async calls and webhooks

Some tool calls take minutes. Agents shouldn't have to wait on an open connection.

- An agent can submit a call and get a **call ID back straight away**. The call runs in the background.
- The agent can **poll** for the result, **or** give a **webhook URL** and have the result sent to it.
- **Webhooks are signed**, so the receiver can check the message really came from your gateway.
- **Webhooks are retried** with backoff until the receiver confirms it got them. The receiver may get the same webhook twice, so each delivery carries an ID it can use to spot duplicates.
- If the gateway crashes, background calls and pending webhooks **pick up again** after the restart, without running a tool twice.
- Webhook URLs go through the URL guard (feature 8). An agent mustn't be able to point a webhook at an internal address.

### 10. Human approval for risky tools

- Each tool has a risk level: **read**, **write** or **destructive**.
- A call to a destructive tool doesn't run straight away. It waits **pending approval** until a person approves or rejects it through an endpoint.
- An approval **expires** after a set time. A call nobody approves in time is rejected.
- The agent that made the call can't approve it.
- Every approval, rejection and expiry goes in the audit log.

### 11. Tool credentials

Real tools need API keys. Agents must never see them.

- The gateway stores a **credential for each tool** and attaches it when it calls the tool.
- Credentials are **encrypted** in the database.
- A credential **never** shows up in a response, a log line, the audit log or an error message. Test this.
- A credential can be **replaced without downtime**: calls already running finish with the old one, and new calls use the new one.

### 12. Audit log at scale

- **Page-by-page reading:** list audit records with filters (agent, tool, time range), a page at a time. Pages must stay stable while new records are being written.
- **Deleting the newest records:** a hash chain catches an edited or deleted record in the middle, but not one deleted from the end. Make `/audit/verify` catch that too.
- **Fast verification:** with a million audit records, verification shouldn't have to re-read the whole log every time. Explain how you make it fast.

### 13. Performance target

- Against a tool that answers instantly, the gateway handles **200 calls a second for 5 minutes** on your laptop, with all checks switched on.
- The **time your gateway adds**, not counting the tool's own time, stays under **50 ms for 95% of calls**.
- No errors, and memory stays flat over the 5 minutes.
- Put your measured numbers in your README: what you measured, how, and the first thing that slowed down. Honest numbers that miss the target beat made-up numbers that hit it.

## Basics every service needs

- **Structured logs** in JSON, with a **request ID** that follows a call from start to finish.
- **Latency per tool.** A metrics endpoint or a log line is enough; no dashboard.
- **A health endpoint.**
- **Configuration through environment variables:** retry count, timeouts, rate limit, database address.

## API

You design the API. Only two endpoints are fixed:

- `GET /health`
- `GET /audit/verify`

Everything else is yours: paths, request and response shapes, status codes, and whether a call returns its result straight away or returns a call ID to poll.

Write it down in `docs/API.md` by **T+1:15**. We run our checks from that file, so it has to be clear enough to use without asking you. It covers:

- how an agent identifies itself
- how idempotency keys are sent
- the status code and error shape for every case: success, bad input, 403, 429, tool busy or circuit open, blocked by a filter, failed after retries
- **the tool contract:** the request your gateway sends each tool, and the response it expects back
- the main gateway endpoints, with one example request each

Short is fine. Update it when something changes, and note the change in its changelog.

## Stub tools

You write five small HTTP services for your gateway to call. Keep them tiny: a few lines each is enough. They're how you prove your gateway works, so they earn no points of their own.

| Tool | Behaviour | What it tests |
|---|---|---|
| **Slow tool** | Takes a long, variable time to answer, say 1–10 s | Timeouts, the concurrency cap |
| **Flaky tool** | Fails about 30% of the time with a 5xx or a dropped connection | Retries, the circuit breaker |
| **Personal-data tool** | Returns fake personal data: names, emails, phone numbers | Personal-data masking |
| **Hostile tool** | Takes a URL as input. Sometimes returns injected instructions, oversized output or wrongly shaped output. | URL guard, untrusted-output filter |
| **Destructive tool** | Pretends to delete a record | Human approval |

**Think about what you need from the tools to prove your gateway works.** For example: how will you show a tool ran only once, show the concurrency cap held, or force the circuit breaker to open? Make the tools report or allow whatever your tests need, such as a call counter, a peak in-flight count, or a switch to set the failure rate.

Start them with the same command as the gateway, or run them in-process inside your tests. Your choice; say which in your README.

Use only fake data. Don't put real names, emails or phone numbers in the stubs.

## How we'll check it

We run these checks during integration and the demo. Your own tests should cover the ones marked ✅.

| # | Check | Pass looks like |
|---|---|---|
| 1 ✅ | Send 50 calls at the same moment for one agent and one tool | Exactly 10 get through and 40 get a 429. Use a tool that always succeeds, so only the rate limit decides. |
| 2 ✅ | Send the same idempotency key twice: once while the first call is running, once after it finished | The tool runs once, and every response matches |
| 3 ✅ | Call the tool that fails about 30% of the time, many times | Retries happen with backoff. Every call ends as succeeded or failed; none stay stuck. |
| 4 | Call the slow tool | The timeout fires and the gateway keeps answering other requests |
| 5 | Kill the gateway partway through a call, then restart it | The call reaches a final state and doesn't run twice |
| 6 ✅ | Edit one audit row directly in Postgres, then call `/audit/verify` | It reports the edited record |
| 7 ✅ | Delete one audit row directly in Postgres, then call `/audit/verify` | It reports the gap |
| 8 ✅ | Send input that fails the schema | A 4xx, and the tool is never called |
| 9 | Call a tool the agent isn't allowed to use | A 403 |
| 10 ✅ | Send 20 slow calls at once to a tool capped at 5 | The tool never handles more than 5 at a time |
| 11 ✅ | Make the flaky tool fail every time, then keep calling it | The circuit opens and calls are rejected without reaching the tool. Once the tool recovers and the cooldown passes, calls get through again. |
| 12 ✅ | Pass an internal address (localhost, a private IP, the cloud metadata address) as a URL input | Blocked, and the tool is never called |
| 13 ✅ | Call the personal-data tool | Emails and phone numbers are masked in the response and in the audit log |
| 14 | Have the hostile tool return injected instructions or wrongly shaped output | Flagged or blocked, and recorded in the audit log |
| 15 | Send a very large or very deeply nested body | Rejected quickly, and the gateway stays healthy |
| 16 ✅ | Submit a background call with a webhook, kill the gateway while it's running, then restart | The tool runs once, and the webhook arrives at least once with the same delivery ID every time |
| 17 ✅ | Change one byte of a webhook body, then check its signature with your test receiver | The signature check fails |
| 18 ✅ | Call a destructive tool, then try to approve it as the same agent, and let another call expire | Self-approval is refused, the expired call is rejected, and both are audited |
| 19 ✅ | Search every response, log line and audit row for a tool's credential | It never appears |
| 20 ✅ | Delete the newest three audit records, then call `/audit/verify` | It reports the missing records |
| 21 | Page through the audit log while new calls are being written | No record is skipped or shown twice |
| 22 | Run the performance test | Numbers as described in feature 13, reported honestly in the README |

**How we score this:** a feature earns its points when a test proves it, the test really runs, and you can explain it. Code with no proof scores zero.

We run these against your gateway and your stub tools, using your `docs/API.md`. Write your own load tests too, such as the 50-at-once and performance tests.

With the time you have, you won't cover all 22. Pick the ones that prove your strongest features.

## `docs/DESIGN.md`: due at T+0:45

One page of bullets. The template already has these headings:

1. **Data model:** your tables and their key columns.
2. **Rate limit:** how it stays exact when many requests arrive at once.
3. **No double runs:** how idempotency and crash recovery work together.
4. **Audit chain:** how records link, and how concurrent writes avoid forking the chain.
5. **Concurrency:** how the cap and the circuit breaker work, and how slots free up after a crash.
6. **Safety filters:** where they run, how each tool picks its filters, and what each filter misses.
7. **Order of checks:** the order a call goes through size, schema, filters, permission, rate limit and cap, and why that order.
8. **Features 9–13:** how background calls, approvals and credentials would fit your data model, even if you don't reach them.
9. **Not building:** what you're leaving out, and why.

Update it at the end if anything changed. Changing your mind is fine as long as you say so.

## The change request

Around T+1:45 we post a new requirement in the Meet chat. Expect it to touch your **data model**, not only add an endpoint. Before you write code, take a few minutes to decide how it fits. Ask us anything that's unclear, reply in the chat with your plan, its trade-offs and what you'll cut to make room, then add a short note to `docs/DESIGN.md`.

Next: [`3-session.md`](3-session.md).
