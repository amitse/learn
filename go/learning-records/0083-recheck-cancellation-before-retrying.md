# Learning Record 0083 — Recheck Cancellation Before Retrying

## Date
2026-12-09

## What was taught
- After an eligible failure and a successful retry wait, check `ctx.Err()` before starting the next outbound lookup. Return a non-nil context error instead of retrying.
- Contrast Go’s explicit return with TypeScript’s `signal.throwIfAborted()`. Neither check replaces passing the original context or signal to the operation.
- Simulate this boundary deterministically: the wait fake calls `cancel()` and returns `nil`. Assert exactly one lookup and an error matching `context.Canceled`. Removing only the new guard should break both assertions.

## Key insight
A successful wait reports the outcome of the delay, not the current state of the request. The post-wait guard notices cancellation that is already visible; it cannot prevent cancellation from racing with a later call.

## Evidence and next step
This builds on Lesson 82, which stopped when the wait itself returned a cancellation error. Learner completion has not been observed. A later lesson can test that the same context still controls the second HTTP exchange after the retry has started.
