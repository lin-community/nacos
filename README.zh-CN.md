[English](README.md) | 简体中文

# nacos

纯 Lin 实现的 **Nacos 2.x（HTTP OpenAPI + gRPC 9848 双向推送编解码与后台 `HeartbeatManager`）** 与 **Consul HTTP API v1** 客户端，基于 [`grove`](https://github.com/lin-community/grove)、[`grpc`](https://github.com/lin-community/grpc) 与 [`resilience`](https://github.com/lin-community/resilience) 构建。

- Lin 官方仓库：<https://github.com/linlang-dev/lin>
- 开源协议：Apache-2.0
- 最低兼容版本：`Lin >= 0.22.0`

## 环境要求

- Lin `>= 0.22.0`
- 纯 Lin 依赖：`grove >=0.7.0`（`features = ["http"]`）、`"lin-community/grpc" = ">=0.2.3"`、`"lin-community/resilience" = ">=0.1.0"`

## 功能特性

- **Nacos 2.x gRPC（端口 9848）双向推送（`NacosGrpcSession`、`NacosGrpcPayload`）**：
  - 基于 `lin-community/grpc >=0.2.3` 实现 `NacosGrpcMetadata` / `NacosGrpcPayload` Protobuf 与 5 字节 gRPC 帧封装，覆盖 `ServerCheckRequest`、`HealthCheckRequest`、`ConfigChangeNotifyRequest`、`NotifySubscriberRequest`、`InstanceRequest` 与 `SubscribeServiceRequest`。
  - 内置双向推送状态机（`GrpcSessionState`：`Disconnected -> Connected -> Reconnecting -> Closed`）、强类型 `ServerPushEvent`（`ConfigChanged`、`ServiceChanged`、`ClientDetection`）、自动 ACK 帧生成以及 `maxConfigBytes` / `maxInstances` 上限校验。
  - 导出常量：`NACOS_GRPC_DEFAULT_PORT`（`9848`）、`NACOS_GRPC_REQUEST_PATH`（`/Request/request`）、`NACOS_GRPC_BI_STREAM_PATH`（`/BiRequestStream/requestBiStream`）。
- **后台 `HeartbeatManager`**：
  - 线程安全（`std.sync.RwLock`）的自动心跳与监听保活循环，内置带抖动指数退避（`ComputeJitteredBackoffMs`）、`HeartbeatStats` 统计、自动触发 `.Reconnecting` 与确定性优雅停止 `Stop()`。
- **Nacos v2 OpenAPI（`NacosClient`）**：
  - 配置中心：`GetConfig`、`PublishConfig`、`RemoveConfig`，以及基于 MD5 的长轮询 `WatchConfigOnce`
  - 服务发现：`RegisterInstance`、`DeregisterInstance`、`Heartbeat`、`ListHealthyInstances` 以及加权轮询挑选 `SelectHealthyInstance`
  - 可选 `/nacos/v1/auth/login` 鉴权令牌缓存，遇到 HTTP 401/403 自动刷新一次
- **Consul HTTP API v1（`ConsulClient`）**：
  - KV 存储：`KvGet`、`KvPut`、`KvDelete`（解码 Base64 前先校验字节预算）
  - 服务发现：`RegisterService`、`DeregisterService`、`HealthyServices`
  - 可选 `X-Consul-Token` ACL 请求头
- **Sans-IO 纯核心（无 `HAS_NET` 目标亦可编译）**：
  - 零 `unsafe` 纯 Lin RFC 1321 MD5（`Md5Hasher`、`Md5Digest`、`Md5Hex`、`Md5TextHex`）
  - 严格 JSON 编解码器（`ParseNacosInstances`、`ParseNacosConfigResponse`、`ParseConsulKvValue`、`ParseConsulServices`），分配前强制校验 `RegistryLimits`
  - 确定性加权与平滑加权轮询（`SelectWeightedInstance`、`SelectSmoothWeightedInstance`）
- **安全与弹性**：
  - `baseUrl` 仅允许 `http://` 与 `https://`（拒绝内嵌账号密码、查询串、片段、空白字符及 `..`）
  - `namespace` / `group` / `dataId` / `serviceName` / `serviceId` 严拒 `/`、`\`、`..`、`?`、`#`、CR/LF/NUL 与控制字符
  - Consul KV Key 拒绝首尾 `/`、空段、`.`/`..`、`\`、`?`、`#` 与 CR/LF/NUL
  - 网络错误、超时及 `429`/`500`/`502`/`503`/`504` 通过 `resilience.RetryPolicy` 执行退避重试

## 安装

```toml
[dependencies]
"lin-community/nacos" = "0.1.4"
```

## 快速开始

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

## 错误处理

所有可能失败的公开函数均返回 `RegistryError`，包含 `kind: RegistryErrorKind`（`InvalidConfig`、`InvalidName`、`Http`、`Auth`、`NotFound`、`Parse`、`LimitExceeded`、`Timeout`、`Io`）、`message: String` 与可选 HTTP 状态码 `status: I64`。

## 已知限制（Known Limitations）

- Nacos 2.x gRPC（9848）提供线协议编解码、双向推送会话状态机、ACK 帧生成与后台 `HeartbeatManager`；实时配置/服务/登录/长轮询请求通过 HTTP v2 OpenAPI 端点完成。
- Consul 支持 KV（`Get`/`Put`/`Delete`）及服务注册与健康检查查询，暂不含 blocking query 长监听与 session 锁。
- 不含内置服务端与 Raft 共识。
- 零 `unsafe`、零 FFI；网络客户端需要 `BuildTarget.HAS_NET`。

## 性能基准（`Lin 0.22.0-rc.1`，Apple M6 `aarch64-macos`，`samples=5, time=200ms`）

实跑 `lin bench . --samples 5 --time 200ms`：

| 基准用例 | `0.1.3` 基线 | `0.1.4` | 加速比 | 每次分配（`0.1.3` → `0.1.4`） |
| :--- | ---: | ---: | ---: | :--- |
| `BenchParseConsulServicesInto`（复用 `List[ServiceInstance]`） | `281.0 us` | **`42.0 us`** | **6.69x** | `175.3 KB / 984` → **`20.4 KB / 130`** |
| `BenchParseConsulServices`（32–33 条 Consul 健康服务） | `281.0 us` | **`42.1 us`** | **6.67x** | `175.3 KB / 984` → **`22.4 KB / 132`** |
| `BenchParseNacosInstancesInto`（复用 `List[ServiceInstance]`） | `159.4 us` | **`31.0 us`** | **5.14x** | `74.8 KB / 407` → **`20.3 KB / 130`** |
| `BenchParseNacosInstances`（32–33 条 Nacos v2 JSON 实例） | `159.4 us` | **`31.3 us`** | **5.09x** | `74.8 KB / 407` → **`22.1 KB / 132`** |
| `BenchMd5ConfigDigestInto`（~3.9 KiB YAML，复用 `List[U8]`） | `44.4 us` | **`13.4 us`** | **3.31x** | **`0 B / 0`** |
| `BenchMd5ConfigDigest`（~3.9 KiB YAML 配置摘要） | `44.4 us` | **`13.4 us`** | **3.31x** | `36 B / 1` |
| `BenchSelectWeightedInstance`（32 个混合权重实例挑选） | `88.8 ns` | **`65.9 ns`** | **1.35x** | **`0 B / 0`** |

## 本地校验命令

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```
