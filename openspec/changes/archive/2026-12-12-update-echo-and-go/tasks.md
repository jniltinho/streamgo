# Tasks: Echo v5.5.0 and Go 1.27.5

## 1. Upgrade

- [x] 1.1 `go get github.com/labstack/echo/v5@v5.5.0 && go mod tidy`; verified by "The module requires Echo
  v5.5.0" (`go list -m github.com/labstack/echo/v5`)
- [x] 1.2 `Dockerfile` and `docker/tools.Dockerfile` on Go 1.27.5 with the digests from
  `docker buildx imagetools inspect`; verified by "The release binary is built with Go 1.27.5"
  (`go version dist/streamgo`) and "Checks and tests run on Go 1.27.5" (`docker run --rm streamgo-tools go version`)
- [x] 1.3 `TestJSONMediaTypeCase` in `internal/httpserver/server_test.go`; verified by "Mixed-case Content-Type"
- [x] 1.4 `TestLiveKitProxyEarlyHints` in `internal/httpserver/livekit_test.go`; verified by "Early hints, then an
  error"
- [x] 1.5 `go get github.com/pion/webrtc/v4@v4.2.29` (dtls v3.1.16); verified by "No known vulnerability"
  (`make check`)
- [x] 1.6 `CHANGELOG.md` entry under Unreleased

## 2. Validation

- [x] 2.1 `make check && make test && make test-db && make build && dist/streamgo version`; "HTTPS keeps its
  certificate" by `cmd/https_test.go`
