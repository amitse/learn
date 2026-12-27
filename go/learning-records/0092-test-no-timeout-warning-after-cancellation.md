# Learning Record 0092 — Test That Cancellation Skips the Timeout Warning

## Date
2026-12-27

## What was taught
- Use a table-driven handler test with the same wrapped lookup deadline in both cases. Cancel the incoming request inside the lookup stub for one case only; do not rely on a timer or a connection closing.
- Capture fresh `slog` JSON output per case and count the stable timeout warning by level and message. Expect one for the active request (positive control) and zero for the canceled request. An unrelated debug event is allowed, but malformed JSON fails the test.
- TypeScript can filter a captured event array; Go can decode successive records from the injected writer with `json.Decoder`.

## Key insight
An absence assertion is convincing only if the test can detect the event when it occurs. Keeping the lookup error fixed makes inbound cancellation the one behavior that changes between the two runs.

## Evidence and next step
Lesson prepared; learner completion has not been observed. The drill removes the cancellation guard and checks that only the canceled case turns red. A possible next step is to verify at the route boundary that a lookup canceled independently of an active incoming request still takes the ordinary failure path.
