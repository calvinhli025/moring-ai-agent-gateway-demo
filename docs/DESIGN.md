# Design note

Python 3.12, FastAPI, asyncpg (raw SQL), Postgres 16, httpx, jsonschema. Docker Compose runs `db`, `gateway` and `tools` (one app serving the five stubs plus an always-OK `echo`). **One gateway process, one uvicorn worker**: the in-memory parts below rely on that.

## 1. Data model

- `tools`: `name` PK, `url`, `input_schema`, `output_schema`, `risk` (read|write|destructive), `max_concurrency`, `timeout_ms`, `dedupes_call_id` (bool), `filters` (ordered names; unknown names rejected at registration).
- `permissions`: PK `(agent_id, tool_name)`, from a seed file.
- `rate_counters`: PK `(agent_id, tool_name, window_start)`, `count`.
- `calls`: `id`, `agent_id`, `tool_name`, `idempotency_key`, `fingerprint`, `status`, `attempts`, `response_status`, `response_body` **bytea**, `approval_expires_at`. **UNIQUE `(agent_id, idempotency_key)`**.
- `audit_log`: `seq` PK (assigned, not `bigserial`), `call_id`, `event`, `agent_id`, `tool_name`, masked `input`/`output`, `outcome`, `attempts`, `filter_events`, `started_at`/`finished_at` `timestamptz(6)`, `prev_hash` NOT NULL **UNIQUE**, `hash`. `audit_head`: `last_seq`, `last_hash`, HMAC over both.

## 2. Rate limit

- Fixed 60 s window, one statement: `INSERT … ON CONFLICT (agent_id, tool_name, window_start) DO UPDATE SET count = rate_counters.count + 1 WHERE rate_counters.count < $limit RETURNING count`. No row → 429.
- Exact: the row lock serializes concurrent upserts. Survives restarts: it's in Postgres.
- Runs inside the admission transaction (§7), so a replay never uses quota, and any rejection rolls the count back.
- Trade-off: up to 2× the limit across a window boundary. Sliding log noted, not built.

## 3. No double runs

- Every call needs an `Idempotency-Key` (400 if missing), scoped per agent. Fingerprint = HMAC of canonical JSON `[tool, input]`. Same key, different fingerprint → 409.
- **Claim** = `INSERT … ON CONFLICT DO NOTHING RETURNING id`. Branch only on `RETURNING`: a row means we own the call. No row means a fresh `SELECT` of the winner, then replay or wait. A blocked duplicate insert *succeeds* if the first transaction rolled back, so it becomes the owner.
- **Duplicate while running:** polls the row (no transaction held) until it's final. Its wait allows for the call deadline plus finalization. It replays the exact bytes the first caller received, after the output filters. A duplicate of a `queued` or `awaiting_approval` call gets 202 with the call ID immediately.
- **States:** `running → succeeded | failed`. Async: `queued → running`. Destructive: `awaiting_approval → queued | rejected | expired`.
- **Busy or circuit-open at admission:** the transaction rolls back, so the key stays free for the agent to retry. Quota isn't used either (same rollback). Once an attempt has been sent, the key stays bound.
- **Crash:** at startup every `running` row is an orphan (one process). It's marked `failed` / `interrupted_outcome_unknown`, audited, and never re-run. `queued` and `awaiting_approval` rows are untouched. Whenever an async call reaches a final state, crash recovery included, the same transaction inserts its webhook delivery, so the agent still hears about it. Resending would be safe for tools with `dedupes_call_id`; it isn't built, to keep startup recovery to one UPDATE. Finalize is `UPDATE … WHERE status='running'`, and the loser returns the stored outcome.
- **Retries:** a 5xx is retried for every tool. A timeout or dropped connection is retried only when `dedupes_call_id` is true, because the tool may have done the work. Every attempt sends the same `X-Call-Id`. All our stubs dedupe (`in_progress`/`done` per ID, destructive included) and count `effects`; tests assert `effects == 1`.

## 4. Audit chain

- One record per call, in the same transaction as its final state. Rejections are audited in their own transaction.
- `hash = HMAC-SHA256(AUDIT_KEY, prev_hash ‖ canonical(record))`. Canonical form: timestamps as UTC ISO with microseconds; JSON with sorted keys and compact separators, rebuilt from the stored columns. `AUDIT_KEY` comes from the environment.
- No forks: append under `pg_advisory_xact_lock`, `seq = last_seq + 1`, and `audit_head` updated in the same transaction. `bigserial` would leave gaps on rollback that look like deletions. Genesis `prev_hash` is a fixed constant, and UNIQUE(`prev_hash`) is the backstop.
- `/audit/verify` does a full walk in one `REPEATABLE READ` snapshot and returns `ok`, `edited` (hash mismatch), `deleted` (seq gap or link mismatch) or `truncated` (head mismatch). Limit: restoring an old head together with an old chain needs an external anchor.
- Personal data: the audit writer **always** masks emails and phone numbers, whatever the tool's filter settings. Fingerprints are HMACs, never plain hashes.
- Cost: rejections take the same audit lock, so a burst of 429s serializes on it.

## 5. Concurrency

- **Per-tool slot counter** in memory. Taking a slot is a check-and-decrement with no `await` in between. It's released in `finally` on every exit. Full → 503 `tool_busy`, no queue.
- The admission slot passes to attempt 1. Retries give it up during backoff and take a new one. No slot on a retry counts as a failed attempt, but not toward the breaker.
- **Breaker** per tool: 5 consecutive failed attempts → open → 503 `circuit_open` without calling the tool. After the cooldown, exactly one probe is granted right before dispatch: success closes the breaker, failure reopens it. Successes are ignored while it's open.
- A crash frees all slots, since they're in memory. Limits: N replicas would mean N × the cap. A gateway timeout doesn't stop work at the tool. On disconnect, a stub cancels if it hasn't done the work and clears `in_progress`, so a retry runs fresh; finished work keeps its stored result. A retry that still finds `in_progress` waits for that run and returns its result (not a 503, which would count toward the breaker). Tests measure the peak at the stub.

## 6. Safety filters

- A filter has `name`, `stage` and `run(ctx) → Allow | Modify(new, reason) | Block(reason)`. A registry maps names to filters, and `tools.filters` picks them per tool. Adding one = a class plus a registry line.
- Fail closed: any error anywhere in the pipeline denies the call. An output-filter error after the tool ran ends the call `failed` / `output_filter_error` (502). That response is stored and replayed, and the audit record says the tool ran but its output was withheld. Every block or change is audited with the filter's name and reason.
- Untrusted output **blocks** (502 `untrusted_output`) on the wrong shape, oversize output or an injection phrase.
- Size and depth: counted on the streamed body before parsing (413). Tool output is size-capped while it streams in.

| Filter | Misses |
|---|---|
| URL guard (nested fields, http/https only, every resolved address public, IPv6) | DNS rebinding after our check; redirects the tool follows |
| Injection | Encoded or novel payloads; false positives on normal text |
| PII mask (emails, phones) | Names, addresses, unusual number formats |
| Untrusted output (schema, size, phrase list), blocks | Paraphrased instructions; blocks legitimate text containing a phrase |

## 7. Order of checks

1. Size and depth → 413
2. `X-Agent-Id` → 401
3. Permission → 403. This runs before the existence check, so an agent can't learn which tools exist.
4. Tool exists → 404
5. Schema → 422, naming the field
6. Key: missing → 400. Lookup: mismatch → 409, or replay/wait. This sits before the filters so a DNS blip can't turn a replay into a 400.
7. Input filters → 400
8. **One transaction:** claim → rate (429) → breaker (503) → slot (503). Any rejection rolls back. Async calls commit as `queued` and destructive calls as `awaiting_approval`; neither takes a slot.
9. Attempts: probe or breaker check, slot, HTTP with `X-Call-Id` and a deadline. Retry 5xx always, and timeouts or dropped connections only for tools with `dedupes_call_id`, with exponential backoff and jitter, up to `MAX_ATTEMPTS` within `CALL_DEADLINE`. A tool 4xx isn't retried. All attempts exhausted → 502.
10. Output filters
11. Finalize + audit

## 8. Features 9–13

- **9:** `mode='async'` and `webhook_url` (URL-guarded) on `calls`. Calls start `queued`; a worker runs them when a slot is free. A `webhook_deliveries` table keeps a stable delivery ID; bodies are HMAC-signed and retried with backoff.
- **10:** `awaiting_approval` with an expiry. A different agent approves (self-approval → 403), which moves the call to `queued`; the worker runs it and the agent polls `GET /calls/{id}`. A sweeper expires late calls. Everything audited.
- **11:** `tool_credentials` versions, Fernet-encrypted. Each call reads one version at its start, so a rotation never cuts a running call.
- **12:** Keyset pages on `seq`. The signed head catches a cut tail. Opt-in fast verify from signed checkpoints.
- **13:** Load script against `echo`. Expected bottleneck: the serialized audit append.

**Order after 1–6:** 8 → 7 → 12 (tail detection) → 11 → 10 → 9 → 13. Feature 10 brings in the minimal `queued` worker (`FOR UPDATE SKIP LOCKED`); feature 9 adds webhooks on top.

## 9. Not building

Real auth (the `X-Agent-Id` header is trusted, as the spec allows), several replicas or Redis, LLM agents (tests act as agents), sliding-window rate limit, DNS pinning.

## Changes during the day

- A busy or circuit-open rejection releases the key (and the quota).
- Timeouts are retried only for tools that dedupe on `X-Call-Id`. All stubs do, destructive included.
- Calls left running by a crash are failed, not resent.
- Untrusted output blocks rather than flags.

## What I've proven

_At the end: each feature, its points, and the test that proves it._
