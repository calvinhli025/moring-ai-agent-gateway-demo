# AI log

Fill this in as you go, not at the end. Short entries are fine.

We're not counting how often you used AI. We want to see that you checked its work.

---

## Entry 1

**What I asked for**

A design for the tamper-evident audit chain.

**What it got wrong**

It numbered audit records with `bigserial` and treated a gap in `seq` as a deleted record. Postgres sequences skip a number whenever a transaction rolls back, so `/audit/verify` would report tampering on an untouched database.

**How I caught it**

Reviewing the design against the spec, I flagged that Postgres sequences skip numbers when a transaction rolls back. I confirmed it in the Postgres docs on sequences before changing anything.

**What I changed**

`seq = last_seq + 1` is assigned under the same advisory lock that serializes appends, so a rolled-back append leaves no gap.

---

## Entry 2

**What I asked for**

The admission protocol: claim the idempotency key and check the rate limit in one transaction.

**What it got wrong**

It claimed that a duplicate INSERT blocked on the unique index "always conflicts". Under READ COMMITTED, if the first transaction rolls back (for example on a 429), the blocked insert succeeds and that request becomes the owner.

**How I caught it**

I flagged it when I reviewed the final admission protocol, and confirmed it in the Postgres docs on unique-index checks and INSERT ON CONFLICT.

**What I changed**

The code branches only on what `RETURNING` gives back: no row means a fresh SELECT to read the winner. A test for the rollback case is planned.

---

## Entry 3

**What I asked for**

Crash safety with "the tool never runs twice", together with retries on timeouts.

**What it got wrong**

It promised at-most-once execution while also retrying timeouts. A tool can finish its work and then lose the reply, so the retry runs it again. Its first fix, counting distinct call IDs, missed a retry that overlaps a still-running attempt.

**How I caught it**

I challenged the design with a concrete timeline: delete starts, the gateway times out at 2 s, the retry arrives at 2.1 s, the first run finishes at 3 s, and the delete runs twice with one call ID.

**What I changed**

Each tool now has a `dedupes_call_id` flag. A 5xx, timeout or dropped connection is retried only when the tool is read-only or dedupes, since any of them can follow work the tool already did. Stubs mark each call ID `in_progress` before acting and count actual `effects`; the planned tests assert `effects == 1`. Calls left running by a crash are still failed rather than resent.

---

## Entry 4

**What I asked for**

The idempotency fingerprint, which detects the same key being reused with different input.

**What it got wrong**

The fingerprint covered only the input, not the tool. The same key and input sent to a different tool would replay the first tool's result. Its fix then hashed `tool + input` as plain concatenation, so `t1` with input `2` collides with `t` with input `12`.

**How I caught it**

Reviewing the data model, I noticed the unique key is per agent but the fingerprint ignored the tool. When I reviewed the fix, I tried the collision case.

**What I changed**

Fingerprint = HMAC of the canonical JSON `[tool, input]`. That's unambiguous, and it avoids storing a plain hash of input that may hold personal data.

---

## Entry 5

**What I asked for**

The order of checks, and where the idempotency lookup goes.

**What it got wrong**

It put the key lookup after the input filters, and argued for keeping it there because schemas don't change. The URL guard resolves DNS, which can fail on a replay.

**How I caught it**

I pushed back with a concrete case. Call 1 with `https://example.org` succeeds. On the replay 30 s later, DNS times out, and the fail-closed URL guard returns 400 instead of the stored 200, which breaks check 2.

**What I changed**

A read-only key lookup now runs after the schema check and before the input filters, so a replay never re-runs DNS-dependent checks.

---

## Entry 6

**What I asked for**

When the tool is busy or the circuit is open, release the idempotency key so the agent can retry with the same key.

**What it got wrong**

It took three attempts:
- First it deleted the already-visible claim, which stranded duplicates waiting on it.
- Next it reserved the slot before the claim. Two simultaneous copies of the same call could then get 503 and 200.
- That same version also ran the slot check before the rate limit, so 50 simultaneous calls would get 503s instead of the required 429s (check 1).

**How I caught it**

I reviewed each revision against the spec's checks and walked through two-request timelines, rather than accepting the first fix.

**What I changed**

One admission transaction: claim, then rate limit, then breaker, then slot. Any rejection rolls back before the claim becomes visible to anyone. A blocked duplicate waits on the unique index: it replays the result if the first call commits, or becomes the owner if the first rolls back.

---

## Decisions I made myself

- Calls left running by a crash are failed, not resent. Resending is safe for tools that dedupe, but failing keeps startup recovery to one UPDATE, and check 5 only needs a final state with no double run.
- A busy or circuit-open rejection releases the idempotency key, so agents retry with the same key. Nothing ran, so nothing can run twice.
- Destructive tools follow the same retry rule as every other tool: a write is retried only when the tool dedupes on `X-Call-Id` (all stubs do), while reads are always retried. No special no-retry rule.
- Untrusted output is blocked, not just flagged: a wrong shape or an injection phrase never reaches the agent, at the cost of some false positives.
