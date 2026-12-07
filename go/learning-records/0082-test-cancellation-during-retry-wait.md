# Learning Record 0082 — Test Cancellation During the Retry Wait

## Date
2026-12-07

## What was taught
- Start with a live request context. Trigger cancellation inside the injected wait only after a retryable first failure. Return the wait’s own `ctx.Err()` so the test also catches a lost request context.
- Verify both the observable sequence (`get`, `wait`, no second `get`) and the returned error identity (`errors.Is(err, context.Canceled)`). Neither assertion alone proves the contract.
- In TypeScript terms, an abort-aware delay rejects before execution reaches the next `await get(signal)`. In Go, the wrapper needs to return explicitly on a non-nil wait error.

## Key insight
A retry that has been approved has not necessarily been started. If the caller cancels during the wait, preserve the cancellation rather than returning the first dependency error or issuing another request.

## Evidence and next step
Lesson 82 combines the injected wait from Lesson 73 with the call-trace testing from Lessons 80–81. The fixture isolates the wrapper, not the timer or HTTP handler. Learner completion has not been observed. A later lesson can address the separate case in which the wait returns successfully just as cancellation arrives.
