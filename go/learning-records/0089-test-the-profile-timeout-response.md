# Learning Record 0089 — Test the Profile Timeout Response

## Date
2026-12-21

## What was taught
- Inject the lookup failure and invoke the handler with `httptest.NewRequest` and `httptest.NewRecorder`. Read the committed status and content type from `rec.Result()` after the handler returns, then decode the recorded bytes and assert the exact public JSON fields rather than formatting.
- Pair a wrapped local deadline (504 / `profile lookup timed out`) with a received upstream 504 that does not wrap a deadline (502 / `profile service unavailable` under this route's policy).
- A fetch-style TypeScript handler test asserts `res.status` and `await res.json()`; the Go equivalent inspects the recorded response rather than making a real request.

## Key insight
A correct classifier does not guarantee a correct HTTP response. The handler test catches status-commit mistakes and response drift without simulating the retry loop, running a deadline timer, or opening a listener.

## Evidence and next step
Lesson prepared; learner completion has not been observed. The practice asks the learner to omit the explicit status only for the deadline path and observe an implicit 200 on that row. Next, test the private timeout log separately if it is part of the route's operational contract.
