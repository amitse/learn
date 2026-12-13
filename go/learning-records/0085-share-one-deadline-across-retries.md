# Learning Record 0085 — Share One Deadline Across Retries

Lesson 85 moves the timeout outside the one-retry helper. Both attempts and the cancellable wait receive one child context, so time already spent reduces what is left for the retry. An earlier caller deadline still wins, and `defer cancel()` releases resources when the lookup finishes early.

## Evidence

Prepared 2026-12-13. The lesson checks remaining budget from a timeline and asks what happens if the parent deadline falls during the wait. Learner completion has not been observed.

## Next step

Test that the two attempts and the injected wait all observe the same absolute deadline without sleeping.
