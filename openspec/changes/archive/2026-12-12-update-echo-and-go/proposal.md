# Echo v5.5.0 and Go 1.27.5

## Why

Echo v5.5.0 (2026-12-11) fixes request binding, `Flush` from a `Before` callback, `StartTLS` mutating the caller's
TLS configuration and several middleware bugs; StreamGo is on v5.4.5 and also misses the v5.4.6 and v5.4.7
security fixes in the Proxy, Rewrite and Static code. Go 1.27.5 is the current patch release; the build images
are on 1.27.4.

## What Changes

- `github.com/labstack/echo/v5` v5.4.5 → v5.5.0 (`go.mod`, `go.sum`).
- `github.com/pion/webrtc/v4` v4.2.23 → v4.2.29, which brings `github.com/pion/dtls/v3` v3.1.10 → v3.1.16:
  `govulncheck` in `make check` now reports GO-2026-7040, -7056, -7057, -7066, -7068 and -7069 against dtls
  v3.1.10 (fixed in v3.1.13 and v3.1.14), and `make check` fails until they are gone. DTLS is linked into the
  binary through the LiveKit server SDK (`internal/livekit`), and Pion WebRTC is used directly by the WHIP and
  single-file integration tests; the other Pion modules move by a patch release with it.
- The Go build images move to 1.27.5, pinned by digest: `golang:1.27.5-alpine` in `Dockerfile` and
  `golang:1.27.5-bookworm` in `docker/tools.Dockerfile`. The `go 1.27` directive of `go.mod` stays.
- A JSON body whose `Content-Type` is spelled in another case (`Application/JSON`) is now accepted instead of
  answered with 415 — Echo's fix, pinned by a test.
- The LiveKit proxy (`net/http/httputil.ReverseProxy` writing to Echo's response) gets the v5.4.7 response fix: an
  informational `103 Early Hints` from LiveKit passes through without committing the response, so the final status
  and body that follow reach the browser and the request log. Pinned by a test.

Impact checked against Echo's "Behavior changes": StreamGo starts its server with `StartConfig.Start` and its own
`TLSConfig` (certificates already set), not `StartTLS`; it uses no JSONP, `Stream`, CSRF, Rewrite, Proxy or Static
middleware of Echo, and already unwraps the response with `echo.UnwrapResponse`. The LiveKit proxy is
`net/http/httputil` but writes through Echo's `Response`, so the `WriteHeader`/`Flush` changes of v5.4.7 and v5.5.0
reach it (see above). Nothing else changes for users.

## Capabilities

### New Capabilities

- `toolchain`: the versions StreamGo is built with and the request handling that depends on them.

### Modified Capabilities

—

## Impact

`go.mod`, `go.sum`, `Dockerfile`, `docker/tools.Dockerfile`, `internal/httpserver/server_test.go`,
`internal/httpserver/livekit_test.go`, `CHANGELOG.md`.
