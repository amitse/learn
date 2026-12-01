# Learning Record 0079 — Carry Upstream Status in a Typed Error

## Date
2026-12-01

## Lesson
0079 — Carry Upstream Status in a Typed Error

## What was taught

- Translate a received non-200 profile response into an `*upstreamStatusError` containing the numeric status. A failed `Client.Do` call stays on the existing wrapped client-error path.
- Register `defer resp.Body.Close()` immediately after `Do` succeeds so the adapter closes the response body before returning from either branch.
- Use `errors.As(err, &statusErr)` to recover that status through `%w` wrappers. After checking context stop signals, return the existing status allowlist’s result directly, including `false` for 501, instead of falling through to transport policy.
- Keep the retry limit, delay and public error mapping unchanged. Decode errors are not transport failures.

## TS → Go comparison

| TypeScript | Go |
|---|---|
| `err instanceof UpstreamStatusError` on a direct error | `errors.As(err, &statusErr)` for a direct or wrapped error |

## Key insight

The adapter owns the response body; the retry wrapper needs only the typed status. Closing the body at the adapter and preserving the status as data keeps those responsibilities separate.

## Zone of proximal development notes

This connects lesson 78’s allowlist to lesson 72’s bounded retry without reteaching the status table. It applies the `errors.As` and `%w` patterns already introduced in lessons 8 and 68.

## What comes next

Use a fake transport to show that a received 503 allows a second attempt, a 501 does not, and the first body has closed before any second call.
