# Learning Record 0088 — Map a Lookup Deadline to 504

## Date
2026-12-19

## What was taught
- At the profile HTTP boundary, check the lookup's returned error with `errors.Is(err, context.DeadlineExceeded)` before the ordinary exhausted-retry 502 branch. Keep caller cancellation and unrelated failures on their existing paths.
- Send 504 with `{"error":"profile lookup timed out"}` when the lookup deadline stopped the call. A received upstream 504 carried by a typed status error does not mean the local budget expired; keep the route's 502 policy for ordinary exhausted upstream failures.
- Keep the public JSON envelope stable and the private error out of the response. The TypeScript comparison uses a timeout signal's reason when the client preserves it, whereas Go's `errors.Is` matches through `%w` wrappers.

## Key insight
The handler maps the reason the lookup ended, not the last upstream status. A 503 followed by an expired retry wait is a local gateway timeout; an upstream 504 returned within budget is an upstream response.

## Evidence and next step
Lesson prepared; learner completion has not been observed. The runnable classifier exercise distinguishes a wrapped deadline from a received upstream status without sleeping. Next, test the actual handler's HTTP status and decoded JSON envelope with injected lookup errors.
