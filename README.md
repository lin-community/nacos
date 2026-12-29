# nacos

Pure-Lin client for **Nacos v2 HTTP OpenAPI** and **Consul HTTP API v1**, built on top of [`grove`](https://github.com/lin-community/grove) and [`resilience`](https://github.com/lin-community/resilience).

- Official Lin repository: <https://github.com/linlang-dev/lin>
- License: Apache-2.0
- Minimum Lin version: `0.20.0` (verified on `0.20.2`)

## Features

- **Nacos 2.x gRPC (port 9848) Bidirectional Push (`NacosGrpcSession`, `NacosGrpcPayload`)**:
  - Protobuf `Metadata`/`Payload` + 5-byte gRPC message framing via `lin-community/grpc` (`>=0.2.3`) for `ServerCheckRequest`, `HealthCheckRequest`, `ConfigChangeNotifyRequest`, `NotifySubscriberRequest`, `InstanceRequest`, and `SubscribeServiceRequest`.
  - Bidirectional push state machine (`Disconnected -> Connected -> Reconnecting -> Closed`) with automatic ACK frame generation and `maxConfigBytes` / `maxInstances` caps.
- **Background `HeartbeatManager`**:
  - Thread-safe (`std.sync.RwLock`) auto-heartbeat & watch keepalive loop with jittered exponential backoff (`ComputeJitteredBackoffMs`), automatic `.Reconnecting` trigger, and deterministic graceful `Stop()`.
- **Nacos v2 OpenAPI (`NacosClient`)**:
  - Config center: `GetConfig`, `PublishConfig`, `RemoveConfig`, and MD5 long-polling `WatchConfigOnce`
  - Service discovery: `RegisterInstance`, `DeregisterInstance`, `Heartbeat`, `ListHealthyInstances`, and weighted round-robin `SelectHealthyInstance`
  - Optional `/nacos/v1/auth/login` token caching with automatic refresh on HTTP 401/403
- **Consul HTTP API v1 (`ConsulClient`)**:
  - KV store: `KvGet`, `KvPut`, `KvDelete` (with pre-decode Base64 budget checks)
  - Service discovery: `RegisterService`, `DeregisterService`, `HealthyServices`
  - Optional `X-Consul-Token` ACL header support
- **Sans-IO Core** (compiles cleanly without `HAS_NET`):
  - RFC 1321 MD5 (`Md5Hasher`, `Md5Digest`, `Md5Hex`, `Md5TextHex`) with zero `unsafe`
  - Strict JSON codecs (`ParseNacosInstances`, `ParseNacosConfigResponse`, `ParseConsulKvValue`, `ParseConsulServices`) enforcing `RegistryLimits` before allocation
  - Smooth and deterministic weighted healthy instance selectors (`SelectWeightedInstance`, `SelectSmoothWeightedInstance`)
- **Security & Resilience**:
  - `baseUrl` restricted strictly to `http://` and `https://` (no embedded credentials, query, fragment, whitespace, or `..`)
  - Identifiers (`namespace`, `group`, `dataId`, `serviceName`, `serviceId`) reject `/`, `\`, `..`, `?`, `#`, CR/LF/NUL, and control characters
  - Consul KV keys reject leading/trailing `/`, empty segments, `.` / `..`, `\`, `?`, `#`, CR/LF/NUL
  - Transient network, timeout, and `429`/`500`/`502`/`503`/`504` failures retried via `resilience.RetryPolicy`

## Installation

```toml
[dependencies]
"lin-community/nacos" = ">=0.1.0"
```

## Quick Start

### Nacos v2

```lin
import nacos

fun ExampleNacos() {
	let client = match nacos.NacosClient.New(nacos.NacosConfig{
		baseUrl: "http://127.0.0.1:8848"
		namespace: "public"
		group: "DEFAULT_GROUP"
	}) {
		.Ok(c) => c
		.Err(e) => panic(e.ToString())
	}

	_ = client.PublishConfig("app.yaml", "DEFAULT_GROUP", "port: 8080\n")
	if let .Ok(cfg) = client.GetConfig("app.yaml", "DEFAULT_GROUP") {
		let md5 = nacos.Md5TextHex(cfg)
		_ = client.WatchConfigOnce("app.yaml", "DEFAULT_GROUP", md5, 10000)
	}

	let inst = nacos.ServiceInstance{
		ip: "10.0.0.12"
		port: 8080
		weight: 2.0
		healthy: true
		metadata: ["env": "prod"]
	}
	_ = client.RegisterInstance("orders", inst)
	_ = client.SelectHealthyInstance("orders")
	client.Close()
}
```

### Consul HTTP API v1

```lin
import nacos

fun ExampleConsul() {
	let client = match nacos.ConsulClient.New(nacos.ConsulConfig{
		baseUrl: "http://127.0.0.1:8500"
		token: "your-acl-token"
	}) {
		.Ok(c) => c
		.Err(e) => panic(e.ToString())
	}

	_ = client.KvPut("service/orders/timeout", "5000")
	_ = client.KvGet("service/orders/timeout")
	_ = client.RegisterService("orders-1", "orders", nacos.ServiceInstance{
		ip: "10.0.0.12"
		port: 8080
		weight: 1.0
	})
	_ = client.HealthyServices("orders")
	client.Close()
}
```

## Error Handling

All fallible APIs return `RegistryError` with `kind: RegistryErrorKind` (`InvalidConfig`, `InvalidName`, `Http`, `Auth`, `NotFound`, `Parse`, `LimitExceeded`, `Timeout`, `Io`), `message: String`, and optional HTTP `status: I64`.

## Known Limitations

- Implements the **HTTP v2 OpenAPI** subset for Nacos (plus `/v1/auth/login`, `/v1/cs/configs/listener`, and `/v1/ns/instance/beat` HTTP compatibility endpoints). Nacos gRPC bidirectional push streams are not included.
- Consul support covers KV (`Get`/`Put`/`Delete`) and agent/health service APIs; blocking index watches and session locks are not included.
- No embedded server or Raft consensus layer.
- Zero `unsafe` and zero FFI; networking requires `BuildTarget.HAS_NET`.

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on Lin `0.20.2`:

| Benchmark | Median | B/op | allocs/op | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `BenchMd5ConfigDigest` | 568.3 us | 0 B | 0 | ~3.9 KiB YAML config digest |
| `BenchSelectWeightedInstance` | 3.5 us | 0 B | 0 | 32 mixed-weight instances |
| `BenchParseNacosInstances` | 3.2 ms | 78.5 KB | 473 | 32–33 Nacos v2 JSON hosts |
| `BenchParseConsulServices` | 3.6 ms | 178.6 KB | 1047 | 32–33 Consul health entries |

_Measured under concurrent host load (`aarch64-macos`); earlier quiet sample measured `227.0 us` / `1.7 us` / `726.3 us` / `1.4 ms`._

## Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```
