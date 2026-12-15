# Learning Record 0086 — Test One Deadline Across Retries

## Date
2026-12-15

## What was taught
- Script a 503 followed by a 200, with an injected wait that returns immediately. Read `ctx.Deadline()` from the context each stage actually receives.
- Require a present deadline at each stage and compare the wait and retry cutoff with the first using `time.Time.Equal`. Check that exactly `first, wait, retry` ran.
- Contrast Go’s cutoff comparison with a TypeScript test that checks reuse of one `AbortSignal` by identity. The Go test allows a derived context that preserves the cutoff.

## Key insight
A propagation test can catch a dropped deadline without waiting for it to expire. Replacing the wait’s context with `context.Background()` should fail at that stage even if both attempts get the correct context. The fixture does not establish exact timeout duration, expiration behavior, or HTTP transport wiring.

## Evidence and next step
Lesson prepared; learner completion has not been observed. Next, carry the same assertion into the fake `RoundTripper` from Lesson 80 so it checks the deadline on the actual outbound requests.
