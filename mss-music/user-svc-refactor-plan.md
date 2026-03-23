# user-svc 整改实施计划

> **基于**: user-svc-audit.md 审查报告  
> **决策结果**: D1=方案A / D2=方案A（含元数据） / D3=立即修改 / D4=不分页，歌单上限200首 / D5=方案A保留不暴露  
> **日期**: 2026-03-10

---

## 目录

1. [变更总览](#1-变更总览)
2. [阶段一：P0 安全修复](#2-阶段一p0-安全修复)
3. [阶段二：P1 功能缺陷修复](#3-阶段二p1-功能缺陷修复)
4. [阶段三：Proto 字段扩展（D3）](#4-阶段三proto-字段扩展d3)
5. [阶段四：Redis 事件发布（D2）](#5-阶段四redis-事件发布d2)
6. [阶段五：P2/P3 其余修复](#6-阶段五p2p3-其余修复)
7. [执行顺序与依赖关系](#7-执行顺序与依赖关系)

---

## 1. 变更总览

| 阶段 | 文件 | 变更类型 | 说明 |
|------|------|----------|------|
| 一 | `internal/middleware/auth.go` | 重写 | 实现真实 JWT 验证（D1-方案A） |
| 一 | `cmd/main.go` | 修改 | 向中间件传入 jwtSecret + 初始化 Redis 客户端 |
| 一 | `internal/handler/errors.go` | 修改 | 401/403 区分；500 隐藏原始错误 |
| 二 | `internal/repository/favorite_repo.go` | 修改 | `GetByID` 处理 `pgx.ErrNoRows` |
| 二 | `internal/repository/history_repo.go` | 修改 | `GetByID` 处理 `pgx.ErrNoRows` |
| 二 | `internal/repository/playlist_repo.go` | 修改 | `GetByID` 处理 `pgx.ErrNoRows` |
| 二 | `internal/handler/playlist_handler.go` | 修改 | 修复参数名；page_size 上限；传递 userID |
| 二 | `internal/handler/favorite_handler.go` | 修改 | page_size 上限校验 |
| 二 | `internal/handler/history_handler.go` | 修改 | page_size 上限校验 |
| 二 | `internal/service/playlist_service.go` | 修改 | UpdatePlaylist 指针参数；所有权检查；歌单200首上限 |
| 二 | `cmd/migrations/002_fix_favorites_unique.up.sql` | 新建 | 修复 favorites 唯一约束 |
| 二 | `cmd/migrations/002_fix_favorites_unique.down.sql` | 新建 | 回滚迁移 |
| 三 | `shared/proto/user/v1/user.proto` | 修改 | 新增 song_name/singer_name/album_cover 字段 |
| 三 | `shared/proto/user/v1/user.pb.go` | 重新生成 | `protoc` 重新生成 |
| 三 | `internal/domain/history.go` | 修改 | 添加 AlbumName 字段 |
| 三 | `internal/grpc/user_server.go` | 修改 | 同步新增字段；修复 ListPlaylists 分页 |
| 四 | `internal/event/publisher.go` | 新建 | Redis Pub/Sub 事件发布器 |
| 四 | `internal/service/favorite_service.go` | 修改 | 注入 Publisher，写成功后发布事件 |
| 四 | `internal/service/playlist_service.go` | 修改 | 注入 Publisher，写成功后发布事件 |
| 四 | `cmd/main.go` | 修改 | 初始化 Publisher 并注入到 Service |
| 五 | `internal/middleware/auth.go` | 修改 | CORS 白名单替换通配符 |
| 五 | `internal/cron/cron.go` | 修改 | 时区显式指定 `Asia/Shanghai` |
| 五 | `internal/service/cleanup_service.go` | 修改 | 改用单条聚合 SQL |
| 五 | `go.mod` + vendor | 修改 | 添加 `github.com/redis/go-redis/v9` 直接依赖 |

---

## 2. 阶段一：P0 安全修复

### 2.1 JWT 中间件重写（D1-方案A）

**决策**: 从 `svcCfg.JWTSecret`（已由 shared/pkg/config 从 Consul `common/jwt_secret` 读取）获取密钥，使用 `shared/pkg/jwt.Manager` 本地验证 token。

**文件**: `internal/middleware/auth.go`

```go
package middleware

import (
	"fmt"
	"net/http"
	"strings"

	sharedjwt "github.com/xiaoxiao0301/listen-stream-v2/server/shared/pkg/jwt"

	"github.com/gin-gonic/gin"
	"github.com/google/uuid"
)

// JWTAuth 创建 JWT 认证中间件，使用 shared/pkg/jwt.Manager 本地验证。
// jwtSecret 从 Consul KV listen-stream/common/jwt_secret 读取后由 main.go 传入。
func JWTAuth(jwtManager *sharedjwt.Manager) gin.HandlerFunc {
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

		claims, err := jwtManager.ValidateToken(parts[1])
		if err != nil {
			c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid or expired token"})
			c.Abort()
			return
		}

		c.Set("user_id", claims.UserID)
		c.Set("device_id", claims.DeviceID)
		c.Next()
	}
}

// CORS 跨域中间件（见阶段五：白名单化）
func CORS(allowedOrigins []string) gin.HandlerFunc {
	originSet := make(map[string]struct{}, len(allowedOrigins))
	for _, o := range allowedOrigins {
		originSet[o] = struct{}{}
	}
	return func(c *gin.Context) {
		origin := c.Request.Header.Get("Origin")
		if _, ok := originSet[origin]; ok {
			c.Writer.Header().Set("Access-Control-Allow-Origin", origin)
			c.Writer.Header().Set("Access-Control-Allow-Credentials", "true")
		}
		c.Writer.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")
		c.Writer.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
		if c.Request.Method == "OPTIONS" {
			c.AbortWithStatus(http.StatusNoContent)
			return
		}
		c.Next()
	}
}

// RequestID 请求ID中间件
func RequestID() gin.HandlerFunc {
	return func(c *gin.Context) {
		requestID := c.GetHeader("X-Request-ID")
		if requestID == "" {
			requestID = uuid.New().String()
		}
		c.Set("request_id", requestID)
		c.Writer.Header().Set("X-Request-ID", requestID)
		c.Next()
	}
}

func generateRequestID() string {
	return fmt.Sprintf("%s", uuid.New().String())
}
```

**`cmd/main.go` 改动**（只列出修改部分）:

```go
// 在 main() 中，svcCfg 加载完成后：

// 初始化 JWT Manager
jwtManager := sharedjwt.NewManager(&sharedjwt.Config{
    Secret: svcCfg.JWTSecret,
    Issuer: "listen-stream",
})

// 传入 startHTTPServer
httpServer := startHTTPServer(favoriteService, historyService, playlistService, jwtManager)
```

```go
func startHTTPServer(
    favoriteService *service.FavoriteService,
    historyService  *service.PlayHistoryService,
    playlistService *service.PlaylistService,
    jwtManager      *sharedjwt.Manager,
) *http.Server {
    gin.SetMode(gin.ReleaseMode)
    router := gin.Default()

    allowedOrigins := []string{
        "http://localhost:5173",
        "http://localhost:3000",
    }
    router.Use(middleware.CORS(allowedOrigins))
    router.Use(middleware.RequestID())

    router.GET("/health", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"status": "ok"})
    })

    api := router.Group("/api/v1")
    api.Use(middleware.JWTAuth(jwtManager))
    // ... 路由注册保持不变
}
```

---

### 2.2 HTTP 错误码修正

**文件**: `internal/handler/errors.go`

```go
package handler

import (
	"errors"
	"log"
	"net/http"

	"user-svc/internal/domain"

	"github.com/gin-gonic/gin"
)

func handleError(c *gin.Context, err error) {
	switch {
	case errors.Is(err, domain.ErrFavoriteNotFound),
		errors.Is(err, domain.ErrHistoryNotFound),
		errors.Is(err, domain.ErrPlaylistNotFound),
		errors.Is(err, domain.ErrSongNotInPlaylist):
		c.JSON(http.StatusNotFound, gin.H{"error": err.Error()})

	case errors.Is(err, domain.ErrFavoriteAlreadyExists),
		errors.Is(err, domain.ErrPlaylistAlreadyExists),
		errors.Is(err, domain.ErrSongAlreadyInPlaylist):
		c.JSON(http.StatusConflict, gin.H{"error": err.Error()})

	case errors.Is(err, domain.ErrInvalidUserID),
		errors.Is(err, domain.ErrInvalidSongID),
		errors.Is(err, domain.ErrInvalidSongName),
		errors.Is(err, domain.ErrInvalidDuration),
		errors.Is(err, domain.ErrInvalidPlaylistID),
		errors.Is(err, domain.ErrInvalidPlaylistName),
		errors.Is(err, domain.ErrPlaylistNameTooLong),
		errors.Is(err, domain.ErrPlaylistDescriptionTooLong),
		errors.Is(err, domain.ErrInvalidPosition),
		errors.Is(err, domain.ErrPlaylistFull): // 新增：歌单已满
		c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})

	// 401: 身份未验证（token 失效/所有者不匹配 → 客户端应刷新 token 或重新登录）
	case errors.Is(err, domain.ErrUnauthorized):
		c.JSON(http.StatusUnauthorized, gin.H{"error": "unauthorized"})

	// 403: 身份已验证但无权访问（访问他人资源）
	case errors.Is(err, domain.ErrForbidden):
		c.JSON(http.StatusForbidden, gin.H{"error": "forbidden"})

	default:
		// 记录原始错误，不向客户端泄露内部细节
		log.Printf("[ERROR] request_id=%s internal error: %v",
			c.GetString("request_id"), err)
		c.JSON(http.StatusInternalServerError, gin.H{"error": "internal server error"})
	}
}
```

**`internal/domain/errors.go` 新增错误**:

```go
// 歌单歌曲上限（D4 决策：每歌单最多 200 首）
ErrPlaylistFull = errors.New("playlist is full (max 200 songs)")
```

---

## 3. 阶段二：P1 功能缺陷修复

### 3.1 Repository：`GetByID` 统一处理 `pgx.ErrNoRows`

三个文件同样的修改模式，以 `favorite_repo.go` 为例：

**文件**: `internal/repository/favorite_repo.go`

```go
import (
    "context"
    "errors"
    "time"

    "user-svc/internal/domain"

    "github.com/jackc/pgx/v5"
    "github.com/jackc/pgx/v5/pgxpool"
)

func (r *FavoriteRepositoryImpl) GetByID(ctx context.Context, id string) (*domain.Favorite, error) {
    query := `
        SELECT id, user_id, song_id, song_name, singer_name, deleted_at, created_at
        FROM favorites
        WHERE id = $1 AND deleted_at IS NULL
    `
    var favorite domain.Favorite
    err := r.db.QueryRow(ctx, query, id).Scan(
        &favorite.ID, &favorite.UserID, &favorite.SongID,
        &favorite.SongName, &favorite.SingerName,
        &favorite.DeletedAt, &favorite.CreatedAt,
    )
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return nil, nil  // Service 层的 nil 检查可以正确触发 ErrXxxNotFound
        }
        return nil, err
    }
    return &favorite, nil
}
```

同样修改：
- `history_repo.go` → `GetByID`
- `playlist_repo.go` → `GetByID`

---

### 3.2 修复 `RemoveSongFromPlaylist` 路由参数

**文件**: `internal/handler/playlist_handler.go`

```go
func (h *PlaylistHandler) RemoveSongFromPlaylist(c *gin.Context) {
    userID := c.GetString("user_id")
    playlistID := c.Param("id")        // 修复：原为 "playlist_id"，路由注册使用 :id
    songID := c.Param("song_id")

    if err := h.service.RemoveSongFromPlaylist(c.Request.Context(), playlistID, userID, songID); err != nil {
        handleError(c, err)
        return
    }
    c.JSON(http.StatusOK, gin.H{"message": "removed successfully"})
}
```

---

### 3.3 `page_size` 上限校验（所有 Handler 统一）

在三个 handler 文件中，所有分页参数解析后添加：

```go
page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
pageSize, _ := strconv.Atoi(c.DefaultQuery("page_size", "20"))
if page < 1 {
    page = 1
}
if pageSize <= 0 {
    pageSize = 20
}
if pageSize > 100 {
    pageSize = 100
}
```

涉及文件：`favorite_handler.go`、`history_handler.go`、`playlist_handler.go`。

---

### 3.4 `UpdatePlaylist` 使用指针参数（PATCH 语义）

**文件**: `internal/handler/playlist_handler.go`

```go
func (h *PlaylistHandler) UpdatePlaylist(c *gin.Context) {
    userID := c.GetString("user_id")
    playlistID := c.Param("id")

    var req struct {
        Name        *string `json:"name"`
        Description *string `json:"description"`
        CoverURL    *string `json:"cover_url"`
        IsPublic    *bool   `json:"is_public"`
    }

    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }

    playlist, err := h.service.UpdatePlaylist(
        c.Request.Context(), playlistID, userID,
        req.Name, req.Description, req.CoverURL, req.IsPublic,
    )
    if err != nil {
        handleError(c, err)
        return
    }
    c.JSON(http.StatusOK, playlist)
}
```

**文件**: `internal/service/playlist_service.go`

```go
func (s *PlaylistService) UpdatePlaylist(
    ctx context.Context,
    playlistID, userID string,
    name, description, coverURL *string,
    isPublic *bool,
) (*domain.UserPlaylist, error) {
    playlist, err := s.playlistRepo.GetByID(ctx, playlistID)
    if err != nil {
        return nil, err
    }
    if playlist == nil {
        return nil, domain.ErrPlaylistNotFound
    }
    if playlist.UserID != userID {
        return nil, domain.ErrUnauthorized
    }

    if name != nil && *name != "" {
        if err := domain.ValidatePlaylistName(*name); err != nil {
            return nil, err
        }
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
    playlist.UpdatedAt = time.Now()

    if err := s.playlistRepo.Update(ctx, playlist); err != nil {
        return nil, err
    }
    return playlist, nil
}
```

---

### 3.5 私密歌单所有权检查 + 歌单 200 首上限（D4）

**文件**: `internal/service/playlist_service.go`

```go
// GetPlaylist 获取歌单详情（含私密访问控制）
// requesterUserID 为空字符串时表示 gRPC 内部调用，跳过私密检查（需调用方保证授权）
func (s *PlaylistService) GetPlaylist(ctx context.Context, playlistID, requesterUserID string) (*domain.UserPlaylist, error) {
    playlist, err := s.playlistRepo.GetByID(ctx, playlistID)
    if err != nil {
        return nil, err
    }
    if playlist == nil {
        return nil, domain.ErrPlaylistNotFound
    }
    if requesterUserID != "" && !playlist.IsPublic && playlist.UserID != requesterUserID {
        return nil, domain.ErrForbidden
    }
    return playlist, nil
}

// GetPlaylistSongs 获取歌单歌曲（含私密访问控制，D4：不分页）
func (s *PlaylistService) GetPlaylistSongs(ctx context.Context, playlistID, requesterUserID string) ([]*domain.PlaylistSong, error) {
    // 先做所有权检查
    if _, err := s.GetPlaylist(ctx, playlistID, requesterUserID); err != nil {
        return nil, err
    }
    return s.playlistSongRepo.List(ctx, playlistID)
}

// AddSongToPlaylist 添加歌曲（含 200 首上限）
func (s *PlaylistService) AddSongToPlaylist(ctx context.Context, playlistID, userID, songID, songName, singerName string) error {
    playlist, err := s.playlistRepo.GetByID(ctx, playlistID)
    if err != nil {
        return err
    }
    if playlist == nil {
        return domain.ErrPlaylistNotFound
    }
    if playlist.UserID != userID {
        return domain.ErrUnauthorized
    }

    // D4 决策：歌单上限 200 首
    if playlist.SongCount >= 200 {
        return domain.ErrPlaylistFull
    }

    exists, err := s.playlistSongRepo.Exists(ctx, playlistID, songID)
    if err != nil {
        return err
    }
    if exists {
        return domain.ErrSongAlreadyInPlaylist
    }

    maxPos, err := s.playlistSongRepo.GetMaxPosition(ctx, playlistID)
    if err != nil {
        return err
    }

    playlistSong := &domain.PlaylistSong{
        PlaylistID: playlistID,
        SongID:     songID,
        SongName:   songName,
        SingerName: singerName,
        Position:   maxPos + 1,
        AddedAt:    time.Now(),
    }

    if err := s.playlistSongRepo.Add(ctx, playlistSong); err != nil {
        return err
    }
    return s.playlistRepo.IncrementSongCount(ctx, playlistID)
}
```

Handler 层同步更新——`GetPlaylist` 和 `GetPlaylistSongs` 均传入 `userID`:

```go
func (h *PlaylistHandler) GetPlaylist(c *gin.Context) {
    userID := c.GetString("user_id")
    playlistID := c.Param("id")

    playlist, err := h.service.GetPlaylist(c.Request.Context(), playlistID, userID)
    if err != nil {
        handleError(c, err)
        return
    }
    c.JSON(http.StatusOK, playlist)
}

func (h *PlaylistHandler) GetPlaylistSongs(c *gin.Context) {
    userID := c.GetString("user_id")
    playlistID := c.Param("id")

    songs, err := h.service.GetPlaylistSongs(c.Request.Context(), playlistID, userID)
    if err != nil {
        handleError(c, err)
        return
    }
    c.JSON(http.StatusOK, gin.H{"data": songs})
}
```

---

### 3.6 迁移文件：修复 favorites 唯一约束

**新建文件**: `cmd/migrations/002_fix_favorites_unique.up.sql`

```sql
-- 删除依赖 NULL 语义的旧 UNIQUE 约束（PostgreSQL NULL != NULL，导致允许重复活跃收藏）
ALTER TABLE favorites
    DROP CONSTRAINT IF EXISTS favorites_user_id_song_id_deleted_at_key;

-- 添加部分唯一索引：仅对活跃行（deleted_at IS NULL）约束唯一性
CREATE UNIQUE INDEX idx_favorites_active_unique
    ON favorites(user_id, song_id)
    WHERE deleted_at IS NULL;
```

**新建文件**: `cmd/migrations/002_fix_favorites_unique.down.sql`

```sql
DROP INDEX IF EXISTS idx_favorites_active_unique;

ALTER TABLE favorites
    ADD CONSTRAINT favorites_user_id_song_id_deleted_at_key
    UNIQUE (user_id, song_id, deleted_at);
```

---

## 4. 阶段三：Proto 字段扩展（D3）

### 4.1 proto 修改内容

**文件**: `shared/proto/user/v1/user.proto`

**变更 1：`AddSongToPlaylistRequest` 新增元数据字段**

```protobuf
message AddSongToPlaylistRequest {
  string user_id    = 1;
  string playlist_id = 2;
  string song_id    = 3;
  int32  position   = 4;           // 现有字段保留
  string song_name   = 5;          // 新增：歌曲名（冗余存储）
  string singer_name = 6;          // 新增：歌手名（冗余存储）
}
```

**变更 2：`PlaylistSong` 消息新增元数据字段**

```protobuf
message PlaylistSong {
  string playlist_id = 1;
  string song_id     = 2;
  int32  position    = 3;
  google.protobuf.Timestamp added_at = 4;
  string song_name   = 5;          // 新增：歌曲名
  string singer_name = 6;          // 新增：歌手名
}
```

**变更 3：`AddPlayHistoryRequest` 新增 `album_cover`**

```protobuf
message AddPlayHistoryRequest {
  string user_id     = 1;
  string song_id     = 2;
  string song_name   = 3;
  string artist_name = 4;
  string album_name  = 5;          // 现有字段
  int32  duration    = 6;          // 现有字段
  string album_cover = 7;          // 新增：专辑封面 URL
}
```

### 4.2 重新生成 pb.go

```bash
# 在 server/shared/ 目录执行
cd server/shared

protoc \
  --go_out=. --go_opt=paths=source_relative \
  --go-grpc_out=. --go-grpc_opt=paths=source_relative \
  proto/user/v1/user.proto

# 同步 vendor 目录
cd ../services/user-svc && go mod vendor
cd ../proxy-svc && go mod vendor
```

### 4.3 Domain 模型同步

**文件**: `internal/domain/history.go`

```go
type PlayHistory struct {
    ID         string    `json:"id"`
    UserID     string    `json:"user_id"`
    SongID     string    `json:"song_id"`
    SongName   string    `json:"song_name"`
    SingerName string    `json:"singer_name"`
    AlbumName  string    `json:"album_name"`   // 新增：与 proto PlayHistory.album_name 对齐
    AlbumCover string    `json:"album_cover"`
    Duration   int       `json:"duration"`
    PlayedAt   time.Time `json:"played_at"`
    CreatedAt  time.Time `json:"created_at"`
}
```

**SQL 迁移**（`AlbumName` 需同步到 `play_histories` 表）:

**新建文件**: `cmd/migrations/003_add_album_name_to_history.up.sql`

```sql
ALTER TABLE play_histories
    ADD COLUMN IF NOT EXISTS album_name VARCHAR(500) NOT NULL DEFAULT '';
```

**新建文件**: `cmd/migrations/003_add_album_name_to_history.down.sql`

```sql
ALTER TABLE play_histories DROP COLUMN IF EXISTS album_name;
```

同步更新 `history_repo.go` 的 `Create`、`GetByID`、`ListByUser` 的 SQL 和 Scan 调用，加入 `album_name` 列。

### 4.4 gRPC Server 同步新增字段

**文件**: `internal/grpc/user_server.go`

**`AddPlayHistory` 更新**:

```go
func (s *UserServer) AddPlayHistory(ctx context.Context, req *userv1.AddPlayHistoryRequest) (*userv1.AddPlayHistoryResponse, error) {
    history, err := s.historyService.AddHistory(
        ctx,
        req.UserId, req.SongId, req.SongName,
        req.ArtistName, req.AlbumName,
        req.AlbumCover,  // 新增字段
        int(req.Duration),
    )
    // ...
}
```

同步修改 `AddHistory` Service 方法签名，加入 `albumName` 参数。

**`ListPlayHistory` 更新**（`AlbumName` 回填）:

```go
pbHistories = append(pbHistories, &userv1.PlayHistory{
    Id:         h.ID,
    UserId:     h.UserID,
    SongId:     h.SongID,
    SongName:   h.SongName,
    ArtistName: h.SingerName,
    AlbumName:  h.AlbumName,   // 现在有值了
    Duration:   int32(h.Duration),
    PlayedAt:   timestamppb.New(h.PlayedAt),
})
```

**`AddSongToPlaylist` 更新**:

```go
err := s.playlistService.AddSongToPlaylist(
    ctx,
    req.PlaylistId, req.UserId, req.SongId,
    req.SongName,    // 原本为 ""，现在来自 proto
    req.SingerName,  // 原本为 ""，现在来自 proto
)
```

**`GetPlaylistSongs` 更新**（回填 song_name / singer_name）:

```go
for _, s := range songs {
    pbSongs = append(pbSongs, &userv1.PlaylistSong{
        PlaylistId: s.PlaylistID,
        SongId:     s.SongID,
        Position:   int32(s.Position),
        AddedAt:    timestamppb.New(s.AddedAt),
        SongName:   s.SongName,    // 新增
        SingerName: s.SingerName,  // 新增
    })
}
```

**`ListPlaylists` 修复硬编码 1000 上限**:

```go
func (s *UserServer) ListPlaylists(ctx context.Context, req *userv1.ListPlaylistsRequest) (*userv1.ListPlaylistsResponse, error) {
    const batchSize = 100
    var all []*domain.UserPlaylist

    for page := 1; ; page++ {
        batch, _, err := s.playlistService.GetUserPlaylists(ctx, req.UserId, page, batchSize)
        if err != nil {
            return nil, status.Errorf(codes.Internal, "failed to list playlists: %v", err)
        }
        all = append(all, batch...)
        if len(batch) < batchSize {
            break
        }
    }

    pbPlaylists := make([]*userv1.Playlist, 0, len(all))
    for _, p := range all {
        pbPlaylists = append(pbPlaylists, domainPlaylistToProto(p))
    }
    return &userv1.ListPlaylistsResponse{Playlists: pbPlaylists}, nil
}
```

**`GetPlaylistSongs` gRPC 传入 `userID`**（内部调用跳过私密检查）:

```go
// gRPC 是内部 RPC，user_id 已在调用方验证，传入空字符串绕过所有权检查
songs, err := s.playlistService.GetPlaylistSongs(ctx, req.PlaylistId, "")
```

---

## 5. 阶段四：Redis 事件发布（D2）

### 5.1 事件格式约定

**频道**:
- 主频道: `ls:pubsub:sync:user:{user_id}`（与 `shared/pkg/redis.SyncEventChannel(userID)` 一致）
- 兼容频道: `sync:user:{user_id}`（阶段性保留，便于 sync-svc 平滑迁移）

**消息格式**（JSON 字符串）:

```json
{
    "id": "evt-uuid",
    "type": "favorite.added",
  "event_type": "favorite.added",
  "user_id": "u-xxx",
    "instance_id": "user-svc-1",
  "timestamp": "2026-03-10T12:00:00Z",
  "data": {
    "favorite_id": "f-xxx",
    "song_id": "abc123",
    "song_name": "起风了",
    "singer_name": "买辣椒也用券"
  }
}
```

**支持的 event_type / type**:

| event_type | 触发时机 | data 字段 |
|------------|----------|-----------|
| `favorite.added` | 收藏成功 | `favorite_id`, `song_id`, `song_name`, `singer_name` |
| `favorite.removed` | 取消收藏 | `favorite_id`, `song_id` |
| `playlist.song.added` | 歌单添加歌曲 | `playlist_id`, `song_id`, `song_name`, `singer_name`, `song_count` |
| `playlist.song.removed` | 歌单移除歌曲 | `playlist_id`, `song_id`, `song_count` |
| `playlist.updated` | 歌单元数据变更 | `playlist_id`, `name`, `is_public` |
| `playlist.deleted` | 歌单删除 | `playlist_id` |

### 5.2 Publisher 实现

**新建文件**: `internal/event/publisher.go`

```go
package event

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"time"

	sharedredis "github.com/xiaoxiao0301/listen-stream-v2/server/shared/pkg/redis"
)

// SyncEvent 同步事件结构
type SyncEvent struct {
    ID        string                 `json:"id"`
    Type      string                 `json:"type"`
	EventType string                 `json:"event_type"`
	UserID    string                 `json:"user_id"`
    InstanceID string                `json:"instance_id,omitempty"`
	Timestamp time.Time              `json:"timestamp"`
	Data      map[string]interface{} `json:"data"`
}

// Publisher 负责向 Redis Pub/Sub 发布用户同步事件
type Publisher struct {
	redisClient *sharedredis.Client
}

// NewPublisher 创建事件发布器
func NewPublisher(redisClient *sharedredis.Client) *Publisher {
	return &Publisher{redisClient: redisClient}
}

// Publish 发布同步事件
func (p *Publisher) Publish(ctx context.Context, userID, eventType string, data map[string]interface{}) {
	event := SyncEvent{
		EventType: eventType,
		UserID:    userID,
		Timestamp: time.Now().UTC(),
		Data:      data,
	}

	payload, err := json.Marshal(event)
	if err != nil {
		log.Printf("[event] failed to marshal event %s for user %s: %v", eventType, userID, err)
		return
	}

	channel := sharedredis.SyncEventChannel(userID)
	if err := p.redisClient.Publish(ctx, channel, string(payload)); err != nil {
		// 事件发布失败不影响主流程，仅记录日志
		log.Printf("[event] failed to publish %s to channel %s: %v", eventType, channel, err)
	}
}

// FavoriteAdded 收藏添加事件
func (p *Publisher) FavoriteAdded(ctx context.Context, userID, favoriteID, songID, songName, singerName string) {
	p.Publish(ctx, userID, "favorite.added", map[string]interface{}{
		"favorite_id": favoriteID,
		"song_id":     songID,
		"song_name":   songName,
		"singer_name": singerName,
	})
}

// FavoriteRemoved 收藏移除事件
func (p *Publisher) FavoriteRemoved(ctx context.Context, userID, favoriteID, songID string) {
	p.Publish(ctx, userID, "favorite.removed", map[string]interface{}{
		"favorite_id": favoriteID,
		"song_id":     songID,
	})
}

// PlaylistSongAdded 歌单添加歌曲事件
func (p *Publisher) PlaylistSongAdded(ctx context.Context, userID, playlistID, songID, songName, singerName string, songCount int) {
    p.Publish(ctx, userID, "playlist.song.added", map[string]interface{}{
		"playlist_id": playlistID,
		"song_id":     songID,
		"song_name":   songName,
		"singer_name": singerName,
		"song_count":  songCount,
	})
}

// PlaylistSongRemoved 歌单移除歌曲事件
func (p *Publisher) PlaylistSongRemoved(ctx context.Context, userID, playlistID, songID string, songCount int) {
    p.Publish(ctx, userID, "playlist.song.removed", map[string]interface{}{
		"playlist_id": playlistID,
		"song_id":     songID,
		"song_count":  songCount,
	})
}

// PlaylistUpdated 歌单元数据更新事件
func (p *Publisher) PlaylistUpdated(ctx context.Context, userID, playlistID, name string, isPublic bool) {
	p.Publish(ctx, userID, "playlist.updated", map[string]interface{}{
		"playlist_id": playlistID,
		"name":        name,
		"is_public":   isPublic,
	})
}

// PlaylistDeleted 歌单删除事件
func (p *Publisher) PlaylistDeleted(ctx context.Context, userID, playlistID string) {
	p.Publish(ctx, userID, "playlist.deleted", map[string]interface{}{
		"playlist_id": playlistID,
	})
}

// Ensure fmt is used (example usage)
var _ = fmt.Sprintf
```

### 5.3 Service 层注入 Publisher

**文件**: `internal/service/favorite_service.go`

```go
type FavoriteService struct {
    repo      repository.FavoriteRepository
    publisher *event.Publisher // 新增
}

func NewFavoriteService(repo repository.FavoriteRepository, publisher *event.Publisher) *FavoriteService {
    return &FavoriteService{repo: repo, publisher: publisher}
}

func (s *FavoriteService) AddFavorite(ctx context.Context, userID, songID, songName, singerName string) (*domain.Favorite, error) {
    // ... 已有逻辑 ...
    if err := s.repo.Create(ctx, favorite); err != nil {
        return nil, err
    }

    // 写入成功后异步发布事件（不阻塞主流程）
    if s.publisher != nil {
        s.publisher.FavoriteAdded(ctx, userID, favorite.ID, songID, songName, singerName)
    }
    return favorite, nil
}

func (s *FavoriteService) RemoveFavorite(ctx context.Context, userID, favoriteID string) error {
    favorite, err := s.repo.GetByID(ctx, favoriteID)
    if err != nil {
        return err
    }
    if favorite == nil {
        return domain.ErrFavoriteNotFound
    }
    if favorite.UserID != userID {
        return domain.ErrUnauthorized
    }
    if err := s.repo.SoftDelete(ctx, favoriteID); err != nil {
        return err
    }

    if s.publisher != nil {
        s.publisher.FavoriteRemoved(ctx, userID, favoriteID, favorite.SongID)
    }
    return nil
}
```

**文件**: `internal/service/playlist_service.go`（增量变更）

```go
type PlaylistService struct {
    playlistRepo     repository.PlaylistRepository
    playlistSongRepo repository.PlaylistSongRepository
    publisher        *event.Publisher // 新增
}

func NewPlaylistService(
    playlistRepo repository.PlaylistRepository,
    playlistSongRepo repository.PlaylistSongRepository,
    publisher *event.Publisher,
) *PlaylistService {
    return &PlaylistService{
        playlistRepo:     playlistRepo,
        playlistSongRepo: playlistSongRepo,
        publisher:        publisher,
    }
}

// AddSongToPlaylist: 在 IncrementSongCount 成功后追加：
if s.publisher != nil {
    updatedPlaylist, _ := s.playlistRepo.GetByID(ctx, playlistID)
    count := 0
    if updatedPlaylist != nil {
        count = updatedPlaylist.SongCount
    }
    s.publisher.PlaylistSongAdded(ctx, playlist.UserID, playlistID, songID, songName, singerName, count)
}

// RemoveSongFromPlaylist: 在 DecrementSongCount 成功后追加：
if s.publisher != nil {
    updatedPlaylist, _ := s.playlistRepo.GetByID(ctx, playlistID)
    count := 0
    if updatedPlaylist != nil {
        count = updatedPlaylist.SongCount
    }
    s.publisher.PlaylistSongRemoved(ctx, playlist.UserID, playlistID, songID, count)
}

// UpdatePlaylist: 在 playlistRepo.Update 成功后追加：
if s.publisher != nil {
    s.publisher.PlaylistUpdated(ctx, playlist.UserID, playlistID, playlist.Name, playlist.IsPublic)
}

// DeletePlaylist: 在 SoftDelete 成功后追加：
if s.publisher != nil {
    s.publisher.PlaylistDeleted(ctx, playlist.UserID, playlistID)
}
```

### 5.4 main.go 初始化 Redis + Publisher

**文件**: `cmd/main.go`

```go
import (
    sharedredis "github.com/xiaoxiao0301/listen-stream-v2/server/shared/pkg/redis"
    "user-svc/internal/event"
)

// 在 main() 中，db 初始化之后：

// 初始化 Redis 客户端
redisClient, err := sharedredis.NewClient(&sharedredis.Config{
    Addr:     svcCfg.RedisAddr(),
    Password: svcCfg.RedisPassword,
    DB:       svcCfg.RedisDB,
})
if err != nil {
    log.Printf("Warning: failed to connect to Redis, sync events will be disabled: %v", err)
    redisClient = nil
}

// 初始化事件发布器（Redis 不可用时 publisher 仍可创建，内部有 nil 保护）
var publisher *event.Publisher
if redisClient != nil {
    publisher = event.NewPublisher(redisClient)
}

// initServices 传入 publisher
favoriteService, historyService, playlistService, cleanupService := initServices(db, publisher)
```

```go
func initServices(db *pgxpool.Pool, publisher *event.Publisher) (...) {
    favoriteRepo := repository.NewFavoriteRepository(db)
    historyRepo  := repository.NewPlayHistoryRepository(db)
    playlistRepo := repository.NewPlaylistRepository(db)
    playlistSongRepo := repository.NewPlaylistSongRepository(db)

    favoriteService := service.NewFavoriteService(favoriteRepo, publisher)
    historyService  := service.NewPlayHistoryService(historyRepo)
    playlistService := service.NewPlaylistService(playlistRepo, playlistSongRepo, publisher)
    cleanupService  := service.NewCleanupService(historyRepo)

    return favoriteService, historyService, playlistService, cleanupService
}
```

### 5.5 go.mod 依赖更新

`go-redis/v9` 目前通过 shared 模块间接使用，需要在 user-svc 中也作为直接依赖声明：

```bash
cd server/services/user-svc
go get github.com/redis/go-redis/v9
go mod vendor
```

---

## 6. 阶段五：P2/P3 其余修复

### 6.1 Cron 时区显式配置

**文件**: `internal/cron/cron.go`

```go
func NewCronManager(cleanupService *service.CleanupService) *CronManager {
    loc, err := time.LoadLocation("Asia/Shanghai")
    if err != nil {
        log.Printf("Warning: failed to load Asia/Shanghai timezone, using UTC: %v", err)
        loc = time.UTC
    }
    return &CronManager{
        cron:           cron.New(cron.WithLocation(loc)),
        cleanupService: cleanupService,
    }
}
```

### 6.2 CleanupService 改用聚合 SQL

**文件**: `internal/service/cleanup_service.go`

```go
// CleanupAllUserHistories 使用单条 SQL 完成全量清理，避免逐用户遍历导致超时
func (s *CleanupService) CleanupAllUserHistories(ctx context.Context) error {
    log.Println("Starting cleanup of all user play histories...")
    startTime := time.Now()

    if err := s.historyRepo.CleanupAll(ctx, MaxHistoryCount); err != nil {
        log.Printf("Cleanup failed: %v", err)
        return err
    }

    log.Printf("Cleanup completed in %v", time.Since(startTime))
    return nil
}
```

**新增 Repository 接口方法** (`internal/repository/repository.go`):

```go
// PlayHistoryRepository 新增：
CleanupAll(ctx context.Context, keepPerUser int) error
```

**新增 Repository 实现** (`internal/repository/history_repo.go`):

```go
// CleanupAll 使用窗口函数批量清理所有超限用户的历史记录
func (r *PlayHistoryRepositoryImpl) CleanupAll(ctx context.Context, keepPerUser int) error {
    query := `
        DELETE FROM play_histories
        WHERE id IN (
            SELECT id FROM (
                SELECT id,
                       ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY played_at DESC) AS rn
                FROM play_histories
            ) ranked
            WHERE rn > $1
        )
    `
    result, err := r.db.Exec(ctx, query, keepPerUser)
    if err != nil {
        return err
    }
    log.Printf("[cleanup] deleted %d oversized history records", result.RowsAffected())
    return nil
}
```

---

## 7. 执行顺序与依赖关系

```
阶段一 (P0 安全修复)
  └── 无外部依赖，可立即执行
       ├── middleware/auth.go 重写
       └── handler/errors.go 修正

阶段二 (P1 功能修复)
  └── 依赖阶段一（JWT 已能正确提取 user_id）
       ├── repository 三个文件处理 pgx.ErrNoRows
       ├── handler/playlist_handler.go 修复参数名 + page_size
       ├── service/playlist_service.go UpdatePlaylist 指针参数
       ├── service/playlist_service.go GetPlaylist/GetPlaylistSongs 所有权检查
       ├── service/playlist_service.go AddSongToPlaylist 200首上限 + 新增 ErrPlaylistFull
       └── 迁移文件 002_fix_favorites_unique

阶段三 (Proto 字段扩展)
  └── 独立于前两阶段，可并行执行
       ├── user.proto 修改
       ├── protoc 重新生成 pb.go
       ├── domain/history.go 添加 AlbumName
       ├── history_repo.go / history_service.go 签名更新
       ├── grpc/user_server.go 同步字段
       └── 迁移文件 003_add_album_name_to_history

阶段四 (Redis 事件发布)
  └── 依赖阶段二（service 方法逻辑稳定后注入 publisher）
       ├── go.mod 添加 go-redis/v9 直接依赖
       ├── internal/event/publisher.go 新建
       ├── service/favorite_service.go 注入 publisher
       ├── service/playlist_service.go 注入 publisher
       └── cmd/main.go 初始化 Redis + Publisher

阶段五 (P2/P3 收尾)
  └── 可在阶段一完成后随时执行
       ├── cron/cron.go 时区
       ├── service/cleanup_service.go 聚合 SQL
       └── repository/history_repo.go CleanupAll
```

---

## 附：不实施的项目说明

| 项目 | 说明 |
|------|------|
| P3-18 song_count 触发器 | 软删除不触发 CASCADE，实际影响极小；`song_count` 当前由应用层维护足够可靠，暂不引入 DB 触发器增加复杂度 |
| D5 Restore 接口 | 保留 `Restore()` 方法但不暴露端点（方案A）；`FavoriteRepository.Restore` 保留供未来使用 |
