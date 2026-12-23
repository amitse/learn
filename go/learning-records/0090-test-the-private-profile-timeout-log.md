# Learning Record 0090 — Test the Private Profile Timeout Log

## Date
2026-12-23

## What was taught
- Use the profile lookup stub from Lesson 89 to return a wrapped `context.DeadlineExceeded`. Inject a `slog` JSON handler backed by a fresh `bytes.Buffer` and run the profile handler once, without starting a timer or listener.
- Decode the buffer as one JSON event and assert the owned fields: `WARN`, the timeout-specific message, and the known wrapped cause in `error`. Decoding the entire buffer catches a missing or duplicate record in this one-event fixture; timestamps and key order are not part of the contract.
- TypeScript can use `JSON.parse` and `toMatchObject` on a test log sink; Go decodes the captured JSON into a narrow struct. The public response retains its stable 504 envelope and is tested separately in Lesson 89.

## Key insight
A 504 response does not prove that operator-facing diagnostics survived a refactor. The private event test should turn red when the log loses timeout-specific information even if the public contract remains green.

## Evidence and next step
Lesson prepared; learner completion has not been observed. The exercise changes only the warning message and checks that the log assertion fails. A possible next step is to distinguish explicitly canceled inbound requests from lookup budget exhaustion at the HTTP boundary.
