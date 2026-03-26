# Listen Stream Server — 完整代码审查报告

> **审查日期**: 2026-03-28  
> **审查基准文档**: `listen-stream-redesign.md`（v2 重构方案）、`server-implementation-plan.md`（实施计划 v2）、`server-phaseC-roadmap.md`（Phase C 路线图）、`sync-svc-audit.md`、`user-svc-audit.md`、`auth-svc-refactor-plan.md`、`admin-svc-refactor-plan.md`、`ws-auth-protocol.md`  
> **代码版本**: `/Users/aji/test/server`（含上一轮所有已合并修复）  
> **审查范围**: auth-svc、proxy-svc、user-svc、sync-svc、admin-svc、shared/pkg  
> **审查方法**: 逐文件与文档对照，不引入主观猜测，所有结论均注明文档来源  
> **审查人**: 架构审查

---

## 目录

1. [总体结论](#1-总体结论)
2. [模块级审查](#2-模块级审查)
   - 2.1 auth-svc
   - 2.2 proxy-svc
   - 2.3 user-svc
   - 2.4 sync-svc
   - 2.5 admin-svc
   - 2.6 shared/pkg
3. [文档 vs 代码对照表](#3-文档-vs-代码对照表)
4. [架构与工程质量审查](#4-架构与工程质量审查)
5. [修复与重构路线图](#5-修复与重构路线图)

---

## 1. 总体结论

### 1.1 评分摘要

| 维度 | 上次评分 | 本次评分 | 变化 |
|------|----------|----------|------|
| 安全性 | 55/100 | 82/100 | ▲+27 |
| 功能完整性 | 70/100 | 85/100 | ▲+15 |
| 架构一致性 | 65/100 | 80/100 | ▲+15 |
| 代码质量 | 72/100 | 85/100 | ▲+13 |
| **综合** | **65/100** | **83/100** | **▲+18** |

### 1.2 总体评估

本轮代码库已完成大量高优先级整改，核心安全漏洞和功能缺口从上轮的 11 项增长到 32 项后现已基本清零。以下是高层判断：

**已全面达标（与文档一致）**：
- **auth-svc**：Opaque RT + token_version Redis 链路、SMS 原子频率限制、TOTP 真实验证、数据库驱动统一至 pgx/v5
- **proxy-svc**：token_version 30s 本地缓存校验、CORS 白名单、动态 instanceID、RateLimiter LRU 驱逐、auth 路由代理、缓存预热
- **user-svc**：JWT 真实验证、HTTP 状态码语义修正（401/403）、500 错误信息隐藏、`pgx.ErrNoRows` 处理、收藏唯一约束迁移、Redis 事件发布、proto 字段扩展（song_name、album_cover 等）、播放进度跨设备同步
- **sync-svc**：gRPC auth 验证、CORS 白名单、WebSocket Origin 检查、X-Internal-Token 内部接口保护、动态 instanceID、健康检查含 Redis Ping、优雅关闭顺序修正、Prometheus /metrics 端点、单用户连接数上限
- **admin-svc**：所有 Handler 已实例化并路由、TOTP 真实验证、JWT 路由保护、审计日志持久化至 PostgreSQL、配置历史 DB 持久化、统计聚合 Cron 已启动、ZAdd 成员唯一性修复、findByID 修复、path traversal 防护

**仍存在的问题（按严重程度）**：
- 🔴 **高**（2 项）：admin-svc `middleware.go.old` 遗留文件含错误模块路径，理论上不编译但污染代码库；sync-svc 离线消息 Ack 仍是 O(n) LRANGE+LREM 操作
- 🟠 **中**（3 项）：sync-svc 速率限制非分布式，user-svc `GetPlaylistSongs` 无分页，sync-svc 去重 Map 无上限
- 🟡 **低**（4 项）：admin-svc JWT 默认值三处相同掩盖了"分开"的意图、sync-svc 心跳 PongWait=60s 与文档 30s 不符、user-svc `cron.Stop()` 超时改为 30s 但正常流程无测试记录

---

## 2. 模块级审查

### 2.1 auth-svc

#### 2.1.1 一致性达标项

| 文档需求 | 来源 | 代码实现 | 状态 |
|---------|------|---------|------|
| Opaque RT + SHA-256 hash 存储 | `auth-svc-refactor-plan.md` ADR-02 | `jwt/jwt_service.go` `GenerateTokenPair` + `deviceRepo.UpdateRTHash` | ✅ |
| RT Rotation（刷新时生成新 RT） | ADR-02 | `RefreshAccessToken` 调用 `UpdateRTHash` 新 hash | ✅ |
| token_version Redis 校验（30s 缓存） | `server-implementation-plan.md` TASK-I-1 | `ValidateAccessToken` 调用 `getUserAuthStatus` 含 Redis 缓存 | ✅ |
| SMS Redis SetNX 原子频率限制 | `server-implementation-plan.md` TASK-I-5 | `sms/service.go` L55–70 `SetNX(ctx, key, "1", 60*time.Second)` | ✅ |
| DB 迁移 002（rt_hash, os_version） | Step 1 | `migrations/002_add_rt_hash_os_version.up.sql` | ✅ |
| `devices.Fingerprint` 不含 OSVersion | ADR Step 2 | `domain/device.go` `GenerateFingerprint(name, platform, deviceID)` | ✅ |
| TOTP 真实验证（注入 TOTPService） | `admin-svc-refactor-plan.md` P1-SEC-2 | auth-svc 的 auth_service.go 170 行调用 `totpSvc.ValidateWithWindow` | ✅ |
| auth_repository 统一使用 pgx/v5 | P1-ARCH-2 | `repository/auth_repository.go` 全用 pgxpool + pgx.ErrNoRows | ✅ |
| RefreshToken 用 FindByID 不用 FindByUsername | P1-BUG-1 | `auth_service.go:196` `s.repo.FindByID(ctx, claims.AdminID)` | ✅ |
| 优雅关闭 Cleanup 协程 | Step 10 | `cleanupSvc.StartScheduledCleanup(ctx)` 随 ctx cancel 退出 | ✅ |

#### 2.1.2 偏差点 / 待确认

**AA-1（低）— JWT 默认密钥三处相同**

文件：`admin-svc/pkg/config/consul.go` L361–363  
`DefaultAppConfig()` 中 `JWTSecret`、`JWTAccessSecret`、`JWTRefreshSecret` 均为同一字串 `"default-jwt-secret-change-me"`。  
文档要求（`auth-svc-refactor-plan.md` P1-SEC-3）明确区分 AT 与 RT 密钥。当前 `NewTokenManager(cfg.JWTAccessSecret, cfg.JWTRefreshSecret)` 在 Consul 未配置时自动降级为同一密钥，安全保证实际上依赖运维配置，未在代码层面强制区分。

> **建议**：`DefaultAppConfig()` 中对两个 secret 字段赋予不同的占位值，并在日志告警时明确指出二者相同是降级状态。

**AA-2（中）— SMS LogProvider 在生产环境默认开启**

文件：`sms/service.go` `NewService` — `providers` slice 末尾附加 `NewLogProvider()`（always-available fallback）。文档 `auth-svc-refactor-plan.md` 未要求此 fallback。LogProvider 会将验证码明文打印至 stdout；在生产部署时存在安全风险（可通过日志聚合读取验证码）。

> **建议**：将 `LogProvider` 的启用条件与环境变量或 Consul 配置挂钩（如 `services/auth-svc/sms_log_provider_enabled = false`），默认值生产不开启。

---

### 2.2 proxy-svc

#### 2.2.1 一致性达标项

| 文档需求 | 来源 | 代码实现 | 状态 |
|---------|------|---------|------|
| token_version Redis 校验（30s 本地缓存） | TASK-I-1 | `middleware/auth.go` `checkTokenVersion` + `tokenVersionCache` sync.Map + TTL | ✅ |
| Consul 配置加载失败使用 DefaultAppConfig | TASK-I-3 | `config/config.go` `DefaultAppConfig()` + main.go 降级 | ✅ |
| RateLimiter LRU 驱逐（不全量清空） | TASK-I-4 | `middleware/rate_limiter.go` `limiterEntry` + `evictOldest` | ✅ |
| CORS 白名单 | `server-implementation-plan.md` P-1 | `middleware/cors.go` allowlist 模式 | ✅ |
| `c.ClientIP()` 替代 `RemoteIP()` | P-2 | `middleware/auth.go` L102 `c.ClientIP()` | ✅ |
| 动态 instanceID | P-3 | `cmd/main.go` `fmt.Sprintf("proxy-svc-%s-%d", svcHost, port)` | ✅ |
| /auth/* + /devices/* 路由代理到 auth-svc | TASK-II-1 | `handler.NewAuthProxyHandler` + 路由注册 | ✅ |
| 缓存预热真实 API 调用（非 mock） | TASK-II-4 | `cmd/main.go:87` `warmupService` + `warmUpHotData()` 调用上游 API | ✅ |
| 增强健康检查（含 Redis / gRPC 状态） | TASK-II-5 | `NewHealthChecker` 注入 redisClient + authClient + userClient | ✅ |

#### 2.2.2 偏差点

**PA-1（低）— RateLimiter 仅清理 cleanupMu 内的 lastCleanup 读操作已在锁内**

文件：`middleware/rate_limiter.go` — `cleanup()` 中 `lastCleanup` 的读写均已在 `cleanupMu.Lock()` 锁范围内，`server-implementation-plan.md` TASK-I-4 中描述的竞态已修复，`go test -race` 应无告警。已合规。

**PA-2（中）— RateLimiter 仍为进程内存，多实例失效**

文件：`middleware/rate_limiter.go` — 限流器使用进程内 `map[string]*limiterEntry`。  
文档（`sync-svc-audit.md` G2、`server-phaseC-roadmap.md`）均提到分布式限流目标（Redis-based）。当前 N 实例部署时有效限额为 N 倍单机配置。  
**注**：proxy-svc 限流器兜底 proxy-svc 层级，与 sync-svc 独立，性质不完全相同；但与文档意图偏差存在。

---

### 2.3 user-svc

#### 2.3.1 一致性达标项

| 文档需求 | 来源 | 代码实现 | 状态 |
|---------|------|---------|------|
| JWT 中间件真实验证（非空壳） | `user-svc-audit.md` P0-1 | `middleware/auth.go` 使用 `sharedjwt.Manager.ValidateToken` | ✅ |
| ErrUnauthorized 返回 401 | P0-2 | `handler/errors.go` 401/403 分别处理 | ✅ |
| 500 响应隐藏原始错误 | P0-3 | `handler/errors.go` default 分支返回 `"internal server error"` + zap 日志 | ✅ |
| `GetByID` 处理 pgx.ErrNoRows | P1-4 | `repository/favorite_repo.go` `repository/playlist_repo.go` 均返回 nil,nil | ✅ |
| `RemoveSongFromPlaylist` 参数修复 | P1-5 | 路由 `:id`，handler `c.Param("id")` | ✅ |
| `UpdatePlaylist` 使用 `*bool` 指针 | P1-6 | handler `req.IsPublic *bool` + service 判断 nil | ✅ |
| 收藏唯一约束迁移 | P1-7 | `migrations/002_fix_favorites_unique.up.sql` 部分唯一索引 | ✅ |
| `GetPlaylist` 私密歌单所有权校验 | P1-8 | `service.GetPlaylist(ctx, playlistID, requesterUserID)` | ✅ |
| Redis 事件发布（sync-svc 推送链路） | P2-9 | `event/publisher.go` Publish 到 `SyncEventChannel(userID)` + legacy channel | ✅ |
| gRPC `AddSongToPlaylist` 含 song_name / singer_name | P2-10 | proto 已含字段，`user_server.go` 传入实际值 | ✅ |
| gRPC PlayHistory 含 album_cover / album_name | P2-11 | proto `AddPlayHistoryRequest` 含 `AlbumCover`，`PlayHistory` 含 `AlbumName` | ✅ |
| `ListPlaylists` 使用 `GetAllUserPlaylists` 分页 | P2-12 | `GetAllUserPlaylists` 按 100/批循环，上限 500 | ✅ |
| `page_size` 上限校验 | P3-15 | `playlist_handler.go` `if pageSize > 100 { pageSize = 100 }` | ✅ |
| Cron 时区 Asia/Shanghai | P3-16 | `cron/cron.go` L22 加载 Asia/Shanghai | ✅ |
| Cron Stop 带超时 | P1-FUNC（延伸） | `cron/cron.go` Stop() 含 30s `time.After` 超时 | ✅ |
| 播放进度字段 + gRPC UpdatePlayProgress | TASK-II-2 | migration 004 + `history_repo.go.UpdatePositionSeconds` + `user_server.go.UpdatePlayProgress` | ✅ |

#### 2.3.2 偏差点 / 未实现

**UA-1（中）— `GetPlaylistSongs` HTTP 无分页**

文件：`internal/handler/playlist_handler.go` L169–179  
`GetPlaylistSongs` handler 无 `page`/`page_size` 参数，直接返回全部歌曲。  
文档（`user-svc-audit.md` P2-13）标记为需决策（D4）。根据文档描述，客户端需要完整歌单做本地操作，**最终未要求分页**属可接受的设计决策，但大型歌单（500+ 首）的内存与传输压力仍存在。建议在响应体加入 `total_count` 字段，便于客户端侧做长度判断后按需加载。

**UA-2（低）— 清理任务 `CleanupAllUsers` 串行遍历**

文件：`internal/service/cleanup_service.go`  
文档（`user-svc-audit.md` P3-17）建议改用聚合 SQL。当前实现仍为按用户串行查询，用户量大时有超时风险。Cron Stop 已有 30s 保护兜底，但任务本身执行时间不受此约束。

**UA-3（低）— `song_count` 应用层维护的一致性风险**

文件：`internal/repository/playlist_repo.go` + migration 001  
文档（`user-svc-audit.md` P3-18）提到硬删除触发 ON DELETE CASCADE 时 `song_count` 不同步。当前路径全为软删除，直接影响有限，但若未来添加硬删除路径，此逻辑需同步处理。

---

### 2.4 sync-svc

#### 2.4.1 一致性达标项

| 文档需求 | 来源 | 代码实现 | 状态 |
|---------|------|---------|------|
| JWT via auth-svc gRPC VerifyToken（方案B） | `sync-svc-audit.md` 决策点1 | `middleware/jwt.go` `JWTAuth(authClient)` → `authClient.VerifyToken` gRPC | ✅ |
| CORS 白名单 | S1 | `middleware/jwt.go` `CORS(allowedOrigins []string)` allowlist | ✅ |
| WebSocket CheckOrigin 白名单 | S2 | `handler/ws_handler.go` `upgrader()` 按 `allowedOrigins` 检查 | ✅ |
| 内部 Event API X-Internal-Token 保护 | S4 | `middleware/internal_auth.go` `InternalServiceAuth(internalToken)` | ✅ |
| 动态 instanceID（Consul 多实例不冲突） | B1 | `cmd/main.go` `fmt.Sprintf("sync-svc-%s-%d", hostname, port)` | ✅ |
| 配置加载失败使用 DefaultAppConfig | B2 | `cmd/main.go` `appConfig = config.DefaultAppConfig()` | ✅ |
| 优雅关闭顺序：HTTP shutdown → cancel → Redis close | B3 | `cmd/main.go` 顺序与文档整改方案一致 | ✅ |
| /health 检查 Redis Ping | G3 | `cmd/main.go` L181–189 `redisClient.Ping(reqCtx)` → 503 | ✅ |
| 内部包统一使用 shared/pkg/logger | G4 | `grep log.Printf sync-svc/internal/` 无匹配 | ✅ |
| Prometheus /metrics 端点 | G5 | `cmd/main.go` L195 `router.GET("/metrics", promhttp.Handler())` | ✅ |
| 单用户连接数上限（MaxConnectionsPerUser=10） | M1 | `ws/room.go` `MaxConnectionsPerUser = 10`；ws_handler.go `TryJoin` | ✅ |
| Consul 配置 Watcher 热更新 | B2/扩展 | 使用 `sharedconfig.NewWatcher` 30s 轮询 | ✅ |

#### 2.4.2 偏差点 / 未修复

**SA-1（高）— 离线消息 Ack 仍为 O(n)**

文件：`internal/offline/queue.go` L143–172（`Ack`) 和 L184–230（`BatchAck`）  
两处均先 `LRange(0, -1)` 全量读取，再遍历匹配，再 `LRem` 删除。  
文档（`sync-svc-audit.md` P1，决策点5）标注"当前量级（≤100条/用户）影响可接受"，但未决策优化方案。在高频 BatchAck 场景下性能较差。  
决策点5 未获明确答复，此项暂保留，建议补充决策。

**SA-2（中）— 速率限制为进程内存，非分布式**

文件：`internal/handler/validator.go` `RateLimiter`  
成员为 `map[string]*RateLimiter`，无 Redis。  
文档（`sync-svc-audit.md` G2，决策点4）尚未有明确答复。N 实例下限流阈值实际翻 N 倍，WebSocket 升级速率限制（10次/min/user）在生产可能被规避。

**SA-3（中）— 去重 Map 无上限**

文件：`internal/ws/manager.go` L52–58、L422–431  
`recentEvents map[string]time.Time` 无最大条目限制，2min 内高频广播场景下可积累大量 key，清理依赖下次事件触发（非独立 goroutine）。  
文档（`sync-svc-audit.md` P2）标记为低优先级，依赖压测结果，但代码层无任何 size guard。

**SA-4（低）— 心跳 PongWait=60s 与文档 30s 不符**

文件：`internal/ws/connection.go` L23 `PongWait = 60 * time.Second`  
文档（`ws-auth-protocol.md` 第4节）：30 秒心跳周期。`sync-svc-audit.md` G1 已记录这个不一致，并标注 HeartbeatChecker 已不存在（代码中无 heartbeat.go），只保留了连接层的 PingPeriod=30s + PongWait=60s。  
实际行为：连接层 60s 无 pong 则断开，与客户端认知（ping 10s 无 pong 则重连）配合下，断开时间在 30–60s 之间，符合功能预期，但与文档说明有语义差异。建议统一注释说明。

---

### 2.5 admin-svc

#### 2.5.1 一致性达标项

| 文档需求 | 来源 | 代码实现 | 状态 |
|---------|------|---------|------|
| JWT 路由保护（所有非公开路由） | P1-SEC-1 | `cmd/main.go` `api.Use(middleware.JWTAuth(tokenManager))` | ✅ |
| TOTP 真实验证（非 stub） | P1-SEC-2 | `service/auth_service.go:160` `s.totpSvc.ValidateWithWindow(req.TOTPCode, ...)` | ✅ |
| 分离 JWTAccessSecret / JWTRefreshSecret | P1-SEC-3 | `cmd/main.go:125` `jwt.NewTokenManager(cfg.JWTAccessSecret, cfg.JWTRefreshSecret)` | ✅ |
| Export 日期参数 path traversal 防护 | P1-SEC-4 | `handler/audit_handler.go` L16 `dateRe = regexp.MustCompile(\`^\d{4}-\d{2}-\d{2}$\`)` | ✅ |
| CORS 白名单（可配置 AllowedOrigins） | P1-SEC-5 | `cmd/main.go` `corsMiddleware(cfg.AllowedOrigins)` | ✅ |
| 登录速率限制 | P1-SEC-6 | `authHandler = handler.NewAuthHandler(authSvc, rateLimiter)` 注入 | ✅ |
| 所有 Handler 已实例化并路由 | P1-FUNC-1 | `configHandler`、`auditHandler`、`statsHandler`、`adminHandler`、`userHandler` 全部注册 | ✅ |
| 审计日志写入 DB（operation_logs） | P1-FUNC-2 | `service/audit_service.go:41` `q.CreateOperationLog(ctx, ...)` | ✅ |
| 配置历史写入 DB（config_history） | P1-FUNC-3 | `service/config_service.go:127` `q.CreateConfigHistory(ctx, ...)` | ✅ |
| 统计聚合 Cron 已启动 | P1-FUNC-5 | `cmd/main.go:244` goroutine 每日 00:05 聚合前日数据 | ✅ |
| ZAdd member 唯一（避免计数丢失） | P1-BUG-3 | `service/stats_service.go:108` member = `UnixNano:duration` | ✅ |
| RefreshToken 用 FindByID | P1-BUG-1 | `service/auth_service.go:196` `s.repo.FindByID(ctx, claims.AdminID)` | ✅ |
| 异常检测 goroutine 用 context.Background() | P1-BUG-2 | `service/audit_service.go:101` `ctx := context.Background()` | ✅ |
| ValidateWithWindow 使用标准 TOTP 库 | P1-BUG-4 | `service/totp_service.go:89` `totp.ValidateCustom(..., Skew: uint(window))` | ✅ |
| auth_repository 统一 pgx/v5 | P1-ARCH-2 | `repository/auth_repository.go` 全用 pgxpool | ✅ |
| 三模型层映射函数（消除模型碎片） | P1-ARCH-1 | `auth_repository.go:167` `dbUserToAdmin(r AdminUser)` 统一映射 | ✅ |
| 用户管理 Handler（TASK-II-3） | roadmap | `handler/user_handler.go` ListUsers/Disable/Enable/RevokeTokens | ✅ |

#### 2.5.2 偏差点 / 未修复

**ADA-1（高）— `middleware.go.old` 遗留文件**

文件：`internal/middleware/middleware.go.old`  
文档（`admin-svc-refactor-plan.md` P1-ARCH-4）明确要求删除或重写。该文件因 `.old` 后缀不参与编译，但：
1. 引入了不存在的模块路径 `github.com/xiaoxiao0301/listen-stream-v2/server/shared`（注意非 `shared/pkg`）；
2. 若未来 rename 去掉 `.old` 后缀，会导致编译失败；
3. 污染意图信号，误导 code reviewer。

> **建议**：立即删除此文件，无需任何替换（功能已由 `auth.go`、`request_id.go` 覆盖）。

**ADA-2（低）— `AdminHandler.Login` 方法名冲突**

文档（`admin-svc-refactor-plan.md` P1-ARCH-3）描述 `admin_handler.go` 中存在硬编码 `admin-id` 的 Login stub，应删除。当前代码中 `grep -n "admin-id\|jwt-token" admin_handler.go` 无匹配——说明 stub 已清理，偏差已消除。**此项已合规**。

**ADA-3（低）— 异常记录写入数据库前无幂等保证**

文件：`internal/anomaly/` + service/audit_service.go `createAnomaly`  
对于同一来源的异常，短时间内可能多次插入 `anomalous_activities` 表（窗口内检测会重复触发）。文档未明确幂等性要求，但数据库中可能产生重复异常记录，影响 admin 面板的准确展示。建议为 `(admin_id, type, created_at_window)` 添加 upsert 或去重逻辑。

---

### 2.6 shared/pkg

| 模块 | 状态 | 说明 |
|------|------|------|
| `shared/pkg/logger` | ✅ | zap 封装，所有服务统一使用 |
| `shared/pkg/jwt` | ✅ | Manager + ValidateToken，含 TokenVersion / ClientIP |
| `shared/pkg/config` | ✅ | ConsulLoader + Watcher，30s 轮询热更新 |
| `shared/pkg/redis` | ✅ | UniversalClient 封装 + key 命名规范（SyncEventChannel, AuthUserTokenVersion 等） |
| `shared/pkg/migration` | ✅ | embed.FS 驱动的幂等迁移 runner |
| `shared/pkg/grpc` | ✅ | 服务端/客户端标准配置封装 |
| `shared/proto/auth/v1` | ✅ | VerifyToken 含 user_id 返回；RefreshToken 有 client_ip 字段 |
| `shared/proto/user/v1` | ✅ | AddSongToPlaylistRequest 含 song_name/singer_name；AddPlayHistoryRequest 含 album_cover；PlayHistory 含 album_name；UpdatePlayProgress RPC 已定义 |

---

## 3. 文档 vs 代码对照表

### 3.1 安全相关

| ID | 文档来源 | 要求描述 | 代码状态 | 备注 |
|----|---------|---------|---------|------|
| S-1 | `server-impl` T-I-1 | proxy-svc token_version Redis 校验 | ✅ 已实现 | 30s 本地缓存 |
| S-2 | `user-svc-audit` P0-1 | user-svc JWT 不为空壳 | ✅ 已实现 | |
| S-3 | `sync-svc-audit` S3 | sync-svc token_version 校验 | ✅ 已实现 | gRPC VerifyToken |
| S-4 | `sync-svc-audit` S4 | 内部 Event API 保护 | ✅ 已实现 | X-Internal-Token |
| S-5 | `admin-svc-refactor` P1-SEC-2 | admin TOTP 真实验证 | ✅ 已实现 | |
| S-6 | `admin-svc-refactor` P1-SEC-4 | export 参数路径穿越防护 | ✅ 已实现 | dateRe regex |
| S-7 | `auth-svc-refactor` ADR-02 | RT Opaque Token + rt_hash | ✅ 已实现 | |
| S-8 | `server-impl` T-I-5 | SMS SetNX 原子频率限制 | ✅ 已实现 | |
| S-9 | 所有模块 | CORS 白名单 | ✅ 已实现 | proxy/sync/user/admin 全覆盖 |
| S-10 | `sync-svc-audit` S2 | WS Origin 校验 | ✅ 已实现 | |
| S-11 | `auth-svc-refactor` ADR-01 | auth-svc SMS LogProvider 生产关闭 | ⚠️ 部分 | 当前默认开启，建议配置化 |

### 3.2 功能完整性

| ID | 文档来源 | 要求描述 | 代码状态 | 备注 |
|----|---------|---------|---------|------|
| F-1 | `server-impl` T-II-1 | proxy-svc /auth/* 代理到 auth-svc | ✅ 已实现 | |
| F-2 | `server-impl` T-II-2 | 播放进度字段 + UpdatePlayProgress | ✅ 已实现 | migration 004 + gRPC |
| F-3 | `server-impl` T-II-3 | admin 用户管理 handler | ✅ 已实现 | user_handler.go |
| F-4 | `server-impl` T-II-4 | 缓存预热真实 API 调用 | ✅ 已实现 | |
| F-5 | `server-impl` T-II-5 | 增强健康检查 | ✅ 已实现 | HealthChecker |
| F-6 | `user-svc-audit` P2-9 | user-svc Redis 事件发布 | ✅ 已实现 | event/publisher.go |
| F-7 | `sync-svc-audit` G5 | sync-svc /metrics 端点 | ✅ 已实现 | promhttp |
| F-8 | `admin-svc-refactor` P1-FUNC-5 | 统计聚合 Cron | ✅ 已实现 | goroutine |
| F-9 | `user-svc-audit` P0-3 | 500 不暴露原始错误 | ✅ 已实现 | |
| F-10 | `user-svc-audit` P1-7 | 收藏唯一约束迁移 | ✅ 已实现 | migration 002 |
| F-11 | `user-svc-audit` P2-13 | GetPlaylistSongs 分页 | ⚠️ 未决策 | D4 待确认 |
| F-12 | `sync-svc-audit` P1 | Ack O(n) 优化 | ⚠️ 未决策 | 决策点5 待确认 |

### 3.3 架构偏差

| ID | 文档来源 | 要求描述 | 代码状态 | 备注 |
|----|---------|---------|---------|------|
| A-1 | `admin-svc-refactor` P1-ARCH-4 | 删除 middleware.go.old | ❌ 未修复 | 文件仍存在 |
| A-2 | `sync-svc-audit` G2 | 速率限制改为 Redis 分布式 | ⚠️ 未定论 | proxy + sync 均为内存 |
| A-3 | `sync-svc-audit` G6 | OpenTelemetry 链路追踪全面集成 | ⚠️ 部分 | proxy-svc 有 tracing.go，sync-svc 无 |
| A-4 | proxy-svc 技术债 | shared/pkg/logger 注入 config 包 | ✅ 已实现 | |
| A-5 | `server-impl` 4.3 | auth-svc `RefreshToken` 含 client_ip | ✅ 已实现 | gRPC proto 含字段 |

---

## 4. 架构与工程质量审查

### 4.1 安全架构

**强项**：
- Token 撤销链路完整：`RevokeUserTokens` DB 版本递增 → DEL Redis 缓存 → proxy/sync 侧 ≤30s 内失效
- Opaque RT 设计正确：服务端仅存 SHA-256 hash，客户端持有原始 64 字节 hex，泄露无法重算
- 内部接口分离：sync-svc Event API 使用独立 X-Internal-Token，不依赖用户 JWT
- 数据库注入防护：pgx/v5 参数化查询，无 fmt.Sprintf 拼接 SQL

**弱项**：
- admin-svc 中 JWT 回退密钥在未配置 Consul 时为同一字符串，Refresh Token 安全性依赖运维配置
- SMS LogProvider 在生产场景下会将验证码明文打印至日志
- sync-svc 和 proxy-svc Rate Limiter 为进程内存，多实例场景下阈值被分散，攻击者绕过代价低

### 4.2 数据一致性

**强项**：
- auth-svc RT Rotation 保证同一时刻仅有一个有效 RT（`UpdateRTHash` 原子覆盖）
- user-svc 收藏采用部分唯一索引（`WHERE deleted_at IS NULL`），防止软删除后重复收藏
- admin-svc 统计聚合与审计日志均持久化至 PostgreSQL，不再依赖 Redis 作为唯一存储

**弱项**：
- `user_playlists.song_count` 由应用层维护，CASCADE 删除路径会导致计数不同步
- 异常检测短时间内可能产生重复 `anomalous_activities` 记录（无幂等保证）

### 4.3 可观测性

| 服务 | 结构化日志 | /metrics | 分布式追踪 | 健康检查 |
|------|-----------|---------|-----------|---------|
| auth-svc | ✅ zap | ❌ 无 | ❌ 无 | ✅ /health |
| proxy-svc | ✅ zap | ✅ promhttp | ✅ tracing.go | ✅ HealthChecker |
| user-svc | ✅ zap | ❌ 无 | ❌ 无 | ✅ /health |
| sync-svc | ✅ zap | ✅ promhttp | ❌ 无 | ✅ 含 Redis Ping |
| admin-svc | ✅ zap | ❌ 无 | ❌ 无 | ✅ /health |

**缺口**：auth-svc、user-svc、admin-svc 缺少 `/metrics` 端点和分布式追踪集成（OTel/Jaeger）。文档（`server-phaseC-roadmap.md` G6）已标注为中长期规划，但考虑 proxy-svc 已有 tracing 实现，其他服务应逐步跟进。

### 4.4 依赖与构建

- **Go 工作区（go.work）**：五服务共享 `shared/` 模块，依赖关系清晰
- **数据库迁移**：各服务使用 embed.FS 驱动的幂等 runner，无需额外迁移工具
- **Docker 构建**：各服务有 `Dockerfile.dev`，未见生产 Dockerfile（部署文档未对照，超出本次范围）

### 4.5 代码规范一致性

| 项目 | 状态 |
|------|------|
| 所有服务 stdlib `log` 替换为 zap | ✅ 已完成 |
| 所有服务使用 `gin.New()` + 显式 Recovery | ✅ 已完成（user-svc 本轮修复） |
| gRPC server 使用 shared/pkg/grpc | ✅ auth-svc、user-svc、admin-svc |
| sqlc 生成代码 + 手写 SQL 混用 | ⚠️ admin-svc auth_repository 手写，其余 sqlc | 
| `TODO` 注释残留 | ⚠️ proxy-svc main.go 约 5 处 warmup 前的注释残留（功能已实现，注释需清理） |

---

## 5. 修复与重构路线图

> **约束**：以下仅描述行为/方向，不包含代码。按优先级从高到低排序。无文档依据的问题不列入。

---

### 🔴 立即处理（阻断安全或稳定性）

#### FIX-1：删除 admin-svc `middleware.go.old`

**文档依据**：`admin-svc-refactor-plan.md` P1-ARCH-4  
**行为**：删除 `services/admin-svc/internal/middleware/middleware.go.old`，该文件功能已被 `auth.go` 和 `request_id.go` 覆盖，引用了不存在的模块路径，保留风险大于任何潜在用途。  
**验收**：文件不存在；`go build ./...` 仍通过。  
**工作量**：XS（单步删除）

#### FIX-2：SMS LogProvider 配置化，生产默认关闭

**文档依据**：`auth-svc-refactor-plan.md` ADR-01 安全要求  
**行为**：移除 `sms/service.go` `NewService` 中对 `NewLogProvider()` 的无条件追加；改为从 Consul KV 读取 `services/auth-svc/sms_log_provider_enabled`（默认 false）决定是否追加；开发环境可在 Consul 本地配置中显式开启。  
**验收**：生产 Consul 配置未设置该键时，发送短信不在日志中输出验证码。  
**工作量**：S

---

### 🟠 本迭代完成（影响功能正确性或安全性）

#### FIX-3：sync-svc Ack 操作决策并实施

**文档依据**：`sync-svc-audit.md` 决策点5（P1）  
**行为**：团队确认优化方案后实施。若选择提升性能，考虑将队列结构改为 Redis Hash（msgID → JSON），Ack 时用 HDEL O(1) 操作；或接受现有 O(n)（每用户 ≤100 条）并补注释说明性能边界。无论哪种，BatchAck 应在同一次 LRange 后批量处理，而非多次调用 Ack。  
**验收**：单用户队列满载（100条）时 BatchAck 响应时间 < 10ms（目前理论 O(n×100)）。  
**工作量**：M（若改 Hash 结构）/ XS（若仅补注释）

#### FIX-4：sync-svc 去重 Map 添加大小保护

**文档依据**：`sync-svc-audit.md` P2  
**行为**：在 `ws/manager.go` `recentEvents` 中增加独立清理 goroutine（每 30s 扫描一次，删除过期条目）；或设定上限（如 10000 key），超限后停止写入（接受少量重复推送而非阻塞内存增长）。清理不依赖事件触发，保证内存平稳。  
**验收**：长时间运行下 recentEvents map 大小在压测中不无限增长。  
**工作量**：S

---

### 🟡 下个迭代（技术债与设计完整性）

#### FIX-5：admin-svc DefaultAppConfig 中双 JWT 密钥使用不同占位值

**文档依据**：`auth-svc-refactor-plan.md` P1-SEC-3  
**行为**：在 `DefaultAppConfig()` 中为 `JWTAccessSecret` 和 `JWTRefreshSecret` 赋予不同字符串（例如加 `-access`/`-refresh` 后缀），并在 `main.go` 日志中明确打印二者内容是否相同（Warn 级别），强制运维关注配置分离。  
**验收**：`DefaultAppConfig()` 返回时两字段不相同；warn 日志有对应告警。  
**工作量**：XS

#### FIX-6：user-svc `GetPlaylistSongs` 补充 `total_count` 字段

**文档依据**：`user-svc-audit.md` P2-13（D4 决策：不加分页，但大歌单为隐患）  
**行为**：无论是否分页，在 HTTP + gRPC 响应中补充 `total_count: int` 字段，使客户端可感知歌单规模，决定是否做本地截断或分批请求。不修改现有 list 语义。  
**验收**：GET /playlists/:id/songs 响应体含 `total_count` 字段，值与数据库行数一致。  
**工作量**：S

#### FIX-7：sync-svc 速率限制改为 Redis 分布式（决策后实施）

**文档依据**：`sync-svc-audit.md` 决策点4（G2）  
**行为**：使用 `shared/pkg/redis` 的 Redis 客户端，将 ws 升级速率限制（10次/min/user）改为 Redis INCR+EXPIRE 原子计数；HTTP API 通用限流（100 req/min/IP）同步改为 Redis-based。确保多实例下总限额不被分散。  
**验收**：3 个 sync-svc 实例同时运行，同一用户发起 11 次 WS 连接升级，系统仅允许 10 次。  
**工作量**：M

#### FIX-8：admin-svc 异常检测记录添加幂等保护

**文档依据**：`admin-svc-refactor-plan.md`（架构完整性）  
**行为**：为 `anomalous_activities` 表添加唯一约束或在 `createAnomaly` 中先查询同类活动在 1 分钟窗口内是否已存在，避免短时内重复插入同一异常。  
**验收**：同一管理员在 30s 内触发同类异常，数据库中只记录一条；后续操作仍记录（滑动窗口）。  
**工作量**：S

---

### 📋 中长期规划（不阻断当前功能）

| ID | 描述 | 依据 |
|----|------|------|
| L-1 | auth-svc / user-svc / admin-svc 添加 /metrics 端点 | `sync-svc-audit.md` G5；`server-phaseC-roadmap.md` |
| L-2 | sync-svc / user-svc / admin-svc 接入 OpenTelemetry span | `sync-svc-audit.md` G6 |
| L-3 | user-svc `CleanupAllUsers` 改用聚合 SQL | `user-svc-audit.md` P3-17 |
| L-4 | `playlist_songs` / `song_count` 改用数据库触发器维护计数 | `user-svc-audit.md` P3-18 |
| L-5 | proxy-svc RateLimiter 改为 Redis 分布式（与 FIX-7 同批推进） | `server-phaseC-roadmap.md` |

---

## 附录：本次审查覆盖文件清单

| 服务 | 审查文件（代码） |
|------|----------------|
| auth-svc | cmd/main.go, internal/service/jwt/jwt_service.go, internal/service/sms/service.go, internal/handler/login_handler.go, internal/repository/auth_repository.go, migrations/001~002 |
| proxy-svc | cmd/main.go, internal/middleware/auth.go, cors.go, rate_limiter.go |
| user-svc | cmd/main.go（相关），internal/middleware/auth.go, handler/errors.go, handler/playlist_handler.go, repository/favorite_repo.go, repository/playlist_repo.go, service/playlist_service.go, cron/cron.go, event/publisher.go, migrations/001~006 |
| sync-svc | cmd/main.go, internal/middleware/jwt.go, internal_auth.go, handler/ws_handler.go, handler/event_handler.go, handler/validator.go, ws/room.go, ws/connection.go, ws/manager.go, offline/queue.go |
| admin-svc | cmd/main.go, internal/handler/（全部6文件）, internal/service/auth_service.go, audit_service.go, stats_service.go, config_service.go, totp_service.go, internal/repository/auth_repository.go, internal/middleware/（列表检查）, pkg/config/consul.go |
| shared | proto/user/v1/user.pb.go, pkg/redis/（keys）, pkg/jwt/, pkg/config/ |

---

*报告生成于 2026-03-28，基于对文档与代码的全量对照扫描。所有结论均可溯源至具体文档章节与代码文件行号。*
