---
title: VLatte — API Mocking Framework
slug: vlatte-fast-lightweight-mocking-api-framework-go-docker-cli
date: 2026-12-11
description: Fast and Lightweight API Mocking Framework Written in Go
language: EN
draft: false
tags:
  - tech
  - go
  - testing
  - mock
  - vlatte
---

Recently, I've published [VLatte](https://vlatte.dev/), an **API Mocking Framework** written in **Go**, and this article offers an introduction to its key capabilities.

> Check the project repository on [GitHub](https://github.com/caffeine-projects/vlatte).

## VLatte

It is common for applications to depend on external APIs with different shapes for many reasons. For example, a mobile application depending on APIs for its data, microservices that interact with each other, an application relying on third-party services for different reasons, and many more scenarios. This presents a series of challenges for development and testing.  
This is where **Mock Servers** can help. Mock Servers are powerful tools that allows simulating the behaviour of real APIs in a controlled environment.

**VLatte** is a fast, lightweight and feature-rich API Mocking Framework, written in Go, that allows simulating real APIs in local Go tests and in any environment using a **CLI** tool or **Docker**.

### Key Features

- Supports regular [HTTP](https://vlatte.dev/http/) and [**gRPC**](https://vlatte.dev/grpc/) APIs.
- SSE (Server-Sent Events).
- Admin.
- Write mocks in code or files (YAML and JSON).
- Rich request matching set.
- Generate mocks from an OpenAPI spec.
- Stateful scenarios.
- MCP.
- Recording and Proxying.
- Faults to simulate different network behaviors, like slow bandwidth, connection resets, bad response format.

## Getting Started

VLatte can be used mainly in two ways: as a standalone executable where API mocks can be configured through files, and as a programmatic API mocking library for **Go** tests.

VLatte offers a friendly programmatic API to express how different endpoints should behave and gives you an easy, and efficient way to assert that the mocked endpoints were called as expected. Check the example below:

```go
func TestCharge(t *testing.T) {
  m, err := mockhttp.New()
  require.NoError(t, err)

  m.MustStart()
  t.Cleanup(m.Close) // Close the mock server when the test finishes.

  // MustMock accepts multiple mocks in a single call.
  // It returns a scoped verifier, the "paid" var, that can be used to assert calls made
  //  to the mock server, but scoped to the provided mocks.
  //  See its usage at the end of the test.

  paid := m.MustMock(mockhttp.Postf("/payments").
    Header("Authorization", match.HasPrefix("Bearer ")).
    Header("Idempotency-Key", match.Present()).
    Body(match.JSONPath("$.amount", match.GreaterThan(0))).
    Reply(mockhttp.Created().
      JSON(map[string]any{"id": "pay_1"})))

  // The payments component would have its own HTTP client.
  //  We pass the mock server URL to it.
  payer := payments.New(m.URL(), "token")
  //Suppose that the payer component returns a Result that includes the returned "id" from the Payment API.
  result, err := payer.Charge(t.Context(), 42)
  require.NoError(t, err)

  require.Equal(t, "pay_1", result.PayID)
  // We assert that ALL mocks bound to the "paid" scope were called.
  paid.AssertCalled(t) 
}
```

The same mock from a YAML file:

```yaml
request:
  method: POST
  path: /payments
  header:
    Authorization: [hasprefix, "Bearer "]
    Idempotency-Key: [present]
  body: [jsonpath, "$.amount", [gt, 0]]
response:
  status: 201
  header:
    Content-Type: application/json
  body:
    id: pay_1
```

We could use libraries like [Testify](https://github.com/stretchr/testify#mock-package) to mock the payment client when testing code that calls it. It would work, but it could leave important logic untested, depending on how the code is structured.

By pointing the client to a mock server, like VLatte, we can check that it sends the expected request data and that it reads the response properly. The client uses its usual HTTP code, while the test stays fast and deterministic because we control the response locally.

### CLI and Docker

VLatte can run with a CLI tool or in Docker containers. Check this section for [installation](#installing).  
For more information about setup and configuration, check the documentation:

- [CLI](https://vlatte.dev/run/cli).
- [Docker](https://vlatte.dev/run/docker).

## Installing

```bash
# Go
go get github.com/caffeine-projects/vlatte

# CLI

## Homebrew (CLI only)
brew install caffeine-projects/tap/vlatte

## Docker (CLI only)
docker run --rm ghcr.io/caffeine-projects/vlatte
```

## Mocking gRPC

VLatte can also be used to mock gRPC APIs. Any RPC type can be mocked:

- Unary.
- Server Streaming.
- Client Streaming.
- Bidirectional Streaming.

### Mocking gRPC in Go tests

#### Unary

```go
func TestGetParcel(t *testing.T) {
	server := mockgrpc.MustNew(mockgrpc.Setup().InMemory())
	t.Cleanup(server.Close)
	server.MustStart()

	server.MustMock(
		mockgrpc.Method(pb.Tracking_GetParcel_FullMethodName).
			Field("id", match.Equal("P1")).
			Reply(mockgrpc.Message(&pb.ParcelStatus{State: "in_transit"})),
	)

	client := pb.NewTrackingClient(server.MustDial())
	parcel, err := client.GetParcel(t.Context(), &pb.ParcelRef{Id: "P1"})
	require.NoError(t, err)
	require.Equal(t, "in_transit", parcel.GetState())
}
```

The same mock from a YAML file:

```yaml
request:
  method: /parcel.v1.Tracking/GetParcel
  fields:
    id: P1
response:
  message:
    state: in_transit
```

#### Server Streaming

`WatchLogs` takes one build ID. The client reads log lines as the server sends them and receives `io.EOF` when the log is complete. The streaming examples use the in-memory `server` setup from the unary test, and `pb` refers to the generated Go types for each service.

```go
server.MustMock(
	mockgrpc.Method(pb.Builds_WatchLogs_FullMethodName).
		Message(&pb.WatchLogsRequest{BuildId: "build-42"}).
		Reply(mockgrpc.Messages(
			&pb.LogLine{Text: "Running tests"},
			&pb.LogLine{Text: "All tests passed"},
		)),
)

client := pb.NewBuildsClient(server.MustDial())
stream, err := client.WatchLogs(t.Context(), &pb.WatchLogsRequest{BuildId: "build-42"})
require.NoError(t, err)

for _, want := range []string{"Running tests", "All tests passed"} {
	line, err := stream.Recv()
	require.NoError(t, err)
	require.Equal(t, want, line.GetText())
}

_, err = stream.Recv()
require.ErrorIs(t, err, io.EOF)
```

`watch-logs.mock.yaml`

```yaml
request:
  method: /ci.v1.Builds/WatchLogs
  message:
    buildId: build-42
response:
  messages:
    - text: Running tests
    - text: All tests passed
```

#### Client Streaming

The client sends two scans. `CloseAndRecv` tells the server the batch is complete and reads the single receipt. The mock matches the scans in the order shown.

```go
server.MustMock(
	mockgrpc.Method(pb.Tracking_UploadScans_FullMethodName).
		Messages(&pb.Scan{Site: "north"}, &pb.Scan{Site: "south"}).
		Reply(mockgrpc.Message(&pb.Receipt{Accepted: 2})),
)

client := pb.NewTrackingClient(server.MustDial())
stream, err := client.UploadScans(t.Context())
require.NoError(t, err)

require.NoError(t, stream.Send(&pb.Scan{Site: "north"}))
require.NoError(t, stream.Send(&pb.Scan{Site: "south"}))

receipt, err := stream.CloseAndRecv()
require.NoError(t, err)
require.Equal(t, uint32(2), receipt.GetAccepted())
```

`upload-scans.mock.yaml`

```yaml
request:
  method: /parcel.v1.Tracking/UploadScans
  messages:
    - site: north
    - site: south
response:
  message:
    accepted: 2
```

#### Bidirectional Streaming

The customer opens one chat, receives a greeting, then asks a question on the same stream. The mock chooses a reply for each incoming message.

```go
chat := mockgrpc.Bidi().
	On(
		match.Field("text", match.Equal("Hello")),
		mockgrpc.Message(&pb.ChatMessage{Text: "How can I help?"}),
	).
	On(
		match.Field("text", match.Equal("When do you open?")),
		mockgrpc.Message(&pb.ChatMessage{Text: "At 9 AM."}),
	)

server.MustMock(mockgrpc.Method(pb.Support_Chat_FullMethodName).Reply(chat))

client := pb.NewSupportClient(server.MustDial())
stream, err := client.Chat(t.Context())
require.NoError(t, err)

require.NoError(t, stream.Send(&pb.ChatMessage{Text: "Hello"}))
greeting, err := stream.Recv()
require.NoError(t, err)
require.Equal(t, "How can I help?", greeting.GetText())

require.NoError(t, stream.Send(&pb.ChatMessage{Text: "When do you open?"}))
answer, err := stream.Recv()
require.NoError(t, err)
require.Equal(t, "At 9 AM.", answer.GetText())

require.NoError(t, stream.CloseSend())
```

`support-chat.mock.yaml`

```yaml
request:
  method: /support.v1.Support/Chat
bidi:
  on:
    - when: [field, text, [eq, "Hello"]]
      response:
        message:
          text: "How can I help?"
    - when: [field, text, [eq, "When do you open?"]]
      response:
        message:
          text: "At 9 AM."
```

## Simulating a Fault Network

VLatte can simulate different fault network behavior, like high latency, malformed responses, different bandwidths, and more.  
Check more in the docs: [Faults](https://vlatte.dev/http/faults).

### Fault Example

The example below shows how to simulate an API with a slow bandwidth:

```go
m.MustMock(
	mockhttp.Getf("/video").
		Pipe(fault.Bandwidth(fault.Bandwidth3G)).
		Reply(mockhttp.OK().BodyFile("video.mp4")),
)
```

## Replies

A **Reply** decides what a mock responds for a matched request. 

To try a YAML example with the CLI, save it as `testdata/vlatte/_mocks/reply.mock.yaml` and start VLatte from the directory containing `testdata`. To serve several files together, give each one a different name ending in `.mock.yaml`.

```bash
vlatte --addr=127.0.0.1:8080
```

### Fixed Replies

The most basic type of reply. A request is matched, and we have a fixed reply for it.

```go
m.MustMock(
	mockhttp.Deletef("/sessions/current").Reply(mockhttp.NoContent()),
)
```

```yaml
request:
  method: DELETE
  path: /sessions/current
response:
  status: 204
```

### Sequence

Reply in sequence different responses. Use `OnSequenceEnded` to configure a reply for when the sequence ends.

```go
m.MustMock(
	mockhttp.Getf("/health").Reply(
		mockhttp.Seq(mockhttp.ServiceUnavailable()).
			OnSequenceEnded(mockhttp.OK()),
	),
)
```

```yaml
request:
  method: GET
  path: /health
response_sequence:
  responses:
    - status: 503
  after_ended:
    status: 200
```

### Random

Replies random responses from a given set.  
A fixed seed lets you repeat the same sequence of outcomes when you restart the mock.

```go
m.MustMock(
	mockhttp.Getf("/sensor").Reply(mockhttp.RandWithSeed(
		42,
		mockhttp.OK(),
		mockhttp.ServiceUnavailable(),
	)),
)
```

```yaml
request:
  method: GET
  path: /sensor
response_random:
  seed: 42
  responses:
    - status: 200
    - status: 503
```

### Proxy

A proxy reply forwards a matching request to another server and returns its response. 

```go
m.MustMock(
	mockhttp.Getf("/catalog").Reply(mockhttp.From("http://127.0.0.1:9000")),
)
```

```yaml
request:
  method: GET
  path: /catalog
proxy:
  target: http://127.0.0.1:9000
```

To use the upstream service as a fallback for requests that no other mock matches, register a `ProxyAll` mock:

```go
m.MustMock(mockhttp.ProxyAll(mockhttp.From("http://127.0.0.1:9000")))
```

```yaml
proxy_all:
  target: http://127.0.0.1:9000
```

### Replies With Templates

A template can use request values in the response.

```go
m.MustMock(
	mockhttp.Getf("/greeting").Reply(
		mockhttp.OK().
			ContentType("text/plain").
			BodyTemplate(`Hello, {{ .Request.Header.Get "X-Name" }}`),
	),
)
```

```yaml
request:
  method: GET
  path: /greeting
response:
  status: 200
  header:
    Content-Type: text/plain
  body: 'Hello, {{ .Request.Header.Get "X-Name" }}'
  template:
    enabled: true
```

### Multipart

Replies multipart responses.

```go
report := mockhttp.MultipartMixed(
	mockhttp.NewPart().BodyJSON(map[string]any{"reportId": 42}),
	mockhttp.NewPart().
		Filename("report.csv").
		ContentType("text/csv").
		BodyText("item,total\ncoffee,12\n"),
)

m.MustMock(
	mockhttp.Getf("/reports/42").Reply(mockhttp.OK().Multipart(report)),
)
```

```yaml
request:
  method: GET
  path: /reports/42
response:
  status: 200
  multipart:
    type: mixed
    parts:
      - body:
          reportId: 42
      - filename: report.csv
        content_type: text/csv
        body: |
          item,total
          coffee,12
```

### Server-sent Events (SSE)

VLatte offers support for SSE (Server-sent Events). Check the example below:

```go
progress := mockhttp.NewEventStream(
	mockhttp.NewEvent().Name("progress").Data("running"),
	mockhttp.NewEvent().Name("progress").Data("ready").Delay(time.Second),
)

m.MustMock(
	mockhttp.Getf("/reports/42/events").Reply(mockhttp.OK().EventStream(progress)),
)
```

```yaml
request:
  method: GET
  path: /reports/42/events
response:
  status: 200
  event_stream:
    events:
      - event: progress
        data: running
      - event: progress
        data: ready
        delay: 1s
```

### Custom Go Function

Use `Func` to use a Go function to build the response. Useful when the test needs to decide the response while it runs.  
In the example below, health checks return `503` until the test marks the service ready.

```go
var ready atomic.Bool

m.MustMock(
	mockhttp.Getf("/ready").Reply(mockhttp.Func(
		func(_ http.ResponseWriter, _ *mockhttp.RequestValues) (*mockhttp.Response, error) {
			status := http.StatusServiceUnavailable
			if ready.Load() {
				status = http.StatusOK
			}
			return &mockhttp.Response{StatusCode: status}, nil
		},
	)),
)

// Later in the test, mark the service ready.
ready.Store(true)
```

### Custom HTTP Handler

Use `Handler` to run an existing Go HTTP handler when a request matches.

```go
func redirectToNew(w http.ResponseWriter, _ *http.Request) {
	w.Header().Set("Location", "/new")
	w.WriteHeader(http.StatusTemporaryRedirect)
}
```

Register it in the test:

```go
m.MustMock(mockhttp.Getf("/old").Reply(mockhttp.Handler(redirectToNew)))
```

## Mocking an MCP tool

VLatte supports mocking MCP tools.  
Check the example below. The first mock defines the MCP endpoint. The second describes the tool and supplies its result. VLatte handles the JSON-RPC messages for discovery and invocation.

```go
m := mockhttp.MustNew()
m.MustStart()
t.Cleanup(m.Close)

m.MustMock(
	mockhttp.MCP("/mcp/").MCPServerInfo("demo", "1.0"),
	mockhttp.MCP("/mcp/").
		MCPTool("ping", "Check connectivity").
		Reply(mockhttp.MCPText("pong")),
)
```

In a Go test, point your MCP client at `m.URL() + "/mcp/"`.

```yaml
mcp:
  endpoint: /mcp/
  server:
    name: demo
    version: "1.0"
---
mcp:
  endpoint: /mcp/
  tool:
    name: ping
    description: Check connectivity
mcp_result:
  text: pong
```

Connect your MCP client to `http://127.0.0.1:8080/mcp/` using Streamable HTTP. Listing tools shows `ping` with the description “Check connectivity.” Calling it returns `pong`.

## TLS

VLatte can serve mocks over TLS. 
You can start with the built-in test certificate or provide your own server certificate and private key. 
Check the examples below:  

### Built-in Test Certificate

Call `StartTLS()` or `MustStartTLS()` to start a TLS mock server with the built-in self-signed certificate. In a Go test, m.URL() gives you the HTTPS address. To connect with certificate verification enabled, configure the test client to trust the test certificate.

```go
m := mockhttp.MustNew()
m.MustStartTLS()
t.Cleanup(m.Close)
```

```bash
vlatte --https
```

### User-provided Certificates

Give VLatte the server certificate and its matching private key as PEM files. 
If a local certificate authority (CA) issued it, configure the client to trust that CA.

```go
setup := mockhttp.Setup().TLSCertKeyPair(
	"testdata/server.pem",
	"testdata/server-key.pem",
)

m := mockhttp.MustNew(setup)
m.MustStartTLS()
t.Cleanup(m.Close)
```

```bash
vlatte --https \
  --tls-cert=testdata/server.pem \
  --tls-key=testdata/server-key.pem
```

### Mutual TLS

With mutual TLS (mTLS), the client verifies the server’s certificate, and the server also requires a valid certificate from the client. Keep the same server certificate and key, then give VLatte the CA certificate it should trust when verifying clients. A client that connects without a certificate fails the TLS handshake before any HTTP mock handles the request.

```go
setup := mockhttp.Setup().TLSMutual(
	"testdata/server.pem",
	"testdata/server-key.pem",
	"testdata/client-ca.pem",
)

m := mockhttp.MustNew(setup)
m.MustStartTLS()
t.Cleanup(m.Close)
```

```bash
vlatte --https \
  --tls-cert=testdata/server.pem \
  --tls-key=testdata/server-key.pem \
  --tls-ca=testdata/client-ca.pem
```

---

> VLatte has many more features! 
> Check the project documentation at [Docs](https://vlatte.dev/) and the source code on [GitHub](https://github.com/caffeine-projects/vlatte).
