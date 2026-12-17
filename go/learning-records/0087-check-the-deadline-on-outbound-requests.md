# Learning Record 0087 — Check the Deadline on Outbound Requests

## Date
2026-12-17

## What was taught
- Combine Lesson 80’s fake `RoundTripper` and Lesson 86’s cutoff comparison. Script a 503 followed by a 200; inspect `req.Context().Deadline()` on each request that actually reaches the transport.
- Require both deadlines and compare them with the cutoff observed by the injected wait using `time.Time.Equal`. Check that the wait ran and there were exactly two exchanges.
- Compare this with checking the `signal` option on each call to an injected TypeScript fetch stub. Go tests the cutoff, not context identity.

## Key insight
A retry callback can receive the right context while the HTTP adapter silently drops it. Swapping `http.NewRequestWithContext` for `http.NewRequest` must make the transport-level test fail. The fake verifies propagation without sockets or sleeps; it does not verify transport behavior on expiration or the exact configured timeout duration.

## Evidence and next step
Lesson prepared; learner completion has not been observed. Next, distinguish a shared-budget timeout from an ordinary exhausted upstream retry at the handler boundary.
