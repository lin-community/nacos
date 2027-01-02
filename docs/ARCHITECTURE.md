# Architecture — `nacos` (`0.1.6`)

Pure-Lin client for Nacos 2.x (HTTP OpenAPI + gRPC 9848 bidirectional push codecs & `HeartbeatManager`) and Consul HTTP API v1 (`lin >= 0.22.0`, Apache-2.0, zero FFI, zero `unsafe`).

## 1. Layered Module DAG (`src/`)

```text
Layer 3 (Networked Clients & Background Runtime — Requires HAS_NET):
  src/nacos_client.lin       NacosClient (v2 HTTP OpenAPI config/naming/auth/long-poll)
  src/consul_client.lin      ConsulClient (HTTP API v1 KV + agent/health discovery)
  src/heartbeat_runner.lin   Background HeartbeatManager loop (RwLock, jittered backoff)
          │
Layer 2 (Protocol State Machines & Fast-Path Codecs — Pure Sans-IO):
  src/grpc_protocol.lin      NacosGrpcSession state machine (Disconnected/Connected/Reconnecting/Closed)
  src/grpc_proto_wire.lin    Nacos 2.x gRPC 9848 protobuf metadata/payload + 5B gRPC framing
  src/heartbeat.lin          HeartbeatConfig, HeartbeatStats, ComputeJitteredBackoffMs
  src/codec.lin              Form/JSON envelope codecs & RegistryLimits budget enforcement
  src/codec_nacos_fast.lin   Single-pass Nacos v2 instance scanner (*Into reusable lists)
  src/codec_consul_fast.lin  Single-pass Consul service scanner (*Into reusable lists)
  src/codec_fast_scan.lin    Shared JSON fast-scan primitives
  src/selector.lin           Weighted & Smooth Weighted Round-Robin (SWRR) instance selectors
          │
Layer 1 (Primitives, Security Validation & Types):
  src/md5.lin                Pure-Lin RFC 1321 MD5 (Md5Hasher, Md5Digest, Md5Hex, Md5TextHex)
  src/validate.lin           Strict baseUrl, identifier, Consul key, header & MD5 validators
  src/types.lin              NacosConfig, ConsulConfig, RegistryLimits, ServiceInstance
  src/errors.lin             RegistryErrorKind, RegistryError
```

External pure-Lin dependencies (`lin.toml`):
- `grove >=0.7.0` (`features = ["http"]`) for HTTP pooling/transport
- `lin-community/grpc >=0.2.3` for Nacos 2.x gRPC 9848 framing
- `lin-community/resilience >=0.1.0` for `RetryPolicy` on transient failures

## 2. Core Contracts & Invariants

1. **Sans-IO Separation**:
   - All JSON/form/gRPC codecs, RFC 1321 MD5 hashing, weighted selectors, input validation, and the `NacosGrpcSession` push state machine have zero OS/socket side effects and compile cleanly without `HAS_NET`.
2. **Input Hygiene & SSRF/Injection Defense (`src/validate.lin`)**:
   - `baseUrl` strictly permits only `http://` and `https://` with no embedded credentials, query, fragment, whitespace, or `..`.
   - Identifiers (`namespace`, `group`, `dataId`, `serviceName`, `serviceId`) reject `/`, `\`, `..`, `?`, `#`, CR/LF/NUL, and control characters.
   - Consul KV keys reject leading/trailing `/`, empty segments, `.`, `..`, `\`, `?`, `#`, and control bytes.
3. **Pre-Allocation Budgets (`RegistryLimits`)**:
   - `maxConfigBytes`, `maxInstances`, and `timeoutMs` are enforced prior to JSON/Base64 decoding (`RegistryErrorKind.LimitExceeded`).
4. **Nacos 2.x gRPC Bidirectional Push & Heartbeat Safety**:
   - `NacosGrpcSession` handles `ServerCheckRequest`, `HealthCheckRequest`, `ConfigChangeNotifyRequest`, `NotifySubscriberRequest`, `InstanceRequest`, and `SubscribeServiceRequest`, emitting typed `ServerPushEvent` values and automatic ACK frames.
   - `HeartbeatManager` guards shared state with `std.sync.RwLock`, applies jittered exponential backoff on errors, transitions to `.Reconnecting`, and shuts down deterministically via `Stop()`.

## 3. Failure & Degradation Behavior

| Failure Mode | Contract & Error Surface |
| :--- | :--- |
| Invalid URL, identifier, Consul key, or header control byte | Rejected locally before I/O (`InvalidConfig` / `InvalidName`) |
| Nacos auth token expiry (HTTP 401/403) | Automatically refreshes `/nacos/v1/auth/login` token once before failing (`Auth`) |
| Transient network, timeout, or HTTP `429`/`500`/`502`/`503`/`504` | Retried according to `resilience.RetryPolicy`; final error returned (`Http`/`Timeout`/`Io`) |
| Config/Base64 payload or instance list exceeding `RegistryLimits` | Fails closed before allocation (`LimitExceeded`) |
| Unhealthy or zero-weight instances during selection | Filtered out; returns `NotFound` if no healthy positive-weight instances remain |

## 4. Non-Goals & Known Boundaries

- Nacos 2.x gRPC (port 9848) provides wire codecs, bidirectional push session state machine, ACK framing, and `HeartbeatManager`; live HTTP v2 OpenAPI handles config/service/auth/long-polling requests.
- Consul support covers KV (`KvGet`/`KvPut`/`KvDelete`) and agent/health service APIs; blocking index watches and Consul session locks are not included.
- No embedded registry server or Raft consensus engine.
