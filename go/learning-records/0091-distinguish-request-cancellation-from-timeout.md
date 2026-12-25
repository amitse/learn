# Learning Record 0091 — Distinguish Request Cancellation from Timeout

## Date
2026-12-25

## What was taught
- On the profile lookup failure path, check the incoming `r.Context().Err()` for `context.Canceled` before choosing an HTTP response or logging a timeout warning. If it is canceled, return without attempting to write an error response.
- When the incoming context is active, match the wrapped lookup deadline with `errors.Is(err, context.DeadlineExceeded)` and retain the 504 mapping. A canceled lookup with an active incoming context still follows the ordinary failure path.
- A caller-only TypeScript `AbortSignal` is the analogy; Go distinguishes cancellation from deadline expiry in `Context.Err()`. The Go drill uses a write spy and a lookup stub, not sleeps or sockets.

## Key insight
The incoming context tells you whether the incoming request has been canceled; the lookup error tells you why the dependency failed. They answer different questions even when timing makes both relevant.

## Evidence and next step
Lesson prepared; learner completion has not been observed. The exercise removes the guard and observes the canceled request incorrectly taking the 504 path. Next, consider verifying that the full handler does not emit a timeout warning when the incoming request is canceled.
