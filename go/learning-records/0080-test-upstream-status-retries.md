# Learning Record 0080 — Test an Upstream Status Retry

## Date
2026-12-03

## Lesson
0080 — Test an Upstream Status Retry

## What was taught

- Inject a fake `http.RoundTripper` beneath the real `http.Client`; return a response and `nil` for both 503 and 501 so the adapter must translate the actual status.
- Run a two-row test through the adapter and bounded profile retry wrapper. A 503 followed by a valid 200 yields the profile; a 501 yields its typed error and no retry.
- Record `get`, the first response body's `close`, and the injected `wait`. Compare `get, close, wait, get` against the retry path and `get, close` against the stop path without network or elapsed-time assertions.

## TS → Go comparison

| TypeScript | Go |
|---|---|
| Inject a fetch stub that resolves to `new Response("", { status: 503 })` | Inject a `RoundTripper` that returns a populated `*http.Response` and `nil` |

## Key insight

The allowlist's unit test cannot prove that a status reaching the adapter takes the intended path. A fake at the HTTP-exchange boundary covers translation, eligibility, and first-body cleanup order as one observable behavior.

## Zone of proximal development notes

This combines Lesson 73’s injected wait, Lesson 78’s status allowlist, and Lesson 79’s typed error and body ownership without changing the existing behavior. The runnable fixture isolates the received-status path; it does not demonstrate cancellation, connection reuse, or handler mapping. Learner completion has not been observed.

## What comes next

Add a row with two consecutive retryable responses to verify that the second failure is returned without a third exchange.
