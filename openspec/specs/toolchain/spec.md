# toolchain Specification

## Purpose
The versions StreamGo is built with (Go, Echo, the build images pinned by digest) and the request handling that depends on them, kept clear of known vulnerabilities.

## Requirements

### Requirement: Pinned build toolchain

StreamGo SHALL be built with Echo v5.5.0 and with Go 1.27.5 from build images pinned by tag and digest.

#### Scenario: The module requires Echo v5.5.0

- **WHEN** `go list -m github.com/labstack/echo/v5` runs at the repository root
- **THEN** it prints `github.com/labstack/echo/v5 v5.5.0`

#### Scenario: The release binary is built with Go 1.27.5

- **WHEN** `make build` runs
- **THEN** its build stage is `golang:1.27.5-alpine` pinned by its `sha256` digest, and `go version dist/streamgo`
  reports `go1.27.5`

#### Scenario: Checks and tests run on Go 1.27.5

- **WHEN** `make check` or `make test` builds the tools image from `docker/tools.Dockerfile`
- **THEN** its base is `golang:1.27.5-bookworm` pinned by its digest, and `docker run --rm streamgo-tools go version`
  reports `go1.27.5`

#### Scenario: No known vulnerability

- **WHEN** `make check` runs `govulncheck ./...`
- **THEN** it reports no vulnerability that the code reaches, and `github.com/pion/dtls/v3` is v3.1.14 or later

### Requirement: JSON media type in any case

The API SHALL read a JSON body whatever the case of its `Content-Type` media type.

#### Scenario: Mixed-case Content-Type

- **GIVEN** a signed-in user and a same-origin request (`Origin` is the public origin)
- **WHEN** they `POST /api/v1/broadcasts` with the JSON body `{"title":"Show"}` and
  `Content-Type: Application/JSON`
- **THEN** the handler binds the body (it sees the title `Show`) and answers 201, exactly as with
  `application/json`

### Requirement: The LiveKit proxy passes informational responses

The LiveKit proxy SHALL pass an informational response from LiveKit through without committing the final one.

#### Scenario: Early hints, then an error

- **GIVEN** LiveKit answers a request with `103 Early Hints` and then `401 Unauthorized` with a body
- **WHEN** a browser makes that request through `/livekit/...`
- **THEN** the browser receives the final `401` and its body, and the request log records status 401

### Requirement: HTTPS unchanged

HTTPS SHALL serve the configured certificate after the upgrade as before it.

#### Scenario: HTTPS keeps its certificate

- **WHEN** the server starts with HTTPS from a self-signed certificate or from certificate files
- **THEN** browsers are served that certificate (`TestSelfSignedServer`, `TestCertificateFromFiles` in
  `cmd/https_test.go`)
