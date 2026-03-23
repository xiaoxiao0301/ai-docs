# Listen Stream — Server 端代码实施计划文档

> **文档版本**: 1.0  
> **制定日期**: 2026-03-15  
> **制定人**: 资深后端架构师  
> **参考来源**: p2.md（d1）、listen-stream-redesign.md（d2）、server-review-2026-03-15.md（r1）  
> **代码仓库**: `github.com/xiaoxiao0301/listen-stream-v2`（monorepo）

---

## 目录

1. [项目现状总结](#一项目现状总结)
2. [差距分析（需求 / 架构 / 代码）](#二差距分析需求--架构--代码)
3. [架构与技术问题分析](#三架构与技术问题分析)
4. [实施计划（核心部分）](#四实施计划核心部分)
5. [优先级路线图](#五优先级路线图)
6. [最终交付物清单](#六最终交付物清单)

---

## 一、项目现状总结

### 1.1 当前 Server 端功能实现情况

项目当前由 5 个微服务组成（较原始设计多出 user-svc），整体完成度评分为 **75/100**，主干业务链路全部可运行，但存在安全漏洞、功能缺口和技术债务。

#### 服务清单

| 服务 | HTTP 端口 | gRPC 端口 | 实现状态 |
|------|-----------|-----------|---------|
| auth-svc | 8001 | 9010 | ✅ 已实现，超预期（含 gRPC Server） |
| proxy-svc | 8002 | 可配置 | ✅ 已实现，存在安全缺口 |
| user-svc | 8003 | 9003 | ✅ 正常工作，存在技术债务 |
| sync-svc | 可配置 | — | ✅ 已实现，端口硬编码错误 |
| admin-svc | 可配置 | — | ✅ 已实现，功能不完整 |

#### 各维度评分

| 维度 | 得分 | 核心问题 |
|------|------|---------|
| 核心功能完成度 | 78/100 | 播放进度、用户管理等功能缺失 |
| 架构升级完成度 | 85/100 | 大部分 d2 改进已落地，热更新未激活 |
| 代码质量 | 72/100 | 注释代码多、重复逻辑、非统一日志 |
| 测试覆盖 | 45/100 | 无集成测试套件，单元测试散点分布 |
| 文档同步 | 55/100 | 代码已超越文档，文档未及时更新 |

#### 已完整实现的核心能力

- **认证域**：手机号+短信登录（4 级 SMS Fallback）、JWT+Opaque RT、Token 版本号、设备管理（5 台上限）、Consul 配置加载、gRPC Server
- **API 网关域**：三级缓存（L1/L2/L3）、SingleFlight 防击穿、多源 Fallback（QQ→Joox→NetEase→Kugou）、独立熔断器、双维速率限制、OpenTelemetry 追踪、全链路中间件、音频流代理
- **用户内容域**：收藏/历史/歌单 CRUD、软删除、Redis 事件发布（双通道兼容）、历史清理 cron
- **实时同步域**：WebSocket（10000 并发上限）、离线消息队列+ACK、跨实例 Pub/Sub、心跳检测、事件去重（2 分钟窗口）
- **管理域**：Setup 初始化、管理员登录+TOTP 2FA、配置管理+历史回滚、审计日志（含 CSV 导出）、每日统计聚合
- **共享模块**：13 个 pkg（breaker、config、consul、crypto、db、errors、grpc、httputil、jwt、limiter、logger、redis、telemetry）
- **基础设施**：三套 Docker Compose（dev/services/production）、Prometheus+Grafana、ELK、Jaeger

---

### 1.2 已实现功能与 d2 设计目标之间的差距

| d2 设计目标 | 落地状态 | 差距说明 |
|------------|---------|---------|
| 三级缓存（L1/L2/L3） | ✅ 完全落地 | — |
| 缓存预热（WarmUp） | ⚠️ 代码注释 | 生产路径全部注释，内部为 TODO 占位 |
| Consul 服务发现 | ✅ 已落地 | — |
| Consul 配置热更新 | ⚠️ Watch 未激活 | Watcher 代码完整但各服务均未启动 goroutine |
| OpenTelemetry 链路追踪 | ✅ 已落地 | — |
| 熔断器（每源独立） | ✅ 已落地 | — |
| SMS 多厂商 Fallback | ✅ 已落地 | — |
| Token 版本号机制 | ⚠️ 半落地 | auth-svc 层完整，proxy 层**未校验** |
| gRPC 内部通信 | ✅ 已落地 | — |
| 离线消息队列+ACK | ✅ 已落地 | — |
| 心跳机制 | ✅ 已落地 | — |
| 配置分层（文件+Consul） | ✅ 已落地 | — |
| 配置历史+回滚 | ✅ 已落地 | — |
| 异常操作告警（自动触发） | ⚠️ 仅模型 | 检测逻辑未见自动触发机制 |
| 审计日志 CSV 导出 | ✅ 已落地 | — |
| IP 绑定功能开关 | ❌ 未实现 | 硬编码 false，未接入 Consul KV |
| Redis Pub/Sub 广播 | ✅ 已落地 | — |
| 速率限制（IP+User 双维） | ✅ 已落地 | 清理逻辑存在竞态问题 |

---

### 1.3 d1 需求与代码实现匹配度

| d1 需求 | 代码实际 | 匹配度 |
|---------|---------|-------|
| 4 个微服务 | 5 个（多了 user-svc，架构演进） | ✅ 合理超越 |
| proxy-svc HTTP 反向代理 auth-svc | 改为 gRPC 直调 | ✅ 架构升级 |
| sync-svc 含用户内容逻辑 | 独立为 user-svc | ✅ 架构优化 |
| sqlc 生成代码 | 大部分用 sqlc，auth-svc repo 为手写 SQL | ⚠️ 部分偏离 |
| proxy-svc 转发 `/auth/*` | 未实现，客户端直连 auth-svc | ❌ 缺失 |
| proxy-svc 转发 `/devices/*` | 未实现 | ❌ 缺失 |
| 播放进度上报与跨设备续播 | history 表无 position_seconds 字段 | ❌ 缺失 |
| admin 用户管理（禁用/角色变更） | 无 `/users` HTTP 路由 | ❌ 缺失 |

---

### 1.4 server-review 指出的关键问题汇总

**安全问题（必须修复）**

| 编号 | 问题 | 严重度 |
|------|------|-------|
| S-1 | proxy-svc 未验证 token_version，被封号用户可持续访问最长 24h | 🔴 高 |
| S-2 | SMS 频率限制基于 DB 的 CountRecent，高并发存在 TOCTOU 竞争 | 🟠 中 |
| S-5 | 默认 JWT Secret 为弱密钥，Consul 不可达时以此密钥签发 Token | 🟠 中 |
| S-4 | IP 绑定验证使用 c.ClientIP()，在反向代理场景可被 X-Forwarded-For 伪造 | 🟡 低（潜在） |
| S-3 | 歌词降级 URL 硬编码，无法动态变更 | 🟡 低 |

**架构/运行时问题（必须修复）**

| 编号 | 问题 | 严重度 |
|------|------|-------|
| A-2 | sync-svc 默认 gRPC 端口为 9001，auth-svc 实际为 9010，Consul 缺失时进程启动失败 | 🔴 高 |
| B-1 | proxy-svc 配置加载失败后 appConfig 可能为 nil，后续访问 panic | 🟠 中 |
| B-3 | RateLimiter.cleanup() lastCleanup 更新不在锁内，多 goroutine 并发执行清理 | 🟠 中 |
| A-1 | 速率限制器超 1 万条整体清空，活跃 IP 计数丢失导致限速短暂失效 | 🟠 中 |

**技术债务**

- proxy-svc/cmd/main.go 约 40 行注释代码、TODO 占位符未清理
- admin-svc 本地重复 JWT/crypto/database 包，与 shared 包行为可能存在差异
- user-svc 使用标准库 `log`，破坏全局结构化日志一致性
- FallbackManager 中 Deprecated 方法未删除，存在死代码分支
- cron 停止无超时保护，可能导致进程无法退出

---

## 二、差距分析（需求 / 架构 / 代码）

### 2.1 按模块差距一览

#### 模块 A：proxy-svc（API 网关）

| 功能项 | 状态 | 来源 | 差距原因 |
|-------|------|------|---------|
| token_version 校验 | ❌ 未实现 | d2/r1-S1 | 中间件逻辑缺失，只做签名验证，未加 Redis 比对步骤 |
| `/auth/*` 路由转发 | ❌ 未实现 | d1/r1 | 架构切换为 gRPC 直调时遗漏了 HTTP 层转发路由补充 |
| `/devices/*` 路由转发 | ❌ 未实现 | d1/r1 | 同上 |
| 歌词降级 URL 配置化 | ⚠️ 硬编码 | r1-S3 | 开发时快速占位，未迁入 Consul KV |
| 缓存预热激活 | ⚠️ 注释 | d2/r1 | 内部数据为 TODO，未完成真实实现就注释封存 |
| 增强健康检查激活 | ⚠️ 注释 | r1 | 已创建 HealthChecker 对象但路由被覆盖 |
| RateLimiter 竞态修复 | ❌ 待修复 | r1-B3 | lastCleanup 更新未加锁 |
| 配置加载 nil 保护 | ❌ 待修复 | r1-B1 | err 分支逻辑错误，未使用安全默认值 |

**阻塞性**：token_version 校验缺失是安全阻塞项，直接影响用户禁用管控能力。

---

#### 模块 B：auth-svc（认证服务）

| 功能项 | 状态 | 来源 | 差距原因 |
|-------|------|------|---------|
| SMS 频率限制 Redis 原子化 | ⚠️ 待改造 | d2/r1-S2 | 当前依赖 DB CountRecent，未对 Redis 原子 INCR 实现 |
| IP 绑定功能开关 | ❌ 硬编码关闭 | d2/r1-R11 | IPBindingEnabled 字段存在但 main.go 写死 false，未读 Consul KV |
| auth-svc repo 改用 sqlc | ⚠️ 手写 SQL | d1 | 历史遗留，其他服务均已用 sqlc，auth-svc 独立手写 |
| 默认 JWT Secret 安全兜底 | ⚠️ 弱密钥 | r1-S5 | Consul 不可达时退化为 `default-jwt-secret-change-me` |

---

#### 模块 C：user-svc（用户内容服务）

| 功能项 | 状态 | 来源 | 差距原因 |
|-------|------|------|---------|
| 播放进度字段（position_seconds） | ❌ 缺失 | d1/r1-R9 | DB 表和 gRPC proto 均无对应字段，未在初始设计中建模 |
| 跨设备续播同步逻辑 | ❌ 缺失 | d1 | 依赖播放进度字段，属联动缺失 |
| user-svc 日志统一 | ⚠️ 标准库 log | r1-A5 | main.go 遗留标准库，未迁 shared/pkg/logger |
| cron 停止超时保护 | ⚠️ 缺失 | r1-B5 | Stop() 无 ctx deadline，清理任务超时会阻塞进程 |

---

#### 模块 D：sync-svc（实时同步服务）

| 功能项 | 状态 | 来源 | 差距原因 |
|-------|------|------|---------|
| auth gRPC 默认端口修正 | ❌ 错误值 | r1-A2 | main.go 硬编码 `localhost:9001`，应为 `9010` |
| Consul 热更新 Watcher 激活 | ⚠️ 未启动 | d2/r1 | shared/pkg/config/watcher.go 已就绪，仅需在 main.go 启动 goroutine |

**阻塞性**：端口错误在 Consul 未配置时直接导致启动失败，阻塞本地联调。

---

#### 模块 E：admin-svc（管理服务）

| 功能项 | 状态 | 来源 | 差距原因 |
|-------|------|------|---------|
| 普通用户管理 HTTP handler | ❌ 未实现 | d1/d2/r1-R10 | 服务仅实现 admin_users 管理，对 users 表无 HTTP 路由 |
| 异常活动自动检测触发 | ⚠️ 仅模型 | d2/r1 | AnomalousActivity 数据模型已定义，检测逻辑（规则引擎/cron）未实现 |
| 本地 JWT/crypto/db 包替换 | ⚠️ 重复实现 | r1-A3/A4 | admin-svc/pkg/ 下存在与 shared 功能重叠的包 |
| migration 统一为 shared runner | ⚠️ 两套连接 | r1-A4 | 用 *sql.DB 做 migration 同时用 pgxpool 做业务查询 |

---

#### 模块 F：配置热更新（跨服务）

| 功能项 | 状态 | 来源 | 差距原因 |
|-------|------|------|---------|
| Consul Watch goroutine 激活 | ⚠️ 全服务未启动 | d2/r1-R7 | watcher.go 已完成实现，各服务 main.go 均未调用 StartWatch |
| 歌词 Fallback URL Consul 化 | ⚠️ 硬编码 | r1-S3 | 开发占位，未纳入 Consul KV 键规划 |

---

#### 模块 G：测试（全局）

| 功能项 | 状态 | 来源 | 差距原因 |
|-------|------|------|---------|
| 集成测试套件 | ❌ 完全缺失 | r1 | 当前所有测试为单元级，无跨服务验证 |
| repository 测试 mock 化 | ⚠️ 依赖真实 DB | r1 | 测试运行需 Docker，CI 不友好 |
| E2E 冒烟测试 | ❌ 缺失 | r1 | 无从主链路验证系统联动正确性的测试 |

---

### 2.2 关键阻塞项梳理

以下差距若不解决，将直接阻塞后续开发或客户端集成：

| 优先级 | 差距项 | 阻塞内容 |
|--------|-------|---------|
| 🔴 P0 | proxy-svc 未校验 token_version | 用户禁用管控形同虚设，存在安全漏洞 |
| 🔴 P0 | sync-svc gRPC 端口错误 | 本地环境（无 Consul）启动即崩溃 |
| 🔴 P0 | proxy-svc 配置 nil 崩溃 | Consul 不可用时 proxy 启动 panic |
| 🟠 P1 | 播放进度字段缺失 | 跨设备续播功能无法实现，客户端占位 |
| 🟠 P1 | admin 用户管理缺失 | 管理后台无法操作普通用户，运营无法禁用违规账号 |
| 🟠 P1 | proxy-svc 无 /auth、/devices 路由 | 客户端需维护两个 base URL，增加配置复杂度 |
| 🟡 P2 | 热更新 Watcher 未激活 | 配置变更需重启服务，运维成本高 |

---

## 三、架构与技术问题分析

### 3.1 目标架构与当前架构的偏差

#### 偏差 1：proxy-svc 的统一入口角色未完成

**d1 设计意图**：proxy-svc 作为客户端的唯一入口，所有请求（包括 `/auth/*`、`/user/*`、`/devices/*`）经由 proxy 转发，客户端只需配置一个 base URL。

**当前现状**：proxy-svc 只覆盖音乐 API 路由，auth 相关路由客户端需直连 auth-svc（8001 端口）。这使客户端需要维护两个服务地址，且在路由层面无法统一收口认证、限流、追踪。

**架构影响**：
- 客户端网络请求无法统一管控（限流绕过、日志不完整）
- 部署时无法对外只暴露一个端口，增加防火墙规则复杂度
- 将来横向扩展 auth 相关路由时，逻辑分散在两处

---

#### 偏差 2：Token 撤销的生效边界

**d2 设计意图**：Token 版本号机制应在所有需要认证的入口点生效，即 proxy-svc 的中间件层实时拦截版本不匹配的 Token。

**当前现状**：token_version 只在 auth-svc 内部（刷新、登出等流程）更新，proxy-svc 中间件不做 version 比对，导致 admin 操作（禁用用户、密钥轮换）在 proxy 层最长延迟 24 小时才生效。

**安全影响**：这是 OWASP A01（Broken Access Control）中典型的授权绕过场景，被封禁用户在 AT 自然过期前依然可以正常使用所有 API。

---

#### 偏差 3：服务间通信架构混用

**现状**：proxy-svc 通过 gRPC 调用 auth-svc 做 Token 验证，但 admin-svc 完全独立，既不通过 gRPC 接入 user/auth 数据，也没有接入 shared/pkg/grpc，导致 admin 要读取用户数据只能直连同一个 PostgreSQL。

**架构风险**：直连 DB 绕过了领域服务的业务规则，未来如果 user-svc 引入缓存或事件机制，admin 的直连方式会产生数据不一致。

---

#### 偏差 4：配置热更新的实际能力

**d2 设计**：业务配置通过 Consul Watch 机制热更新，服务无需重启。

**现状**：`shared/pkg/config/watcher.go` 完整实现了 Watch 逻辑，但每个服务的 `main.go` 均未调用 `StartWatch`，所有配置变更实际上需要服务重启才能生效。这使 Consul KV 配置中心退化为「只有重启才生效的静态配置文件」，与 d2 设计目标完全相悖。

---

### 3.2 模块边界、数据流、事件流问题

#### 问题 1：用户状态一致性

当 admin 禁用用户时，当前数据流：
```
admin-svc → PostgreSQL users.is_active = false
```
缺失：
```
admin-svc → auth-svc (gRPC) → 推进 token_version → 清除该用户所有 Redis session
```
这导致「admin 已禁用用户」与「用户依然可以访问 API」之间的状态不一致窗口最长为 24 小时。

#### 问题 2：事件流的双通道过渡

user-svc 目前发布双通道事件（legacy `sync:user:*` + 新 `ls:pubsub:sync:user:*`），这是迁移期的兼容手段，但没有明确的下线计划和迁移完成标志，会长期增加维护成本。

#### 问题 3：缓存预热时序

proxy-svc 三级缓存的 L1 层在冷启动后完全为空，warmup 代码被注释，首批用户请求直接全部穿透到上游 API（QQ Music），可能瞬时触发上游限流或熔断，造成首批用户服务失败。

---

### 3.3 错误处理、并发控制、资源管理不足

#### 并发问题

**RateLimiter 竞态（B-3）**：
```go
// 问题：lastCleanup 更新在 cleanupMu 锁之外
func (r *RateLimiter) cleanup() {
    if time.Since(r.lastCleanup) < cleanupInterval { return } // 读取
    r.cleanupMu.Lock()
    defer r.cleanupMu.Unlock()
    // ... 清理逻辑
    r.lastCleanup = time.Now() // 更新在锁内 ✅ 但读取在锁外 ❌
}
```
多个 goroutine 可能同时通过第一行检查，并发执行清理，导致重复清理和计数器丢失。

**用于 SMS 的 TOCTOU（S-2）**：
```go
// 问题：两个并发请求同时通过 CountRecent 检查
count, _ := smsRepo.CountRecent(ctx, phone, 60*time.Second)
if count >= 1 { return ErrSMSTooFrequent } // 两个请求都通过
// 两个请求都执行到这里，各自发送短信
```
解决方案是使用 Redis `INCR` + `EXPIRE` 原子操作替代 DB 查询。

#### 资源泄漏风险

**cron 停止无超时保护（B-5）**：
```go
// user-svc/cron/cron.go
func (m *CronManager) Stop() {
    ctx := m.cron.Stop()
    <-ctx.Done() // 无超时限制，可能永久阻塞
}
```
若清理任务（如大批量删除历史记录）超时，进程将无法正常退出，影响部署和滚动更新。

#### 配置加载空指针

**proxy-svc 启动逻辑（B-1）**：当 Consul 不可达时，代码在 `err != nil` 分支重复调用 `LoadAppConfig()` 且赋值被忽略，第一次调用的返回值 `appConfig` 仍可能为 `nil`，后续所有使用 `appConfig.xxx` 的地方均会 panic。

---

### 3.4 代码质量问题

| 类型 | 具体表现 | 影响 |
|------|---------|-----|
| **死代码** | `FallbackManager.GetSongURLWithFallback` 标注 Deprecated 未删除；`ErrSongNotFound` 分支永远无法触发 | 可读性、误导性 |
| **注释代码** | proxy-svc main.go 约 40 行注释（warmup、health check、cleanup）| 可读性差，意图不明 |
| **TODO 占位** | `warmUpHotData` 内用硬编码 mock 数据，带 `// TODO` | 生产不可用 |
| **重复实现** | admin-svc 本地 JWT、crypto、database 包与 shared 重复 | 行为差异风险、维护成本翻倍 |
| **日志不统一** | user-svc 用 `log`，其余服务用 zap | 日志聚合（ELK/Kibana）无法统一解析 |
| **硬编码配置** | sync-svc gRPC 端口、歌词 URL、IP 绑定开关等多处 | 不可配置、不可观测 |
| **auth-svc 手写 SQL** | 其他服务用 sqlc，auth-svc repo 手写 | 类型安全缺失、维护风格不一致 |

---

## 四、实施计划（核心部分）

### 4.1 任务拆分总览

任务按影响域分为 5 组，共 22 个实施任务，标记依赖关系（→ 表示前置依赖）。

---

### 组 I：安全与稳定性修复（P0）

#### TASK-I-1：修复 proxy-svc token_version 校验缺失

| 项目 | 内容 |
|------|------|
| **目标** | 在 proxy-svc auth 中间件中增加 token_version Redis 比对，确保被禁用用户或密钥轮换后的旧 Token 在 proxy 层立即失效 |
| **输入** | `proxy-svc/internal/middleware/auth.go`；`shared/pkg/redis/keys.go`（`AuthUserTokenVersion` 键已定义）|
| **实现思路** | JWT 签名验证通过后，从 Redis 读取 `ls:auth:user:{uid}:token_version`（30s 本地缓存），比对 `claims.TokenVersion`；不一致则返回 401 |
| **输出** | 更新后的 auth.go，增加 version 本地缓存（sync.Map + TTL）|
| **完成标准** | admin 禁用用户后，该用户的下一个请求（≤30s 缓存窗口内）返回 401；被轮换密钥的 Token 立即返回 401 |
| **依赖** | 无（独立修复）|
| **风险** | Redis 不可用时需降级策略（建议：Redis 故障时仅做签名校验，记录告警日志，不直接拒绝所有请求）|
| **工作量** | **S** |

---

#### TASK-I-2：修复 sync-svc gRPC 默认端口

| 项目 | 内容 |
|------|------|
| **目标** | 修正 sync-svc main.go 中 auth-svc gRPC 地址默认值，确保本地无 Consul 时也能正常启动 |
| **输入** | `sync-svc/cmd/main.go` L64 |
| **实现思路** | 将默认值 `localhost:9001` 改为 `localhost:9010`；同步更新 QUICKSTART.md 和 docker-compose 中的环境变量文档 |
| **输出** | 修正后的 main.go，更新 Consul KV 默认键值表 |
| **完成标准** | 不配置 Consul 的情况下，sync-svc 可正常启动并连接 auth-svc |
| **依赖** | 无 |
| **风险** | 低 |
| **工作量** | **XS** |

---

#### TASK-I-3：修复 proxy-svc 配置加载 nil 崩溃

| 项目 | 内容 |
|------|------|
| **目标** | 确保 Consul 不可达时 proxy-svc 可以使用安全默认配置启动，而非 panic |
| **输入** | `proxy-svc/cmd/main.go` L57~61 |
| **实现思路** | 新增 `config.DefaultAppConfig()` 函数返回合理默认值；`err != nil` 分支直接使用默认值，不重复调用 `LoadAppConfig`；启动日志 WARN 级别记录降级信息 |
| **输出** | 修复后的 main.go，新增 DefaultAppConfig 函数 |
| **完成标准** | 关闭 Consul 后，proxy-svc 可启动（降级模式），/health 返回 200，配置相关字段有合理默认值 |
| **依赖** | 无 |
| **工作量** | **S** |

---

#### TASK-I-4：修复 RateLimiter 竞态条件

| 项目 | 内容 |
|------|------|
| **目标** | 消除 proxy-svc RateLimiter.cleanup() 中 lastCleanup 读取不在锁内的竞态 |
| **输入** | `proxy-svc/internal/middleware/rate_limiter.go` L85~103 |
| **实现思路** | 使用 `sync/atomic.Value` 存储 lastCleanup 时间，或将时间读取移入 `cleanupMu` 锁内；同时将清理策略从「全量清空」改为「LRU 驱逐最旧 N 条」|
| **输出** | 修复后的 rate_limiter.go，增加竞态测试 |
| **完成标准** | `go test -race ./middleware/...` 无竞态告警 |
| **依赖** | 无 |
| **工作量** | **S** |

---

#### TASK-I-5：SMS 频率限制改为 Redis 原子计数

| 项目 | 内容 |
|------|------|
| **目标** | 消除短信发送频率限制的 TOCTOU 竞争，确保同一手机号每分钟只发送一次 |
| **输入** | `auth-svc/internal/service/sms/service.go` L40~45 |
| **实现思路** | 使用 Redis `INCR` + `EXPIRE`（SET NX 方式）原子判断；Key 格式：`ls:auth:sms:rate:{phone}`，TTL 60s；count > 1 即拒绝 |
| **输出** | 修改后的 sms/service.go，移除 CountRecent DB 调用 |
| **完成标准** | 压测同一手机号并发 10 次请求，只有 1 次短信实际发送 |
| **依赖** | 无 |
| **工作量** | **S** |

---

### 组 II：核心功能补全（P1）

#### TASK-II-1：proxy-svc 添加 /auth/* 和 /devices/* 路由转发

| 项目 | 内容 |
|------|------|
| **目标** | proxy-svc 成为客户端唯一入口，所有认证和设备管理 API 经由 proxy-svc 转发，客户端只需一个 base URL |
| **输入** | `proxy-svc/cmd/main.go` setupRouter；`proxy-svc/internal/handler/` 目录 |
| **实现思路** | 新增 `auth_proxy_handler.go`，基于 `httputil.ReverseProxy` 或 gRPC 二次封装转发以下路由到 auth-svc（HTTP:8001）：`POST /auth/send-code`、`POST /auth/login`、`POST /auth/refresh`、`POST /auth/logout`、`GET /devices`、`DELETE /devices/:id` |
| **输出** | auth_proxy_handler.go，路由注册更新，客户端 API 文档更新 |
| **完成标准** | 客户端只配置 proxy-svc base URL，可完成完整的登录、刷新、登出、设备管理流程 |
| **依赖** | TASK-I-1（确保 token 验证在 proxy 层正确工作）|
| **风险** | 需注意 proxy 层不应对 /auth/send-code、/auth/login 做 JWT 验证（这两个是未授权接口）|
| **工作量** | **M** |

---

#### TASK-II-2：添加播放进度字段与同步逻辑

| 项目 | 内容 |
|------|------|
| **目标** | 支持播放进度上报，实现跨设备续播（上报进度 → sync-svc 推送 → 其他设备恢复）|
| **输入** | user-svc DB migration、gRPC proto（user/v1）、sync-svc 事件处理 |
| **实现思路** | 1）新增 migration：`ALTER TABLE history ADD COLUMN position_seconds INT NOT NULL DEFAULT 0`；2）更新 user-svc proto（`UpdatePlayProgress` RPC）；3）更新 history handler 接收 position_seconds 参数；4）更新 Redis 事件 payload 携带进度；5）sync-svc 推送 `playback.progress_updated` 事件给同用户其他设备 |
| **输出** | DB migration 文件、更新后的 proto、handler、事件 schema 定义 |
| **完成标准** | 设备 A 上报进度 120s，设备 B 通过 WebSocket 收到 `playback.progress_updated` 事件，切换播放起点为 120s |
| **依赖** | 无（独立功能，仅涉及 user-svc + sync-svc）|
| **工作量** | **M** |

---

#### TASK-II-3：admin-svc 补全普通用户管理 Handler

| 项目 | 内容 |
|------|------|
| **目标** | admin 后台可查询、禁用、恢复普通用户，并支持角色变更（SUPER_ADMIN 权限）|
| **输入** | `admin-svc/internal/handler/` 目录；users 表；auth-svc proto（若需 gRPC 调用）|
| **实现思路** | 新增 `user_handler.go`，直接查询 PostgreSQL users 表（admin-svc 已有 pgxpool），增加路由：`GET /api/v1/admin/users`（分页、关键词搜索）、`PUT /api/v1/admin/users/:id/disable`、`PUT /api/v1/admin/users/:id/enable`、`PUT /api/v1/admin/users/:id/role`（SUPER_ADMIN 保护）；禁用操作完成后，通过 Redis Pub/Sub 发布 `ls:pubsub:user:disabled:{uid}` 事件，触发 proxy-svc 缓存版本失效 |
| **输出** | user_handler.go、路由注册、操作写入 operation_log |
| **完成标准** | admin 面板可完整执行用户管理，禁用后用户 AT 在 proxy 层 ≤30s 内失效（依赖 TASK-I-1）|
| **依赖** | TASK-I-1 |
| **工作量** | **M** |

---

#### TASK-II-4：激活缓存预热

| 项目 | 内容 |
|------|------|
| **目标** | proxy-svc 冷启动时预加载热点数据（banner、热门歌单），降低首批请求穿透到上游的概率 |
| **输入** | `proxy-svc/cmd/main.go` L87~106（注释代码）；`warmUpHotData` 函数 |
| **实现思路** | 替换 warmUpHotData 内的 mock 数据为真实 API 调用；实现 GET /recommend/playlist（前 10 个歌单）和 GET /recommend/banner；启动时异步执行（不阻塞服务就绪）；定时任务（每小时）刷新 L1 缓存 |
| **输出** | 取消注释并完善 warmup 代码，warmUpHotData 实现真实 API 调用 |
| **完成标准** | proxy-svc 启动 10s 后，/recommend/banner 命中 L1 缓存 |
| **依赖** | TASK-I-3（确保配置加载正常）|
| **工作量** | **S** |

---

#### TASK-II-5：激活增强健康检查

| 项目 | 内容 |
|------|------|
| **目标** | /health 接口返回各依赖（Redis、PostgreSQL、上游 API）的可达状态，支持 Kubernetes/Consul 健康检查 |
| **输入** | `proxy-svc/cmd/main.go`（HealthChecker 对象已创建但路由被注释）|
| **实现思路** | 取消注释 `public.Any("/health", healthChecker.Check)`，删除简单占位版本；确保 HealthChecker 检测 Redis PING、DB PING、至少一个上游 URL 的 HEAD 请求 |
| **输出** | 更新后的路由配置，健康检查响应 schema 文档 |
| **完成标准** | Redis 故障时 /health 返回 503 并说明故障组件；所有依赖正常时返回 200 |
| **依赖** | 无 |
| **工作量** | **XS** |

---

#### TASK-II-6：IP 绑定功能开关接入 Consul

| 项目 | 内容 |
|------|------|
| **目标** | IPBindingEnabled 改由 Consul KV `features/token_ip_binding` 控制，支持热更新开启/关闭 |
| **输入** | `auth-svc/cmd/main.go`（硬编码 false）；`proxy-svc/middleware/auth.go`（潜在 IP 伪造问题）|
| **实现思路** | auth-svc 从 Consul KV 读取 `features/token_ip_binding`（默认 false）；同时修复 proxy-svc IP 校验使用 `c.ClientIP()` 的问题，配合 `gin.SetTrustedProxies` 防止 X-Forwarded-For 伪造 |
| **输出** | 更新后的 auth-svc 配置读取；proxy-svc TrustedProxies 配置 |
| **完成标准** | 在 Consul KV 设置 `features/token_ip_binding=true` 后（不重启），auth-svc 签发的新 Token 带 IP 锁定；proxy 层验证 IP 时来自可信代理 |
| **依赖** | TASK-III-1（热更新 Watcher 激活）|
| **工作量** | **S** |

---

### 组 III：架构完善（P1~P2）

#### TASK-III-1：激活 Consul 配置热更新 Watcher

| 项目 | 内容 |
|------|------|
| **目标** | 各服务启动 Consul Watch goroutine，实现业务配置变更后无需重启服务即生效 |
| **输入** | `shared/pkg/config/watcher.go`（已就绪）；各服务 `cmd/main.go` |
| **实现思路** | 在 auth-svc、proxy-svc、user-svc、sync-svc、admin-svc 的 main.go 中，在服务启动完成后调用 `configManager.StartWatch(ctx)`；绑定关键配置变更回调（JWT secret 变更 → 更新 JWT Manager；API key 变更 → 清空缓存）|
| **输出** | 各服务 main.go 更新，配置热更新回调函数 |
| **完成标准** | 在 Consul KV 修改 `api/qq_music/api_key`，proxy-svc 日志显示「Config updated」，无需重启即读取新值 |
| **依赖** | 无（watcher.go 已就绪）|
| **工作量** | **M** |

---

#### TASK-III-2：admin-svc 移除重复包，统一依赖 shared

| 项目 | 内容 |
|------|------|
| **目标** | 消除 admin-svc/pkg/ 下的 JWT、crypto、database 重复实现，统一使用 shared/pkg |
| **输入** | `admin-svc/pkg/jwt/jwt.go`、`admin-svc/pkg/crypto/`、`admin-svc/cmd/main.go`（两套 DB 连接）|
| **实现思路** | 将 admin-svc 对 local JWT 的所有引用改为 `shared/pkg/jwt`；将 migration 改用 `shared/pkg/db` migration runner（pgxpool 同一连接）；若 crypto 接口一致可直接替换 import 路径 |
| **输出** | 删除 admin-svc/pkg/ 下重复包，更新所有 import |
| **完成标准** | `go vet ./admin-svc/...` 无错误；admin-svc 登录、Token 签发行为与 auth-svc 一致 |
| **依赖** | 无 |
| **风险** | JWT 实现存在细微行为差异时需要回归测试 |
| **工作量** | **S** |

---

#### TASK-III-3：user-svc 日志统一为 zap，cron 增加超时保护

| 项目 | 内容 |
|------|------|
| **目标** | user-svc 使用结构化日志，确保 ELK 可正常解析；cron 停止加超时避免进程卡死 |
| **输入** | `user-svc/cmd/main.go`；`user-svc/internal/cron/cron.go` |
| **实现思路** | 将 `log.xxx` 替换为 `shared/pkg/logger` 的 zap logger；cron.Stop() 增加 `context.WithTimeout(ctx, 30*time.Second)` |
| **输出** | 更新后的 main.go 和 cron.go |
| **完成标准** | user-svc 日志格式与其他服务一致（JSON 结构）；停止 cron 最长等待 30s 后强制退出 |
| **依赖** | 无 |
| **工作量** | **XS** |

---

#### TASK-III-4：auth-svc repository 迁移到 sqlc

| 项目 | 内容 |
|------|------|
| **目标** | 消除 auth-svc 中手写 SQL 与 sqlc 风格的不一致，提高类型安全 |
| **输入** | `auth-svc/internal/repo/` 手写 SQL 文件；sqlc.yaml 配置 |
| **实现思路** | 将现有手写 SQL 提取为 `.sql` query 文件；运行 `sqlc generate` 生成类型安全代码；替换 handler/service 中的 repo 调用 |
| **输出** | auth-svc/internal/repo/query/*.sql，生成的 db.go / models.go / query.sql.go |
| **完成标准** | `sqlc generate` 无错误；repo 方法签名与其他服务一致 |
| **依赖** | 无 |
| **工作量** | **M** |

---

#### TASK-III-5：清理技术债务（代码）

| 项目 | 内容 |
|------|------|
| **目标** | 清理注释代码、死代码、TODO 占位符，提升代码可读性 |
| **输入** | proxy-svc/cmd/main.go（注释代码），fallback_manager.go（Deprecated），song_handler.go（硬编码 URL）|
| **实现思路** | 1）将 warmup、cleanup 代码从注释中提取为激活状态（依赖 TASK-II-4 完成）；2）删除 FallbackManager 中 Deprecated 方法及死代码分支；3）将歌词 Fallback URL 提取为 Consul KV 键 `proxy-svc/lyric_fallback_url`；4）删除 TODO 占位 mock 数据 |
| **输出** | 清理后的文件，Consul KV 键新增至配置文档 |
| **完成标准** | proxy-svc/cmd/main.go 中无注释代码块；fallback_manager.go 无 Deprecated 方法 |
| **依赖** | TASK-II-4（warmup 激活后才能删注释）、TASK-III-1（热更新就绪后才能配置化）|
| **工作量** | **S** |

---

### 组 IV：异常检测与告警（P2）

#### TASK-IV-1：admin-svc 异常活动自动检测触发

| 项目 | 内容 |
|------|------|
| **目标** | 建立自动检测规则，在可疑操作发生时写入 anomalous_activities 表并触发告警 |
| **输入** | `admin-svc/internal/domain/anomalous_activity.go`（模型已定义）；operation_logs 表 |
| **实现思路** | 在 admin-svc 增加 `anomaly_detector.go`，实现两条规则：1）同一管理员 1 分钟内禁用 > 10 个用户；2）非工作时间（23:00~06:00 UTC+8）修改 JWT 密钥或 SMS 配置；通过 cron（每 5 分钟）或操作日志写入的 Hook 触发；写入 anomalous_activities 并调用 Alertmanager webhook |
| **输出** | anomaly_detector.go，Alertmanager 告警规则配置 |
| **完成标准** | 连续禁用 11 个用户后，anomalous_activities 表有记录，Alertmanager 收到告警 |
| **依赖** | TASK-II-3（用户管理 Handler 完成后才有足够操作数据）|
| **工作量** | **M** |

---

#### TASK-IV-2：legacy Pub/Sub 通道下线计划

| 项目 | 内容 |
|------|------|
| **目标** | 明确双通道（legacy + 新命名空间）的迁移完成标志，并在确认 sync-svc 已迁移后下线 legacy 通道 |
| **输入** | `user-svc/internal/event/publisher.go`（双通道发布）；`sync-svc/internal/pubsub/`（双通道订阅）|
| **实现思路** | 1）在 Consul KV 增加 `features/legacy_pubsub_enabled`（默认 true，迁移完成后改 false）；2）user-svc event publisher 从该 flag 决定是否发布 legacy 通道；3）sync-svc 仅订阅新通道，待确认客户端全量升级后（30 天观察期）删除 legacy 订阅 |
| **输出** | 功能开关接入，关闭 legacy 通道的最终 PR |
| **完成标准** | 关闭 `features/legacy_pubsub_enabled` 后，sync-svc 仍正常接收用户事件 |
| **依赖** | TASK-III-1（热更新就绪）|
| **工作量** | **S** |

---

### 组 V：测试补全（P2~P3）

#### TASK-V-1：auth-svc repository mock 化测试

| 项目 | 内容 |
|------|------|
| **目标** | auth-svc repository 测试去除真实 DB 依赖，使用 sqlmock 或 testcontainers |
| **输入** | auth-svc/internal/repo/\*_test.go |
| **工作量** | **M** |

---

#### TASK-V-2：集成测试套件（关键链路）

| 项目 | 内容 |
|------|------|
| **目标** | 建立覆盖登录→获取歌单→播放→收藏→实时同步主链路的集成测试 |
| **输入** | Docker Compose test profile；`infra/compose/test.yaml` |
| **实现思路** | 使用 Go `testing` + `testcontainers-go` 启动 PostgreSQL、Redis、Consul；依序测试：1）auth-svc 发送验证码 → 登录，2）proxy-svc 获取推荐歌单，3）user-svc 收藏歌曲，4）sync-svc WebSocket 接收到 favorite.added 事件 |
| **输出** | `integration/` 目录，Makefile target `make test-integration` |
| **完成标准** | `make test-integration` 在 CI 环境成功运行，覆盖主链路 Happy Path |
| **依赖** | TASK-II-1、TASK-II-2（主链路功能完整后再写集成测试）|
| **工作量** | **L** |

---

#### TASK-V-3：E2E 冒烟测试

| 项目 | 内容 |
|------|------|
| **目标** | 基于真实部署（staging 环境）的端到端冒烟测试，验证发版后主链路可用 |
| **输入** | staging Docker Compose；HTTP 测试工具（k6 或 Go http 客户端）|
| **实现思路** | 针对 proxy-svc 端点编写 5 个核心测试用例：登录、获取 banner、获取歌单详情、收藏歌曲、WebSocket 连接；作为发版前门（deploy gate）|
| **输出** | `e2e/smoke_test.go`，CI pipeline 中的 smoke gate |
| **完成标准** | staging 部署后，smoke test 在 60s 内通过 |
| **依赖** | TASK-V-2 |
| **工作量** | **M** |

---

### 4.2 任务依赖关系图

```
TASK-I-2  (立即)
TASK-I-3  (立即)
TASK-I-4  (立即)
TASK-I-5  (立即)
TASK-II-5 (立即)
TASK-III-2 (立即)
TASK-III-3 (立即)
TASK-V-1  (立即)

TASK-I-1  → TASK-II-1, TASK-II-3
TASK-I-3  → TASK-II-4
TASK-II-4 → TASK-III-5
TASK-II-3 → TASK-IV-1
TASK-III-1 → TASK-II-6, TASK-III-5, TASK-IV-2
TASK-II-1,2 → TASK-V-2
TASK-V-2  → TASK-V-3
TASK-IV-1 → (可与 TASK-V-2 并行)
TASK-III-4 → (可与 V-1 合并 Sprint)
```

---

### 4.3 风险与规避策略

| 风险 | 概率 | 影响 | 规避策略 |
|------|------|------|---------|
| token_version 校验引入 Redis 高频查询，影响 proxy-svc 性能 | 中 | 高 | 使用 in-process sync.Map 缓存（TTL 30s），避免每次请求查 Redis |
| auth-svc repo 迁移 sqlc 时发现手写 SQL 存在隐性业务逻辑 | 中 | 中 | 迁移前完整记录手写 SQL 测试用例，迁移后逐一验证 |
| admin-svc 替换本地 JWT 包后登录 Token 行为不一致 | 低 | 高 | 先写 JWT 比对测试，确认两个实现生成和验证逻辑一致后再替换 |
| 激活缓存预热导致启动时 QQ Music API 限流 | 中 | 中 | warmup 异步执行（不阻塞就绪探针）；失败只记录日志，不影响服务启动 |
| 集成测试环境 DB/Redis 结构与生产不同步 | 低 | 中 | 测试环境使用与生产相同的 migration 脚本，testcontainers 启动时自动运行 |

---

### 4.4 工作量评估汇总

| 任务 | 规模 | 预估工时（人天）|
|------|------|--------------|
| TASK-I-1 token_version 校验 | S | 0.5 |
| TASK-I-2 gRPC 端口修正 | XS | 0.1 |
| TASK-I-3 配置 nil 保护 | S | 0.5 |
| TASK-I-4 RateLimiter 竞态 | S | 0.5 |
| TASK-I-5 SMS Redis 限流 | S | 0.5 |
| TASK-II-1 /auth + /devices 路由 | M | 2 |
| TASK-II-2 播放进度字段与续播 | M | 2.5 |
| TASK-II-3 admin 用户管理 Handler | M | 2 |
| TASK-II-4 缓存预热激活 | S | 1 |
| TASK-II-5 增强健康检查激活 | XS | 0.3 |
| TASK-II-6 IP 绑定功能开关 | S | 0.5 |
| TASK-III-1 Consul 热更新激活 | M | 1.5 |
| TASK-III-2 admin-svc 删除重复包 | S | 1 |
| TASK-III-3 user-svc 日志 + cron 超时 | XS | 0.3 |
| TASK-III-4 auth-svc sqlc 迁移 | M | 2 |
| TASK-III-5 代码清理 | S | 0.5 |
| TASK-IV-1 异常活动检测 | M | 2 |
| TASK-IV-2 legacy 通道下线 | S | 0.5 |
| TASK-V-1 repo mock 化测试 | M | 1.5 |
| TASK-V-2 集成测试套件 | L | 4 |
| TASK-V-3 E2E 冒烟测试 | M | 2 |
| **合计** | | **≈ 26 人天** |

> 备注：工时为单人估算，假设熟悉现有代码库。可并行执行组内独立任务。

---

## 五、优先级路线图

### 第一阶段：安全修复与稳定性兜底（Sprint 1，约 5 人天）

> **阶段目标**：消灭所有高风险安全漏洞和运行时崩溃，确保系统在生产环境安全、可用、可运维

#### 关键任务

| 任务 | 工作量 | 负责服务 |
|------|-------|---------|
| TASK-I-1：proxy-svc token_version 校验 | S | proxy-svc |
| TASK-I-2：sync-svc gRPC 端口修正 | XS | sync-svc |
| TASK-I-3：proxy-svc 配置 nil 保护 | S | proxy-svc |
| TASK-I-4：RateLimiter 竞态修复 | S | proxy-svc |
| TASK-I-5：SMS Redis 原子限流 | S | auth-svc |
| TASK-II-5：激活增强健康检查 | XS | proxy-svc |
| TASK-III-3：user-svc 日志 + cron 超时 | XS | user-svc |

#### 交付物

- 修复后的 proxy-svc auth.go（含 token_version 校验 + Redis 缓存）
- 修复后的 sync-svc/cmd/main.go（正确默认端口）
- 修复后的 proxy-svc/cmd/main.go（nil 保护 + DefaultAppConfig）
- 修复后的 rate_limiter.go（无竞态，`go test -race` 通过）
- 修复后的 auth-svc sms/service.go（Redis INCR 原子限流）
- 激活 health check 路由
- user-svc 结构化日志 + cron 超时保护

#### 验收标准

- [ ] admin 禁用用户后 ≤30s 内该用户 API 请求返回 401
- [ ] sync-svc 无 Consul 时可正常启动
- [ ] Consul 关闭时 proxy-svc 以降级模式启动，不 panic
- [ ] 同一手机号并发 10 次发码请求只发 1 条短信
- [ ] proxy-svc /health 返回各依赖状态
- [ ] `go test -race ./...` 无竞态告警

---

### 第二阶段：核心功能补全与架构融合（Sprint 2~3，约 13 人天）

> **阶段目标**：MVP 功能完整，proxy-svc 成为统一入口，热更新生效，管理面板具备完整用户管控能力

#### 关键任务

| 任务 | 工作量 | 前置依赖 |
|------|-------|---------|
| TASK-II-1：/auth、/devices 路由转发 | M | TASK-I-1 |
| TASK-II-2：播放进度字段与续播 | M | 无 |
| TASK-II-3：admin 用户管理 Handler | M | TASK-I-1 |
| TASK-II-4：缓存预热激活 | S | TASK-I-3 |
| TASK-II-6：IP 绑定功能开关 | S | TASK-III-1 |
| TASK-III-1：Consul 热更新激活 | M | 无 |
| TASK-III-2：admin-svc 删除重复包 | S | 无 |
| TASK-III-4：auth-svc sqlc 迁移 | M | 无 |
| TASK-V-1：repo mock 化测试 | M | 无 |

#### 交付物

- proxy-svc auth_proxy_handler.go（/auth/* + /devices/* 路由）
- user-svc DB migration（position_seconds 字段）+ proto 更新（UpdatePlayProgress）
- admin-svc user_handler.go（用户管理 CRUD）
- 各服务 main.go 启动 Consul Watch goroutine
- 缓存预热真实实现（非 mock）
- admin-svc 依赖 shared/pkg，删除本地重复包
- auth-svc sqlc query 文件及生成代码
- auth-svc repository 单元测试（mock 化）
- 更新 Consul KV 键清单文档

#### 验收标准

- [ ] 客户端只配置 proxy-svc base URL 可完成全部认证流程
- [ ] 跨设备续播：设备 A 退出时上报进度，设备 B 从断点继续
- [ ] admin 面板可查询用户列表、禁用/恢复用户
- [ ] 修改 Consul KV 配置后无需重启，各服务日志显示 `Config updated`
- [ ] proxy-svc 启动后 10s 内 banner 命中 L1 缓存
- [ ] `go vet ./admin-svc/...` 无依赖错误

---

### 第三阶段：告警、测试体系、代码清洁化（Sprint 4，约 8 人天）

> **阶段目标**：系统可观测性增强，测试覆盖率提升，代码库清洁，为生产发布做准备

#### 关键任务

| 任务 | 工作量 | 前置依赖 |
|------|-------|---------|
| TASK-III-5：代码清理 | S | TASK-II-4、TASK-III-1 |
| TASK-IV-1：异常活动自动检测 | M | TASK-II-3 |
| TASK-IV-2：legacy 通道下线 | S | TASK-III-1 |
| TASK-V-2：集成测试套件 | L | TASK-II-1、TASK-II-2 |
| TASK-V-3：E2E 冒烟测试 | M | TASK-V-2 |

#### 交付物

- 清洁后的 proxy-svc codebase（无注释代码、无 Deprecated、歌词 URL 配置化）
- admin-svc anomaly_detector.go + Alertmanager 配置
- legacy Pub/Sub 下线开关及删除 PR
- `integration/` 测试目录，覆盖主链路 Happy Path
- `e2e/smoke_test.go`，CI pipeline 中的 smoke gate
- 更新后的架构文档（反映 user-svc、gRPC 架构、实际端口表）

#### 验收标准

- [ ] proxy-svc main.go 无注释代码块，可读性分满足团队 review 标准
- [ ] 连续禁用 11 个用户后 anomalous_activities 有记录且 Alertmanager 收到告警
- [ ] `make test-integration` 在 CI 成功运行
- [ ] staging 发版后 smoke test 在 60s 内通过全部用例
- [ ] 文档更新：实际服务架构图（5 服务）、端口表、Consul KV 键清单

---

## 六、最终交付物清单

### 6.1 代码模块与功能

| 模块 | 交付内容 |
|------|---------|
| proxy-svc/middleware/auth.go | token_version 校验 + Redis 缓存；IP 校验 TrustedProxies |
| proxy-svc/internal/handler/auth_proxy_handler.go | /auth/* 和 /devices/* 转发路由 |
| proxy-svc/cmd/main.go | nil 保护、缓存预热激活、健康检查激活、注释代码清理 |
| proxy-svc/internal/middleware/rate_limiter.go | 竞态修复（原子时间更新）|
| auth-svc/internal/service/sms/service.go | Redis 原子限流替代 DB CountRecent |
| auth-svc/cmd/main.go | IP 绑定开关接入 Consul；默认密钥安全兜底 |
| auth-svc/internal/repo/ | sqlc 迁移（query/*.sql + 生成代码）|
| user-svc/cmd/main.go | zap 日志替代标准库 log |
| user-svc/internal/cron/cron.go | Stop() 增加超时保护 |
| user-svc/db/migration/ | 新增 position_seconds 字段 migration |
| user-svc/proto/user/v1/ | UpdatePlayProgress RPC 定义及实现 |
| sync-svc/cmd/main.go | authGRPCAddr 默认端口修正；Consul Watch 激活 |
| admin-svc/internal/handler/user_handler.go | 普通用户管理（查询/禁用/角色变更）|
| admin-svc/internal/service/anomaly_detector.go | 异常活动自动检测规则 |
| admin-svc/cmd/main.go、pkg/ | 删除重复包，统一依赖 shared |
| 各服务 cmd/main.go | Consul Watch goroutine 启动 |

---

### 6.2 文档更新

| 文档 | 更新内容 |
|------|---------|
| `docs/p2.md` | 更新服务架构（5 服务）、实际端口表、user-svc 说明 |
| `docs/listen-stream-redesign.md` | 补充 user-svc 独立服务说明；更新 proxy-svc 统一入口设计；修正 token_version 校验流程图 |
| `QUICKSTART.md` | Consul KV 必配键清单；各服务默认端口表；本地快速启动步骤 |
| `docs/consul-kv-keys.md`（新建）| 所有 Consul KV 键名、默认值、用途、服务订阅方说明 |
| `docs/grpc-contracts.md`（新建）| 基于 shared/proto/*.proto 生成的 gRPC 接口契约文档 |
| `docs/api-routes.md`（更新）| 补充 /auth/*、/devices/* 路由说明；更新 /health 响应 schema |
| `infra/` README | Docker Compose 三套配置说明；Prometheus 告警规则说明 |

---

### 6.3 测试范围

#### 单元测试（新增/修复）

| 模块 | 测试内容 |
|------|---------|
| proxy-svc/middleware/ | token_version 校验（mock Redis）；RateLimiter 竞态测试（`-race`）|
| auth-svc/service/sms/ | 并发限流测试（mock Redis INCR）|
| auth-svc/repo/ | sqlc 迁移后全量 repo 方法测试（testcontainers）|
| admin-svc/service/anomaly/ | 检测规则单元测试 |
| user-svc/service/ | UpdatePlayProgress 业务逻辑测试 |

#### 集成测试（新建）

| 测试套件 | 覆盖场景 |
|---------|---------|
| integration/auth_flow_test.go | 发送验证码 → 登录 → 刷新 Token → 登出 |
| integration/music_api_test.go | 获取 banner → 歌单详情 → 歌曲 URL（含 Fallback）|
| integration/user_content_test.go | 收藏歌曲 → 查看收藏 → 取消收藏 |
| integration/sync_test.go | WebSocket 连接 → 收藏变更触发 push |
| integration/admin_test.go | 初始化 → 登录 → 配置变更 → 禁用用户 |

#### E2E 冒烟测试（新建）

| 测试用例 | 期望结果 |
|---------|---------|
| 登录主流程 | AT + RT 返回，WS 可连接 |
| 核心 API 可达 | banner / 歌单 / 搜索 ≤ 500ms |
| 健康检查 | /health 返回所有依赖 healthy |
| WebSocket 建立 | WS 握手成功，心跳回应正常 |
| Token 撤销生效 | 禁用用户后 ≤30s 请求返回 401 |

---

### 6.4 验收标准

#### 功能验收

| 验收项 | 标准 |
|-------|------|
| Token 撤销实时性 | admin 禁用用户后，该用户 API 请求在 ≤30s 内返回 401（缓存窗口内） |
| 跨设备续播 | 设备 A 上报进度，设备 B WebSocket 收到 `playback.progress_updated`，延迟 < 1s |
| 缓存预热 | 服务启动 10s 后，banner 和热门歌单命中 L1 |
| 配置热更新 | 修改 Consul KV 后，代理服务 30s 内读取新值，无需重启 |
| 普通用户管理 | admin 面板可完整执行禁用、恢复、角色变更，并写入 operation_log |
| SMS 防刷 | 同手机号并发 10 次请求，仅发送 1 条短信 |
| 统一入口 | 客户端单 base URL 可完成登录、刷新、设备管理全流程 |

#### 性能验收

| 接口 | P99 延迟目标 | 说明 |
|------|------------|------|
| /auth/login | ≤ 500ms | 含 SMS 验证 + DB 写入 |
| /recommend/banner | ≤ 50ms（命中 L1 缓存）| — |
| /playlist/detail | ≤ 100ms（命中 L2 缓存）| — |
| /song/url | ≤ 2s（含 Fallback）| 最多尝试 4 个上游源 |
| WebSocket 事件推送 | ≤ 500ms（端到端）| 从 user-svc 事件发布到客户端收到 |

#### 稳定性验收

| 场景 | 验收标准 |
|------|---------|
| Consul 不可达 | proxy-svc 以降级配置启动，主链路可用 |
| Redis 不可达 | proxy-svc 跳过 token_version 校验（降级），记录告警，主链路可用 |
| 上游 API 全部故障 | 所有 `/api/*` 返回 503；/health 显示上游 degraded；服务不 crash |
| auth-svc 故障 | proxy-svc 所有认证请求返回 503；music API（无认证路由）不受影响 |
| 水平扩展 | proxy-svc 三实例运行，WebSocket 离线消息跨实例可达 |

#### 安全验收

| 场景 | 验收标准 |
|------|---------|
| 帐号禁用 | AT 在 proxy 层 ≤30s 内失效，RT 在 auth-svc 层立即失效 |
| 密钥轮换 | 旧 JWT 签名在 proxy 层立即 401 |
| SMS 防刷 | 并发和时间窗口内仅一次发送成功 |
| IP 伪造防御 | TrustedProxies 配置后，`c.ClientIP()` 返回真实 IP |
| TOTP 管理员 | 未绑定 TOTP 的管理员无法执行高权限操作（SUPER_ADMIN）|

---

*本文档由资深后端架构师基于 p2.md、listen-stream-redesign.md、server-review-2026-03-15.md 三份文档综合分析生成，适用于工程团队 Sprint 规划与落地执行。建议在 Sprint 启动前与团队 Review 本文档，按实际人员配置调整任务并行分配。*
