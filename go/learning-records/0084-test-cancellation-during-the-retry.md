# Learning Record 0084 — Test Cancellation During the Retry

Lesson 84 teaches how to verify that the caller’s context still controls the second outbound HTTP exchange: let a local test server return a 503, wait for it to acknowledge the second request, then cancel and assert `errors.Is(err, context.Canceled)`. Unlike the pre-retry guard in Lesson 83, this test fails when only the second request is detached from the caller’s context.

## Evidence

Published 2026-12-11. Learner completion has not been observed.