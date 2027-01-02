English | [简体中文](README.zh-CN.md)

# nacos

Pure-Lin client for **Nacos 2.x (HTTP OpenAPI + gRPC 9848 bidirectional push codecs & `HeartbeatManager`)** and **Consul HTTP API v1**, built on top of [`grove`](https://github.com/lin-community/grove), [`grpc`](https://github.com/lin-community/grpc), and [`resilience`](https://github.com/lin-community/resilience).

- Official Lin repository: <https://github.com/linlang-dev/lin>
- License: Apache-2.0
- Minimum Lin version: `0.22.0`

## Requirements

- Lin `>= 0.22.0`
- Pure-Lin dependencies: `grove >=0.7.0` (`features = ["http"]`), `"lin-community/grpc" = ">=0.2.3"`, `"lin-community/resilience" = ">=0.1.0"`

## Features

- **Nacos 2.x gRPC (port 9848) Bidirectional Push (`NacosGrpcSession`, `NacosGrpcPayload`)**:
  - Protobuf `NacosGrpcMetadata` / `NacosGrpcPayload` + 5-byte gRPC message framing via `lin-community/grpc >=0.2.3` for `ServerCheckRequest`, `HealthCheckRequest`, `ConfigChangeNotifyRequest`, `NotifySubscriberRequest`, `InstanceRequest`, and `SubscribeServiceRequest`.
  - Bidirectional push state machine (`GrpcSessionState`: `Disconnected -> Connected -> Reconnecting -> Closed`) with typed `ServerPushEvent` (`ConfigChanged`, `ServiceChanged`, `ClientDetection`), automatic ACK frame generation, and `maxConfigBytes` / `maxInstances` caps.
  - Exposes `NACOS_GRPC_DEFAULT_PORT` (`9848`), `NACOS_GRPC_REQUEST_PATH` (`/Request/request`), and `NACOS_GRPC_BI_STREAM_PATH` (`/BiRequestStream/requestBiStream`).
- **Background `HeartbeatManager`**:
  - Thread-safe (`std.sync.RwLock`) auto-heartbeat & watch keepalive loop with jittered exponential backoff (`ComputeJitteredBackoffMs`), `HeartbeatStats`, automatic `.Reconnecting` trigger, and deterministic graceful `Stop()`.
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
"lin-community/nacos" = "0.1.6"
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

- Nacos 2.x gRPC (9848) provides wire codecs, bidirectional push session state machine, ACK framing, and background `HeartbeatManager`; HTTP v2 OpenAPI endpoints handle live config/service/auth/long-polling requests.
- Consul support covers KV (`Get`/`Put`/`Delete`) and agent/health service APIs; blocking index watches and session locks are not included.
- No embedded server or Raft consensus layer.
- Zero `unsafe` and zero FFI; networking requires `BuildTarget.HAS_NET`.

## Benchmarks (`Lin 0.22.0`, `aarch64-macos`, `--opt speed`, `samples=3, time=100ms`)

Measured with `lin bench --opt speed --time 100ms --samples 3 .`:

| Benchmark | `0.1.6` Median | `vs pre_opt` (`0.1.5`) | Alloc / Op |
| :--- | ---: | ---: | :--- |
| `BenchParseConsulServicesInto` (reusable `List[ServiceInstance]`) | **`44.0 us`** | **`-14.1%`** | `20.3 KB / 130` |
| `BenchParseConsulServices` (`32–33` Consul health entries) | **`44.5 us`** | **`-17.2%`** | `22.3 KB / 132` |
| `BenchParseNacosInstancesInto` (reusable `List[ServiceInstance]`) | **`33.6 us`** | **`-12.3%`** | `20.4 KB / 130` |
| `BenchParseNacosInstances` (`32–33` Nacos v2 JSON hosts) | **`33.7 us`** | **`-6.9%`** | `22.2 KB / 133` |
| `BenchMd5ConfigDigestInto` (~3.9 KiB YAML, reusable `List[U8]`) | **`13.8 us`** | **`-23.8%`** | **`0 B / 0`** |
| `BenchMd5ConfigDigest` (~3.9 KiB YAML config digest) | **`13.9 us`** | **`-15.2%`** | **`0 B / 0`** |
| `BenchSelectWeightedInstance` (`32` mixed-weight instances) | **`65.1 ns`** | **`-13.0%`** | **`0 B / 0`** |

## Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin bench --opt speed --samples 3 --time 100ms .
```
