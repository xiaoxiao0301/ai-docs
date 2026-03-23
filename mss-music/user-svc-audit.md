# user-svc 代码审查与整改实施文档

> **审查基准**: p2.md 分析报告 + listen-stream-redesign.md 重构方案  
> **审查日期**: 2026-03-10  
> **覆盖范围**: `server/services/user-svc/` 全量代码

---

## 目录

1. [问题汇总](#1-问题汇总)
2. [P0 — 安全漏洞（必须修复）](#2-p0--安全漏洞必须修复)
3. [P1 — 功能缺陷（影响正确性）](#3-p1--功能缺陷影响正确性)
4. [P2 — 设计缺口（与重构方案不符）](#4-p2--设计缺口与重构方案不符)
5. [P3 — 代码质量（建议修复）](#5-p3--代码质量建议修复)
6. [需要决策的项目](#6-需要决策的项目)

---

## 1. 问题汇总

| # | 级别 | 所在文件 | 问题描述 |
|---|------|----------|----------|
| 1 | **P0** | `middleware/auth.go` | JWT 中间件是空壳，`user_id` 硬编码为 `"test-user-id"` |
| 2 | **P0** | `handler/errors.go` | `ErrUnauthorized` 返回 HTTP 403，应为 401 |
| 3 | **P0** | `handler/errors.go` | 500 响应直接暴露原始 DB 错误信息 |
| 4 | **P1** | 所有 Repository `GetByID` | `pgx.ErrNoRows` 未转换，导致找不到记录时返回 500 而非 404 |
| 5 | **P1** | `handler/playlist_handler.go` | `RemoveSongFromPlaylist` 路由参数读取错误（`:playlist_id` vs `:id`） |
| 6 | **P1** | `service/playlist_service.go` | `UpdatePlaylist` 总是将 `is_public` 覆写为 `false` |
| 7 | **P1** | `cmd/migrations/*.sql` | `favorites` 唯一约束对 NULL 无效，允许同一用户重复收藏同一首歌 |
| 8 | **P1** | `service/playlist_service.go` | `GetPlaylist` / `GetPlaylistSongs` 未检查所有权，私密歌单可被任意用户访问 |
| 9 | **P2** | 全局缺失 | 无 Redis 事件发布，sync-svc 侧无法收到收藏/歌单变更推送 |
| 10 | **P2** | `grpc/user_server.go` | `AddSongToPlaylist` 传入空 song_name / singer_name |
| 11 | **P2** | `grpc/user_server.go` | `AddPlayHistory` 传入空 album_cover，`ListPlayHistory` 缺失 album_name |
| 12 | **P2** | `grpc/user_server.go` | `ListPlaylists` 硬编码 1000 条上限 |
| 13 | **P2** | `handler/playlist_handler.go` | `GetPlaylistSongs` 无分页，超大歌单会全量返回 |
| 14 | **P3** | `middleware/auth.go` | CORS 允许所有来源 (`*`) 同时设置 `Allow-Credentials: true`（浏览器会拒绝） |
| 15 | **P3** | 所有 HTTP handler | `page_size` 无上限校验，可传入极大值 |
| 16 | **P3** | `cron/cron.go` | 使用 `time.Local`，容器默认 UTC，清理时间依赖宿主时区 |
| 17 | **P3** | `service/cleanup_service.go` | 清理任务串行遍历所有用户，用户量大时单次执行时间可能超过 30min 超时 |
| 18 | **P3** | `service/playlist_service.go` | `song_count` 依赖应用层维护，级联删除（`ON DELETE CASCADE`）不触发 decrement |

---

## 2. P0 — 安全漏洞（必须修复）

### 问题 1：JWT 中间件是空壳

**文件**: `internal/middleware/auth.go`

**现状**:
```go
// TODO: 验证JWT token，从auth-svc获取用户信息
// 这里暂时简单处理，实际应该调用auth-svc验证token
if token == "" {
    c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid token"})
    c.Abort()
    return
}

// TODO: 从token解析用户ID
c.Set("user_id", "test-user-id")  // ← 所有请求都使用同一个假 user_id
```

**影响**: 任何持有非空 Bearer token 的客户端都能以 `"test-user-id"` 身份操作所有人的数据。这是严重的身份认证失效（OWASP A07）。

**修复方案**（需结合决策点 D1）:

```go
import (
    "github.com/golang-jwt/jwt/v5"
)

func JWTAuth(jwtSecret string) gin.HandlerFunc {
    return func(c *gin.Context) {
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "missing authorization header"})
            c.Abort()
            return
        }
        parts := strings.SplitN(authHeader, " ", 2)
        if len(parts) != 2 || parts[0] != "Bearer" {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid authorization header format"})
            c.Abort()
            return
        }
        token, err := jwt.Parse(parts[1], func(t *jwt.Token) (interface{}, error) {
            if _, ok := t.Method.(*jwt.SigningMethodHMAC); !ok {
                return nil, fmt.Errorf("unexpected signing method: %v", t.Header["alg"])
            }
            return []byte(jwtSecret), nil
        })
        if err != nil || !token.Valid {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid or expired token"})
            c.Abort()
            return
        }
        claims, ok := token.Claims.(jwt.MapClaims)
        if !ok {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid token claims"})
            c.Abort()
            return
        }
        userID, ok := claims["user_id"].(string)
        if !ok || userID == "" {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "missing user_id in token"})
            c.Abort()
            return
        }
        c.Set("user_id", userID)
        c.Next()
    }
}
```

`jwtSecret` 需从 Consul KV (`listen-stream/common/jwt_secret`) 读取，通过 `sharedconfig` 传入。

---

### 问题 2：`ErrUnauthorized` 返回 HTTP 403 应为 401

**文件**: `internal/handler/errors.go`

**现状**:
```go
case errors.Is(err, domain.ErrUnauthorized),
    errors.Is(err, domain.ErrForbidden):
    c.JSON(http.StatusForbidden, gin.H{"error": err.Error()})  // 都是 403
```

**影响**: 客户端（Flutter/iOS/Android）收到 403 不会触发 Token 刷新逻辑，而 401 会。错误码语义混淆导致客户端无法正确处理认证失效场景。

**修复**:
```go
case errors.Is(err, domain.ErrUnauthorized):
    c.JSON(http.StatusUnauthorized, gin.H{"error": "unauthorized"})

case errors.Is(err, domain.ErrForbidden):
    c.JSON(http.StatusForbidden, gin.H{"error": "forbidden"})
```

---

### 问题 3：500 响应暴露原始数据库错误

**文件**: `internal/handler/errors.go`

**现状**:
```go
default:
    c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
    // 可能暴露: "ERROR: relation "favorites" does not exist (SQLSTATE 42P01)"
```

**影响**: 泄露表名、列名、数据库类型等内部信息（OWASP A05）。

**修复**:
```go
default:
    // 记录原始错误到日志，响应使用通用消息
    log.Printf("[ERROR] internal error: %v", err)
    c.JSON(http.StatusInternalServerError, gin.H{"error": "internal server error"})
```

---

## 3. P1 — 功能缺陷（影响正确性）

### 问题 4：`GetByID` 将 `pgx.ErrNoRows` 错误当 500 处理

**文件**: `repository/favorite_repo.go`, `repository/history_repo.go`, `repository/playlist_repo.go`

**现状**: 三个 repo 的 `GetByID` 在记录不存在时返回 `(nil, pgx.ErrNoRows)`。  
Service 层代码如下:
```go
favorite, err := s.repo.GetByID(ctx, favoriteID)
if err != nil {
    return nil, err        // pgx.ErrNoRows 在这里被返回 → handleError 走 default → 500
}
if favorite == nil {       // 永远不会执行到这里
    return nil, domain.ErrFavoriteNotFound
}
```

**修复方案（在三个 repo 统一处理）**:
```go
import "github.com/jackc/pgx/v5"

func (r *FavoriteRepositoryImpl) GetByID(ctx context.Context, id string) (*domain.Favorite, error) {
    var favorite domain.Favorite
    err := r.db.QueryRow(ctx, query, id).Scan(...)
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return nil, nil  // 让 service 层的 nil 检查生效
        }
        return nil, err
    }
    return &favorite, nil
}
```

同样修改适用于 `history_repo.go → GetByID` 和 `playlist_repo.go → GetByID`。

---

### 问题 5：`RemoveSongFromPlaylist` 路由参数名错误

**文件**: `internal/handler/playlist_handler.go`

**现状**:
```go
// 路由注册:
api.DELETE("/playlists/:id/songs/:song_id", playlistHandler.RemoveSongFromPlaylist)

// Handler 实现:
func (h *PlaylistHandler) RemoveSongFromPlaylist(c *gin.Context) {
    playlistID := c.Param("playlist_id")  // ← 错误：应为 "id"
```

**影响**: `playlistID` 永远是空字符串，`RemoveSongFromPlaylist` 传入空 ID 调用数据库，行为不可预期。

**修复**:
```go
playlistID := c.Param("id")
```

---

### 问题 6：`UpdatePlaylist` 将 `is_public` 覆写为默认值 `false`

**文件**: `internal/service/playlist_service.go`

**现状**:
```go
playlist.IsPublic = isPublic  // bool 零值是 false，PATCH 语义变成 PUT
```

客户端发送 `{"name": "新名称"}` 更新歌单名，`is_public` 会被静默设置为 `false`，将公开歌单变为私密。

**修复方案**（使用指针接收可选更新）:

Handler 侧:
```go
var req struct {
    Name        *string `json:"name"`
    Description *string `json:"description"`
    CoverURL    *string `json:"cover_url"`
    IsPublic    *bool   `json:"is_public"`
}
```

Service 侧:
```go
func (s *PlaylistService) UpdatePlaylist(ctx context.Context, playlistID, userID string,
    name, description, coverURL *string, isPublic *bool) (*domain.UserPlaylist, error) {
    ...
    if name != nil && *name != "" {
        playlist.SetName(*name)
    }
    if description != nil {
        playlist.Description = *description
    }
    if coverURL != nil {
        playlist.CoverURL = *coverURL
    }
    if isPublic != nil {
        playlist.IsPublic = *isPublic
    }
    ...
}
```

---

### 问题 7：`favorites` 表唯一约束对 NULL 无效

**文件**: `cmd/migrations/001_create_user_content_tables.up.sql`

**现状**:
```sql
UNIQUE(user_id, song_id, deleted_at)
```

**问题**: PostgreSQL UNIQUE 约束将所有 NULL 视为互不相等，因此 `(user1, songA, NULL)` 可以插入多次——即软删除后再次收藏会创建多条 deleted_at=NULL 的活跃记录，使 `Exists` 检查失效也产生重复行。

**修复**（需要新建迁移文件 `002_fix_favorites_unique.up.sql`）:
```sql
-- 删除旧约束（约束名需根据实际命名确认）
ALTER TABLE favorites DROP CONSTRAINT IF EXISTS favorites_user_id_song_id_deleted_at_key;

-- 添加正确的部分唯一索引
CREATE UNIQUE INDEX idx_favorites_active_unique ON favorites(user_id, song_id) 
WHERE deleted_at IS NULL;
```

---

### 问题 8：私密歌单未做所有权校验

**文件**: `internal/service/playlist_service.go`

**现状**:
```go
func (s *PlaylistService) GetPlaylist(ctx context.Context, playlistID string) (*domain.UserPlaylist, error) {
    return s.playlistRepo.GetByID(ctx, playlistID)  // 无权限检查
}

func (s *PlaylistService) GetPlaylistSongs(ctx context.Context, playlistID string) ([]*domain.PlaylistSong, error) {
    return s.playlistSongRepo.List(ctx, playlistID)  // 无权限检查
}
```

**影响**: 任何已认证用户可通过 UUID 枚举访问他人私密歌单及其歌曲内容。

**修复**: 在 HTTP handler 中传入 `userID` 并在 service 中检查:
```go
func (s *PlaylistService) GetPlaylist(ctx context.Context, playlistID, requesterUserID string) (*domain.UserPlaylist, error) {
    playlist, err := s.playlistRepo.GetByID(ctx, playlistID)
    if err != nil || playlist == nil {
        return nil, domain.ErrPlaylistNotFound
    }
    // 私密歌单只有创建者可访问
    if !playlist.IsPublic && playlist.UserID != requesterUserID {
        return nil, domain.ErrForbidden
    }
    return playlist, nil
}
```

---

## 4. P2 — 设计缺口（与重构方案不符）

### 问题 9：缺少 Redis 事件发布，sync-svc 无法收到推送

**重构方案要求**: sync-svc 监听 Redis Pub/Sub 频道，向客户端推送 `favorite.added`、`favorite.removed`、`playlist.song_added`、`playlist.song_removed` 事件。

**现状**: user-svc 执行数据库操作后没有任何事件发布代码，sync-svc 侧的 WebSocket 通知永远不会触发。

**整改方向**: 在 Service 层注入 Redis 客户端，在写操作成功后发布事件。  
具体的频道设计和消息格式需与 sync-svc 对齐——**见决策点 D2**。

---

### 问题 10：gRPC `AddSongToPlaylist` 传入空 song_name / singer_name

**文件**: `internal/grpc/user_server.go`

**现状**:
```go
err := s.playlistService.AddSongToPlaylist(
    ctx, req.PlaylistId, req.UserId, req.SongId,
    "",  // songName - proto中没有此字段
    "",  // singerName - proto中没有此字段
)
```

**影响**: 通过 gRPC 调用添加的歌曲在歌单中没有名称信息，离线显示为空白。

**整改方向**: 需在 proto `AddSongToPlaylistRequest` 中添加 `song_name` 和 `singer_name` 字段——**见决策点 D3**。

---

### 问题 11：gRPC PlayHistory 字段不完整

**文件**: `internal/grpc/user_server.go`

**现状**:
```go
// AddPlayHistory: album_cover 传入空字符串（proto 无此字段）
// ListPlayHistory 响应: album_name 字段写 ""（domain 无此字段）
```

**整改方向**: 需更新 proto `AddPlayHistoryRequest` 添加 `album_cover`，domain model 添加 `album_name` 字段——**见决策点 D3**。

---

### 问题 12：`ListPlaylists` gRPC 硬编码 1000 条上限

**文件**: `internal/grpc/user_server.go`

```go
playlists, _, err := s.playlistService.GetUserPlaylists(ctx, req.UserId, 1, 1000)
```

**影响**: 拥有超过 1000 个歌单的用户数据被截断。

**修复**: 改为无限次分页循环拉取全量，或在 proto 中添加分页参数:
```go
page := 1
const batchSize = 100
var all []*domain.UserPlaylist
for {
    batch, _, err := s.playlistService.GetUserPlaylists(ctx, req.UserId, page, batchSize)
    if err != nil { return nil, status.Errorf(codes.Internal, ...) }
    all = append(all, batch...)
    if len(batch) < batchSize { break }
    page++
}
```

---

### 问题 13：`GetPlaylistSongs` 无分页

**文件**: `internal/handler/playlist_handler.go`, `internal/grpc/user_server.go`

**现状**: HTTP 和 gRPC 均一次性返回歌单全部歌曲，无 `limit`/`offset`。

**影响**: 歌单歌曲过多时（数百首）响应体过大，可能引发内存和超时问题。

**整改方向**: HTTP 端添加 `?page=&page_size=` 参数；gRPC 端在 proto 中添加分页字段——**见决策点 D4**（是否需要分页此接口）。

---

## 5. P3 — 代码质量（建议修复）

### 问题 14：CORS 配置无效组合

**文件**: `internal/middleware/auth.go`

```go
c.Writer.Header().Set("Access-Control-Allow-Origin", "*")
c.Writer.Header().Set("Access-Control-Allow-Credentials", "true")
```

`Allow-Origin: *` + `Allow-Credentials: true` 违反 CORS 规范，浏览器会拒绝响应。管理后台以 `http://localhost:5173` 访问时会报错。

**修复**:
```go
// 方案A: 指定允许的来源列表（推荐）
allowedOrigins := map[string]bool{
    "http://localhost:5173": true,
    "https://admin.yourdomain.com": true,
}
origin := c.Request.Header.Get("Origin")
if allowedOrigins[origin] {
    c.Writer.Header().Set("Access-Control-Allow-Origin", origin)
    c.Writer.Header().Set("Access-Control-Allow-Credentials", "true")
}

// 方案B: 去掉 Allow-Credentials 头（如果不需要跨域携带 Cookie）
```

---

### 问题 15：`page_size` 无上限校验

**文件**: 所有 HTTP handlers

```go
pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
// 没有 if pageSize > 100 { pageSize = 100 } 的保护
```

建议统一添加:
```go
if pageSize <= 0 { pageSize = 20 }
if pageSize > 100 { pageSize = 100 }
```

---

### 问题 16：Cron 时区依赖宿主机设置

**文件**: `internal/cron/cron.go`

```go
cron.New(cron.WithLocation(time.Local))
// 容器默认 UTC，"0 2 * * *" = UTC 02:00，可能与预期的本地凌晨2点不符
```

**修复**:
```go
loc, _ := time.LoadLocation("Asia/Shanghai")  // 或通过配置传入
cron.New(cron.WithLocation(loc))
```

---

### 问题 17：清理任务串行遍历，超时风险

**文件**: `internal/service/cleanup_service.go`

`CleanupAllUserHistories` 对每个用户依次执行 `Count` + `Cleanup` 两次数据库操作。若用户量达到万级别，30 分钟超时将不够用。

**改进方向**（不阻碍当前功能，低优先级）: 改用一条聚合 SQL:
```sql
DELETE FROM play_histories
WHERE id IN (
    SELECT id FROM (
        SELECT id,
               ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY played_at DESC) AS rn
        FROM play_histories
    ) ranked
    WHERE rn > 500
);
```

---

### 问题 18：`song_count` 与 `playlist_songs` 可能不一致

**文件**: `cmd/migrations/*.sql`

`playlist_songs` 表定义了 `ON DELETE CASCADE`，当 `user_playlists` 执行硬删除时，关联歌曲会级联删除，但 `song_count` 并不会同步更新（软删除路径不会触发 cascade，此处实际影响有限，但逻辑存在风险）。

**建议**: 在 `playlist_songs` 表引入数据库触发器维护 `song_count`，或在返回时通过 `COUNT` 查询替代存储的计数值。

---

## 6. 需要决策的项目

以下项目存在多种可行方案，需要确认后再实施：

---

### D1：JWT 验证方式

**背景**: user-svc 需要知道请求方的真实 `user_id`。有两种方案:

| 方案 | 说明 | 优点 | 缺点 |
|------|------|------|------|
| **A. 本地解析 JWT** | 从 Consul 读取 `jwt_secret`，user-svc 自行验证签名并解析 `sub`/`user_id` | 零网络延迟，无单点 | JWT secret 需同步到 user-svc |
| **B. gRPC 调用 auth-svc** | 向 `auth-svc` 发送验证请求，由其返回 user_id | 集中验证，token 版本号检查完整 | 每次请求多一跳 gRPC 调用，auth-svc 故障影响 user-svc |

> **建议方案 A**（与当前 proxy-svc 保持一致）。请确认。

---

### D2：sync-svc 事件通知方式

**背景**: 收藏/歌单变更后需通知客户端同步。

| 方案 | 说明 |
|------|------|
| **A. Redis Pub/Sub** | user-svc 在写入成功后 `PUBLISH` 事件到 `listen-stream:sync:<user_id>` 频道，sync-svc 订阅并推送 WebSocket |
| **B. 直接 gRPC 调用 sync-svc** | user-svc 维护 sync-svc 的 gRPC 连接，直接调用推送接口 |

> **建议方案 A**（已有 Redis 基础设施，解耦更好）。请确认。  
> 还需确认：**事件需要携带哪些字段**（只有 ID，还是包含 song_name 等元数据）？

---

### D3：proto 字段扩展

**背景**: gRPC 接口与 domain 模型存在字段缺失。

需决策是否修改 proto 文件：

| 接口 | 缺失字段 | 建议 |
|------|----------|------|
| `AddSongToPlaylistRequest` | `song_name`, `singer_name` | 添加（否则歌单歌曲无元数据） |
| `AddPlayHistoryRequest` | `album_cover` | 添加（否则历史记录无封面） |
| `PlayHistory` (response) | `album_name` | 添加（domain 也需同步添加字段） |

> 请确认是否现在统一修改 proto，还是后续版本处理。

---

### D4：歌单歌曲分页

**背景**: `GetPlaylistSongs` 当前全量返回。

| 方案 | 说明 |
|------|------|
| **A. 不加分页** | 客户端需要完整歌单列表进行本地操作（播放队列、排序），分页会增加复杂度 |
| **B. 加分页** | 避免超大歌单性能问题，客户端按需加载 |

> 请决定歌单是否需要分页。

---

### D5：软删除恢复功能

**背景**: `FavoriteRepository` 和 `PlaylistRepository` 均实现了 `Restore()` 方法，但目前没有任何 HTTP / gRPC 端点暴露此功能。

| 方案 | 说明 |
|------|------|
| **A. 保留但不暴露** | 内部保留，未来可能用于"误删恢复" |
| **B. 前端添加撤销操作** | 删除后在 UI 显示"撤销"按钮，通过 Restore 接口实现 |
| **C. 删除此功能** | 直接硬删除，简化代码 |

> 请决定是否需要暴露 Restore 接口。

---

## 整改优先级建议

```
立即修复（上线前必须）:
  P0-1: JWT 中间件实现真实验证          → middleware/auth.go
  P0-2: ErrUnauthorized 返回 401        → handler/errors.go
  P0-3: 500 响应隐藏原始错误            → handler/errors.go
  P1-4: GetByID pgx.ErrNoRows 处理      → 三个 repo 文件
  P1-5: RemoveSongFromPlaylist 参数修复  → handler/playlist_handler.go
  P1-7: 收藏唯一约束迁移               → 新建迁移文件

第二批（功能完整性）:
  P1-6: UpdatePlaylist 使用指针参数
  P1-8: GetPlaylist 所有权检查
  P2-9: Redis 事件发布（等 D2 决策）
  P2-12: ListPlaylists 修复分页

第三批（与重构方案对齐）:
  P2-10/11: proto 字段扩展（等 D3 决策）
  P3-14: CORS 配置修复
  P3-15: page_size 上限校验
  P3-16: Cron 时区显式配置
```
