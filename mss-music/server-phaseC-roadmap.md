# Phase C — 可执行开发路线图

> 版本：2026-03-15  
> 状态：Phase A（知识库）✅ | Phase B（架构设计）✅ | **Phase C（路线图）← 当前**  
> 下次触发：用户输入「开始阶段 D」后进入代码生成阶段

---

## 路线图总览

| 组 | 编号 | 标题 | 规模 | 优先级 | 前置依赖 |
|---|---|---|---|---|---|
| I | I-1 | 修复 token\_version 校验缺失 | S | P0 | — |
| I | I-2 | 修复 sync-svc gRPC 默认端口 | XS | P0 | — |
| I | I-3 | 修复 proxy-svc 配置加载 nil 崩溃 | S | P0 | — |
| I | I-4 | 修复 RateLimiter 全清竞态 | S | P0 | — |
| I | I-5 | SMS 频率限制改为 Redis 原子操作 | S | P0 | — |
| II | II-1 | proxy-svc 添加 /auth/* /devices/* 路由 | M | P1 | I-1 |
| II | II-2 | 播放进度字段与跨设备同步 | M | P1 | — |
| II | II-3 | admin-svc 用户管理 Handler + RevokeAll | M | P1 | I-1 |
| II | II-4 | 激活缓存预热 | S | P1 | I-3 |
| II | II-5 | 激活增强健康检查 | XS | P1 | — |
| II | II-6 | IP 绑定开关接入 Consul | S | P2 | III-1 |
| III | III-1 | 激活 Consul 配置热更新 Watcher | M | P1 | — |
| III | III-2 | admin-svc 移除重复包 | S | P1 | — |
| III | III-3 | user-svc 日志统一 + cron 超时保护 | XS | P2 | — |
| III | III-4 | auth-svc repository 迁移 sqlc | M | P2 | — |
| III | III-5 | 清理技术债务 | S | P3 | II-4, III-1 |
| IV | IV-1 | 异常活动自动检测触发 | M | P2 | II-3 |
| IV | IV-2 | legacy Pub/Sub 通道下线计划 | S | P2 | III-1 |
| V | V-1 | auth-svc repository mock 化测试 | M | P2 | — |
| V | V-2 | 集成测试套件（主链路） | L | P3 | II-1, II-2 |
| V | V-3 | E2E 冒烟测试 | M | P3 | V-2 |

**执行顺序**：组 I 全部（并行） → 组 II（II-5 可立即，其余看依赖）→ 组 III → 组 IV → 组 V

---

## 组 I：安全与稳定性修复（P0，全部立即执行）

### TASK-I-1：修复 proxy-svc token\_version 校验缺失

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/proxy-svc/internal/middleware/auth.go` | 全文（待读取精确行号） | JWT 中间件，当前只验证签名 |
| `shared/pkg/redis/keys.go` | L63 | `UserTokenKey(userID)` → `ls:user:{uid}:token_version` |

#### 改动清单

1. **`services/proxy-svc/internal/middleware/auth.go`**：
   - 在 `AuthConfig` 结构体中新增字段 `RedisClient *goredis.Client`
   - 在文件顶部引入 `sync` 和 `time` 包（如尚未引入）
   - 在包级别声明：
     ```go
     var (
         tokenVersionCache   sync.Map          // key: userID (string), value: versionEntry
     )
     type versionEntry struct {
         version   int64
         expiresAt time.Time
     }
     ```
   - 在 JWT 签名验证成功（`claims` 解析完毕）后、`c.Set("user_id", ...)` 之前，插入以下逻辑：
     - 从 `tokenVersionCache.Load(claims.UserID)` 加载缓存条目
     - 若缓存命中且未过期（`time.Now().Before(entry.expiresAt)`），直接比对 `entry.version` 与 `claims.TokenVersion`
     - 若缓存缺失或已过期，调用 `cfg.RedisClient.Get(ctx, redis.UserTokenKey(claims.UserID))` 读取 Redis，将结果写入缓存（TTL 30s），再比对
     - 版本不匹配（或 Redis 中的版本 > claims.TokenVersion）→ 返回 401 `{"code":"TOKEN_REVOKED","message":"token has been revoked"}`
     - Redis 不可用（`err == redis.Nil` 之外的错误）→ **降级**：仅打印告警日志，继续通过（不直接拒绝请求），避免 Redis 故障引发全站 401

2. **`services/proxy-svc/cmd/main.go`**：
   - 找到 `setupRouter` 调用处（L176 附近），将 `redisClient` 传入 `AuthConfig`（或增加一个参数传入 `setupRouter`）
   - 在 `setupRouter` 函数签名中增加 `redisClient *goredis.Client` 参数，并在构造 `AuthConfig` 时赋值

#### 验收标准

```bash
# 1. 使用有效 JWT 正常请求 → 200
curl -H "Authorization: Bearer <valid_token>" http://localhost:8002/api/home/recommend

# 2. admin 禁用用户（直接将 Redis 中 ls:user:{uid}:token_version 值 +1）
redis-cli SET ls:user:42:token_version 999
# 等待最多 30s 缓存过期后再请求 → 401，响应体含 TOKEN_REVOKED

# 3. 关闭 Redis 后请求 → 200（降级通过，日志含 WARN token_version_check_failed）
```

#### 风险

- **Redis 高频查询**：缓存 TTL 30s 可缓解，但冷启动时首批请求均触发 Redis 读取 → 监控 `redis_commands_total` 指标，若 QPS > 1000 考虑将 TTL 调整为 60s
- **同一 uid 并发穿透**：sync.Map 无法防双写，但 token_version 只增不减，即使双写最终值相同，不影响正确性

**依赖**：无（独立修复）

---

### TASK-I-2：修复 sync-svc gRPC 默认端口

#### 输入文件

| 文件 | 行号 | 描述 |
|---|---|---|
| `services/sync-svc/cmd/main.go` | L79（`authGRPCAddr :=` 行） | 默认值 `"localhost:9001"` 错误 |

#### 改动清单

1. **`services/sync-svc/cmd/main.go` L79**：
   ```go
   // 修改前
   authGRPCAddr := configManager.GetWithDefault("services/auth-svc/grpc_addr", "localhost:9001")
   // 修改后
   authGRPCAddr := configManager.GetWithDefault("services/auth-svc/grpc_addr", "localhost:9010")
   ```

2. **文档（若存在）**：更新 `docs/config-example-local.yaml` 或 Consul KV 默认键值表中 `services/auth-svc/grpc_addr` 的默认值示例

#### 验收标准

```bash
# 不启动 Consul，直接启动 sync-svc
go run ./services/sync-svc/cmd/...
# 日志应显示 "connected to auth-svc gRPC at localhost:9010"，无 "connection refused" 错误
```

#### 风险

- 极低；单行修改，无副作用

**依赖**：无

---

### TASK-I-3：修复 proxy-svc 配置加载 nil 崩溃

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/proxy-svc/cmd/main.go` | L53–61 | `appConfig, _ = configManager.LoadAppConfig()` 静默忽略错误 |
| `shared/pkg/config/`（待确认目录） | — | `Manager` + `AppConfig` 定义所在 |

#### 改动清单

1. **新增函数 `DefaultAppConfig()`**（位置：与 `LoadAppConfig` 同文件，或新建 `services/proxy-svc/cmd/defaults.go`）：
   ```go
   func DefaultAppConfig() *config.AppConfig {
       return &config.AppConfig{
           ProxyHTTPPort:  8002,
           ProxyGRPCPort:  9002,
           RedisHost:      "localhost",
           RedisPort:      6379,
           RedisDB:        0,
           JWTSecret:      "",      // 空值：auth 中间件后续判断
           JWTVersion:     "v1",
           QQMusicBaseURL: "https://u.y.qq.com",
           JOOXBaseURL:    "",
       }
   }
   ```
   > 字段以 `AppConfig` 结构体实际定义为准；上方仅为示例，实现时需先读取 `AppConfig` 所有字段

2. **`services/proxy-svc/cmd/main.go` L53–61**，将：
   ```go
   appConfig, err := configManager.LoadAppConfig()
   if err != nil {
       log.Warn("Failed to load config from Consul, using defaults", ...)
       appConfig, _ = configManager.LoadAppConfig()   // ← 删除这行
   }
   ```
   改为：
   ```go
   appConfig, err := configManager.LoadAppConfig()
   if err != nil {
       log.Warn("Failed to load config from Consul, using defaults",
           logger.String("error", err.Error()))
       appConfig = DefaultAppConfig()   // ← 安全降级，不再重复失败调用
   }
   ```

#### 验收标准

```bash
# 关闭 Consul 后启动 proxy-svc
CONSUL_ADDR=http://localhost:8500 go run ./services/proxy-svc/cmd/...
# 日志含 WARN "Failed to load config from Consul, using defaults"
# 服务正常启动，curl http://localhost:8002/api/health → 200
# 无 panic / nil pointer dereference
```

#### 风险

- `DefaultAppConfig()` 中 `JWTSecret` 为空时，auth 中间件在签名验证阶段会失败 → 需确认 TASK-I-1 实现时对空 secret 的处理（建议：auth-svc 侧强制配置 JWT secret，proxy-svc 侧仅验证签名，若 secret 为空则拒绝所有需认证请求并记录 FATAL）

**依赖**：无

---

### TASK-I-4：修复 RateLimiter 全清竞态

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/proxy-svc/internal/middleware/rate_limiter.go` | L88–113 | `cleanup()` 函数：全量清空策略 |

#### 当前代码（L100–112）

```go
// 清理IP限流器（简化：清空所有，实际应该清理不活跃的）
rl.ipMu.Lock()
if len(rl.ipLimiters) > 10000 {
    rl.ipLimiters = make(map[string]*rate.Limiter)   // ← 全量清空
}
rl.ipMu.Unlock()

rl.userMu.Lock()
if len(rl.userLimiters) > 10000 {
    rl.userLimiters = make(map[string]*rate.Limiter) // ← 全量清空
}
rl.userMu.Unlock()
```

#### 改动清单

1. **新增辅助结构**（同文件顶部）：
   ```go
   type limiterEntry struct {
       limiter    *rate.Limiter
       lastAccess time.Time
   }
   ```
   > 将 `ipLimiters` 和 `userLimiters` 的 value 类型由 `*rate.Limiter` 改为 `*limiterEntry`，在每次 `getOrCreate` 时更新 `lastAccess`

2. **修改 `cleanup()` L100–112**：将全量清空替换为「驱逐最久未使用的 20%」：
   ```go
   rl.ipMu.Lock()
   if len(rl.ipLimiters) > 10000 {
       evictOldest(rl.ipLimiters, 2000)  // 保留最近 8000 条
   }
   rl.ipMu.Unlock()

   rl.userMu.Lock()
   if len(rl.userLimiters) > 10000 {
       evictOldest(rl.userLimiters, 2000)
   }
   rl.userMu.Unlock()
   ```

3. **新增 `evictOldest(m map[string]*limiterEntry, count int)`**：
   - 遍历 map，将所有条目放入切片并按 `lastAccess` 升序排序
   - 删除前 `count` 个最旧条目

4. **同步修复潜在竞态**：`lastCleanup` 的读取（L94 `now.Sub(rl.lastCleanup)`）已在 `cleanupMu.Lock()` 内，**当前无竞态**，无需额外修改

#### 验收标准

```bash
# 竞态检测
go test -race ./services/proxy-svc/internal/middleware/... 
# 输出：PASS，无 DATA RACE

# 功能验证（可在单测中）：
# 向 ipLimiters 写入 10001 个不同 IP entry，触发 cleanup
# cleanup 后 len(ipLimiters) == 8001（删除最旧 2000 + 触发阈值时新增的 1 条）
# 最近访问的 IP entry 仍在 map 中
```

#### 风险

- 引入 `limiterEntry` 包装后，所有调用 `getOrCreate` 的地方需同步更新，否则编译报错 → 使用 `go build ./...` 立即发现

**依赖**：无

---

### TASK-I-5：SMS 频率限制改为 Redis 原子操作

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/auth-svc/internal/service/sms/service.go` | L49–57 | `SendVerificationCode`：TOCTOU 竞态 |
| `shared/pkg/redis/keys.go` | L93 | `SMSRateLimitKey(phone, period)` 已存在 |

#### 当前代码（L51–57）

```go
recentCount, err := s.verificationRepo.CountRecent(ctx, phone, time.Now().Add(-domain.SMSCodeRateLimit))
if err != nil {
    return nil, fmt.Errorf("check rate limit: %w", err)
}
if recentCount > 0 {
    return nil, domain.ErrSMSTooFrequent
}
```

#### 改动清单

1. **新增 Redis key 函数**（`shared/pkg/redis/keys.go`，在 `SMSRateLimitKey` 之后）：
   ```go
   // SMSPerMinuteRateKey returns the Redis key for the per-minute SMS rate limiter.
   // Format: ls:auth:sms:rate:minute:{phone}
   // TTL: 60s, value: "1" (set via SETNX)
   func SMSPerMinuteRateKey(phone string) string {
       return NewKeyBuilder().Domain("auth").Entity("sms").ID("rate:minute:" + phone).Build()
   }
   ```
   > 实际 key 格式以 `ls:{domain}:{entity}:{id}` 命名约定为准

2. **`services/auth-svc/internal/service/sms/service.go`**：
   - 在 `Service` 结构体中新增字段 `redisClient redis.UniversalClient`（或 `*goredis.Client`）
   - 将 `NewService(...)` 构造函数更新以接收 `redisClient`
   - 将 L51–57 替换为：
     ```go
     rateLimitKey := rediskeys.SMSPerMinuteRateKey(phone)
     set, err := s.redisClient.SetNX(ctx, rateLimitKey, "1", 60*time.Second).Result()
     if err != nil {
         return nil, fmt.Errorf("check rate limit: %w", err)
     }
     if !set {
         return nil, domain.ErrSMSTooFrequent
     }
     ```
   - **保留** `verificationRepo.CountRecent` 调用用于验证码过期管理（非频率限制，逻辑不同）

3. **`services/auth-svc/cmd/main.go`**：
   - 找到 `sms.NewService(...)` 调用处，传入 `redisClient`

#### 验收标准

```bash
# 并发压测：同一手机号 10 个并发请求
go test -run TestSMSRateLimit -count=1 ./services/auth-svc/internal/service/sms/...
# 预期：只有 1 个请求触发真实短信发送，其余 9 个返回 ErrSMSTooFrequent

# Redis 验证
redis-cli GET "ls:auth:sms:rate:minute:13812345678"
# 返回 "1"，TTL < 60
```

#### 风险

- Redis 不可用时，`SetNX` 返回错误 → 当前代码返回 500，建议降级为：Redis 故障时允许发送（宽松限制），记录告警
- 旧的 `CountRecent` 在 DB 层面仍有频率检查兜底，可以双保险

**依赖**：无

---

## 组 II：核心功能补全（P1）

### TASK-II-1：proxy-svc 添加 /auth/* 和 /devices/* 路由转发

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/proxy-svc/cmd/main.go` | L252（`setupRouter` 定义）、L289（`public := router.Group("/api")`） | 路由注册入口 |
| `services/proxy-svc/internal/handler/` | — | 目录中无 auth_proxy_handler.go |
| `services/auth-svc/cmd/main.go` | L197 | auth-svc HTTP 端口确认（默认 8001） |

#### 改动清单

1. **新建 `services/proxy-svc/internal/handler/auth_proxy_handler.go`**：

   ```go
   package handler

   import (
       "net/http"
       "net/http/httputil"
       "net/url"
       "github.com/gin-gonic/gin"
   )

   // AuthProxyHandler forwards auth/device requests to auth-svc via reverse proxy.
   type AuthProxyHandler struct {
       proxy *httputil.ReverseProxy
   }

   func NewAuthProxyHandler(authSvcHTTPAddr string) (*AuthProxyHandler, error) {
       target, err := url.Parse("http://" + authSvcHTTPAddr)
       if err != nil {
           return nil, err
       }
       proxy := httputil.NewSingleHostReverseProxy(target)
       // Rewrite path: strip proxy prefix, forward to auth-svc native path
       proxy.Director = func(req *http.Request) {
           req.URL.Scheme = target.Scheme
           req.URL.Host   = target.Host
           req.Host       = target.Host
           // e.g. /auth/login → /api/auth/login (auth-svc native path)
       }
       return &AuthProxyHandler{proxy: proxy}, nil
   }

   func (h *AuthProxyHandler) ForwardToAuthSvc(c *gin.Context) {
       h.proxy.ServeHTTP(c.Writer, c.Request)
   }
   ```

   > **关键**：需先确认 auth-svc 的 native path（如 `/api/auth/login` vs `/auth/login`），路径重写策略以实际为准。

2. **`services/proxy-svc/cmd/main.go`**：

   a. 在 `setupRouter` 函数签名（L257）增加参数 `authSvcHTTPAddr string`

   b. 在 `setupRouter` 函数体内、`public := router.Group("/api")` 之前（L289 之前），插入：
   ```go
   // ── Auth 路由转发（公开接口，无需 JWT）──────────────────────────────
   authProxy, err := handler.NewAuthProxyHandler(authSvcHTTPAddr)
   if err != nil {
       log.Fatal("Failed to create auth proxy handler", logger.String("error", err.Error()))
   }
   authPublic := router.Group("/auth")
   {
       authPublic.POST("/send-code", authProxy.ForwardToAuthSvc)
       authPublic.POST("/login",     authProxy.ForwardToAuthSvc)
       authPublic.POST("/refresh",   authProxy.ForwardToAuthSvc)
   }

   // ── Auth 需登录接口（需 JWT）────────────────────────────────────────
   authPrivate := router.Group("/auth")
   authPrivate.Use(middleware.Auth(middleware.AuthConfig{
       JWTSecret:    jwtSecret,
       RequiredAuth: true,
   }))
   {
       authPrivate.POST("/logout", authProxy.ForwardToAuthSvc)
   }

   // ── 设备管理路由（需 JWT）──────────────────────────────────────────
   deviceGroup := router.Group("/devices")
   deviceGroup.Use(middleware.Auth(middleware.AuthConfig{
       JWTSecret:    jwtSecret,
       RequiredAuth: true,
   }))
   {
       deviceGroup.GET("",          authProxy.ForwardToAuthSvc)
       deviceGroup.DELETE("/:id",   authProxy.ForwardToAuthSvc)
   }
   ```

   c. 在 `main()` 中找到 `setupRouter(...)` 调用处（L176 附近），从 Consul/config 读取 `authSvcHTTPAddr`（键：`services/auth-svc/http_addr`，默认 `localhost:8001`），传入。

#### 验收标准

```bash
# 登录（经由 proxy-svc）
curl -X POST http://localhost:8002/auth/login \
     -H "Content-Type: application/json" \
     -d '{"phone":"13800000000","code":"123456"}'
# 返回 200，body 含 access_token

# 登出（需 Bearer Token）
curl -X POST http://localhost:8002/auth/logout \
     -H "Authorization: Bearer <access_token>"
# 返回 200

# 设备列表
curl http://localhost:8002/devices \
     -H "Authorization: Bearer <access_token>"
# 返回 200，body 含 devices 数组
```

#### 风险

- **路径双重前缀**：auth-svc 的 native path 若包含 `/api/` 前缀，反向代理的 Director 需要路径映射，否则 404 → 实现前先 `grep -r "router.POST\|router.Group" services/auth-svc/` 确认 auth-svc native route prefix
- **`/auth/refresh` 不应做 token_version 检查**：refresh token 是 opaque token，与 JWT 验证不同，需确保 authPublic group 不套 Auth 中间件

**依赖** → TASK-I-1（auth 中间件 Redis 版本检查已就位）

---

### TASK-II-2：播放进度字段与跨设备同步

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `shared/proto/user/v1/user.proto` | 全文（10 个 RPC，无 UpdatePlayProgress） | 待新增 RPC |
| `services/user-svc/internal/` | 待扫描 | handler/repo 实现位置 |
| `services/user-svc/internal/cron/cron.go` | — | 现有清理 cron（参考结构） |
| `shared/pkg/redis/keys.go` | — | 待新增 PlaybackProgressKey |

#### 改动清单

##### Step 1：DB Migration

新建文件 `services/user-svc/migrations/YYYYMMDDHHMMSS_add_play_history_position.sql`（或遵循现有迁移文件命名规范）：

```sql
-- +goose Up
ALTER TABLE play_history
  ADD COLUMN position_seconds INTEGER NOT NULL DEFAULT 0;

-- +goose Down
ALTER TABLE play_history
  DROP COLUMN position_seconds;
```

> 运行前先确认迁移工具（goose / golang-migrate），执行 `find services/user-svc/migrations -name "*.sql" | head -3` 查看命名约定

##### Step 2：proto 新增 RPC

在 `shared/proto/user/v1/user.proto` 的服务定义末尾、`GetPlaylistSongs` RPC 之后添加：

```protobuf
// UpdatePlayProgress updates the playback position for the most recent play
// history record. Used for cross-device resume-from-position.
rpc UpdatePlayProgress(UpdatePlayProgressRequest) returns (UpdatePlayProgressResponse);
```

新增消息定义（追加到文件末尾）：

```protobuf
// UpdatePlayProgressRequest carries the latest reported playback position.
message UpdatePlayProgressRequest {
  string user_id        = 1;
  string song_mid       = 2;  // unique song identifier from QQ Music
  int32  position_seconds = 3;
}

message UpdatePlayProgressResponse {
  bool   updated       = 1;
  string error_message = 2;
}
```

执行代码生成：
```bash
cd /Users/aji/test/server
buf generate                   # 或 protoc，取决于项目约定
# 确认 shared/proto/user/v1/user_grpc.pb.go 包含 UpdatePlayProgress
```

##### Step 3：user-svc gRPC server 实现

在 `services/user-svc/internal/service/` 下找到播放历史相关 service（`play_history_service.go` 或类似），新增方法 `UpdatePlayProgress`：

- 接收 `userID`、`songMid`、`positionSeconds`
- **节流**：使用 Redis key `PlaybackProgressKey(userID, songMid)`（新增，见 Step 4），每 10s 允许一次 DB 写入
  - 如果 `SET NX EX 10` 设置失败（已存在）→ **仅更新 Redis 缓存，不写 DB**
  - 如果 SET 成功 → 执行 `UPDATE play_history SET position_seconds=$1 WHERE user_id=$2 AND song_mid=$3 ORDER BY played_at DESC LIMIT 1`
- 每次 DB 写入后，向 Redis Pub/Sub 发布事件：
  ```json
  {"event":"playback.progress_updated","user_id":"42","song_mid":"xxx","position_seconds":120}
  ```
  Channel：`PubSubChannel("playback.progress_updated")` 或 `SyncEventChannel(userID)`（以现有约定为准）

##### Step 4：新增 Redis key

`shared/pkg/redis/keys.go`，追加：

```go
// PlaybackProgressKey returns the throttle key for play progress DB writes.
// Format: ls:user:{uid}:progress:throttle:{song_mid}
// TTL: 10s (set by user-svc to rate-limit DB writes)
func PlaybackProgressKey(userID, songMid string) string {
    return NewKeyBuilder().Domain("user").ID(userID).Field("progress:throttle:" + songMid).Build()
}
```

##### Step 5：sync-svc 事件处理

在 `services/sync-svc/internal/` 找到事件订阅处理文件（`pubsub/` 或 `handler/event_handler.go`），新增对 `playback.progress_updated` 事件的订阅处理逻辑：

- 解析 payload 中的 `userID`、`songMid`、`positionSeconds`
- 通过 WebSocket 推送给该 user 的**其他在线设备**（排除当前上报设备）：
  ```json
  {"type":"playback.progress_updated","song_mid":"xxx","position_seconds":120}
  ```

#### 验收标准

```bash
# 1. 上报进度
curl -X POST http://localhost:8002/api/user/play/progress \
     -H "Authorization: Bearer <token>" \
     -H "Content-Type: application/json" \
     -d '{"song_mid":"xxxxx","position_seconds":120}'
# 返回 200

# 2. 检查 DB（等待 10s 节流窗口后应有 DB 写入）
psql -c "SELECT position_seconds FROM play_history WHERE user_id=42 ORDER BY played_at DESC LIMIT 1;"
# 返回 120

# 3. 设备 B 的 WebSocket 收到
# {"type":"playback.progress_updated","song_mid":"xxxxx","position_seconds":120}
```

#### 风险

- `UPDATE ... LIMIT 1` 在 PostgreSQL 中需要 `ctid` 子查询实现（PostgreSQL 不支持 `LIMIT` in `UPDATE`）→ 改用 `UPDATE play_history SET position_seconds=$1 WHERE id = (SELECT id FROM play_history WHERE user_id=$2 AND song_mid=$3 ORDER BY played_at DESC LIMIT 1)`
- proto 生成需要 `buf` 或 `protoc` 可用，CI 必须包含 proto 生成步骤

**依赖**：无（独立功能，仅涉及 user-svc + sync-svc）

---

### TASK-II-3：admin-svc 补全用户管理 Handler + RevokeAllUserTokens

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/admin-svc/internal/handler/` | — | 无 user_handler.go |
| `services/admin-svc/cmd/main.go` | L114–165 | Handler 注册位置 |
| `shared/proto/auth/v1/auth.proto` | 末尾 | 待新增 RevokeAllUserTokens RPC |
| `services/auth-svc/internal/` | 待扫描 | gRPC server 实现位置 |

#### 改动清单

##### Step 1：proto 新增 RPC

`shared/proto/auth/v1/auth.proto`，在 `ValidateTokenVersion` RPC 之后追加：

```protobuf
// RevokeAllUserTokens invalidates all tokens for a given user (e.g., admin disable).
// Increments the user's token_version in Redis, causing all existing JWTs to fail
// the version check in proxy-svc within the cache TTL window (≤30s).
rpc RevokeAllUserTokens(RevokeAllUserTokensRequest) returns (RevokeAllUserTokensResponse);
```

消息定义（追加到文件末尾）：

```protobuf
message RevokeAllUserTokensRequest {
  string user_id      = 1;
  string revoked_by   = 2;  // admin ID, for audit
  string reason       = 3;
}

message RevokeAllUserTokensResponse {
  bool   success       = 1;
  int64  new_version   = 2;
  string error_message = 3;
}
```

执行 proto 代码生成（同 TASK-II-2 Step 2）。

##### Step 2：auth-svc gRPC server 实现

在 `services/auth-svc/internal/` 找到 gRPC server 实现文件（`grpc/server.go` 或 `server/auth_server.go`），实现 `RevokeAllUserTokens`：

```go
func (s *AuthServer) RevokeAllUserTokens(ctx context.Context, req *authv1.RevokeAllUserTokensRequest) (*authv1.RevokeAllUserTokensResponse, error) {
    key := rediskeys.UserTokenKey(req.UserId)
    newVersion, err := s.redisClient.Incr(ctx, key).Result()
    if err != nil {
        return &authv1.RevokeAllUserTokensResponse{Success: false, ErrorMessage: err.Error()}, nil
    }
    // Audit log
    s.logger.Info("all tokens revoked for user",
        logger.String("user_id", req.UserId),
        logger.String("revoked_by", req.RevokedBy),
        logger.Int64("new_version", newVersion),
    )
    return &authv1.RevokeAllUserTokensResponse{Success: true, NewVersion: newVersion}, nil
}
```

##### Step 3：新建 user_handler.go

`services/admin-svc/internal/handler/user_handler.go`：

```go
package handler

// UserHandler provides admin user management endpoints.
// Operates directly on the users table via pgxpool (shared with admin-svc DB connection).
// Sensitive operations (disable/enable) also call auth-svc.RevokeAllUserTokens via gRPC
// and publish Redis Pub/Sub event ls:pubsub:user:disabled:{uid}.
type UserHandler struct {
    db         *pgxpool.Pool
    authClient authv1grpc.AuthServiceClient
    redis      redis.UniversalClient
    auditSvc   AuditService
    logger     logger.Logger
}
```

提供以下方法（每个方法须写入 `operation_log`）：

| 方法 | HTTP | 路径 | 权限 |
|---|---|---|---|
| `ListUsers` | GET | `/api/v1/admin/users` | ADMIN+ |
| `GetUser` | GET | `/api/v1/admin/users/:id` | ADMIN+ |
| `DisableUser` | PUT | `/api/v1/admin/users/:id/disable` | SUPER_ADMIN |
| `EnableUser` | PUT | `/api/v1/admin/users/:id/enable` | SUPER_ADMIN |
| `UpdateUserRole` | PUT | `/api/v1/admin/users/:id/role` | SUPER_ADMIN |

`DisableUser` 逻辑：
1. DB `UPDATE users SET status='disabled' WHERE id=$1`
2. 调用 auth-svc gRPC `RevokeAllUserTokens(user_id, admin_id, reason)`
3. Redis `PUBLISH ls:pubsub:user:disabled:{uid} "{\"disabled_at\":...}"`
4. 写入 operation_log

##### Step 4：路由注册

`services/admin-svc/cmd/main.go` L115–118（handler 注册处）之后：

```go
userHandler := handler.NewUserHandler(db, authGRPCClient, redisClient, auditSvc, appLogger)
```

在 L147（`api := router.Group(...)` 下的 `api.POST("/auth/logout"...)` 后）追加：

```go
// User management (SUPER_ADMIN only for write operations)
usersGroup := api.Group("/users")
{
    usersGroup.GET("",          userHandler.ListUsers)
    usersGroup.GET("/:id",      userHandler.GetUser)
    usersGroup.PUT("/:id/disable", middleware.RequireRole("SUPER_ADMIN"), userHandler.DisableUser)
    usersGroup.PUT("/:id/enable",  middleware.RequireRole("SUPER_ADMIN"), userHandler.EnableUser)
    usersGroup.PUT("/:id/role",    middleware.RequireRole("SUPER_ADMIN"), userHandler.UpdateUserRole)
}
```

需在 admin-svc main.go 中新增 auth-svc gRPC client 创建（目前 admin-svc 未连接 auth-svc gRPC）：

```go
authGRPCAddr := cfg.AuthGRPCAddr  // 从 Consul 或 config 读取，默认 "localhost:9010"
authGRPCConn, err := grpc.NewClient(authGRPCAddr, grpc.WithTransportCredentials(insecure.NewCredentials()))
authGRPCClient := authv1grpc.NewAuthServiceClient(authGRPCConn)
```

#### 验收标准

```bash
# 1. 列举用户
curl http://localhost:8003/api/v1/admin/users?page=1&size=20 \
     -H "Authorization: Bearer <admin_token>"
# 返回 200，含分页用户列表

# 2. 禁用用户
curl -X PUT http://localhost:8003/api/v1/admin/users/42/disable \
     -H "Authorization: Bearer <super_admin_token>"
# 返回 200

# 3. 验证 token 失效（依赖 TASK-I-1，最多等待 30s）
redis-cli GET ls:user:42:token_version  # 值已递增
curl -H "Authorization: Bearer <user_42_token>" http://localhost:8002/api/user/profile
# 返回 401 TOKEN_REVOKED
```

#### 风险

- admin-svc 目前无 auth-svc gRPC 连接，需新增依赖，可能影响 admin-svc 启动顺序（auth-svc 必须先就绪）→ 使用懒连接（lazy dial）或增加服务健康等待
- `users` 表字段结构需与 admin-svc 使用的 DB 连接一致（admin-svc 已有 pgxpool，但 users 表属于 auth-svc schema）→ 确认两者是否共享同一 PostgreSQL database

**依赖** → TASK-I-1（proxy 层 token_version 检查生效后，禁用操作才能在 ≤30s 内失效 AT）

---

### TASK-II-4：激活缓存预热

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/proxy-svc/cmd/main.go` | L87–106 | 完整注释掉的 warmup / cleanup 代码块 |

#### 改动清单

1. **取消注释 L87–106 的三个 goroutine**（warmup、定时预热、定期清理过期 L1 缓存）

2. **修复 `warmUpHotData(ctx, warmupService)`**（当前内部为 mock 数据）：
   - 找到该函数定义（搜索 `func warmUpHotData` in proxy-svc），将 mock 替换为真实 qqMusic API 调用
   - 预热内容：
     - 推荐 Banner（调用 `qqMusic.GetBanner()` 或等效方法）
     - 热门歌单前 10 条（调用 `qqMusic.GetRecommendPlaylist(1, 10)`）
   - 预热失败只记录 Error 日志，不 panic，不阻塞服务就绪

3. **取消注释清理 goroutine**（L1 内存缓存定期清理），确认 `cacheLayer.CleanExpired()` 方法存在

#### 验收标准

```bash
# proxy-svc 启动后 10s
curl http://localhost:8002/api/home/recommend
# 响应 X-Cache-Hit: L1 （或日志显示 cache hit L1）

# 日志确认
grep "warmup" proxy-svc.log | head -5
# 应含 "Cache warmup completed" 或 "warmUpHotData done"
```

#### 风险

- 启动时 QQ Music API 限流 → warmup 异步执行（不阻塞就绪探针），只要服务能响应 /health 即可；失败只打 Error，不影响功能
- mock 数据被删除后若真实 API 接口签名不同 → 运行前先阅读 `qqMusic` 对象的方法列表（`grep -n "func.*QQMusic\|func.*qqMusic"` in handler 目录）

**依赖** → TASK-I-3（proxy-svc 配置加载安全，`cacheLayer` 不为 nil）

---

### TASK-II-5：激活增强健康检查

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/proxy-svc/cmd/main.go` | L289–297 | 注释掉的 `healthChecker.Check` 路由 |

#### 改动清单

1. **`services/proxy-svc/cmd/main.go` L292–297**：将：
   ```go
   // public.Any("/health", healthChecker.Check)
   public.GET("/health", func(ctx *gin.Context) {
       ctx.JSON(http.StatusOK, gin.H{"status": "ok", "service": "proxy-svc"})
   })
   ```
   替换为：
   ```go
   public.Any("/health", healthChecker.Check)
   ```

2. 确认 `HealthChecker.Check` 实现检查：Redis PING、DB PING、至少一个上游 URL HEAD 请求
   - 若缺少某项检查，在 `NewHealthChecker` 或 `Check` 中补充

#### 验收标准

```bash
# 所有依赖正常
curl http://localhost:8002/api/health
# 返回 200，body: {"status":"healthy","components":{"redis":"ok","upstream":"ok"}}

# 关闭 Redis
curl http://localhost:8002/api/health
# 返回 503，body: {"status":"unhealthy","components":{"redis":"failed"}}
```

#### 风险

- 极低；主要工作是取消注释。需确认 Consul 健康检查探针 URL 指向 `/api/health`（L191 已配置），不需要改动

**依赖**：无（可立即执行）

---

### TASK-II-6：IP 绑定功能开关接入 Consul

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/auth-svc/cmd/main.go` | — | IP 绑定硬编码 false 处（需搜索 `IPBinding\|ip_binding\|CheckIP`） |
| `services/proxy-svc/internal/middleware/auth.go` | — | `c.ClientIP()` 不安全使用 |
| `services/proxy-svc/cmd/main.go` | 路由器初始化处 | 需设置 `TrustedProxies` |

#### 改动清单

1. **auth-svc**：将 IP 绑定开关从硬编码改为 Consul KV 读取：
   ```go
   ipBindingEnabled := configManager.GetBool("features/token_ip_binding", false)
   ```

2. **proxy-svc middleware/auth.go**：将 `c.ClientIP()` 改为信任代理后的真实 IP：
   ```go
   // 修改前
   clientIP := c.ClientIP()
   // 修改后（信任 nginx/LB 设置的 X-Forwarded-For）
   clientIP := c.RemoteIP()  // 配合 gin.SetTrustedProxies 使用
   ```

3. **proxy-svc cmd/main.go**（gin engine 初始化处）：
   ```go
   router := gin.New()
   trustedProxies := appConfig.TrustedProxies  // e.g. ["10.0.0.0/8","172.16.0.0/12"]
   if len(trustedProxies) > 0 {
       router.SetTrustedProxies(trustedProxies)
   }
   ```
   需在 `AppConfig` 中增加 `TrustedProxies []string` 字段，从 Consul KV `proxy-svc/trusted_proxies` 读取（JSON 数组）

#### 验收标准

```bash
# 设置 Consul KV
consul kv put features/token_ip_binding "true"

# 不重启 auth-svc，发送新登录请求 → 签发的 token 携带 IP
# proxy 层验证 IP 时使用 TrustedProxies 确定真实 IP
```

**依赖** → TASK-III-1（Consul 热更新 Watcher 激活后，features/token\_ip\_binding 变更才能无重启生效）

---

## 组 III：架构完善（P1~P2）

### TASK-III-1：激活 Consul 配置热更新 Watcher

#### 输入文件

| 文件 | 描述 |
|---|---|
| `shared/pkg/config/watcher.go` | `NewWatcher(loader *ConsulLoader, interval)`, `OnChange(ChangeHandler)`, `Start()`, `Stop()` |
| `shared/pkg/config/`（loader.go 或类似） | `NewConsulLoader(*ConsulConfig)` |
| 各服务 `cmd/main.go`（5 个） | 待修改 |

#### Watcher API（来自代码确认）

```go
// 创建 loader
loader, err := sharedconfig.NewConsulLoader(&sharedconfig.ConsulConfig{
    Address: consulAddr,
    // ... 其他字段
})

// 创建 watcher（30s 轮询）
watcher := sharedconfig.NewWatcher(loader, 30*time.Second)

// 注册变更回调
watcher.OnChange(func(cfg *sharedconfig.BusinessConfig) error {
    // cfg 是最新业务配置
    log.Info("config updated", logger.String("jwt_version", cfg.JWTVersion))
    return nil
})

// 启动（在所有服务启动后）
go watcher.Start()
defer watcher.Stop()
```

#### 各服务改动点

| 服务 | 文件 | 插入位置 | 回调关键配置 |
|---|---|---|---|
| proxy-svc | `services/proxy-svc/cmd/main.go` | `serverReady` 之后（HTTP server 启动后） | QQ Music API key、L1 缓存 TTL |
| auth-svc | `services/auth-svc/cmd/main.go` | gRPC server 启动后 | JWT secret（→原子更新 jwtManager）|
| user-svc | `services/user-svc/cmd/main.go` | cron 启动后 | 清理周期、DB pool size |
| sync-svc | `services/sync-svc/cmd/main.go` | WebSocket server 启动后 | internal token |
| admin-svc | `services/admin-svc/cmd/main.go` | Consul 注册后 | IP binding flag |

**auth-svc 的 JWT secret 热更新**（最复杂）需原子替换：

```go
var jwtManagerAtomic atomic.Value  // stores *jwt.Manager

watcher.OnChange(func(cfg *sharedconfig.BusinessConfig) error {
    if cfg.JWTSecret != "" {
        newMgr := jwt.NewManager(&jwt.Config{Secret: cfg.JWTSecret})
        jwtManagerAtomic.Store(newMgr)
        log.Info("JWT manager updated with new secret")
    }
    return nil
})
```

#### 验收标准

```bash
# 修改 Consul KV
consul kv put api/qq_music/api_key "new_api_key_value"

# proxy-svc 日志（30s 内）
grep "config updated" proxy-svc.log
# 应含 "config updated api_key=new_api_key_value"
# 无需重启即生效
```

#### 风险

- auth-svc JWT secret 变更导致所有在线用户 token 验证失败（旧 secret 签发的 token 无法被新 secret 验证）→ 推荐策略：支持双 secret（old + new），过渡窗口 1 个 AT 有效期（15min）后完全切换；详见 Phase B 安全模型 Q-4
- Watcher 需要 `ConsulLoader`，若各服务当前只有 `Manager` 而无 `loader` 实例 → 先 `grep -n "NewConsulLoader"` 确认调用方式，必要时在各服务 main.go 中新建一个 `ConsulLoader` 实例（使用相同 `consulAddr`）

**依赖**：无（watcher.go 已就绪）

---

### TASK-III-2：admin-svc 移除重复包，统一依赖 shared

#### 输入文件

| 文件 | 描述 |
|---|---|
| `services/admin-svc/pkg/jwt/jwt.go` | 本地 JWT 实现（待删除） |
| `services/admin-svc/pkg/crypto/` | 本地 crypto 包（待删除） |
| `services/admin-svc/cmd/main.go` | 两套 DB 连接（待合并） |

#### 改动清单

1. 全局替换 admin-svc 内部对 `admin-svc/pkg/jwt` 的引用为 `shared/pkg/jwt`
   ```bash
   grep -rn "admin-svc/pkg/jwt" services/admin-svc/ | grep "\.go"
   # 对每个找到的文件，修改 import 路径
   ```

2. 删除 `services/admin-svc/pkg/jwt/` 和 `services/admin-svc/pkg/crypto/`（若 crypto 接口兼容）

3. 合并 DB 连接：确认 admin-svc 是否有多个 `pgxpool.New` 调用，若有则合并为同一连接并在全局传递

#### 验收标准

```bash
go build ./services/admin-svc/...
# 编译无错误

go test ./services/admin-svc/...
# 登录、Token 签发行为回归测试通过
```

#### 风险

- `shared/pkg/jwt` 与本地实现的 token Claims 结构差异 → 先对比两者 `Parse`、`Generate` 函数签名，写对比测试

**依赖**：无

---

### TASK-III-3：user-svc 日志统一为 zap，cron 增加超时保护

#### 输入文件

| 文件 | 行范围 | 描述 |
|---|---|---|
| `services/user-svc/cmd/main.go` | — | 使用 `log.xxx` 标准库 |
| `services/user-svc/internal/cron/cron.go` | L37–50 | `Start()` 方法，`Stop()` 无超时 |

#### 改动清单

1. **`services/user-svc/cmd/main.go`**：
   - 将 `import "log"` 替换为 `shared/pkg/logger`
   - 全文替换 `log.Printf` → `appLog.Info`，`log.Fatalf` → `appLog.Fatal`

2. **`services/user-svc/internal/cron/cron.go`**（`Stop()` 方法）：
   ```go
   // 修改前
   func (m *CronManager) Stop() {
       m.cron.Stop()
   }
   // 修改后
   func (m *CronManager) Stop() {
       stopCtx := m.cron.Stop()
       select {
       case <-stopCtx.Done():
           // all jobs finished
       case <-time.After(30 * time.Second):
           log.Warn("cron forced shutdown after 30s timeout")
       }
   }
   ```
   > `cron.Stop()` 返回 `context.Context`，在 Done() 时意味着所有运行中的 job 已完成

#### 验收标准

```bash
# 日志格式检查
go run ./services/user-svc/cmd/... 2>&1 | head -5
# 应为 JSON 结构，含 "level":"info","ts":...,"msg":...

# cron 停止测试（需单测或手动触发 SIGTERM 观察日志）
# 日志无 "cron forced shutdown" 表示 job 正常完成
```

**依赖**：无

---

### TASK-III-4：auth-svc repository 迁移 sqlc

#### 输入文件

| 文件 | 描述 |
|---|---|
| `services/auth-svc/internal/repo/` | 手写 SQL 文件 |
| `sqlc.yaml`（若存在）或待创建 | sqlc 配置 |

#### 改动清单

1. 检查现有手写 SQL（`grep -rn "query\|SELECT\|INSERT\|UPDATE" services/auth-svc/internal/repo/`）

2. 提取为 `services/auth-svc/internal/repo/query/` 下的 `.sql` 文件，每个文件对应一个 domain（users.sql、sms_verifications.sql、refresh_tokens.sql 等）

3. 在 `services/auth-svc/` 根目录创建/更新 `sqlc.yaml`（参考 user-svc 的 sqlc.yaml 作为模板）

4. 运行 `sqlc generate`，生成 `db.go`、`models.go`、`query.sql.go`

5. 替换 service/handler 中的手写 SQL repo 调用为 sqlc 生成代码

#### 验收标准

```bash
sqlc generate && go build ./services/auth-svc/...
# 无错误

go test ./services/auth-svc/internal/repo/...
# 所有 repo 测试通过
```

**依赖**：无（但建议与 TASK-V-1 合并为同一 Sprint）

---

### TASK-III-5：清理技术债务

#### 输入文件

| 文件 | 描述 |
|---|---|
| `services/proxy-svc/cmd/main.go` | 注释代码块（已由 TASK-II-4 激活） |
| 待确认 `fallback_manager.go` | Deprecated 方法 |
| 待确认 `song_handler.go` | 硬编码歌词 fallback URL |

#### 改动清单（前置 TASK-II-4 和 TASK-III-1 完成后执行）

1. 删除 proxy-svc/cmd/main.go 中已激活代码的原注释块
2. 删除 `fallback_manager.go` 中带 `Deprecated` 注释的方法
3. 将歌词 fallback URL（`JOOXFallbackURL` 或类似）提取为 Consul KV 键 `proxy-svc/lyric_fallback_url`，通过热更新读取
4. 删除 `warmUpHotData` 中残留的 TODO mock 占位数据

**依赖** → TASK-II-4（warmup 激活后才删注释）、TASK-III-1（热更新就绪后才能配置化 fallback URL）

---

## 组 IV：异常检测与告警（P2）

### TASK-IV-1：admin-svc 异常活动自动检测触发

#### 输入文件

| 文件 | 描述 |
|---|---|
| `services/admin-svc/internal/domain/anomalous_activity.go` | 模型已定义 |
| `services/admin-svc/internal/` | 待新建 anomaly 检测器 |

#### 改动清单

1. 新建 `services/admin-svc/internal/anomaly/detector.go`，实现两条规则：
   - **规则 1**：同一管理员 1 分钟内禁用 > 10 个用户 → 写入 `anomalous_activities` + 触发 webhook
   - **规则 2**：非工作时间（23:00–06:00 UTC+8）修改 JWT 密钥或 SMS 配置 → 写入 + 触发 webhook

2. 触发方式：在 `user_handler.DisableUser` 和 `config_handler.UpdateConfig` 中调用 `detector.Check(ctx, event)` Hook（同步调用，轻量）

3. Alertmanager webhook 地址从 Consul KV `admin-svc/alertmanager_webhook_url` 读取

#### 验收标准

```bash
# 1 分钟内禁用 11 个用户后
psql -c "SELECT * FROM anomalous_activities ORDER BY created_at DESC LIMIT 1;"
# 含 type="bulk_user_disable", admin_id=...
# Alertmanager 收到 POST webhook
```

**依赖** → TASK-II-3（需有 user\_handler.DisableUser 方法）

---

### TASK-IV-2：legacy Pub/Sub 通道下线计划

#### 输入文件

| 文件 | 描述 |
|---|---|
| `services/user-svc/internal/event/publisher.go` | 双通道发布（old + new） |
| `services/sync-svc/internal/pubsub/` | 双通道订阅 |

#### 改动清单

1. Consul KV 新增 `features/legacy_pubsub_enabled`（默认 `true`）

2. user-svc event publisher：判断 flag，若 `false` 则只发布新通道

3. 30 天观察期后（确认无遗留客户端使用 legacy 通道），删除 sync-svc 中 legacy 通道订阅代码

#### 验收标准

```bash
# 关闭 legacy
consul kv put features/legacy_pubsub_enabled "false"
# sync-svc 仍正常收到 user 事件（通过新通道）
```

**依赖** → TASK-III-1（热更新就绪）

---

## 组 V：测试补全（P2~P3）

### TASK-V-1：auth-svc repository mock 化测试

#### 输入文件

| 文件 | 描述 |
|---|---|
| `services/auth-svc/internal/repo/*_test.go` | 现有测试（若有） |

#### 改动清单

1. 选择测试方案：`pgmock` / `sqlmock` for 单测 或 `testcontainers-go` for 集成测试
2. 为每个 repo 方法编写测试，覆盖：正常路径、not found、DB 错误
3. 推荐与 TASK-III-4（sqlc 迁移）合并，生成代码后直接补测试

**依赖**：无（建议与 TASK-III-4 同 Sprint）

---

### TASK-V-2：集成测试套件（关键主链路）

#### 输入文件

| 文件 | 描述 |
|---|---|
| Docker Compose（如 `infra/compose/docker-compose.yml`） | 依赖服务定义 |

#### 改动清单

1. 新建 `integration/` 目录，创建 `main_test.go`：
   - 使用 `testcontainers-go` 启动 PostgreSQL、Redis、Consul
   - 启动 auth-svc、user-svc 进程（或 in-process）
   
2. 实现 4 个链路测试：
   - `TestLogin`：发送验证码 → 登录 → 获取 access token
   - `TestRecommend`：proxy-svc 获取推荐歌单（含缓存命中判断）
   - `TestFavorite`：user-svc 收藏歌曲
   - `TestSyncPush`：sync-svc WebSocket 收到 `favorite.added` 事件

3. Makefile 新增：`make test-integration`

#### 验收标准

```bash
make test-integration
# 所有 4 个测试在 CI 环境 PASS，总耗时 < 120s
```

**依赖** → TASK-II-1、TASK-II-2（主链路功能完整）

---

### TASK-V-3：E2E 冒烟测试

#### 改动清单

1. 新建 `e2e/smoke_test.go`，基于真实 staging 环境
2. 5 个核心用例：登录、获取 banner、获取歌单详情、收藏歌曲、WebSocket 连接
3. CI pipeline 新增 smoke gate（staging 部署后自动触发）

**依赖** → TASK-V-2

---

## 执行节奏建议

### Sprint 1（P0 全部，≈ 4 天）

```
并行：TASK-I-2  TASK-I-3  TASK-I-4  TASK-I-5  TASK-II-5  TASK-III-2  TASK-III-3
串行：TASK-I-1
```

Sprint 1 结束门控：
- `go test -race ./...` 无竞态
- proxy-svc 关闭 Redis 后仍可启动并通过 /health
- sync-svc 默认配置下能连接 auth-svc gRPC

---

### Sprint 2（P1 核心功能，≈ 7 天）

```
TASK-III-1（先完成，后续 II-6 依赖它）
TASK-II-1  TASK-II-2  TASK-II-3（三者可并行）
TASK-II-4（依赖 I-3，I-3 在 Sprint 1 完成）
```

Sprint 2 结束门控：
- 客户端只配置一个 base URL，可完成完整登录流程
- 播放进度跨设备同步 Demo 可运行
- admin 可禁用用户且 ≤30s 内 AT 失效

---

### Sprint 3（P2 架构完善，≈ 6 天）

```
TASK-II-6  TASK-III-4  TASK-III-5  TASK-IV-1  TASK-IV-2
```

---

### Sprint 4（P3 测试，≈ 8 天）

```
TASK-V-1  TASK-V-2  TASK-V-3
```

---

## 附录：代码定位速查表

> 以下行号基于 Phase C 准备阶段代码读取，如文件有修改请重新确认

| TASK | 文件 | 关键行号 | 备注 |
|---|---|---|---|
| I-1 | `proxy-svc/internal/middleware/auth.go` | L93（token_version set 处） | 在此之前插入 Redis 版本检查 |
| I-2 | `sync-svc/cmd/main.go` | L79（authGRPCAddr 赋值） | 改 9001 → 9010 |
| I-3 | `proxy-svc/cmd/main.go` | L57（appConfig, _ = ...） | 改为 DefaultAppConfig() |
| I-4 | `proxy-svc/internal/middleware/rate_limiter.go` | L100–112（cleanup body） | 全清 → 部分驱逐 |
| I-5 | `auth-svc/internal/service/sms/service.go` | L51–57（CountRecent 调用） | 改为 SETNX |
| II-1 | `proxy-svc/cmd/main.go` | L289（public group 之前） | 新增 /auth /devices 路由组 |
| II-2 | `shared/proto/user/v1/user.proto` | 末尾 | 新增 UpdatePlayProgress RPC |
| II-3 | `admin-svc/cmd/main.go` | L114–165 | 新增 userHandler + 路由 |
| II-4 | `proxy-svc/cmd/main.go` | L87–106 | 取消注释 warmup goroutine |
| II-5 | `proxy-svc/cmd/main.go` | L292 | 取消注释 healthChecker.Check |
| III-1 | 各服务 `cmd/main.go` | 服务启动后 | 新增 watcher.Start() |
| Auth-S5 | `auth-svc/cmd/main.go` | L59（default-jwt-secret） | 降级模式（见 Phase B 安全模型） |

---

*Phase C 完成。等待「开始阶段 D」指令后进入代码生成。*
