# Learning Record 0093 — Test Lookup-Only Cancellation

## Date
2026-12-29

## What was taught
- Cancel a lookup child from inside the injected stub, then wrap its `context.Canceled` error. Leave the incoming request context active. Cancellation propagates from parent to child, not in reverse.
- At the handler boundary, assert the profile route’s ordinary dependency-failure response: HTTP 502 and the decoded `{"error":"profile service unavailable"}` envelope. This mapping is route policy, not a generic HTTP rule for canceled operations.
- Compare separate TypeScript abort controllers with the distinct parent and child in Go. The TypeScript sketch illustrates separate state, not propagation wiring.

## Key insight
A canceled dependency is not a canceled caller. A guard broadened with `|| errors.Is(err, context.Canceled)` will recognize a wrapped lookup error but incorrectly skip the response a still-active caller needs.

## Evidence and next step
This lesson extends Lesson 91’s status-only case by canceling an actual child context and protecting the public JSON response. The drill broadens the guard to see the assertion fail, then restores it. Learner completion has not been observed. A possible next step is to review the route’s failure cases together against their public response contracts.
