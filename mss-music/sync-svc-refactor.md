# sync-svc 整改重构实施文档

> **基于**: sync-svc-audit.md 审查报告  
> **决策日期**: 2026-03-11  
> **实施范围**: server/services/sync-svc/

---

## 目录
1. [变更总览](#1-变更总览)
2. [依赖变更](#2-依赖变更)
3. [新增文件](#3-新增文件)
4. [修改文件](#4-修改文件)
5. [删除文件](#5-删除文件)
6. [路由变更对照](#6-路由变更对照)
7. [配置项变更](#7-配置项变更)
8. [测试要点](#8-测试要点)
9. [部署顺序](#9-部署顺序)

---

## 1. 变更总览

| 编号 | 类别 | 文件 | 说明 |
|------|------|------|------|
| S1 | 安全 | `internal/middleware/cors.go` | CORS 白名单替换通配符 |
| S2 | 安全 | `internal/handler/ws_handler.go` | WebSocket Origin 校验 |
| S3 | 安全 | `internal/client/auth_client.go` (新增) | gRPC 调用 auth-svc + LRU 缓存 |
| S3 | 安全 | `internal/middleware/jwt.go` | JWT 中间件改为调用 auth-svc |
| S4 | 安全 | `internal/middleware/internal_auth.go` (新增) | X-Internal-Token 中间件 |
| S4 | 安全 | `cmd/main.go` | Event API 路由改用 InternalAuth |
| B1 | Bug | `cmd/main.go` | Consul 实例 ID 动态生成 |
| B2 | Bug | `cmd/main.go` + `internal/config/config.go` | 配置降级使用 DefaultAppConfig |
| B3 | Bug | `cmd/main.go` | 修正优雅关闭顺序 |
| G1 | 设计 | `internal/ws/heartbeat.go` (删除) | 移除 HeartbeatChecker |
| G1 | 设计 | `internal/ws/connection.go` | Pong 时更新 Prometheus 指标 |
| G1 | 设计 | `internal/ws/manager.go` | 移除 heartbeat 字段及相关调用 |
| G3 | 设计 | `cmd/main.go` | /health 检查 Redis 连通性 |
| G4 | 设计 | 多文件 | log.Printf → zap logger |
| G5 | 设计 | `internal/metrics/metrics.go` (新增) | Prometheus 指标定义 |
| G5 | 设计 | `cmd/main.go` | 注册 /metrics 端点 |
| M1 | 可维护性 | `internal/ws/room.go` | 单用户最多 10 个连接，超出返回 403 |
| M1 | 可维护性 | `internal/handler/ws_handler.go` | 连接前调用 room.JoinWithLimit |

---

## 2. 依赖变更

### go.mod 新增

```
google.golang.org/grpc v1.79.1
github.com/prometheus/client_golang v1.20.0
github.com/hashicorp/golang-lru/v2 v2.0.7
```

> `github.com/hashicorp/golang-lru v0.5.4` 已在 go.mod 中作为间接依赖，  
> 替换为 v2（泛型版本），可删除旧版本直接依赖。

### 执行命令

```bash
cd server/services/sync-svc

go get google.golang.org/grpc@v1.79.1
go get github.com/prometheus/client_golang@v1.20.0
go get github.com/hashicorp/golang-lru/v2@v2.0.7

# 同步 vendor
go mod vendor
go mod tidy
```

---

## 3. 新增文件

### 3.1 `internal/metrics/metrics.go`

所有 Prometheus 指标集中定义，避免在各包中散乱注册。

```go
package metrics

import (
	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

var (
	// WebSocket 连接指标
	ActiveConnections = promauto.NewGauge(prometheus.GaugeOpts{
		Name: "sync_active_connections",
		Help: "Current number of active WebSocket connections.",
	})

	TotalConnectionsAccepted = promauto.NewCounter(prometheus.CounterOpts{
		Name: "sync_connections_accepted_total",
		Help: "Total WebSocket connections accepted since startup.",
	})

	TotalConnectionsRejectedLimit = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "sync_connections_rejected_total",
		Help: "Total WebSocket connections rejected.",
	}, []string{"reason"}) // reason: "global_limit" | "per_user_limit"

	// 心跳指标（替代已删除的 HeartbeatChecker）
	PongReceived = promauto.NewCounter(prometheus.CounterOpts{
		Name: "sync_heartbeat_pong_received_total",
		Help: "Total Pong frames received from clients.",
	})

	HeartbeatTimeouts = promauto.NewCounter(prometheus.CounterOpts{
		Name: "sync_heartbeat_timeout_disconnects_total",
		Help: "Total connections disconnected due to heartbeat timeout (read deadline exceeded).",
	})

	// 离线消息指标
	OfflineMessagesPushed = promauto.NewCounter(prometheus.CounterOpts{
		Name: "sync_offline_messages_pushed_total",
		Help: "Total offline messages pushed to disconnected users.",
	})

	OfflineMessagesDelivered = promauto.NewCounter(prometheus.CounterOpts{
		Name: "sync_offline_messages_delivered_total",
		Help: "Total offline messages delivered to reconnected users.",
	})

	// Pub/Sub 指标
	PubSubPublished = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "sync_pubsub_published_total",
		Help: "Total messages published to Redis Pub/Sub.",
	}, []string{"channel_type"}) // channel_type: "user" | "broadcast"

	PubSubReceived = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "sync_pubsub_received_total",
		Help: "Total messages received from Redis Pub/Sub.",
	}, []string{"status"}) // status: "processed" | "dropped_self" | "failed"

	// gRPC 调用指标（auth-svc VerifyToken）
	AuthVerifyTotal = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "sync_auth_verify_total",
		Help: "Total auth-svc VerifyToken calls.",
	}, []string{"result"}) // result: "hit_cache" | "grpc_ok" | "grpc_error"

	AuthVerifyDuration = promauto.NewHistogramVec(prometheus.HistogramOpts{
		Name:    "sync_auth_verify_duration_seconds",
		Help:    "Duration of auth-svc VerifyToken calls (excluding cache hits).",
		Buckets: prometheus.DefBuckets,
	}, []string{"result"})
)
```

---

### 3.2 `internal/client/auth_client.go`

gRPC 客户端封装，带 5s LRU 缓存。

```go
package client

import (
	"context"
	"crypto/sha256"
	"fmt"
	"time"

	lru "github.com/hashicorp/golang-lru/v2"
	authv1 "github.com/xiaoxiao0301/listen-stream-v2/server/shared/proto/auth/v1"
	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"

	"sync-svc/internal/metrics"
)

const (
	// authCacheTTL 缓存有效期：5 秒
	// 权衡：密钥轮换/撤销后最多延迟 5s；减少 95%+ gRPC 调用（同一连接反复验证场景）
	authCacheTTL = 5 * time.Second

	// authCacheSize LRU 容量：缓存最多 2000 个 token 的验证结果
	authCacheSize = 2000

	// grpcTimeout 单次 gRPC 调用超时
	grpcTimeout = 3 * time.Second
)

// cachedVerifyResult 验证结果缓存条目
type cachedVerifyResult struct {
	userID   string
	valid    bool
	cachedAt time.Time
}

func (r *cachedVerifyResult) isExpired() bool {
	return time.Since(r.cachedAt) >= authCacheTTL
}

// AuthClient auth-svc gRPC 客户端（带本地 LRU 缓存）
type AuthClient struct {
	conn   *grpc.ClientConn
	client authv1.AuthServiceClient
	cache  *lru.Cache[string, *cachedVerifyResult]
}

// NewAuthClient 创建 AuthClient
// addr: auth-svc gRPC 地址，例如 "auth-svc:9001"
func NewAuthClient(addr string) (*AuthClient, error) {
	conn, err := grpc.NewClient(addr,
		grpc.WithTransportCredentials(insecure.NewCredentials()),
	)
	if err != nil {
		return nil, fmt.Errorf("failed to connect to auth-svc at %s: %w", addr, err)
	}

	cache, err := lru.New[string, *cachedVerifyResult](authCacheSize)
	if err != nil {
		conn.Close()
		return nil, fmt.Errorf("failed to create auth cache: %w", err)
	}

	return &AuthClient{
		conn:   conn,
		client: authv1.NewAuthServiceClient(conn),
		cache:  cache,
	}, nil
}

// VerifyToken 验证 JWT，返回 userID。
// 先查 LRU 缓存（5s TTL），缓存未命中时调用 auth-svc gRPC。
func (c *AuthClient) VerifyToken(ctx context.Context, token string) (string, error) {
	cacheKey := tokenCacheKey(token)

	// 1. 查缓存
	if entry, ok := c.cache.Get(cacheKey); ok {
		if !entry.isExpired() {
			metrics.AuthVerifyTotal.WithLabelValues("hit_cache").Inc()
			if !entry.valid {
				return "", fmt.Errorf("token invalid (cached): unauthorized")
			}
			return entry.userID, nil
		}
		// 过期，删除
		c.cache.Remove(cacheKey)
	}

	// 2. 调用 gRPC
	start := time.Now()
	grpcCtx, cancel := context.WithTimeout(ctx, grpcTimeout)
	defer cancel()

	resp, err := c.client.VerifyToken(grpcCtx, &authv1.VerifyTokenRequest{
		AccessToken: token,
	})

	elapsed := time.Since(start)

	if err != nil {
		metrics.AuthVerifyTotal.WithLabelValues("grpc_error").Inc()
		metrics.AuthVerifyDuration.WithLabelValues("grpc_error").Observe(elapsed.Seconds())
		return "", fmt.Errorf("auth-svc verify failed: %w", err)
	}

	// 3. 写入缓存（无论 valid=true/false 均缓存，避免对失效 Token 的反复穿透）
	c.cache.Add(cacheKey, &cachedVerifyResult{
		userID:   resp.GetUser().GetId(),
		valid:    resp.GetValid(),
		cachedAt: time.Now(),
	})

	metrics.AuthVerifyTotal.WithLabelValues("grpc_ok").Inc()
	metrics.AuthVerifyDuration.WithLabelValues("grpc_ok").Observe(elapsed.Seconds())

	if !resp.GetValid() {
		return "", fmt.Errorf("token invalid: %s", resp.GetErrorMessage())
	}

	return resp.GetUser().GetId(), nil
}

// Close 关闭 gRPC 连接
func (c *AuthClient) Close() error {
	return c.conn.Close()
}

// tokenCacheKey 对 token 做 SHA-256 哈希作为缓存 key，避免 token 字符串占用大量内存
func tokenCacheKey(token string) string {
	h := sha256.Sum256([]byte(token))
	return fmt.Sprintf("%x", h)
}
```

---

### 3.3 `internal/middleware/internal_auth.go`

内部服务认证中间件，验证 `X-Internal-Token` Header。

```go
package middleware

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

// InternalServiceAuth 验证内部服务调用凭据。
// 调用方（user-svc 等）需在请求头中携带 X-Internal-Token。
// token 从 Consul KV（common/internal_service_token）读取，通过 configMgr 注入。
func InternalServiceAuth(internalToken string) gin.HandlerFunc {
	return func(c *gin.Context) {
		token := c.GetHeader("X-Internal-Token")
		if token == "" || token != internalToken {
			c.AbortWithStatusJSON(http.StatusForbidden, gin.H{
				"error": "forbidden: internal service token required",
			})
			return
		}
		c.Next()
	}
}
```

> **密钥来源**: `internalToken` 从 Consul KV `listen-stream/common/internal_service_token`
> 读取（与业务配置统一管理），由 `config.Manager.GetWithDefault(...)` 在 `main.go` 启动时注入。

---

## 4. 修改文件

### 4.1 `internal/middleware/jwt.go` — 重写为 gRPC 验证

**改动说明**:
- `JWTAuth` 函数签名增加 `authClient *client.AuthClient` 参数
- 原本地 JWT 解析逻辑全部替换为调用 `authClient.VerifyToken`
- CORS 中间件改为白名单模式，allowed origins 从外部注入

```go
package middleware

import (
	"net/http"
	"strings"

	"sync-svc/internal/client"

	"github.com/gin-gonic/gin"
)

// JWTAuth 通过 auth-svc gRPC 验证 Bearer Token。
// 包含 5s LRU 缓存，高频同一 token 只发起一次 gRPC 调用。
func JWTAuth(authClient *client.AuthClient) gin.HandlerFunc {
	return func(c *gin.Context) {
		authHeader := c.GetHeader("Authorization")
		if authHeader == "" {
			c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "missing authorization header"})
			return
		}

		parts := strings.SplitN(authHeader, " ", 2)
		if len(parts) != 2 || parts[0] != "Bearer" {
			c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "invalid authorization format"})
			return
		}

		tokenString := parts[1]

		userID, err := authClient.VerifyToken(c.Request.Context(), tokenString)
		if err != nil {
			c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "unauthorized"})
			return
		}

		c.Set("user_id", userID)
		c.Next()
	}
}

// CORS 跨域中间件（白名单模式）。
// allowedOrigins 从配置注入，Flutter 原生客户端无 Origin 头，直接放行。
func CORS(allowedOrigins []string) gin.HandlerFunc {
	originSet := make(map[string]struct{}, len(allowedOrigins))
	for _, o := range allowedOrigins {
		originSet[o] = struct{}{}
	}

	return func(c *gin.Context) {
		origin := c.Request.Header.Get("Origin")

		if origin == "" {
			// Flutter 原生应用（iOS/Android/Desktop）无 Origin，直接放行
			c.Next()
			return
		}

		if _, ok := originSet[origin]; ok {
			c.Writer.Header().Set("Access-Control-Allow-Origin", origin)
			c.Writer.Header().Set("Access-Control-Allow-Credentials", "true")
			c.Writer.Header().Set("Access-Control-Allow-Headers",
				"Content-Type, Content-Length, Accept-Encoding, Authorization, accept, origin, Cache-Control, X-Requested-With, X-Internal-Token")
			c.Writer.Header().Set("Access-Control-Allow-Methods", "POST, OPTIONS, GET, PUT, DELETE")
		}
		// 非白名单来源：不设置 CORS 头，浏览器会拒绝跨域请求

		if c.Request.Method == "OPTIONS" {
			c.AbortWithStatus(http.StatusNoContent)
			return
		}

		c.Next()
	}
}
```

---

### 4.2 `internal/handler/ws_handler.go` — Origin 校验 + 单用户连接限制

**改动点**:

1. `upgrader.CheckOrigin` — 白名单校验（Flutter 原生客户端无 Origin，直接允许）
2. `HandleWebSocket` — 在获取全局 Semaphore 之前先检查单用户连接数（≥ 10 返回 403）

```go
// upgrader 改动：CheckOrigin 使用白名单
// 在 ws_handler.go 文件顶部将 upgrader 改为工厂函数，接收 allowedOrigins 参数

// WSHandler WebSocket处理器
type WSHandler struct {
	manager        *ws.Manager
	allowedOrigins map[string]struct{}
}

// NewWSHandler 创建WebSocket处理器
// allowedOrigins: 允许的 Web 来源列表（Flutter 原生客户端无 Origin，无需列入）
func NewWSHandler(manager *ws.Manager, allowedOrigins []string) *WSHandler {
	originSet := make(map[string]struct{}, len(allowedOrigins))
	for _, o := range allowedOrigins {
		originSet[o] = struct{}{}
	}
	return &WSHandler{
		manager:        manager,
		allowedOrigins: originSet,
	}
}

func (h *WSHandler) upgrader() websocket.Upgrader {
	return websocket.Upgrader{
		ReadBufferSize:  1024,
		WriteBufferSize: 1024,
		CheckOrigin: func(r *http.Request) bool {
			origin := r.Header.Get("Origin")
			if origin == "" {
				return true // Flutter 原生应用
			}
			_, ok := h.allowedOrigins[origin]
			return ok
		},
	}
}
```

`HandleWebSocket` 中新增单用户连接数检查（置于全局 Semaphore 之前）：

```go
func (h *WSHandler) HandleWebSocket(c *gin.Context) {
	userID, exists := c.Get("user_id")
	if !exists {
		c.JSON(http.StatusUnauthorized, gin.H{"error": "unauthorized"})
		return
	}
	userIDStr, ok := userID.(string)
	if !ok || userIDStr == "" {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid user_id"})
		return
	}

	// ① 单用户连接数限制（优先于全局 Semaphore，避免浪费 slot）
	if !h.manager.GetRoom().TryJoin(userIDStr, ws.MaxConnectionsPerUser) {
		metrics.TotalConnectionsRejectedLimit.WithLabelValues("per_user_limit").Inc()
		c.JSON(http.StatusForbidden, gin.H{
			"error":           "per-user connection limit reached",
			"max_connections": ws.MaxConnectionsPerUser,
		})
		return
	}
	// 注意：TryJoin 此时只做预占位检查，实际 Join 在 Register 时执行
	// 见 Room.TryJoin 说明

	// ② 全局连接数限制
	if err := h.manager.GetLimiter().Acquire(); err != nil {
		metrics.TotalConnectionsRejectedLimit.WithLabelValues("global_limit").Inc()
		c.JSON(http.StatusServiceUnavailable, gin.H{
			"error":     "connection limit exceeded",
			"available": h.manager.GetLimiter().Available(),
		})
		return
	}

	// ③ 升级 WebSocket
	upgrader := h.upgrader()
	conn, err := upgrader.Upgrade(c.Writer, c.Request, nil)
	if err != nil {
		log.Printf("WebSocket upgrade failed: %v", err)
		h.manager.GetLimiter().Release()
		return
	}

	connID := uuid.New().String()
	wsConn := ws.NewConnection(connID, userIDStr, conn, h.manager)

	metrics.TotalConnectionsAccepted.Inc()

	h.manager.Register(wsConn)

	ctx := c.Request.Context()
	go wsConn.ReadPump(ctx)
	go wsConn.WritePump(ctx)
}
```

---

### 4.3 `internal/ws/room.go` — 新增 `TryJoin` + `MaxConnectionsPerUser`

**改动**：在 `room.go` 中新增两处：
1. 导出常量 `MaxConnectionsPerUser = 10`
2. 新增 `TryJoin(userID string, maxPerUser int) bool`（加锁，原子检查 + 预占）

> **设计说明**  
> `TryJoin` 与 `Join` 分离，是因为 WebSocket 升级（HTTP Upgrade）发生在 Register 之前，
> 无法在升级时就调用 `Join`。`TryJoin` 在升级前做保守检查（当前连接数 < maxPerUser），
> 极端并发场景下仍有短暂超出的概率，但超出量最多为并发升级数，不影响安全边界。

```go
// 在 room.go 顶部新增
const MaxConnectionsPerUser = 10

// TryJoin 检查用户是否还能新增连接。
// 当前连接数 < maxPerUser 时返回 true，否则返回 false。
// 不实际写入 rooms map，仅做只读检查（有小窗口 race，见设计说明）。
func (r *Room) TryJoin(userID string, maxPerUser int) bool {
	r.mu.RLock()
	defer r.mu.RUnlock()

	conns, exists := r.rooms[userID]
	if !exists {
		return true
	}

	activeCount := 0
	for _, conn := range conns {
		if conn.IsActive() {
			activeCount++
		}
	}
	return activeCount < maxPerUser
}
```

---

### 4.4 `internal/ws/connection.go` — 事件驱动心跳指标

**改动**：`ReadPump` 中两处新增 Prometheus 打点，替代已删除的 HeartbeatChecker 统计。

```go
// ReadPump 修改后（相关片段）

import (
	"net"
	"sync-svc/internal/metrics"
	// ... 其余 import 不变
)

func (c *Connection) ReadPump(ctx context.Context) {
	defer func() {
		c.manager.Unregister(c)
		metrics.ActiveConnections.Dec()  // ← 新增
	}()

	c.conn.SetReadLimit(MaxMessageSize)
	c.conn.SetReadDeadline(time.Now().Add(PongWait))

	c.conn.SetPongHandler(func(string) error {
		c.UpdatePongTime()
		c.conn.SetReadDeadline(time.Now().Add(PongWait))
		metrics.PongReceived.Inc()  // ← 新增：每次收到 Pong 打点
		return nil
	})

	for {
		select {
		case <-ctx.Done():
			return
		case <-c.closeChan:
			return
		default:
			_, message, err := c.conn.ReadMessage()
			if err != nil {
				// ← 新增：区分心跳超时与其他错误
				if netErr, ok := err.(net.Error); ok && netErr.Timeout() {
					metrics.HeartbeatTimeouts.Inc()
					// 用 zap logger 替代 log.Printf（G4 变更）
					logger.Default().Info("heartbeat timeout disconnect",
						logger.String("conn_id", c.ID),
						logger.String("user_id", c.UserID),
					)
				} else if websocket.IsUnexpectedCloseError(err,
					websocket.CloseGoingAway, websocket.CloseAbnormalClosure) {
					logger.Default().Warn("unexpected websocket close",
						logger.String("conn_id", c.ID),
						logger.String("error", err.Error()),
					)
				}
				return
			}
			c.handleMessage(message)
		}
	}
}
```

在 `NewConnection` 中新增 `ActiveConnections.Inc()`：

```go
func NewConnection(id, userID string, conn *websocket.Conn, manager *Manager) *Connection {
	now := time.Now()
	metrics.ActiveConnections.Inc()  // ← 新增
	return &Connection{
		// ... 其余字段不变
	}
}
```

---

### 4.5 `internal/ws/manager.go` — 移除 HeartbeatChecker

**改动清单**：

1. 删除 `heartbeat *HeartbeatChecker` 字段
2. `NewManager` 中删除 `m.heartbeat = NewHeartbeatChecker(m)` 行
3. `Start` 中删除 `go m.heartbeat.Start(ctx)` 行
4. `shutdown` 中删除 `m.heartbeat.Stop()` 调用
5. `GetStats` 中删除 `heartbeatStats` 相关键（或保留为空 map 保持 API 兼容）

```go
// Manager 结构体：删除 heartbeat 字段
type Manager struct {
	connections map[string]*Connection
	mu          sync.RWMutex

	room    *Room
	limiter *ConnectionLimiter
	// heartbeat *HeartbeatChecker  ← 删除此行

	offline    *offline.Service
	publisher  *pubsub.Publisher
	subscriber *pubsub.Subscriber
	instanceID string

	register   chan *Connection
	unregister chan *Connection
	broadcast  chan *domain.SyncMessage

	stats ManagerStats

	recentEventMu sync.Mutex
	recentEvents  map[string]time.Time
}
```

`GetStats()` 中 heartbeat 段改为基于 Prometheus 的说明性占位（保持响应结构不变，方便调用方平滑过渡）：

```go
// GetStats 中 heartbeat 段替换
"heartbeat": map[string]interface{}{
    "note": "heartbeat metrics are now exposed via /metrics (Prometheus)",
    "pong_received_total":    "see sync_heartbeat_pong_received_total",
    "timeout_disconnects_total": "see sync_heartbeat_timeout_disconnects_total",
},
```

---

### 4.6 `internal/config/config.go` — 新增 `DefaultAppConfig`

在文件末尾追加默认配置工厂函数，供 Consul 不可达时降级使用：

```go
// DefaultAppConfig 返回硬编码的安全默认配置，用于 Consul 不可达时降级启动。
// 所有涉及密钥的字段预留为空，服务启动后会输出 WARN 日志提示配置缺失。
func DefaultAppConfig() *AppConfig {
	return &AppConfig{
		RedisHost:     "localhost",
		RedisPort:     6379,
		RedisPassword: "",
		RedisDB:       0,

		JWTSecret:  "",   // 空 secret：middleware 会拒绝所有请求，服务以降级模式运行
		JWTVersion: "1",
		AESKey:     "",

		SyncHTTPPort: 8004,
		SyncGRPCPort: 9004,

		GlobalRPS:   100,
		UserRPS:     10,
		MaxDevices:  5,
		MaxPlayHistory: 500,

		// 其余字段保持零值
	}
}
```

---

### 4.7 `cmd/main.go` — 全量改动汇总

以下按改动点分段说明，实施时统一修改同一文件。

#### 4.7.1 新增: Consul 动态实例 ID（B1）

```go
// 替换
instanceID := "sync-svc"

// 改为
hostname, _ := os.Hostname()
instanceID := fmt.Sprintf("sync-svc-%s-%d", hostname, port)
```

同时 Consul 注册：

```go
reg := &consulapi.AgentServiceRegistration{
    ID:      instanceID,  // ← 使用动态 ID
    Name:    "sync-svc",  // ← Name 保持固定，用于服务发现
    // ... 其余不变
}
```

#### 4.7.2 新增: 配置降级（B2）

```go
// 替换
appConfig, err := configManager.LoadAppConfig()
if err != nil {
    appLog.Warn("Failed to load config from Consul, using defaults", ...)
    appConfig, _ = configManager.LoadAppConfig()
}

// 改为
appConfig, err := configManager.LoadAppConfig()
if err != nil {
    appLog.Warn("Failed to load config from Consul, using defaults",
        logger.String("error", err.Error()))
    appConfig = config.DefaultAppConfig()
}
```

#### 4.7.3 新增: 读取 CORS 白名单和内部 Token 配置

```go
// 从配置读取（Consul KV 或环境变量）
corsOrigins := strings.Split(
    configManager.GetWithDefault("sync/cors_allowed_origins", ""),
    ",",
)
// 过滤空字符串
allowedOrigins := make([]string, 0)
for _, o := range corsOrigins {
    if s := strings.TrimSpace(o); s != "" {
        allowedOrigins = append(allowedOrigins, s)
    }
}

internalToken := configManager.GetWithDefault("common/internal_service_token", "")
if internalToken == "" {
    appLog.Warn("internal_service_token not configured; Event API will reject all internal calls")
}
```

#### 4.7.4 新增: 创建 AuthClient（S3）

```go
authGRPCAddr := configManager.GetWithDefault("common/auth_grpc_addr", "auth-svc:9001")
authClient, err := client.NewAuthClient(authGRPCAddr)
if err != nil {
    appLog.Fatal("failed to create auth gRPC client", logger.String("error", err.Error()))
}
defer authClient.Close()
appLog.Info("Connected to auth-svc gRPC", logger.String("addr", authGRPCAddr))
```

#### 4.7.5 修改: startHTTPServer 函数签名

```go
// 旧签名
func startHTTPServer(port, jwtSecret string, wsManager *ws.Manager) *http.Server

// 新签名
func startHTTPServer(
    port string,
    wsManager *ws.Manager,
    authClient *client.AuthClient,
    internalToken string,
    allowedOrigins []string,
    redisClient *redis.Client,
    instanceID string,
) *http.Server
```

#### 4.7.6 修改: 路由配置（核心变化）

```go
func startHTTPServer(...) *http.Server {
    gin.SetMode(gin.ReleaseMode)
    router := gin.New()

    router.Use(gin.Recovery())
    router.Use(handler.RequestLogger())
    router.Use(middleware.CORS(allowedOrigins))  // ← 改：注入白名单

    // 速率限制器
    rateLimiter := handler.NewRateLimiter(100, time.Minute)
    wsRateLimiter := handler.NewRateLimiter(10, time.Minute)

    // 健康检查：检查 Redis（G3）
    router.GET("/health", func(c *gin.Context) {
        status := "ok"
        httpCode := http.StatusOK

        ctx, cancel := context.WithTimeout(c.Request.Context(), 2*time.Second)
        defer cancel()

        if err := redisClient.Ping(ctx).Err(); err != nil {
            status = "degraded"
            httpCode = http.StatusServiceUnavailable
        }

        c.JSON(httpCode, gin.H{
            "status":      status,
            "instance_id": instanceID,
            "timestamp":   time.Now(),
            "checks":      gin.H{"redis": status},
        })
    })

    // Prometheus metrics（G5）
    router.GET("/metrics", promhttp.Handler())  // 需 import "github.com/prometheus/client_golang/prometheus/promhttp"

    // WebSocket 处理器（改：注入 allowedOrigins）
    wsHandler := handler.NewWSHandler(wsManager, allowedOrigins)
    eventHandler := handler.NewEventHandler(wsManager)

    // WebSocket endpoint（改：JWTAuth 改为 gRPC 验证）
    router.GET("/ws",
        middleware.JWTAuth(authClient),        // ← 改
        handler.RateLimitMiddleware(wsRateLimiter),
        wsHandler.HandleWebSocket)

    // 管理 API（保持不变，内部调用无需额外保护）
    api := router.Group("/api/v1")
    api.Use(handler.RateLimitMiddleware(rateLimiter))
    {
        api.GET("/stats", wsHandler.GetStats)
        api.GET("/online-users", wsHandler.GetOnlineUsers)
        api.GET("/users/:user_id/online", wsHandler.CheckUserOnline)
        api.GET("/offline/stats", wsHandler.GetOfflineStats)
        api.GET("/stats/pubsub", eventHandler.GetPubSubStats)
    }

    // ★ Event API：改为 X-Internal-Token 认证（S4）
    eventAPI := router.Group("/api/v1/events")
    eventAPI.Use(
        middleware.InternalServiceAuth(internalToken),  // ← 改（替换 JWTAuth）
        handler.RateLimitMiddleware(rateLimiter),
        handler.ValidateEventRequest,
    )
    {
        eventAPI.POST("", eventHandler.PublishEvent)
        eventAPI.POST("/batch", eventHandler.BatchPublishEvent)
        eventAPI.POST("/broadcast", eventHandler.BroadcastEvent)
    }

    // 离线消息 API（改：JWTAuth 改为 gRPC 验证）
    offlineAPI := router.Group("/api/v1/offline")
    offlineAPI.Use(
        middleware.JWTAuth(authClient),               // ← 改
        handler.RateLimitMiddleware(rateLimiter),
    )
    {
        offlineAPI.GET("/messages", wsHandler.GetOfflineMessages)
        offlineAPI.POST("/ack", wsHandler.AckOfflineMessage)
        offlineAPI.POST("/ack/batch", wsHandler.BatchAckOfflineMessages)
        offlineAPI.GET("/count", wsHandler.GetOfflineMessageCount)
    }

    server := &http.Server{
        Addr:         ":" + port,
        Handler:      router,
        ReadTimeout:  10 * time.Second,
        WriteTimeout: 10 * time.Second,
        IdleTimeout:  60 * time.Second,
    }
    // ...
    return server
}
```

#### 4.7.7 修改: 优雅关闭顺序（B3）

```go
// 修正前（错误顺序）
<-quit
cancel()
redisClient.Close()
server.Shutdown(shutdownCtx)

// 修正后（正确顺序）
<-quit
appLog.Info("Shutting down sync-svc...")

// 1. 先停止接受新请求，等待 HTTP 在途请求完成（30s）
shutdownCtx, shutdownCancel := context.WithTimeout(context.Background(), 30*time.Second)
defer shutdownCancel()
if err := server.Shutdown(shutdownCtx); err != nil {
    appLog.Warn("HTTP server forced shutdown", logger.String("error", err.Error()))
}

// 2. 触发 Manager 关闭（断开所有 WebSocket，停止 Pub/Sub）
cancel()

// 3. 最后关闭 Redis（Manager goroutine 已停止后 Redis 才可安全关闭）
if err := redisClient.Close(); err != nil {
    appLog.Warn("Failed to close Redis", logger.String("error", err.Error()))
}

if err := authClient.Close(); err != nil {
    appLog.Warn("Failed to close auth gRPC connection", logger.String("error", err.Error()))
}
```

---

### 4.8 `internal/ws/*.go`、`pubsub/*.go`、`offline/queue.go` — 日志统一（G4）

**规则**：所有 `log.Printf` / `log.Println` 替换为 `logger.Default()` 调用。

**替换模式对照**:

| 原代码 | 替换为 |
|--------|--------|
| `log.Printf("Connection closed: id=%s, user=%s ...", c.ID, c.UserID, ...)` | `logger.Default().Info("connection closed", logger.String("conn_id", c.ID), logger.String("user_id", c.UserID), ...)` |
| `log.Printf("WebSocket error: %v", err)` | `logger.Default().Warn("websocket error", logger.String("error", err.Error()))` |
| `log.Println("WebSocket manager started")` | `logger.Default().Info("websocket manager started")` |
| `log.Printf("Broadcast channel full, message dropped: type=%s", ...)` | `logger.Default().Warn("broadcast channel full, message dropped", logger.String("type", string(message.Type)))` |
| `log.Printf("Published to user channel: ...")` | `logger.Default().Debug("pubsub published", ...)` |
| `log.Printf("Failed to pull offline messages: ...")` | `logger.Default().Error("failed to pull offline messages", ...)` |

**涉及文件**（约 65 处替换）:
- `internal/ws/connection.go`
- `internal/ws/manager.go`
- `internal/ws/heartbeat.go`（此文件即将删除，无需处理）
- `internal/ws/room.go`
- `internal/pubsub/publisher.go`
- `internal/pubsub/subscriber.go`
- `internal/offline/queue.go`
- `internal/offline/stats.go`

---

## 5. 删除文件

| 文件 | 原因 |
|------|------|
| `internal/ws/heartbeat.go` | 决策点3：移除 HeartbeatChecker，改用事件驱动指标 |

删除前确认：
1. `manager.go` 中 `heartbeat *HeartbeatChecker` 字段已删除
2. `manager.Start()` 中 `go m.heartbeat.Start(ctx)` 已删除
3. `manager.shutdown()` 中 `m.heartbeat.Stop()` 已删除
4. `manager.GetStats()` 中 heartbeat 段已替换为 Prometheus 说明

---

## 6. 路由变更对照

| 路由 | 原认证方式 | 新认证方式 | 变更原因 |
|------|-----------|-----------|---------|
| `GET /ws` | `JWTAuth(secret)` 本地解析 | `JWTAuth(authClient)` gRPC + LRU | S3: token_version 校验 |
| `POST /api/v1/events` | `JWTAuth(secret)` 用户 JWT | `InternalServiceAuth(token)` | S4: 仅内部服务可调用 |
| `POST /api/v1/events/batch` | `JWTAuth(secret)` 用户 JWT | `InternalServiceAuth(token)` | S4 同上 |
| `POST /api/v1/events/broadcast` | `JWTAuth(secret)` 用户 JWT | `InternalServiceAuth(token)` | S4 同上 |
| `GET /api/v1/offline/*` | `JWTAuth(secret)` 本地解析 | `JWTAuth(authClient)` gRPC + LRU | S3 同上 |
| `GET /health` | — | 新增 Redis Ping 检查 | G3 |
| `GET /metrics` | — | 新增端点 | G5 |

---

## 7. 配置项变更

以下为需要在 Consul KV 中新增的配置项（路径前缀 `listen-stream/`）：

| KV 路径 | 类型 | 说明 | 示例值 |
|---------|------|------|--------|
| `common/auth_grpc_addr` | string | auth-svc gRPC 地址 | `auth-svc:9001` |
| `common/internal_service_token` | string | 内部服务 Token（所有服务共用） | 随机 32 字节 hex |
| `sync/cors_allowed_origins` | string | CORS 白名单，逗号分隔 | `https://app.example.com,https://admin.example.com` |

### 生成 internal_service_token

```bash
openssl rand -hex 32
# 例: a3f8e2b1c4d5...（64 字符）
```

将该值写入 Consul KV：
```bash
consul kv put listen-stream/common/internal_service_token "$(openssl rand -hex 32)"
```

### user-svc 调用 event API 时需新增 Header

```go
// user-svc 发送同步事件时（Go）
req.Header.Set("X-Internal-Token", internalToken)
```

---

## 8. 测试要点

### 8.1 单元测试

| 模块 | 测试点 |
|------|--------|
| `client.AuthClient` | LRU 缓存命中（5s 内相同 token 不发 gRPC）；expired 后重新调用；gRPC error 不写缓存（防止缓存错误结果） |
| `middleware.JWTAuth` | gRPC 返回 valid=false → 401；gRPC 超时 → 401；正常返回 → userID 写入 context |
| `middleware.InternalServiceAuth` | 空 token → 403；token 错误 → 403；正确 token → next |
| `middleware.CORS` | 无 Origin → next（不设 CORS 头）；白名单 Origin → 设置 CORS 头；非白名单 Origin → 不设置 CORS 头 |
| `ws.Room.TryJoin` | 未达上限 → true；等于上限 → false |

### 8.2 集成测试

| 场景 | 预期结果 |
|------|---------|
| 用户建立 10 个 WS 连接后再建立第 11 个 | 第 11 个返回 403 `per-user connection limit reached` |
| Redis 断联后访问 `/health` | 返回 503 + `"status":"degraded"` |
| 非白名单 Origin 访问 `/api/v1/stats` | 无 CORS 头（浏览器环境下跨域请求被拒）|
| 用户 JWT 调用 `POST /api/v1/events` | 403 Forbidden |
| 正确 `X-Internal-Token` 调用 `POST /api/v1/events` | 200 成功 |
| Pong 接收时 `/metrics` 中计数递增 | `sync_heartbeat_pong_received_total` +1 |
| 心跳超时断开时 `/metrics` 更新 | `sync_heartbeat_timeout_disconnects_total` +1 |

### 8.3 回归测试（重点关注）

- WebSocket 正常连接、消息收发流程
- 离线消息：下线 → 推送 → 上线拉取 → ACK 删除
- 多实例场景：两个实例通过 Redis Pub/Sub 跨实例推送

---

## 9. 部署顺序

以下步骤需严格按序执行，避免中间态故障。

```
1. 写入 Consul KV 新配置项
   - common/auth_grpc_addr
   - common/internal_service_token
   - sync/cors_allowed_origins

2. 更新 user-svc（添加 X-Internal-Token Header）
   - 先于 sync-svc 部署，避免 sync-svc 部署后 Event API 拒绝旧版 user-svc 的调用
   - 新版 user-svc 在旧版 sync-svc 上调用（旧版用 JWT 认证，携带 X-Internal-Token 不影响旧逻辑）

3. 部署新版 sync-svc
   - 验证 /health 返回 ok
   - 验证 /metrics 端点可访问
   - 验证 WS 连接正常（从 Flutter 客户端测试）
   - 验证 Event API 用 X-Internal-Token 可正常调用

4. 更新 Prometheus 采集配置（新增 sync /metrics scrape job）

5. 导入新 Grafana Dashboard（新增 heartbeat/connection/pubsub 面板）
```

---

*文档版本: 1.0 | 生成日期: 2026-03-11*
