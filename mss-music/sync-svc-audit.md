# sync-svc 代码审查与整改实施文档

> **审查基准**: listen-stream-redesign.md（v2.0 重构方案）  
> **代码版本**: 现有实现（2026-03-10）  
> **审查范围**: server/services/sync-svc/  

---

## 目录
1. [审查结论摘要](#1-审查结论摘要)
2. [安全问题](#2-安全问题)
3. [Bug](#3-bug)
4. [设计偏差](#4-设计偏差)
5. [性能问题](#5-性能问题)
6. [可维护性](#6-可维护性)
7. [整改优先级总览](#7-整改优先级总览)
8. [待决策事项](#8-待决策事项)

---

## 1. 审查结论摘要

### 已达标项（与重构方案一致）

| 模块 | 功能 | 状态 |
|------|------|------|
| `ws/connection.go` | 30s Ping/Pong 心跳机制 | ✅ 已实现 |
| `ws/limiter.go` | 10000 并发连接 Semaphore 限制 | ✅ 已实现 |
| `ws/heartbeat.go` | HeartbeatChecker 心跳超时检测 | ✅ 已实现 |
| `ws/room.go` | 按 UserID 分组的房间管理 | ✅ 已实现 |
| `offline/queue.go` | Redis List 离线消息队列 + 7 日 TTL | ✅ 已实现 |
| `offline/queue.go` | AckToken 消息确认机制 + LREM 删除 | ✅ 已实现 |
| `pubsub/publisher.go` | Redis Pub/Sub 跨实例广播 | ✅ 已实现 |
| `pubsub/subscriber.go` | 自动重连 + instanceID 过滤（防循环） | ✅ 已实现 |
| `ws/manager.go` | 用户上线时自动推送离线消息 | ✅ 已实现 |
| `ws/manager.go` | 事件去重（shouldDropDuplicate, 2 分钟窗口） | ✅ 已实现 |
| `cmd/main.go` | Consul 服务注册 + 健康检查 | ✅ 已实现 |
| `cmd/main.go` | 优雅关闭（context cancel + shutdown） | ✅ 基本实现（有顺序问题，见 B3） |

### 问题汇总

| 级别 | 数量 | 分类 |
|------|------|------|
| 🔴 高 | 2 | 安全（S3、S4） |
| 🟠 中 | 4 | 安全（S1、S2）、Bug（B1、B3）|
| 🟡 低 | 9 | Bug（B2）、设计偏差（G1-G6）、性能（P1、P2）、可维护性（M1）|
| ⚠️ 决策点 | 6 | 需要决定后才能整改 |

---

## 2. 安全问题

### S1. CORS 配置为通配符 🟠中

**文件**: `internal/middleware/jwt.go`

```go
// 当前代码
c.Writer.Header().Set("Access-Control-Allow-Origin", "*")
c.Writer.Header().Set("Access-Control-Allow-Credentials", "true")
```

**问题**: `Origin: *` 与 `Credentials: true` 同时存在时，浏览器会拒绝（规范要求），但 `*` 本身在没有 Credentials 的场景下会允许任意来源跨域访问内部 API（如 `/api/v1/stats`、`/api/v1/online-users`），有信息泄露风险。

**整改方案**:
```go
// 改为白名单来源
allowedOrigins := []string{
    "https://app.yourdomain.com",
    "https://admin.yourdomain.com",
}

func isAllowedOrigin(origin string) bool {
    for _, allowed := range allowedOrigins {
        if origin == allowed {
            return true
        }
    }
    return false
}

func CORS() gin.HandlerFunc {
    return func(c *gin.Context) {
        origin := c.Request.Header.Get("Origin")
        if isAllowedOrigin(origin) {
            c.Writer.Header().Set("Access-Control-Allow-Origin", origin)
            c.Writer.Header().Set("Access-Control-Allow-Credentials", "true")
        }
        // ... 其余 CORS 头不变
    }
}
```

---

### S2. WebSocket 不验证 Origin 🟠中

**文件**: `internal/handler/ws_handler.go`

```go
// 当前代码
var upgrader = websocket.Upgrader{
    CheckOrigin: func(r *http.Request) bool {
        return true // ← 允许任意来源建立 WebSocket
    },
}
```

**问题**: 任何页面（包括恶意页面）都可以发起跨域 WebSocket 连接，CSRF 保护完全依赖 JWT。虽然 JWT 验证在 WebSocket 升级前执行，但仍增加攻击面（未来如移除 JWT 中间件或出现绕过时）。

**整改方案**:
```go
var upgrader = websocket.Upgrader{
    ReadBufferSize:  1024,
    WriteBufferSize: 1024,
    CheckOrigin: func(r *http.Request) bool {
        origin := r.Header.Get("Origin")
        // 复用 CORS 白名单，或本地允许（原生客户端无 Origin 头）
        if origin == "" {
            return true // Flutter 原生应用无 Origin
        }
        return isAllowedOrigin(origin)
    },
}
```

---

### S3. JWT 中间件缺少 token_version 校验 🔴高

**文件**: `internal/middleware/jwt.go`

```go
// 当前代码：只验证签名 + 有效期
token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
    if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
        return nil, jwt.ErrSignatureInvalid
    }
    return []byte(secret), nil
})
// 未校验 claims["token_version"]
```

**问题**: 重构方案要求 Token 携带版本号（`User.TokenVersion`），密钥轮换或强制下线时只需递增版本号即可全局失效旧 Token。当前实现的旧 Token 在有效期内永远可用，失去了这一安全机制。

**整改方案（依赖 ⚠️ 决策点1）**:
```go
// 方案A：sync-svc 从 Consul/Redis 读取当前 jwt_version（本地 30s 缓存）
func JWTAuth(secret string, configMgr *config.Manager) gin.HandlerFunc {
    return func(c *gin.Context) {
        // ... 解析 token 同现在 ...
        if claims, ok := token.Claims.(jwt.MapClaims); ok {
            // 校验 token_version
            claimVersion, _ := claims["token_version"].(string)
            currentVersion := configMgr.GetWithDefault("common/jwt_version", "1")
            if claimVersion != currentVersion {
                c.JSON(http.StatusUnauthorized, gin.H{"error": "token version expired"})
                c.Abort()
                return
            }
            // ... 其余逻辑 ...
        }
    }
}

// 方案B（更强）：调用 auth-svc gRPC VerifyToken 接口
// 优点：集中校验逻辑  缺点：增加 sync-svc 对 auth-svc 的依赖
```

> **⚠️ 决策点1**（见第 8 节）

---

### S4. 内部 Event API 权限过放 🔴高

**文件**: `cmd/main.go`（路由配置）

```go
// 当前代码：使用用户 JWT 保护
eventAPI := router.Group("/api/v1/events")
eventAPI.Use(middleware.JWTAuth(jwtSecret), ...)
// POST /api/v1/events  → PublishEvent：可向任意 userID 发送任意类型消息
// POST /api/v1/events/broadcast → 向所有在线用户广播
```

**问题**: `/api/v1/events` 本意是供 user-svc 等内部服务调用的推送接口，但当前任何持有有效 JWT 的终端用户都可以：
- 向任意其他用户推送 `favorite.added`、`playlist.created` 等伪造事件
- 发起全局广播，干扰所有在线用户

**整改方案（依赖 ⚠️ 决策点2）**:
```go
// 方案A：内网 IP 白名单（最简单，前提是服务间通信在同一网段）
func InternalIPOnly() gin.HandlerFunc {
    allowedCIDRs := []string{"10.0.0.0/8", "172.16.0.0/12", "127.0.0.1/32"}
    return func(c *gin.Context) {
        clientIP := c.ClientIP()
        if !isIn(clientIP, allowedCIDRs) {
            c.AbortWithStatus(http.StatusForbidden)
            return
        }
        c.Next()
    }
}

// 方案B：预共享服务 Token（Internal-Token Header）
func InternalServiceAuth(serviceToken string) gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("X-Internal-Token")
        if token != serviceToken {
            c.AbortWithStatus(http.StatusForbidden)
        }
        c.Next()
    }
}
```

> **⚠️ 决策点2**（见第 8 节）

---

## 3. Bug

### B1. Consul 服务 ID 硬编码，多实例冲突 🟠中

**文件**: `cmd/main.go`

```go
// 当前代码
instanceID := "sync-svc"
// ...
reg := &consulapi.AgentServiceRegistration{
    ID:   "sync-svc",   // ← 所有实例同一 ID
    Name: "sync-svc",
    // ...
}
```

**问题**: 多实例部署时，后启动的实例会覆盖之前实例的 Consul 注册，最终 Consul 只记录最后一个实例，其他实例无法被服务发现，Consul 健康检查结果也不可靠。

**整改方案**:
```go
import "os"

hostname, _ := os.Hostname()
instanceID := fmt.Sprintf("sync-svc-%s-%d", hostname, port)

reg := &consulapi.AgentServiceRegistration{
    ID:   instanceID,
    Name: "sync-svc",   // Name 保持一致，表示同一逻辑服务
    // ...
}

// 同时将 instanceID 用于 Pub/Sub 去重
wsManager := ws.NewManager(defaultMaxConnections, redisClient, instanceID)
```

---

### B2. 配置加载失败后重试逻辑无意义 🟡低

**文件**: `cmd/main.go`

```go
// 当前代码
appConfig, err := configManager.LoadAppConfig()
if err != nil {
    appLog.Warn("Failed to load config from Consul, using defaults", ...)
    appConfig, _ = configManager.LoadAppConfig()  // ← 相同代码，仍然会失败
}
```

**问题**: 同一错误条件下立即重试 `LoadAppConfig()`，Consul 还是不可达时仍然失败，没有真正使用默认值，`appConfig` 可能为 nil。

**整改方案**:
```go
appConfig, err := configManager.LoadAppConfig()
if err != nil {
    appLog.Warn("Failed to load config from Consul, using defaults", logger.String("error", err.Error()))
    appConfig = config.DefaultAppConfig() // 返回硬编码默认值的工厂函数
}
```

---

### B3. 优雅关闭时序错误 🟠中

**文件**: `cmd/main.go`

```go
// 当前代码顺序
cancel()                              // 1. 取消 context，触发 manager 关闭
if err := redisClient.Close(); err != nil { ... }  // 2. 关闭 Redis
// 然后才：
if err := server.Shutdown(shutdownCtx); err != nil { ... }  // 3. 关闭 HTTP
```

**问题**: 步骤 2 关闭 Redis 之后，HTTP server 还在运行（5 秒 shutdown 等待期内）。期间如果有客户端请求 ACK、拉取离线消息等，会因 Redis 连接已关闭而返回 500 错误，破坏优雅关闭保证。

**整改方案**:
```go
<-quit
appLog.Info("Shutting down sync-svc...")

// 1. 停止接受新请求 + 等待当前请求完成
shutdownCtx, shutdownCancel := context.WithTimeout(context.Background(), 30*time.Second)
defer shutdownCancel()
if err := server.Shutdown(shutdownCtx); err != nil {
    appLog.Warn("Server forced to shutdown", logger.String("error", err.Error()))
}

// 2. 触发 manager 关闭（断开 WebSocket + 停止 Pub/Sub）
cancel()

// 3. 最后关闭 Redis（manager 停止后 Redis 才可安全关闭）
if err := redisClient.Close(); err != nil {
    appLog.Warn("Failed to close Redis", logger.String("error", err.Error()))
}
```

---

## 4. 设计偏差

### G1. 心跳超时双层机制参数不一致 🟡低

**文件**: `internal/ws/connection.go`、`internal/ws/heartbeat.go`

```
连接层 (gorilla websocket):   PingPeriod = 30s, PongWait = 60s
Manager 层 (HeartbeatChecker): CheckInterval = 15s, Timeout = 90s
```

**设计文档要求**: 30 秒心跳，超时断开。

**实际行为**:
- 连接因 `SetReadDeadline` (PongWait=60s) 触发而断开
- HeartbeatChecker 在 90s 后才触发第二次关闭（此时连接已被第一层关闭）
- 两层检测逻辑重叠，会触发对已关闭连接的重复关闭（`closeOnce` 保护了不会崩溃，但日志会出现混乱）

> **⚠️ 决策点3**（见第 8 节）

---

### G2. 速率限制非分布式，多实例下失效 🟡低

**文件**: `internal/handler/validator.go`

```go
// 当前代码：纯内存实现
type RateLimiter struct {
    clients map[string]*clientLimit  // 本进程内存
    // ...
}
```

**问题**: 部署 N 个 sync-svc 实例时，每个实例各自计数，全局有效限额 = 单实例限额 × N。攻击者只需让请求均匀分布到所有实例即可突破限制。

**注意**: 当前该限制器只用于 WebSocket 升级速率（每用户每分钟 10 次 WS 连接）和 HTTP API 通用限流（100 req/min），不是关键路径，但与设计文档中强调的分布式限流目标不符。

> **⚠️ 决策点4**（见第 8 节）

---

### G3. /health 端点不检查 Redis 连通性 🟡低

**文件**: `cmd/main.go`

```go
// 当前代码：无论 Redis 状态如何都返回 OK
router.GET("/health", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{
        "status":      "ok",
        "instance_id": wsManager.GetInstanceID(),
        "timestamp":   time.Now(),
    })
})
```

**问题**: Redis 故障时，WebSocket 消息无法推送、离线队列不可用，但 Consul 健康检查仍通过，该实例会继续接收新连接，用户会得到功能缺失的服务。

**整改方案**:
```go
router.GET("/health", func(c *gin.Context) {
    status := "ok"
    httpCode := http.StatusOK
    
    ctx, cancel := context.WithTimeout(c.Request.Context(), 2*time.Second)
    defer cancel()
    
    if err := redisClient.Ping(ctx).Err(); err != nil {
        status = "degraded"
        httpCode = http.StatusServiceUnavailable
        appLog.Warn("Redis health check failed", logger.String("error", err.Error()))
    }
    
    c.JSON(httpCode, gin.H{
        "status":      status,
        "instance_id": wsManager.GetInstanceID(),
        "timestamp":   time.Now(),
        "checks": gin.H{
            "redis": status,
        },
    })
})
```

---

### G4. 日志系统不一致 🟡低

**问题**: `cmd/main.go` 使用 `shared/pkg/logger`（zap + 结构化字段），而 `ws/`、`pubsub/`、`offline/` 包全部使用标准库 `log.Printf`。

**影响**:
- 无 TraceID 注入，跨服务调试困难
- 无日志级别控制（无法在生产关闭 DEBUG 日志）
- 无结构化字段（EK Stack 无法解析 log.Printf 的格式字符串）

**整改范围**: 以下文件中的 `log.Printf` / `log.Println` 替换为 `logger` 调用：
- `internal/ws/connection.go`（约 15 处）
- `internal/ws/manager.go`（约 20 处）
- `internal/ws/heartbeat.go`（约 5 处）
- `internal/pubsub/publisher.go`（约 10 处）
- `internal/pubsub/subscriber.go`（约 10 处）
- `internal/offline/queue.go`（约 5 处）

---

### G5. 缺少 Prometheus /metrics 端点 🟡低

**问题**: 设计文档要求 `/metrics` 端点，连接数、消息数、Pub/Sub 统计等指标数据已通过 `GetStats()` 采集，但未暴露为 Prometheus 格式。

**整改方案**:
1. 在 `go.mod` 中添加 `prometheus/client_golang`
2. 注册并更新 Gauge/Counter 指标
3. 添加路由 `GET /metrics`（使用内网 IP 白名单限制访问，避免指标泄露）

```go
// 示例指标定义
var (
    activeConnections = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "sync_active_connections",
        Help: "Number of active WebSocket connections",
    })
    publishedMessages = promauto.NewCounterVec(prometheus.CounterOpts{
        Name: "sync_published_messages_total",
        Help: "Total messages published via Pub/Sub",
    }, []string{"type"})
)
```

---

### G6. OpenTelemetry 链路追踪完全缺失 🟡低

**问题**: 设计文档在 `FallbackChain` 和中间件栈中均明确要求 `OpenTelemetry` 集成，但 sync-svc 当前没有任何 span 创建，无法与其他服务的链路追踪拼接。

**整改范围**（优先级从高到低）:
1. `ws_handler.go`：WebSocket 升级和消息接收的 span
2. `event_handler.go`：事件发布的 span
3. `manager.go`：离线消息推送的 span
4. 日志中注入 TraceID（依赖 G4 日志统一）

---

## 5. 性能问题

### P1. ACK 操作 O(n) 复杂度 🟡低

**文件**: `internal/offline/queue.go`

```go
// Ack() 当前实现：两次 O(n) 操作
results, _ := q.redis.LRange(ctx, queueKey, 0, -1)  // O(n) 全量读取
for _, msgJSON := range results {
    if msg.ID == msgID { targetJSON = msgJSON; break }  // O(n) 遍历
}
q.redis.LRem(ctx, queueKey, 0, targetJSON)  // O(n) LREM 扫描
```

**说明**: 每用户上限 100 条消息时，最坏情况为 200 次 Redis 操作。量级不大，但 BatchAck 时会依次执行多次 O(n)，高并发场景下累积明显。

> **⚠️ 决策点5**（见第 8 节）

---

### P2. 事件去重 Map 无上限 🟡低

**文件**: `internal/ws/manager.go`

```go
// 当前代码
recentEvents  map[string]time.Time  // key = type:userID:msgID，无大小限制
eventDedupWindow = 2 * time.Minute
```

**问题**: 2 分钟内高频广播场景下，map 可以积累大量 key。虽然有过期清理，但清理操作是在下一次事件触发时触发的遍历（非独立 goroutine），可能存在清理滞后的内存压力。

**整改方案**:
```go
// 1. 添加独立清理 goroutine（每 30s 清理一次）
// 2. 或改用带 LRU 淘汰的缓存库（如 groupcache/lru）
// 3. 或通过 maxSize 限制：超过 maxSize 时停止记录新 key（接受少量重复推送）
```

---

## 6. 可维护性

### M1. 单用户连接数无上限 ⚠️待决策

**文件**: `internal/ws/room.go`

**问题**: 全局 10000 连接限制由 Semaphore 控制，但单个用户可以占用任意数量的并发连接（受全局上限约束）。极端情况下，单个用户可以占满所有连接槽，拒绝其他用户连接。

**现状**: 设计文档未明确每用户连接数上限（仅提到设备管理中最多 5 台设备）。

> **⚠️ 决策点6**（见第 8 节）

---

## 7. 整改优先级总览

### 立即整改（不需要决策，优先级由高到低）

| ID | 问题 | 文件 | 难度 |
|----|------|------|------|
| S4 | 内部 Event API 用用户 JWT 保护 → 任意用户可伪造事件 | `cmd/main.go` | 低 |
| B1 | Consul 实例 ID 硬编码，多实例冲突 | `cmd/main.go` | 低 |
| B3 | 优雅关闭时序：Redis 在 HTTP server 之前关闭 | `cmd/main.go` | 低 |
| S1 | CORS `Origin: *` 通配符 | `internal/middleware/jwt.go` | 低 |
| S2 | WebSocket 不验证 Origin | `internal/handler/ws_handler.go` | 低 |
| B2 | 配置加载失败后无意义重试 | `cmd/main.go` | 低 |
| G3 | /health 不检查 Redis | `cmd/main.go` | 低 |
| G4 | 日志系统不一致（log.Printf → zap） | 多文件 | 中 |
| G5 | 缺少 /metrics 端点 | `cmd/main.go` + 新增 | 中 |

### 决策后整改

| ID | 决策点 | 涉及内容 |
|----|--------|---------|
| S3 | 决策点1 | JWT token_version 校验方式 |
| G2 | 决策点4 | 速率限制是否改为 Redis-based |
| G1 | 决策点3 | 心跳双层机制保留策略 |
| P1 | 决策点5 | ACK 操作性能优化方案 |
| M1 | 决策点6 | 单用户连接数上限 |

### 中长期规划

| ID | 问题 | 说明 |
|----|------|------|
| G6 | OpenTelemetry 集成 | 依赖基础设施；建议统一各服务同步推进 |
| P2 | 去重 Map 无上限 | 当前量级影响有限，视压测结果决定是否优化 |

---

## 8. 待决策事项

以下问题需要你来决定，之后再执行整改。

---

### ⚠️ 决策点1：JWT token_version 校验放在哪里？

**背景**: sync-svc 中间件需要验证 Token 版本号，但版本号存储在 Consul/Redis 中。

**方案A**（自持缓存，推荐低依赖）  
sync-svc 自己订阅 Consul Watch 或 Redis Pub/Sub 感知 jwt_version 变化，本地缓存 30s。  
- 优点：无跨服务依赖，延迟低  
- 缺点：各服务都要实现一遍，逻辑重复

**方案B**（调用 auth-svc gRPC VerifyToken）  
JWT 验证统一收口到 auth-svc，sync-svc 通过 gRPC 调用。  
- 优点：逻辑集中，未来 Token 结构变更只改一处  
- 缺点：增加服务间依赖，WS 升级时多一次 gRPC 调用（一次性，影响可接受）

**请决定**: 方案 A 还是方案 B？

---

### ⚠️ 决策点2：内部 Event API 认证方式？

**背景**: `/api/v1/events` 是内部服务调用接口，应限制外部用户访问。

**方案A**（内网 IP 白名单）  
仅允许来自内网 CIDR（如 `10.0.0.0/8`）的请求调用该端点。  
- 优点：零代码改动（Nginx/K8s 层实现均可）  
- 缺点：依赖网络隔离，测试/本地开发需要额外配置

**方案B**（预共享服务 Token，`X-Internal-Token` Header）  
各服务调用时携带相同的预共享密钥，sync-svc 验证该 Header。  
- 优点：独立于网络拓扑  
- 缺点：密钥需要管理，所有调用方需更新

**方案C**（双重保护：保留用户 JWT + 加上调用者类型校验）  
在 JWT claims 中添加 `scope: "internal"` 字段，内部服务使用特殊签发的 Token。  
- 优点：复用现有 JWT 框架  
- 缺点：auth-svc 需支持签发 internal scope Token

**请决定**: 方案 A、B 还是 C？

---

### ⚠️ 决策点3：心跳双层检测是否保留？

**背景**: 当前有两层超时检测：
- 层1：gorilla websocket `PongWait=60s`，通过 `SetReadDeadline` 触发连接断开
- 层2：`HeartbeatChecker` 以 90s 超时主动关闭连接

两层均基于 `lastPongTime` 检测，层1 实际上先触发，层2 在 90s 后触发（此时连接已关闭）。

**方案A**（保留双层，调整参数）  
将 HeartbeatChecker 的 Timeout 收紧到约 75s（略大于 PongWait），作为二次保险防止极端场景下层1失效。  
- 建议: `PongWait=60s`，`HeartbeatTimeout=75s`

**方案B**（只保留层1，移除 HeartbeatChecker）  
层1（gorilla 内置 ReadDeadline）已经足够可靠，移除 HeartbeatChecker，减少代码复杂度。  
- 影响: 失去 HeartbeatStats（连接健康分布统计）

**请决定**: 方案 A 还是方案 B？

---

### ⚠️ 决策点4：速率限制是否需要分布式化？

**背景**: 当前速率限制为内存实现。

**部署预期**: sync-svc 在生产环境会部署几个实例？

- 如果 **单实例**：当前实现足够
- 如果 **多实例（≥2）**：每实例独立计数，全局有效限额 = 单实例限额 × N

**方案A**（接受当前内存实现）  
适度提高单实例限额配置，或在 Nginx 层实现全局限流。

**方案B**（Redis 滑动窗口限流）  
使用 Redis INCR + EXPIRE 实现分布式计数，整改 `validator.go`。  
- 增加 Redis RTT 开销（约 1ms/次，在 WS 升级场景可接受）

**请决定**: 方案 A 还是方案 B？

---

### ⚠️ 决策点5：离线消息 ACK 性能优化？

**背景**: 当前 `Ack()` 是 O(n) 操作（全量读取 → 遍历 → LREM）。

**方案A**（接受当前实现）  
每用户上限 100 条消息，O(n) = O(100)，性能影响在 ms 级，可接受。

**方案B**（Redis Hash + List 双结构）  
```
offline:data:{userID}       # Redis Hash: msgID → JSON（支持 O(1) 查找）
offline:order:{userID}      # Redis List: 存 msgID 列表（维护顺序）
```
Push 时写两个结构，Ack 时 `HDEL` 删 Hash + `LREM` 删 List。  
- 优点：Ack O(1)  
- 缺点：双写复杂度增加，需要事务保证一致性

**请决定**: 方案 A 还是方案 B？

---

### ⚠️ 决策点6：是否限制单用户最大并发连接数？

**背景**: 全局 10000 连接 Semaphore 无单用户限制。

**场景**:
- 正常用户：手机 + 桌面端，最多 2-3 个连接
- auth-svc 设备管理：最多 5 台设备
- 理论上：恶意用户可以抢占大量连接槽

**建议**: 限制单用户最多 **10 个并发连接**（与设备上限 5 的 2 倍留余量）。

**请决定**:
1. 是否添加单用户连接数限制？
2. 如果是，上限值是多少？

---

*文档生成日期: 2026-03-10*  
*下一步: 请确认上述 6 个决策点后，即可开始对应整改项的实施*
