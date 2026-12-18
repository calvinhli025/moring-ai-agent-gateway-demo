# Design note

Due T+0:45. One page; bullets are fine. Update it at the end and say where you changed your mind. Copy in any chat answer you relied on.

## 1. Data model

_Your tables and their key columns._

## 2. Rate limit

_How it stays exact when many requests arrive at once. Which window type, and why._

## 3. No double runs

_How idempotency and crash recovery work together. Your call states, and what happens to a call stuck in `running` after a crash._

## 4. Audit chain

_How records link, how concurrent writes avoid forking the chain, and what you store when a tool returns personal data._

## 5. Concurrency

_How the per-tool cap and circuit breaker work, and how slots free up after a crash._

## 6. Safety filters

_Where they run, how each tool picks its filters, what happens if a filter errors, and what each filter misses._

## 7. Order of checks

_The order a call goes through size, schema, filters, permission, rate limit and cap, and why._

## 8. Features 9–13

_How background calls, approvals and credentials would fit your data model, even if you don't reach them._

## 9. Not building

_What you're leaving out, and why._

## Changes during the day

_The change request, answers from the chat that changed a decision, and anything else that changed._

## What I've proven

_At the end: each feature, its points, and the test that proves it._
