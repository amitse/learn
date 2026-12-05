# Learning Record 0081 — Test That a Retry Stops After Two Attempts

A `503 → 504` script exercises retry exhaustion: both statuses qualify, but only two exchanges and one wait are allowed, and the wrapper must return the second typed status error. Using different retryable statuses catches a stale first error; explicitly rejecting a third exchange catches a missing attempt bound.

## Evidence

Lesson published 2026-12-05 as an exercise extending Lesson 80’s fake transport. Learner completion has not been observed.

## Implications

Keep this test at the adapter/retry boundary. Public 502 mapping and private diagnostics belong in separate handler tests (Lessons 76–77).
