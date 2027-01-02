# Roadmap — `nacos`

Target ecosystem tier: **Tier 2 Service Discovery & Configuration Client** (Pure-Lin Nacos 2.x + Consul HTTP v1).

## Maturity Tiers & Exit Criteria

| Stage | Target Grade | Exit Criteria |
| :--- | :---: | :--- |
| **Stage 1 (Current `0.1.6`)** | **A** | Pure-Lin Nacos v2 OpenAPI + gRPC 9848 codecs/state machine + `HeartbeatManager`, Consul HTTP v1 KV/service client, fast-path `*Into` scanners, zero-alloc MD5/weighted selection, clean `lin fmt --check`, `lin check --deny-warnings --include-tests`, `lin test --no-cache` (`def`, `--opt speed`, `--race`), `lin semver-check`, and Tier 2 docs suite. |
| **Stage 2 (`0.2.x` Full gRPC Live Wire)** | **A+** | End-to-end live HTTP/2 bidirectional `NacosGrpcClient` transport bound to `NacosGrpcSession` on port `9848`, Consul blocking index queries (`?index=&wait=`), and live integration harness against Nacos 2.3+ and Consul 1.18+. |
| **Stage 3 (`0.3.x` Production)** | **S** | Local snapshot/failover cache for offline config bootstrap, Consul distributed session locks, multi-server endpoint rotation with health tracking, and sustained Linux soak under registry failover. |

## Prerequisites & Upstream Dependencies

- `lin-community/grove >=0.7.0` (`features = ["http"]`)
- `lin-community/grpc >=0.2.3` (bidirectional streaming support for live Nacos 9848 transport)
- `lin-community/resilience >=0.1.0` (retry & circuit-breaking primitives)

## Tracked Work Items

1. **Live Nacos 9848 Bi-Stream Transport**: Wire `NacosGrpcSession` directly over `grpc.H2Conn` for live push-based config/service subscriptions without polling.
2. **Consul Blocking Queries & Session Locks**: Add `index`/`wait` long-poll support for `KvGet` and `HealthyServices`, plus Consul session create/renew/acquire/release APIs.
3. **Local Failover Snapshot**: Optional read-through cache allowing `NacosClient` to serve last-known-good config/instance lists during transient control-plane outages.
4. **Live Interop Verification**: Automated verification suite targeting upstream Nacos 2.x and Consul containers.
