# Listen Stream Server 端 全面审查报告

> **审查日期**: 2026-03-15  
> **审查人**: 资深架构师 + PMP  
> **代码路径**: `/Users/aji/test/server`  
> **参考文档**: `docs/p2.md`（d1）、`docs/listen-stream-redesign.md`（d2）  
> **版本标识**: `listen-stream-v2`（monorepo，github.com/xiaoxiao0301/listen-stream-v2）

---

## 目录

1. [项目完成度评估](#一项目完成度评估)
2. [文档与代码一致性](#二文档与代码一致性)
3. [代码质量与架构分析](#三代码质量与架构分析)
4. [风险与问题点](#四风险与问题点)
5. [下一步建议](#五下一步建议)
6. [附录：服务与文件索引](#六附录服务与文件索引)

---

## 一、项目完成度评估

### 1.1 总体评分

| 维度 | 得分 | 说明 |
|------|------|------|
| 核心功能完成度 | **78/100** | 主链路均可工作，少量功能已实现但未激活 |
| 架构升级完成度 | **85/100** | d2 中的大部分架构改进已落地 |
| 代码质量 | **72/100** | 部分不一致、注释代码较多 |
| 测试覆盖 | **45/100** | 单元测试散点分布，无集成测试套件 |
| 文档同步 | **55/100** | 代码超越文档，但文档未及时更新 |
| **综合评分** | **🟡 75/100** | — |

---

### 1.2 服务列表（实际 vs 文档预期）

| 服务 | d1 描述 | d2 设计 | 代码实现 | 状态 |
|------|---------|---------|---------|------|
| auth-svc | ✅ 端口 8001 | ✅ | HTTP:8001 + gRPC:9010 | ✅ 已实现（超预期：加了 gRPC）|
| proxy-svc | ✅ 端口 8002 | ✅ | HTTP:8002 + gRPC配置化 | ✅ 已实现 |
| sync-svc | ✅ 端口 8003 | ✅ | WebSocket + HTTP | ✅ 已实现 |
| admin-svc | ✅ 端口 8004 | ✅ | HTTP 独立 | ✅ 已实现 |
| **user-svc** | ❌ 未提及 | ⚠️ 部分提及 | HTTP:8003 + gRPC:9003 | ⚠️ **新增服务，d1 未记录** |

> **重要发现**：代码中将原 `sync-svc` 承担的用户内容功能（收藏、历史、歌单）独立为 `user-svc`，这是 d2 领域模型里的"用户内容"域的正确落地，但 d1/d2 文档均未明确描述 user-svc 作为独立进程存在。

---

### 1.3 功能完成度明细

#### ✅ 已完整实现

**认证域 (auth-svc)**
- 手机号 + 短信验证码登录（支持 Aliyun / Tencent / Twilio / LogProvider 四级 fallback）
- JWT（AT） + Opaque Refresh Token（RT = SHA-256 Hash 存 DB）
- Token 版本号机制（密钥轮换时全局撤销旧 Token）
- 设备管理（上限 5 台，登录超限自动清除最旧设备）
- Consul KV 配置加载（启动失败才用本地默认值）
- Consul 服务注册 + 健康检查
- gRPC Server（auth/v1 proto）
- 定时清理过期短信验证码 + 设备 + 发送记录

**API 网关域 (proxy-svc)**
- 完整三级缓存（L1 内存 1000 条 5min → L2 Redis → L3 Stale 24h）
- SingleFlight 防缓存击穿
- 多源 Fallback 链（QQ Music → Joox → NetEase → Kugou）
- 每个上游源独立 CircuitBreaker（closed / open / half-open）
- 双维度速率限制（IP: 100/s burst200 + User: 500/s burst1000）
- OpenTelemetry 请求追踪 middleware
- CORS / Recovery / RequestID / Logging 全链路中间件
- gRPC 调用 auth-svc 和 user-svc（连接池复用）
- 所有音乐 API 路由（banner/playlist/singer/ranking/radio/mv/album/song/search/lyric）
- 歌曲播放 URL Fallback（自动降级到备用源）
- 歌词 Fallback（上游失败时调 gdstudio.xyz 外部 API）
- 音频流代理（GetSongStream 路由）
- 用户内容路由（需认证，转发到 user-svc 的收藏/历史/歌单 CRUD）

**用户内容域 (user-svc)**
- 收藏增删查（软删除、Redis Pub/Sub 发布事件）
- 播放历史增查（硬删除历史保留策略：cron 每天凌晨 2 点清理，保留最新 500 条）
- 用户歌单 CRUD + 歌单-歌曲关联管理
- gRPC Server（user/v1 proto，供 proxy-svc 调用）
- Redis 事件发布（双通道兼容：新命名空间 + legacy 通道）

**实时同步域 (sync-svc)**
- WebSocket 连接管理（最大 10000 并发，超限返回503）
- Redis Pub/Sub 跨实例广播（订阅两个通道版本，迁移期兼容）
- 离线消息队列（Redis List，ACK Token 机制，限 100 条/用户，TTL 7天）
- 心跳检测（connection.go 中实现）
- 事件去重（2 分钟窗口，防重复推送）
- 内部服务认证（`X-Internal-Token`）
- Prometheus 指标暴露 `/metrics`
- 在线状态查询 API

**管理域 (admin-svc)**
- 初始化 API（Setup）+ 系统状态检测
- 管理员登录（用户名+密码）+ TOTP 2FA（启用/验证/禁用）
- 角色分层（SUPER_ADMIN 全权 / ADMIN 只读管理）
- 配置管理（读写 Consul KV，写入 PostgreSQL 历史，支持回滚）
- 操作审计日志（分页查询 + CSV 导出）
- 异常活动检测（模型定义 + 解决接口）
- 每日统计聚合（cron 凌晨执行，Dashboard 实时指标 Redis 缓存）
- 登录速率限制（Redis，5次/分钟）

**共享模块 (shared/)**
- `pkg/breaker` — CircuitBreaker（三态，可配置）+ 测试
- `pkg/config` — Consul KV + 文件配置双轨，服务配置模型，Watcher，缓存30s，Validator
- `pkg/consul` — 服务注册 + 服务发现
- `pkg/crypto` — AES-256-GCM / Argon2id hash / KeyGen / Mask
- `pkg/db` — pgxpool 封装 + 健康检查 + 统一 migration runner
- `pkg/errors` — 结构化错误 + 测试
- `pkg/grpc` — Server / Client / Interceptors（auth/logging/ratelimit/recovery/tracing）
- `pkg/httputil` — 统一响应体
- `pkg/jwt` — JWT Manager（HS256）+ 测试
- `pkg/limiter` — 令牌桶速率限制 + 测试
- `pkg/logger` — zap 封装 + 日志轮转
- `pkg/redis` — Redis 客户端封装 + 键命名规范 + Pub/Sub + SingleFlight
- `pkg/telemetry` — OpenTelemetry 初始化

**基础设施 (infra/)**
- Docker Compose（dev/services/production 三套）
- Consul 配置
- Prometheus + Grafana + Alertmanager
- ELK Stack（Elasticsearch + Logstash + Kibana）
- OpenTelemetry Collector + Jaeger（分布式追踪）

---

#### ⚠️ 部分实现（已写代码但未激活或不完整）

| 功能 | 状态 | 说明 |
|------|------|------|
| 缓存预热（WarmUp） | 代码完整，**生产路径全部注释** | `proxy-svc/cmd/main.go` 第 87–106 行注释了 warmupService 启动及定时任务；warmUpHotData 内部数据为 TODO 占位符 |
| 增强健康检查 | 代码完整，**被简单替换** | `public.GET("/health")` 直接返回 ok，HealthChecker 对象已创建但路由已注释掉 |
| 歌词降级 URL | 功能可用，**地址硬编码** | `song_handler.go` 中 `music-api.gdstudio.xyz` 地址未走 Consul KV 配置 |
| Consul配置热更新 Watcher | 代码完整，**服务未启动 Watch goroutine** | `shared/pkg/config/watcher.go` 实现了 Watch，但各服务 main.go 均未启用 |

---

#### ❌ 未实现（d1/d2 有明确描述但代码缺失）

| 功能 | 来自 | 说明 |
|------|------|------|
| proxy-svc Token 版本校验 | d2 设计 | proxy 中间件只做签名+过期校验，不验证 `token_version` 是否与 Redis 中用户当前版本一致，无法在网关层实时阻断被撤销的 Token |
| proxy-svc 转发 `/auth/*` 路由 | d1 明确描述 | d1 中 proxy 作为"统一入口"，包含 `/auth/*` 反向代理到 auth-svc；当前代码中 auth 路由不经过 proxy，客户端需直连 auth-svc |
| proxy-svc 转发 `/devices/*` 路由 | d1 设计 | 设备管理 API 在 auth-svc 实现，但 proxy-svc 无对应转发路由 |
| SMS 发送频率 Redis 限流 | d2 改进 | 当前使用 DB 查询（`CountRecent`）判断频率，高并发下存在 TOCTOU 竞争；d2 要求用 Redis 原子计数 |
| 管理后台用户管理（禁用/角色变更） | d1/d2 | admin-svc handler 中未见 `/users` 相关 HTTP 路由（仅有 admin accounts），无法通过 admin 控制台管理普通用户 |
| 播放进度上报与跨设备续播 | d1 明确 | user-svc 有 history handler，但未见进度（`position_seconds`）字段和同步逻辑 |
| IP 绑定 Token（可选功能开关） | d2 设计 | auth-svc jwt_service 中 `IPBindingEnabled` 字段存在，但 main.go 硬编码为 `false`，未接入 Consul 功能开关 |

---

## 二、文档与代码一致性

### 2.1 d1 → 代码差异

| d1 描述 | 代码实际 | 差异性质 |
|---------|---------|---------|
| 4 个微服务 | **5 个微服务**（多了 user-svc）| 代码超越文档 |
| sync-svc 含收藏/历史/歌单逻辑 | 已单独抽为 user-svc | 架构演进，d1 未更新 |
| `shared/go` 含 config/crypto/rdb | 实际新增了 breaker/consul/errors/grpc/httputil/jwt/limiter/logger/migration/telemetry | 模块显著增加，d1 只是起点 |
| proxy-svc 反向代理 auth-svc | proxy-svc **直接 gRPC 调用** auth-svc，不做 HTTP 反向代理 | 架构变更（gRPC 替代 HTTP 代理） |
| sqlc 生成代码 | 大部分已用 sqlc，但 auth-svc repository 为手写 SQL | 部分偏离 |
| DB 表: `phone`+`role`+`disabled` | auth-svc 实际字段：`phone`+`token_version`+`is_active`；`role` 字段仅在 admin_users | 字段设计变化 |

### 2.2 d2 → 代码一致性

| d2 设计项 | 是否落地 | 备注 |
|----------|---------|------|
| 三级缓存（L1/L2/L3）| ✅ 完全落地 | proxy-svc/internal/cache/layer.go |
| Consul 服务发现 + 配置热更新 | ✅ 发现已落地；热更新 Watch 未激活 | |
| OpenTelemetry 链路追踪 | ✅ 中间件已接入 | |
| 熔断器（每源独立）| ✅ proxy-svc upstream/breaker.go | |
| SMS 多厂商 Fallback | ✅ Aliyun/Tencent/Twilio/Log | |
| Token 版本号 | ✅ auth-svc 层已完整实现 | proxy 层未校验 |
| gRPC 内部通信 | ✅ proto 定义 + 生成代码齐全 | |
| 离线消息队列 + ACK | ✅ sync-svc offline 包 | |
| 心跳机制 | ✅ ws/connection.go | |
| 配置分层（文件 + Consul KV）| ✅ | |
| 配置历史 + 回滚 | ✅ admin-svc | |
| 异常操作告警 | ⚠️ 数据模型有，检测逻辑未见自动触发 | |
| 审计日志 CSV 导出 | ✅ export_service.go | |
| IP 绑定功能开关 | ❌ 硬编码 false | |
| 缓存预热 | ⚠️ 代码注释 | |
| Redis Pub/Sub 广播 | ✅ | |
| 速率限制（IP + User 双维）| ✅ proxy-svc | |

### 2.3 代码中存在但文档未覆盖的内容

- **user-svc** 作为独立服务（含 gRPC server、cron 清理、事件发布）
- **gRPC interceptor 体系**（auth、logging、ratelimit、recovery、tracing）
- **日志轮转**（shared/pkg/logger/rotate.go）
- **SMS 统计**（auth-svc/service/sms/stats.go）
- **代理音频流**（proxy-svc GetSongStream 路由）
- **sync-svc 事件去重**（2 分钟窗口）
- **双通道兼容**（legacy sync:user: + 新 ls:pubsub:sync:user:）

---

## 三、代码质量与架构分析

### 3.1 架构合理性

**✅ 优点**
- Monorepo 结构清晰，shared 包职责边界明确，各服务 vendor 目录独立，构建互不依赖
- 服务间通信统一走 gRPC，proto 文件版本化（v1），接口契约清晰
- 域模型（domain/）与基础设施（repository/）分层，符合 DDD 思路
- 配置分层（启动文件 vs Consul KV）设计合理，支持不同变更频率的配置分开管理
- 所有服务均实现优雅关闭（signal.SIGTERM + ctx timeout）

**⚠️ 问题**

| 编号 | 问题描述 | 位置 | 严重程度 |
|------|---------|------|---------|
| A-1 | proxy-svc 速率限制器的清理策略（超 1 万条才整体清空）是粗暴的 O(N) 丢弃，活跃 IP 刚建的限速计数器也会被清掉，导致限速短暂失效 | `middleware/rate_limiter.go` L95~108 | 中 |
| A-2 | sync-svc 中 `authGRPCAddr` 默认值为 `localhost:9001`，与 auth-svc 实际 gRPC 端口 `9010` **不一致**；若 Consul 配置不完整则连接失败 | `sync-svc/cmd/main.go` L64 | 高 |
| A-3 | admin-svc 使用自己本地的 `pkg/jwt/jwt.go` 而非 `shared/pkg/jwt`，重复实现且行为可能存在细微差异 | `admin-svc/pkg/jwt/jwt.go` | 低 |
| A-4 | admin-svc migration 管理器用 `*sql.DB`，其余逻辑用 `pgxpool`，一个服务两个数据库连接对象；其他服务统一用 shared migration runner | `admin-svc/cmd/main.go` L75~86 | 低 |
| A-5 | user-svc main.go 使用标准库 `log`，其他服务使用 `shared/pkg/logger`（zap），风格不统一，且标准 `log` 无结构化字段 | `user-svc/cmd/main.go` | 低 |

### 3.2 安全相关

| 编号 | 安全问题 | 位置 | 严重程度 |
|------|---------|------|---------|
| S-1 | **proxy-svc 中间件未校验 token_version**：当 admin 禁用用户或执行密钥轮换后，该用户已发出的 AT 在 proxy 层仍然有效直到过期（最长 24h）。proxy 中间件只验证签名和 IP，不查询 Redis 中的当前版本 | `proxy-svc/middleware/auth.go` | ⚠️ 高 |
| S-2 | **短信频率限制基于 DB 查询**（`CountRecent`），高并发下存在 TOCTOU 竞争：两个并发请求同时通过频率检查，各自发送短信，实际发了两条 | `auth-svc/service/sms/service.go` L40~45 | 中 |
| S-3 | **歌词降级外部 URL 硬编码**在业务代码中（`music-api.gdstudio.xyz`），无法动态变更，若该域名解析失败会导致歌词接口报错 | `proxy-svc/handler/song_handler.go` L108 | 低 |
| S-4 | proxy-svc `RequiredAuth` middleware 验证 IP 绑定时使用 `c.ClientIP()`，Gin 在有反向代理时会优先读取 `X-Forwarded-For`，可被伪造。若 `CheckIPBinding` 上线，需配合 `TrustedProxies` | `proxy-svc/middleware/auth.go` | 低（当前 IP 绑定关闭，潜在） |
| S-5 | auth-svc 默认 JWT Secret 为 `"default-jwt-secret-change-me"`，若 Consul 不可达时以该密钥签发 Token，存在密钥泄露风险 | `auth-svc/cmd/main.go` L59 | 中（依赖运维规范） |

### 3.3 潜在 Bug 与逻辑漏洞

| 编号 | 描述 | 位置 | 严重程度 |
|------|------|------|---------|
| B-1 | proxy-svc 启动时 `appConfig, _ = configManager.LoadAppConfig()` 在 err != nil 分支里**重复调用 LoadAppConfig 且忽略了前一个 err**，如果 Consul 持续不可用会进入死循环式静默降级，appConfig 可能是 nil | `proxy-svc/cmd/main.go` L57~61 | 中 |
| B-2 | FallbackManager `GetSongURL` 最后返回 `ErrSongNotFound` 的条件是 `lastErr == nil`，但只有所有 client 都返回 `(nil, nil)` 时才会走到这里，实际上无法触发，逻辑分支存在死代码 | `upstream/fallback_manager.go` L60~63 | 低 |
| B-3 | `RateLimiter.cleanup()` 在高并发下，`lastCleanup` 时间更新不在 lock 内（更新在 `cleanupMu` 外头），多个 goroutine 可能并发执行清理逻辑 | `middleware/rate_limiter.go` L85~103 | 中 |
| B-4 | sync-svc 离线消息 `Queue.Push` 使用 Pipeline 写入，但 `pipe.LTrim` 中的 maxOfflineMessages 为包级常量，若将来允许每用户配置不同上限，此处无法扩展 | `offline/queue.go` L69 | 低（设计约束） |
| B-5 | user-svc `cron.CronManager.Stop()` 调用 `m.cron.Stop()` 返回 `ctx.Done()` 后阻塞等待，但没有超时保护；若正在运行的清理任务超时（>30min），进程无法退出 | `cron/cron.go` L67 | 低 |

### 3.4 技术债务

| 类型 | 描述 | 位置 |
|------|------|------|
| 注释代码 | proxy-svc main.go 约 40 行注释（warmup、cleanup、健康检查）未清理，影响可读性 | `proxy-svc/cmd/main.go` L87–106, L297 |
| TODO 占位 | `warmUpHotData` 内用硬编码 mock 数据，带 TODO 注释，生产不可用 | `proxy-svc/cmd/main.go` L435 |
| Deprecated 注释 | `FallbackManager.GetSongURLWithFallback` 标注 Deprecated 未删除，仍占据文件空间 | `upstream/fallback_manager.go` L69+ |
| 重复实现 | admin-svc 有独立 JWT、crypto、database 包，与 shared 重复 | `admin-svc/pkg/` |
| 非统一日志 | user-svc 用标准库 `log`，其余用 `shared/pkg/logger` | `user-svc/cmd/main.go` |
| 硬编码配置 | sync-svc auth gRPC 地址默认端口错误、歌词降级 URL、IP 绑定开关 | 多处 |

---

## 四、风险与问题点

### 4.1 高风险（可能导致功能失效或安全漏洞）

#### R-1：Token 撤销在 proxy 层不生效
**描述**：admin 禁用用户或用户执行登出/密钥轮换后，已签发的 AT 在 proxy-svc 层仍然有效，直到自然过期（最长 24h）。  
**根因**：proxy-svc `middleware/auth.go` 只解码 JWT 签名校验，不查询 Redis 的 `token_version`。  
**影响**：被封号用户可继续访问所有需要认证的 API 长达 24 小时。  
**修复**：在 proxy 中间件完成 JWT 签名验证后，通过 `gRPC` 调用 auth-svc 验证 token_version（使用 tokenVersionCache 缓存 30s 避免每次查 DB）；或将 token_version 的 Redis Key 设计为 proxy 可直接读取（shared/redis/keys.go 已有 `AuthUserTokenVersion` 键）。

#### R-2：sync-svc gRPC 连接端口错误
**描述**：sync-svc 连接 auth-svc 的 gRPC 地址默认端口为 `9001`，但 auth-svc 实际监听 `9010`。  
**影响**：若 Consul 中 `services/auth-svc/grpc_addr` 未配置，sync-svc 启动即失败（Fatal）。  
**修复**：修改 sync-svc/cmd/main.go 中默认值为 `localhost:9010`，并在 Makefile/QUICKSTART.md 中记录。

#### R-3：proxy-svc 配置加载失败后 appConfig 为 nil
**描述**：当 Consul 不可用时，代码在 `err != nil` 分支再次调用 `configManager.LoadAppConfig()` 且忽略返回值，appConfig 仍可能为 nil，后续访问 appConfig.RedisHost 等字段会 panic。

---

### 4.2 中等风险（影响稳定性或可运维性）

| 编号 | 描述 |
|------|------|
| R-4 | SMS 频率限制 TOCTOU：高频并发时同一手机号可能同时通过检查并各自发码 |
| R-5 | 缓存预热未激活：proxy-svc 冷启动时 L1/L2 全部为空，首批请求直接穿透到上游，可能触发 QQ Music API 限流 |
| R-6 | admin-svc 在 Consul 不可用时直接 `log.Fatalf`（不同于其他服务降级到默认值），导致 admin 面板全部不可用 |
| R-7 | 配置热更新 Watcher 未激活：Consul KV 变更后，各服务需重启才能生效，与 d2 设计"热更新"目标不符 |

---

### 4.3 阻塞未来开发的问题

| 编号 | 描述 | 影响的功能 |
|------|------|-----------|
| R-8 | proxy-svc 无 `/devices` 转发路由 | 客户端设备管理页面需直连 auth-svc，客户端路由配置复杂 |
| R-9 | 播放进度字段缺失 | 跨设备续播无法实现（history 中无 position_seconds 字段） |
| R-10 | admin-svc 无普通用户管理 HTTP handler | 管理面板无法查看/禁用普通用户 |
| R-11 | IP 绑定功能开关硬编码关闭 | d2 设计的可选严格模式无法通过 Consul KV 动态开启 |

---

## 五、下一步建议

### P0 — 必须修复（阻断安全或主链路）

#### 5.1.1 修复 Token 撤销在 proxy 层不生效（R-1）

在 `proxy-svc/internal/middleware/auth.go` 的 Auth 中间件中，JWT 签名校验通过后增加 token_version 验证：

```go
// 在 JWT 验证通过后，增加 token_version 校验（30s Redis 缓存）
currentVersion, err := getTokenVersionFromCache(ctx, redisClient, claims.UserID)
if err == nil && claims.TokenVersion != currentVersion {
    c.AbortWithStatusJSON(401, gin.H{"message": "Token has been revoked"})
    return
}
```

Redis Key 格式复用 `shared/pkg/redis/keys.go` 已定义的 `AuthUserTokenVersion(userID)` 键，无需 DB 查询。

#### 5.1.2 修复 sync-svc gRPC 默认端口（R-2）

```go
// sync-svc/cmd/main.go
// Before:
authGRPCAddr := configManager.GetWithDefault("services/auth-svc/grpc_addr", "localhost:9001")
// After:
authGRPCAddr := configManager.GetWithDefault("services/auth-svc/grpc_addr", "localhost:9010")
```

#### 5.1.3 修复 proxy-svc 配置加载 nil 崩溃（R-3）

```go
// proxy-svc/cmd/main.go
if err != nil {
    log.Warn("Failed to load config from Consul, using defaults", ...)
    appConfig = config.DefaultAppConfig() // 使用明确的默认值函数，不重复调用
}
```

---

### P1 — 必须补齐功能（MVP 完整性）

#### 5.2.1 激活缓存预热

取消注释 `proxy-svc/cmd/main.go` 中的 warmup goroutine，并将 `warmUpHotData` 替换为真实的上游 API 调用（获取热门 banner 和 playlist）。

#### 5.2.2 激活增强健康检查

将 `public.Any("/health", healthChecker.Check)` 取消注释，删除简单占位版本。

#### 5.2.3 短信频率限制改为 Redis 原子计数

```go
// 替换 CountRecent DB 查询为 Redis INCR + EXPIRE
key := fmt.Sprintf("sms:rate:%s", phone)
count, err := rdb.Incr(ctx, key).Result()
if count == 1 {
    rdb.Expire(ctx, key, 60*time.Second)
}
if count > 1 {
    return nil, domain.ErrSMSTooFrequent
}
```

#### 5.2.4 添加播放进度字段

在 user-svc `history` 表 migration 中增加 `position_seconds INT DEFAULT 0`，history handler 对应增加 position 参数。

#### 5.2.5 添加普通用户管理 Handler（admin-svc）

在 admin-svc 增加 `user_handler.go`，通过 gRPC 调用 user-svc 或直连 DB（参考 admin/v1 proto 是否已定义 ListUsers），增加路由：
```
GET    /api/v1/admin/users            # 分页查询
PUT    /api/v1/admin/users/:id/disable # 禁用用户
PUT    /api/v1/admin/users/:id/role    # 角色变更（SUPER_ADMIN）
```

#### 5.2.6 在 proxy-svc 添加 /devices 转发路由

```go
// proxy-svc/cmd/main.go setupRouter 中添加
authenticated.GET("/devices", authClient.ListDevices)
authenticated.DELETE("/devices/:id", authClient.RemoveDevice)
```

---

### P2 — 必须修复的技术债务

| 优先级 | 任务 |
|--------|------|
| P2-1 | 将 admin-svc 的 JWT/crypto/database 改依赖 shared 包，删除本地重复实现 |
| P2-2 | user-svc main.go 换用 `shared/pkg/logger` 替代 `log` |
| P2-3 | 删除 `upstream/fallback_manager.go` 中 Deprecated 注释代码块 |
| P2-4 | 清理 proxy-svc/cmd/main.go 中全部注释代码，提取成独立函数 |
| P2-5 | 将歌词降级 URL 提取到 Consul KV（`proxy-svc/lyric_fallback_url`）|
| P2-6 | 修复 RateLimiter.cleanup() lastCleanup 更新不在锁内的竞态 |

---

### P3 — 文档与测试补充

| 任务 | 说明 |
|------|------|
| 更新 d1/d2 文档 | 反映 user-svc 独立服务、gRPC 架构、proto 接口定义、实际端口表 |
| 补充 QUICKSTART.md | 说明 Consul KV 需配置的 key 列表（含 `services/auth-svc/grpc_addr`）|
| 激活 Consul 热更新 Watcher | shared/pkg/config/watcher.go 已就绪，各服务 main.go 启动 goroutine 即可 |
| 完善集成测试 | 当前测试均为单元级（手动 mock），建议补充基于 Docker Compose `test` profile 的 E2E 冒烟测试 |
| 补充 IP 绑定功能开关 | 将 `IPBindingEnabled` 读自 Consul KV `features/token_ip_binding` |
| 文档输出 proto 接口契约 | 基于 shared/proto/*.proto 生成 API 文档 |

---

## 六、附录：服务与文件索引

### 6.1 服务端口与协议总览

| 服务 | HTTP 端口 | gRPC 端口 | Consul 注册名 |
|------|-----------|-----------|--------------|
| auth-svc | 8001 | 9010 | auth-svc |
| proxy-svc | 8002（可配置）| 可配置 | proxy-svc |
| user-svc | 8003 | 9003 | user-svc |
| sync-svc | 可配置 | — | sync-svc |
| admin-svc | 可配置 | — | admin-svc |

### 6.2 主要问题文件快速定位

| 问题 | 文件 | 行号 |
|------|------|------|
| Token 版本不校验 | `proxy-svc/internal/middleware/auth.go` | 全文 |
| gRPC 端口错误默认值 | `sync-svc/cmd/main.go` | ~64 |
| Config nil 崩溃 | `proxy-svc/cmd/main.go` | ~57–61 |
| 注释代码未清理 | `proxy-svc/cmd/main.go` | 87–106 |
| Deprecated 死代码 | `proxy-svc/internal/upstream/fallback_manager.go` | 69+ |
| RateLimiter 竞态 | `proxy-svc/internal/middleware/rate_limiter.go` | 85–103 |
| 歌词硬编码 URL | `proxy-svc/internal/handler/song_handler.go` | ~108 |

### 6.3 测试文件分布

| 服务 | 测试文件 | 覆盖内容 |
|------|---------|---------|
| auth-svc | handler/ + service/ + repository/ | gRPC server, handler, jwt_service, sms, device |
| proxy-svc | cache/ + upstream/ | cache layer, upstream client |
| sync-svc | ws/ + offline/ + pubsub/ + handler/ | manager, dedup, offline queue, pubsub |
| user-svc | cron/ + event/ | cleanup cron, event publisher |
| shared | 各包均有 _test.go | breaker, config, crypto, db, grpc, jwt, limiter, logger, redis |

> 注：无跨服务集成测试，所有 repository 测试均需真实 DB 连接（未使用 mock），本地运行需 Docker 环境。

---

*本报告由架构师基于代码静态分析生成，建议在 code review 会议中与团队逐条确认优先级后排入 Sprint。*
