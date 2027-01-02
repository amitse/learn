# Learning Record 0095 — Test the Mounted Profile Route

## Date
2027-01-02

## What was taught
- Keep direct handler tests for branch coverage. Add one test through the same router constructor used by the server to verify route registration and path matching without a listener.
- Send `GET /profiles/42` through `ServeMux.ServeHTTP` using `httptest`. Leave the lookup stubbed to return a wrapped deadline and assert both 504 and the exact ID passed to the lookup.
- A renamed wildcard still matches the URL but an outdated `PathValue` key gives an empty string. A status-only assertion misses that error when the stub returns the same response regardless of ID.

## Evidence
Lesson prepared; learner completion has not been observed. The drill renames the wildcard alone, checks that the ID assertion fails, then updates the handler’s key and reruns.
