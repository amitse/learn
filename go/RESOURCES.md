# Go Resources

## Knowledge

- [A Tour of Go](https://go.dev/tour/)
  The official interactive Go tutorial. Use for: verifying syntax, trying snippets, quick reference on any language feature.

- [Go by Example](https://gobyexample.com/)
  Annotated examples for every major Go construct. Use for: "how do I do X in Go" reference — closest thing to a Go cookbook.

- [Effective Go](https://go.dev/doc/effective_go)
  Official idioms and style guide. Use for: understanding why Go code looks the way it does, after the basics are in.

- [net/http — Go Standard Library](https://pkg.go.dev/net/http)
  The stdlib HTTP package used in every lesson. Use for: handler signatures, request/response types, routing.

- [Using Subtests and Sub-benchmarks — The Go Blog](https://go.dev/blog/subtests)
  Official examples of using subtests to name and isolate individual rows of a table-driven test.

- [JSON and Go — The Go Blog](https://go.dev/blog/json)
  Canonical guide to encoding/json. Use for: marshalling/unmarshalling, struct tags, error handling with JSON.

- [Go `context` package](https://pkg.go.dev/context) and [`errors.Is`](https://pkg.go.dev/errors#Is)
  Use for: canceling request-scoped work, reading the reason with `Context.Err`, and checking cancellation through wrapped errors.

- [MDN: `AbortSignal.throwIfAborted()`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/throwIfAborted)
  Use for: comparing an explicit TypeScript abort check with Go’s `Context.Err` before starting the next operation.

- [Go: `http.NewRequestWithContext`](https://pkg.go.dev/net/http#NewRequestWithContext) and [`httptest.NewServer`](https://pkg.go.dev/net/http/httptest#NewServer)
  Use for: attaching a caller context to an outbound HTTP exchange and verifying cancellation against a local test server.

- [MDN: Using Fetch — Canceling a request](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#canceling_a_request)
  Use for: comparing a Go request context to the signal passed to `fetch`.

- [Go: `context.WithTimeout`](https://pkg.go.dev/context#WithTimeout) and [`context.WithDeadline`](https://pkg.go.dev/context#WithDeadline)
  Use for: giving the whole retry sequence one deadline without extending the caller’s earlier deadline.

- [MDN: `AbortSignal.any()`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/any_static) and [`AbortSignal.timeout()`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static)
  Use for: composing caller cancellation and a timeout once, then passing the same signal through the retry sequence.

- [Go: `context.Context`](https://pkg.go.dev/context#Context) and [`time.Time.Equal`](https://pkg.go.dev/time#Time.Equal)
  Use for: checking whether a deadline exists and comparing deadline instants without an elapsed-time assertion.

- [Go: `http.RoundTripper`](https://pkg.go.dev/net/http#RoundTripper)
  Use for: observing the context on real outbound request objects under a fake client transport without opening sockets.

- [HTTP Semantics (RFC 9110): 504 Gateway Timeout](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6.5)
  Use for: deciding when a gateway reports an upstream lookup timeout to its caller.

- [Go: `httptest.ResponseRecorder.Result`](https://pkg.go.dev/net/http/httptest#ResponseRecorder.Result)
  Use for: inspecting the response committed by a handler in an in-process test, without a listener.

- [Go: `slog.JSONHandler.Handle`](https://pkg.go.dev/log/slog#JSONHandler.Handle) and [`json.Unmarshal`](https://pkg.go.dev/encoding/json#Unmarshal)
  Use for: verifying one captured structured log event, including how `slog` renders an error attribute and how Go decodes selected fields into a struct.

- [Go: `http.Request.Context`](https://pkg.go.dev/net/http#Request.Context) and [MDN: `AbortSignal.aborted`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/aborted)
  Use for: checking the incoming request’s cancellation separately from a dependency’s error.

- [Go: `json.Decoder.Decode`](https://pkg.go.dev/encoding/json#Decoder.Decode) and [`slog.JSONHandler`](https://pkg.go.dev/log/slog#JSONHandler)
  Use for: reading successive structured log records to test for a specific event without requiring an empty sink.

- [Go: `context.WithCancel`](https://pkg.go.dev/context#WithCancel) and [MDN: `AbortController.abort()`](https://developer.mozilla.org/en-US/docs/Web/API/AbortController/abort)
  Use for: understanding why canceling a lookup child need not cancel the incoming request, and comparing independent cancellation state in TypeScript.

- [Go: `http.ResponseWriter`](https://pkg.go.dev/net/http#ResponseWriter)
  Use for: identifying which calls commit a status or write a response body when testing that a handler makes no write attempt.

- [Go: `http.ServeMux`](https://pkg.go.dev/net/http#ServeMux) and [`Request.PathValue`](https://pkg.go.dev/net/http#Request.PathValue)
  Use for: testing that the Go 1.22+ router matches a method and path and passes the named segment to the handler.

## Wisdom (Communities)

- [r/golang](https://reddit.com/r/golang)
  Active, beginner-friendly. Good for "is this idiomatic?" questions.

- [Gophers Slack](https://invite.slack.golangbridge.org/)
  #beginners channel is patient and fast. Best place for live troubleshooting.
