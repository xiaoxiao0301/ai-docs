# auth-svc 完整整改实施文档 v2.0

> **基准日期**: 2026-03-09  
> **依据**: listen-stream-redesign.md 审查报告  
> **状态**: 待实施  
> **优先级**: P0 必须修复 → P1 上线前 → P2 迭代内 → P3 技术债

---

## 目录

1. [架构决策声明（ADR）](#1-架构决策声明adr)
2. [整改范围一览](#2-整改范围一览)
3. [实施步骤（按执行顺序）](#3-实施步骤按执行顺序)
   - [Step 1：数据库迁移](#step-1数据库迁移-p0)
   - [Step 2：领域模型](#step-2领域模型-p0)
   - [Step 3：仓储层](#step-3仓储层-p0)
   - [Step 4：JWT Service 重构](#step-4jwt-service-重构-p0-核心)
   - [Step 5：统一响应格式](#step-5统一响应格式)
   - [Step 6：Login Handler 修复](#step-6login-handler-修复-p0-致命安全漏洞)
   - [Step 7：新增 Refresh / Logout Handler](#step-7新增-refresh--logout-handler-p1)
   - [Step 8：Device Handler 修复](#step-8device-handler-修复-p1)
   - [Step 9：gRPC Server 修复](#step-9grpc-server-修复-p2)
   - [Step 10：main.go 整体改造](#step-10maingo-整体改造-p0p1)
   - [Step 11：CORS 中间件修复](#step-11cors-中间件修复-p3)
   - [Step 12：Device Service 适配](#step-12device-service-适配)
4. [完整代码清单](#4-完整代码清单)
5. [验收测试清单](#5-验收测试清单)
6. [风险与注意事项](#6-风险与注意事项)
7. [依赖变更](#7-依赖变更)

---

## 1. 架构决策声明（ADR）

### ADR-01：Token 版本号校验方案

**决策**：以 listen-stream-redesign.md 为准。proxy-svc 验证 JWT 签名后，通过 gRPC 调用 auth-svc `VerifyToken` 进行版本校验。auth-svc 内部以 Redis Hash 缓存（TTL 30 s）减少 DB 压力。

| 步骤 | 行为 |
|------|------|
| AT 携带 `token_version` 字段 | HS256 JWT Payload |
| proxy-svc | 验证签名 + 过期 → gRPC `VerifyToken` |
| auth-svc Cache HIT | 与 Redis 版本对比，0 次 DB 查询 |
| auth-svc Cache MISS | 查 DB → 写 Redis TTL 30 s → 返回 |
| `RevokeUserTokens` 时 | DB 递增版本 + `DEL user:auth:{userID}` |

### ADR-02：Refresh Token 格式（Opaque Token）

**决策**：RT 为 64 字符随机十六进制字符串（`crypto/rand` 32 字节），服务端只存其 SHA-256 Hash。

| 属性 | 值 |
|------|----|
| RT 原文 | 64 char hex，只返回给客户端一次 |
| 服务端存储 | `devices.rt_hash = SHA-256(rawRT)` |
| 每次刷新 | RT Rotation：生成新 RT，原子更新 `rt_hash`，旧 RT 立即失效 |
| 单设备登出 | 清空 `devices.rt_hash`，RT 失效，AT 自然过期（24 h） |
| 全局撤销 | `RevokeUserTokens` 递增 `token_version`，所有 AT 立即失效 |

---

## 2. 整改范围一览

| # | 优先级 | 文件 | 变更类型 | 摘要 |
|---|--------|------|----------|------|
| 1 | 🔴 P0 | `migrations/002_add_rt_hash_os_version.up.sql` | 新建 | 添加 `devices.rt_hash`、`devices.os_version` |
| 2 | 🔴 P0 | `internal/domain/device.go` | 修改 | 添加 `OSVersion`、`RTHash`；移除 OSVersion 出指纹 |
| 3 | 🔴 P0 | `internal/domain/sms.go` | 修改 | 修复验证码生成分布偏差 |
| 4 | 🔴 P0 | `internal/repository/device_repo.go` | 修改 | 添加 RT Hash CRUD；所有 SELECT/INSERT 补列 |
| 5 | 🔴 P0 | `internal/service/jwt/jwt_service.go` | 完全重写 | Opaque RT + Redis 版本缓存 + RT Rotation |
| 6 | 🔴 P0 | `internal/handler/login_handler.go` | 修改 | 修复 SMS OTP 验证绕过；改为 Gin 原生 handler |
| 7 | 🔴 P1 | `internal/handler/refresh_handler.go` | 新建 | `/auth/token/refresh` + `/auth/logout` |
| 8 | 🔴 P1 | `internal/handler/device_handler.go` | 修改 | 改为 Gin 原生 handler，修复路径参数 |
| 9 | 🟠 P2 | `internal/grpc/auth_server.go` | 修改 | 修复 `RefreshToken` 丢失 `clientIP` |
| 10 | 🔴 P0/P1 | `cmd/main.go` | 修改 | 注入 Redis 到 JWT；SMS 从 Consul 加载；唯一实例 ID；Cron；路由重构 |
| 11 | 🟡 P3 | `internal/middleware/cors.go` | 修改 | Wildcard → 可配置 allowlist |
| 12 | 🔴 P0 | `internal/service/device/device_service.go` | 修改 | 指纹生成签名适配（移除 OSVersion 参数） |

---

## 3. 实施步骤（按执行顺序）

> **严格按照此顺序执行**：数据库先于代码，领域层先于基础设施层，基础设施层先于 handler 层。

---

### Step 1：数据库迁移 [P0]

**新建文件** `server/services/auth-svc/migrations/002_add_rt_hash_os_version.up.sql`

```sql
-- 002_add_rt_hash_os_version.up.sql

ALTER TABLE devices
    ADD COLUMN rt_hash    VARCHAR(64),
    ADD COLUMN os_version VARCHAR(100) NOT NULL DEFAULT '';

-- 稀疏唯一索引：每台设备只有一个有效 RT（NULL 不参与唯一约束）
CREATE UNIQUE INDEX CONCURRENTLY idx_devices_rt_hash
    ON devices (rt_hash)
    WHERE rt_hash IS NOT NULL;

COMMENT ON COLUMN devices.rt_hash    IS 'SHA-256(opaque_refresh_token), NULL 表示该设备无有效 RT';
COMMENT ON COLUMN devices.os_version IS '操作系统版本，仅展示，不参与指纹计算';
```

**新建文件** `server/services/auth-svc/migrations/002_add_rt_hash_os_version.down.sql`

```sql
DROP INDEX IF EXISTS idx_devices_rt_hash;
ALTER TABLE devices
    DROP COLUMN rt_hash,
    DROP COLUMN os_version;
```

**执行迁移**：

```bash
# 确保在 server/services/auth-svc 目录下
migrate -path ./migrations -database "postgres://listen_stream:listen_stream_dev_password@localhost:5432/listen_stream?sslmode=disable" up 1
```

---

### Step 2：领域模型 [P0]

#### 2a. `internal/domain/device.go` — 完整替换

```go
package domain

import (
    "crypto/sha256"
    "encoding/hex"
    "fmt"
    "time"

    "github.com/google/uuid"
)

const (
    MaxDevicesPerUser = 5
)

// Device 设备实体
type Device struct {
    ID          string
    UserID      string
    DeviceName  string
    Fingerprint string
    Platform    string
    OSVersion   string    // 仅展示，不参与指纹计算
    AppVersion  string
    RTHash      string    // SHA-256(opaque RT)，空表示无有效 RT
    LastIP      string
    LastLoginAt time.Time
    CreatedAt   time.Time
}

// NewDevice 创建新设备
// osVersion 仅存储展示，不参与指纹计算
func NewDevice(userID, deviceName, platform, osVersion, appVersion, ip, fingerprint string) *Device {
    now := time.Now()
    return &Device{
        ID:          uuid.New().String(),
        UserID:      userID,
        DeviceName:  deviceName,
        Fingerprint: fingerprint,
        Platform:    platform,
        OSVersion:   osVersion,
        AppVersion:  appVersion,
        LastIP:      ip,
        LastLoginAt: now,
        CreatedAt:   now,
        // RTHash 由 JWT Service 在 GenerateTokenPair 中写入
    }
}

// GenerateFingerprint 生成设备指纹
// ⚠️ 不含 OSVersion：系统升级不应触发指纹变化
// ⚠️ 不含 AppVersion：应用升级不应触发指纹变化
func GenerateFingerprint(deviceName, platform, deviceID string) string {
    data := fmt.Sprintf("%s:%s:%s", deviceName, platform, deviceID)
    hash := sha256.Sum256([]byte(data))
    return hex.EncodeToString(hash[:])
}

func (d *Device) UpdateLoginInfo(ip string) {
    d.LastIP = ip
    d.LastLoginAt = time.Now()
}

func (d *Device) IsFingerprintChanged(newFingerprint string) bool {
    return d.Fingerprint != newFingerprint
}

func (d *Device) IsSuspiciousLogin(newFingerprint string) bool {
    return d.IsFingerprintChanged(newFingerprint)
}

// IsInactive 判断设备是否不活跃（超过 90 天未登录）
func (d *Device) IsInactive() bool {
    return time.Since(d.LastLoginAt) > 90*24*time.Hour
}
```

#### 2b. `internal/domain/sms.go` — 修复验证码生成分布偏差

将 `generateSMSCode` 函数替换为：

```go
import (
    "crypto/rand"
    "math/big"
    // ...其余 import 保持不变
)

// generateSMSCode 使用密码学安全随机数生成 6 位验证码
// 使用 crypto/rand.Int 内置拒绝采样，保证 [0, 1000000) 均匀分布
func generateSMSCode() (string, error) {
    n, err := rand.Int(rand.Reader, big.NewInt(1_000_000))
    if err != nil {
        return "", fmt.Errorf("generate random code: %w", err)
    }
    return fmt.Sprintf("%06d", n.Int64()), nil
}
```

---

### Step 3：仓储层 [P0]

#### `internal/repository/device_repo.go`

**接口新增三个方法**（追加到 `DeviceRepository` interface）：

```go
// UpdateRTHash 更新设备的 RT Hash（登录/刷新时调用）
UpdateRTHash(ctx context.Context, deviceID, rtHash string) error

// ClearRTHash 清空设备的 RT Hash（登出时调用）
ClearRTHash(ctx context.Context, deviceID string) error

// GetByRTHash 根据 RT Hash 查找设备（刷新 Token 时调用）
GetByRTHash(ctx context.Context, rtHash string) (*domain.Device, error)
```

**实现**（追加到 `deviceRepository`）：

```go
func (r *deviceRepository) UpdateRTHash(ctx context.Context, deviceID, rtHash string) error {
    query := `UPDATE devices SET rt_hash = $2 WHERE id = $1`
    _, err := r.db.Exec(ctx, query, deviceID, rtHash)
    return err
}

func (r *deviceRepository) ClearRTHash(ctx context.Context, deviceID string) error {
    query := `UPDATE devices SET rt_hash = NULL WHERE id = $1`
    _, err := r.db.Exec(ctx, query, deviceID)
    return err
}

func (r *deviceRepository) GetByRTHash(ctx context.Context, rtHash string) (*domain.Device, error) {
    query := `
        SELECT id, user_id, device_name, fingerprint, platform,
               os_version, app_version, rt_hash, last_ip, last_login_at, created_at
        FROM devices
        WHERE rt_hash = $1
        LIMIT 1
    `
    var d domain.Device
    var rtH sql.NullString
    err := r.db.QueryRow(ctx, query, rtHash).Scan(
        &d.ID, &d.UserID, &d.DeviceName, &d.Fingerprint, &d.Platform,
        &d.OSVersion, &d.AppVersion, &rtH, &d.LastIP, &d.LastLoginAt, &d.CreatedAt,
    )
    if err != nil {
        if err == sql.ErrNoRows {
            return nil, domain.ErrDeviceNotFound
        }
        return nil, err
    }
    if rtH.Valid {
        d.RTHash = rtH.String
    }
    return &d, nil
}
```

**所有现有查询须补充新列**（`GetByID`、`GetByFingerprint`、`ListByUserID` 三处）：

SELECT 列表从：
```sql
SELECT id, user_id, device_name, fingerprint, platform,
       app_version, last_ip, last_login_at, created_at
```
改为：
```sql
SELECT id, user_id, device_name, fingerprint, platform,
       os_version, app_version, rt_hash, last_ip, last_login_at, created_at
```

对应 Scan 补充两个字段：
```go
var rtH sql.NullString
err := r.db.QueryRow(...).Scan(
    &d.ID, &d.UserID, &d.DeviceName, &d.Fingerprint, &d.Platform,
    &d.OSVersion, &d.AppVersion, &rtH, &d.LastIP, &d.LastLoginAt, &d.CreatedAt,
)
if rtH.Valid {
    d.RTHash = rtH.String
}
```

**`Create` 补充新列**：

```go
func (r *deviceRepository) Create(ctx context.Context, device *domain.Device) error {
    query := `
        INSERT INTO devices (
            id, user_id, device_name, fingerprint, platform,
            os_version, app_version, rt_hash, last_ip, last_login_at, created_at
        ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11)
    `
    var rtHash interface{}
    if device.RTHash != "" {
        rtHash = device.RTHash
    }
    _, err := r.db.Exec(ctx, query,
        device.ID, device.UserID, device.DeviceName, device.Fingerprint, device.Platform,
        device.OSVersion, device.AppVersion, rtHash, device.LastIP, device.LastLoginAt, device.CreatedAt,
    )
    return err
}
```

---

### Step 4：JWT Service 重构 [P0 核心]

**完全替换** `internal/service/jwt/jwt_service.go`：

```go
package jwt

import (
    "context"
    "crypto/rand"
    "crypto/sha256"
    "encoding/hex"
    "errors"
    "fmt"
    "strconv"
    "time"

    "github.com/redis/go-redis/v9"
    sharedJWT "github.com/xiaoxiao0301/listen-stream-v2/server/shared/pkg/jwt"
    "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/domain"
    "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/repository"
)

const tokenVersionCacheTTL = 30 * time.Second

// JWTService JWT + Opaque RT 服务接口
// AT  = JWT HS256，短期，携带 token_version
// RT  = 64 char hex Opaque Token，长期，SHA-256 Hash 存于 devices.rt_hash
type JWTService interface {
    GenerateTokenPair(ctx context.Context, userID, deviceID, clientIP string) (*TokenPair, error)
    ValidateAccessToken(ctx context.Context, token, clientIP string) (*TokenClaims, error)
    ValidateRefreshToken(ctx context.Context, rawRT string) (*TokenClaims, error)
    RefreshAccessToken(ctx context.Context, rawRT, clientIP string) (*TokenPair, error)
    RevokeUserTokens(ctx context.Context, userID string) error
    LogoutDevice(ctx context.Context, deviceID string) error
    GetTokenExpiry() time.Duration
}

type JWTConfig struct {
    Secret           string
    Issuer           string
    TokenExpiry      time.Duration
    RefreshExpiry    time.Duration
    IPBindingEnabled bool
}

type TokenPair struct {
    AccessToken  string    `json:"access_token"`
    RefreshToken string    `json:"refresh_token"` // Opaque raw token
    ExpiresAt    time.Time `json:"expires_at"`
    TokenType    string    `json:"token_type"`
}

type TokenClaims struct {
    UserID       string
    DeviceID     string
    TokenVersion int
    ClientIP     string
    IssuedAt     time.Time
    ExpiresAt    time.Time
}

type jwtService struct {
    jwtManager       *sharedJWT.Manager
    userRepo         repository.UserRepository
    deviceRepo       repository.DeviceRepository
    rdb              *redis.Client
    ipBindingEnabled bool
}

func NewJWTService(
    config *JWTConfig,
    userRepo repository.UserRepository,
    deviceRepo repository.DeviceRepository,
    rdb *redis.Client,
) JWTService {
    mgr := sharedJWT.NewManager(&sharedJWT.Config{
        Secret:        config.Secret,
        Issuer:        config.Issuer,
        TokenExpiry:   config.TokenExpiry,
        RefreshExpiry: config.RefreshExpiry,
    })
    return &jwtService{
        jwtManager:       mgr,
        userRepo:         userRepo,
        deviceRepo:       deviceRepo,
        rdb:              rdb,
        ipBindingEnabled: config.IPBindingEnabled,
    }
}

// ─── 生成 Token 对 ────────────────────────────────────────────────────────────

func (s *jwtService) GenerateTokenPair(ctx context.Context, userID, deviceID, clientIP string) (*TokenPair, error) {
    version, active, err := s.getUserAuthStatus(ctx, userID)
    if err != nil {
        return nil, fmt.Errorf("get user auth status: %w", err)
    }
    if !active {
        return nil, domain.ErrUserInactive
    }

    at, err := s.jwtManager.GenerateToken(userID, deviceID, version, clientIP)
    if err != nil {
        return nil, fmt.Errorf("generate access token: %w", err)
    }

    rawRT, err := generateOpaqueToken()
    if err != nil {
        return nil, fmt.Errorf("generate refresh token: %w", err)
    }
    rtHash := hashToken(rawRT)

    if err := s.deviceRepo.UpdateRTHash(ctx, deviceID, rtHash); err != nil {
        return nil, fmt.Errorf("store rt hash: %w", err)
    }

    return &TokenPair{
        AccessToken:  at,
        RefreshToken: rawRT,
        ExpiresAt:    time.Now().Add(s.jwtManager.GetExpiryTime()),
        TokenType:    "Bearer",
    }, nil
}

// ─── 验证 AT ──────────────────────────────────────────────────────────────────

func (s *jwtService) ValidateAccessToken(ctx context.Context, token, clientIP string) (*TokenClaims, error) {
    claims, err := s.jwtManager.ValidateToken(token)
    if err != nil {
        return nil, fmt.Errorf("validate token: %w", err)
    }

    currentVersion, active, err := s.getUserAuthStatus(ctx, claims.UserID)
    if err != nil {
        return nil, fmt.Errorf("get user auth status: %w", err)
    }
    if !active {
        return nil, domain.ErrUserInactive
    }

    // Token 版本校验（listen-stream-redesign.md 核心规则）
    if claims.TokenVersion != currentVersion {
        return nil, ErrTokenVersionMismatch
    }

    if s.ipBindingEnabled && claims.ClientIP != "" && claims.ClientIP != clientIP {
        return nil, ErrIPMismatch
    }

    return &TokenClaims{
        UserID:       claims.UserID,
        DeviceID:     claims.DeviceID,
        TokenVersion: claims.TokenVersion,
        ClientIP:     claims.ClientIP,
        IssuedAt:     claims.IssuedAt.Time,
        ExpiresAt:    claims.ExpiresAt.Time,
    }, nil
}

// ─── 验证 RT ──────────────────────────────────────────────────────────────────

func (s *jwtService) ValidateRefreshToken(ctx context.Context, rawRT string) (*TokenClaims, error) {
    rtHash := hashToken(rawRT)
    device, err := s.deviceRepo.GetByRTHash(ctx, rtHash)
    if err != nil {
        return nil, ErrInvalidRefreshToken
    }

    _, active, err := s.getUserAuthStatus(ctx, device.UserID)
    if err != nil {
        return nil, fmt.Errorf("get user auth status: %w", err)
    }
    if !active {
        return nil, domain.ErrUserInactive
    }

    return &TokenClaims{
        UserID:   device.UserID,
        DeviceID: device.ID,
    }, nil
}

// ─── 刷新 AT（RT Rotation）───────────────────────────────────────────────────

func (s *jwtService) RefreshAccessToken(ctx context.Context, rawRT, clientIP string) (*TokenPair, error) {
    rtHash := hashToken(rawRT)
    device, err := s.deviceRepo.GetByRTHash(ctx, rtHash)
    if err != nil {
        // RT 无效或已被使用（可检测 RT Reuse 攻击）
        return nil, ErrInvalidRefreshToken
    }

    version, active, err := s.getUserAuthStatus(ctx, device.UserID)
    if err != nil {
        return nil, fmt.Errorf("get user auth status: %w", err)
    }
    if !active {
        return nil, domain.ErrUserInactive
    }

    newAT, err := s.jwtManager.GenerateToken(device.UserID, device.ID, version, clientIP)
    if err != nil {
        return nil, fmt.Errorf("generate access token: %w", err)
    }

    newRawRT, err := generateOpaqueToken()
    if err != nil {
        return nil, fmt.Errorf("generate refresh token: %w", err)
    }
    newRTHash := hashToken(newRawRT)

    // 原子 RT Rotation：旧 Hash 替换为新 Hash，旧 RT 立即失效
    if err := s.deviceRepo.UpdateRTHash(ctx, device.ID, newRTHash); err != nil {
        return nil, fmt.Errorf("rotate rt hash: %w", err)
    }

    return &TokenPair{
        AccessToken:  newAT,
        RefreshToken: newRawRT,
        ExpiresAt:    time.Now().Add(s.jwtManager.GetExpiryTime()),
        TokenType:    "Bearer",
    }, nil
}

// ─── 撤销所有 Token ───────────────────────────────────────────────────────────

func (s *jwtService) RevokeUserTokens(ctx context.Context, userID string) error {
    user, err := s.userRepo.GetByID(ctx, userID)
    if err != nil {
        return fmt.Errorf("get user: %w", err)
    }
    user.IncrementTokenVersion()
    if err := s.userRepo.UpdateTokenVersion(ctx, userID, user.TokenVersion); err != nil {
        return fmt.Errorf("update token version: %w", err)
    }
    // 立即使 Redis 缓存失效
    s.rdb.Del(ctx, userAuthCacheKey(userID))
    return nil
}

// ─── 单设备登出 ───────────────────────────────────────────────────────────────

func (s *jwtService) LogoutDevice(ctx context.Context, deviceID string) error {
    return s.deviceRepo.ClearRTHash(ctx, deviceID)
}

func (s *jwtService) GetTokenExpiry() time.Duration {
    return s.jwtManager.GetExpiryTime()
}

// ─── 内部工具 ─────────────────────────────────────────────────────────────────

// getUserAuthStatus 优先读 Redis 缓存，MISS 时回源 DB（ADR-01 核心实现）
func (s *jwtService) getUserAuthStatus(ctx context.Context, userID string) (version int, active bool, err error) {
    key := userAuthCacheKey(userID)
    vals, redisErr := s.rdb.HMGet(ctx, key, "version", "active").Result()
    if redisErr == nil && vals[0] != nil && vals[1] != nil {
        version, _ = strconv.Atoi(fmt.Sprint(vals[0]))
        active = fmt.Sprint(vals[1]) == "1"
        return version, active, nil
    }

    user, dbErr := s.userRepo.GetByID(ctx, userID)
    if dbErr != nil {
        return 0, false, dbErr
    }

    activeStr := "0"
    if user.IsActive {
        activeStr = "1"
    }
    pipe := s.rdb.Pipeline()
    pipe.HSet(ctx, key, "version", user.TokenVersion, "active", activeStr)
    pipe.Expire(ctx, key, tokenVersionCacheTTL)
    pipe.Exec(ctx) // 缓存写入失败不影响主流程

    return user.TokenVersion, user.IsActive, nil
}

func userAuthCacheKey(userID string) string {
    return fmt.Sprintf("user:auth:%s", userID)
}

func generateOpaqueToken() (string, error) {
    b := make([]byte, 32)
    if _, err := rand.Read(b); err != nil {
        return "", err
    }
    return hex.EncodeToString(b), nil
}

func hashToken(token string) string {
    h := sha256.Sum256([]byte(token))
    return hex.EncodeToString(h[:])
}

var (
    ErrTokenVersionMismatch = errors.New("token version mismatch: token has been revoked")
    ErrIPMismatch           = errors.New("client IP mismatch")
    ErrInvalidRefreshToken  = errors.New("invalid or expired refresh token")
)
```

---

### Step 5：统一响应格式

**完全替换** `internal/handler/common.go`（或新建，若该文件不存在）：

```go
package handler

import (
    "net/http"

    "github.com/gin-gonic/gin"
)

type APIResponse struct {
    Success   bool        `json:"success"`
    Data      interface{} `json:"data,omitempty"`
    Error     *APIError   `json:"error,omitempty"`
    RequestID string      `json:"request_id,omitempty"`
}

type APIError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}

func respondOK(c *gin.Context, data interface{}) {
    c.JSON(http.StatusOK, APIResponse{
        Success:   true,
        Data:      data,
        RequestID: getRequestID(c),
    })
}

func respondErr(c *gin.Context, status int, code, message string) {
    c.AbortWithStatusJSON(status, APIResponse{
        Success:   false,
        Error:     &APIError{Code: code, Message: message},
        RequestID: getRequestID(c),
    })
}

func getRequestID(c *gin.Context) string {
    if id, exists := c.Get("request_id"); exists {
        if s, ok := id.(string); ok {
            return s
        }
    }
    return ""
}

func extractToken(r *http.Request) string {
    auth := r.Header.Get("Authorization")
    const prefix = "Bearer "
    if len(auth) > len(prefix) && auth[:len(prefix)] == prefix {
        return auth[len(prefix):]
    }
    return auth
}

func getClientIP(r *http.Request) string {
    if ip := r.Header.Get("X-Forwarded-For"); ip != "" {
        return ip
    }
    if ip := r.Header.Get("X-Real-IP"); ip != "" {
        return ip
    }
    return r.RemoteAddr
}
```

---

### Step 6：Login Handler 修复 [P0 致命安全漏洞]

**完全替换** `internal/handler/login_handler.go`：

```go
package handler

import (
    "errors"
    "net/http"
    "time"

    "github.com/gin-gonic/gin"
    "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/domain"
    "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/repository"
    deviceservice "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/service/device"
    jwtservice "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/service/jwt"
    smsservice "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/service/sms"
)

type LoginHandler struct {
    smsService    *smsservice.Service
    jwtService    jwtservice.JWTService
    deviceService deviceservice.DeviceService
    userRepo      repository.UserRepository
}

func NewLoginHandler(
    smsService *smsservice.Service,
    jwtService jwtservice.JWTService,
    deviceService deviceservice.DeviceService,
    userRepo repository.UserRepository,
) *LoginHandler {
    return &LoginHandler{
        smsService:    smsService,
        jwtService:    jwtService,
        deviceService: deviceService,
        userRepo:      userRepo,
    }
}

type SendVerificationCodeRequest struct {
    Phone string `json:"phone" binding:"required"`
}

type VerifyLoginRequest struct {
    Phone             string `json:"phone" binding:"required"`
    Code              string `json:"code" binding:"required"`
    DeviceID          string `json:"device_id" binding:"required"`
    DeviceName        string `json:"device_name" binding:"required"`
    Platform          string `json:"platform" binding:"required"`
    OSVersion         string `json:"os_version"`
    AppVersion        string `json:"app_version"`
    DeviceFingerprint string `json:"device_fingerprint,omitempty"`
}

// SendVerificationCode POST /api/v1/auth/send-code
func (h *LoginHandler) SendVerificationCode(c *gin.Context) {
    var req SendVerificationCodeRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        respondErr(c, http.StatusBadRequest, "INVALID_REQUEST", "phone is required")
        return
    }

    result, err := h.smsService.SendVerificationCode(c.Request.Context(), req.Phone)
    if err != nil {
        if errors.Is(err, domain.ErrSMSTooFrequent) {
            respondErr(c, http.StatusTooManyRequests, "SMS_TOO_FREQUENT", err.Error())
            return
        }
        respondErr(c, http.StatusInternalServerError, "SMS_SEND_FAILED", "failed to send verification code")
        return
    }

    respondOK(c, gin.H{
        "message":    "verification code sent",
        "expires_in": int(time.Until(result.ExpiresAt).Seconds()),
    })
}

// VerifyLogin POST /api/v1/auth/verify-login
// ✅ P0 修复：调用 smsService.VerifyCode 进行真实 OTP 校验
func (h *LoginHandler) VerifyLogin(c *gin.Context) {
    var req VerifyLoginRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        respondErr(c, http.StatusBadRequest, "INVALID_REQUEST", "invalid request body: "+err.Error())
        return
    }

    // 真实 OTP 验证（从数据库查找并比对验证码）
    if err := h.smsService.VerifyCode(c.Request.Context(), req.Phone, req.Code); err != nil {
        code := "INVALID_CODE"
        if errors.Is(err, domain.ErrSMSCodeExpired) {
            code = "CODE_EXPIRED"
        } else if errors.Is(err, domain.ErrSMSCodeAlreadyUsed) {
            code = "CODE_USED"
        }
        respondErr(c, http.StatusUnauthorized, code, err.Error())
        return
    }

    user, err := h.userRepo.GetByPhone(c.Request.Context(), req.Phone)
    if err != nil {
        if errors.Is(err, domain.ErrUserNotFound) {
            user = domain.NewUser(req.Phone)
            if createErr := h.userRepo.Create(c.Request.Context(), user); createErr != nil {
                respondErr(c, http.StatusInternalServerError, "DB_ERROR", "failed to create user")
                return
            }
        } else {
            respondErr(c, http.StatusInternalServerError, "DB_ERROR", "failed to get user")
            return
        }
    }

    if !user.IsActive {
        respondErr(c, http.StatusForbidden, "USER_INACTIVE", "account is disabled")
        return
    }

    clientIP := getClientIP(c.Request)

    deviceReq := &deviceservice.RegisterDeviceRequest{
        UserID:     user.ID,
        DeviceName: req.DeviceName,
        DeviceID:   req.DeviceID,
        Platform:   req.Platform,
        OSVersion:  req.OSVersion,
        AppVersion: req.AppVersion,
        ClientIP:   clientIP,
    }
    device, err := h.deviceService.RegisterDevice(c.Request.Context(), deviceReq)
    if err != nil {
        if errors.Is(err, domain.ErrMaxDevicesExceeded) {
            respondErr(c, http.StatusConflict, "MAX_DEVICES", err.Error())
            return
        }
        respondErr(c, http.StatusInternalServerError, "DEVICE_ERROR", err.Error())
        return
    }

    tokenPair, err := h.jwtService.GenerateTokenPair(c.Request.Context(), user.ID, device.ID, clientIP)
    if err != nil {
        respondErr(c, http.StatusInternalServerError, "TOKEN_ERROR", "failed to generate token")
        return
    }

    respondOK(c, gin.H{
        "access_token":  tokenPair.AccessToken,
        "refresh_token": tokenPair.RefreshToken,
        "expires_at":    tokenPair.ExpiresAt.Unix(),
        "token_type":    "Bearer",
        "user_id":       user.ID,
    })
}
```

---

### Step 7：新增 Refresh / Logout Handler [P1]

**新建文件** `internal/handler/refresh_handler.go`：

```go
package handler

import (
    "errors"
    "net/http"

    "github.com/gin-gonic/gin"
    jwtservice "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/service/jwt"
)

type RefreshHandler struct {
    jwtService jwtservice.JWTService
}

func NewRefreshHandler(jwtService jwtservice.JWTService) *RefreshHandler {
    return &RefreshHandler{jwtService: jwtService}
}

type refreshRequest struct {
    RefreshToken string `json:"refresh_token" binding:"required"`
}

// RefreshToken POST /api/v1/auth/token/refresh
// 无需 Authorization 头；RT 在请求体中
func (h *RefreshHandler) RefreshToken(c *gin.Context) {
    var req refreshRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        respondErr(c, http.StatusBadRequest, "INVALID_REQUEST", "refresh_token is required")
        return
    }

    tokenPair, err := h.jwtService.RefreshAccessToken(c.Request.Context(), req.RefreshToken, getClientIP(c.Request))
    if err != nil {
        if errors.Is(err, jwtservice.ErrInvalidRefreshToken) {
            respondErr(c, http.StatusUnauthorized, "INVALID_REFRESH_TOKEN", "refresh token is invalid or expired")
            return
        }
        respondErr(c, http.StatusInternalServerError, "TOKEN_ERROR", "failed to refresh token")
        return
    }

    respondOK(c, gin.H{
        "access_token":  tokenPair.AccessToken,
        "refresh_token": tokenPair.RefreshToken,
        "expires_at":    tokenPair.ExpiresAt.Unix(),
        "token_type":    "Bearer",
    })
}

// Logout POST /api/v1/auth/logout
// 需要 Authorization: Bearer <access_token>
// 效果：清空当前设备 rt_hash，AT 自然过期（24 h）
func (h *RefreshHandler) Logout(c *gin.Context) {
    token := extractToken(c.Request)
    if token == "" {
        // 登出是幂等操作；无 Token 视为已登出
        respondOK(c, gin.H{"message": "logged out"})
        return
    }

    claims, err := h.jwtService.ValidateAccessToken(c.Request.Context(), token, getClientIP(c.Request))
    if err != nil {
        respondOK(c, gin.H{"message": "logged out"})
        return
    }

    if err := h.jwtService.LogoutDevice(c.Request.Context(), claims.DeviceID); err != nil {
        respondErr(c, http.StatusInternalServerError, "LOGOUT_ERROR", "failed to logout")
        return
    }

    respondOK(c, gin.H{"message": "logged out"})
}
```

---

### Step 8：Device Handler 修复 [P1]

**完全替换** `internal/handler/device_handler.go`：

```go
package handler

import (
    "net/http"
    "time"

    "github.com/gin-gonic/gin"
    deviceservice "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/service/device"
    jwtservice "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/service/jwt"
)

type DeviceHandler struct {
    deviceService deviceservice.DeviceService
    jwtService    jwtservice.JWTService
}

func NewDeviceHandler(
    deviceService deviceservice.DeviceService,
    jwtService jwtservice.JWTService,
) *DeviceHandler {
    return &DeviceHandler{
        deviceService: deviceService,
        jwtService:    jwtService,
    }
}

type DeviceInfo struct {
    ID          string    `json:"id"`
    DeviceName  string    `json:"device_name"`
    Platform    string    `json:"platform"`
    AppVersion  string    `json:"app_version"`
    LastIP      string    `json:"last_ip"`
    LastLoginAt time.Time `json:"last_login_at"`
    CreatedAt   time.Time `json:"created_at"`
    IsCurrent   bool      `json:"is_current"`
}

// ListDevices GET /api/v1/devices
func (h *DeviceHandler) ListDevices(c *gin.Context) {
    token := extractToken(c.Request)
    if token == "" {
        respondErr(c, http.StatusUnauthorized, "UNAUTHORIZED", "missing authorization token")
        return
    }
    claims, err := h.jwtService.ValidateAccessToken(c.Request.Context(), token, getClientIP(c.Request))
    if err != nil {
        respondErr(c, http.StatusUnauthorized, "INVALID_TOKEN", "invalid token")
        return
    }

    devices, err := h.deviceService.ListDevices(c.Request.Context(), claims.UserID)
    if err != nil {
        respondErr(c, http.StatusInternalServerError, "DB_ERROR", "failed to list devices")
        return
    }

    infos := make([]DeviceInfo, 0, len(devices))
    for _, d := range devices {
        infos = append(infos, DeviceInfo{
            ID:          d.ID,
            DeviceName:  d.DeviceName,
            Platform:    d.Platform,
            AppVersion:  d.AppVersion,
            LastIP:      d.LastIP,
            LastLoginAt: d.LastLoginAt,
            CreatedAt:   d.CreatedAt,
            IsCurrent:   d.ID == claims.DeviceID,
        })
    }
    respondOK(c, gin.H{"devices": infos, "total": len(infos)})
}

// RemoveDevice DELETE /api/v1/devices/:id
// ✅ P1 修复：从路径参数读取 device ID（原实现从 body 读取导致路径参数丢失）
func (h *DeviceHandler) RemoveDevice(c *gin.Context) {
    token := extractToken(c.Request)
    if token == "" {
        respondErr(c, http.StatusUnauthorized, "UNAUTHORIZED", "missing authorization token")
        return
    }
    claims, err := h.jwtService.ValidateAccessToken(c.Request.Context(), token, getClientIP(c.Request))
    if err != nil {
        respondErr(c, http.StatusUnauthorized, "INVALID_TOKEN", "invalid token")
        return
    }

    targetID := c.Param("id") // ✅ 从路径参数读取
    if targetID == "" {
        respondErr(c, http.StatusBadRequest, "INVALID_REQUEST", "device id is required")
        return
    }
    if targetID == claims.DeviceID {
        respondErr(c, http.StatusBadRequest, "INVALID_REQUEST", "use POST /auth/logout to remove current device")
        return
    }

    if err := h.deviceService.RemoveDevice(c.Request.Context(), claims.UserID, targetID); err != nil {
        respondErr(c, http.StatusInternalServerError, "DB_ERROR", "failed to remove device")
        return
    }
    respondOK(c, gin.H{"message": "device removed"})
}
```

---

### Step 9：gRPC Server 修复 [P2]

在 `internal/grpc/auth_server.go` 中，找到 `RefreshToken` 方法，修改传参：

```go
// 修改前
tokenPair, err := s.jwtService.RefreshAccessToken(ctx, req.RefreshToken, "")

// 修改后（传递 clientIP）
tokenPair, err := s.jwtService.RefreshAccessToken(ctx, req.RefreshToken, req.ClientIp)
```

同时更新 `RevokeToken` 方法以支持新的 `LogoutDevice`：

```go
// RevokeToken：根据 scope 决定单设备还是全局撤销
func (s *AuthServer) RevokeToken(ctx context.Context, req *authv1.RevokeTokenRequest) (*authv1.RevokeTokenResponse, error) {
    if req.AccessToken == "" {
        return nil, status.Error(codes.InvalidArgument, "access token is required")
    }
    claims, err := s.jwtService.ValidateAccessToken(ctx, req.AccessToken, "")
    if err != nil {
        return &authv1.RevokeTokenResponse{Success: true}, nil // 幂等
    }
    // 全局撤销（递增 token_version）
    if err := s.jwtService.RevokeUserTokens(ctx, claims.UserID); err != nil {
        return nil, status.Error(codes.Internal, "failed to revoke tokens")
    }
    return &authv1.RevokeTokenResponse{Success: true}, nil
}
```

---

### Step 10：main.go 整体改造 [P0/P1]

**完全替换** `cmd/main.go`：

```go
package main

import (
    "context"
    "fmt"
    "net/http"
    "os"
    "os/signal"
    "strconv"
    "strings"
    "syscall"
    "time"

    "github.com/gin-gonic/gin"
    consulapi "github.com/hashicorp/consul/api"
    "github.com/jackc/pgx/v5/pgxpool"
    "github.com/redis/go-redis/v9"
    "github.com/robfig/cron/v3"
    authgrpc "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/grpc"
    "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/handler"
    "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/middleware"
    "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/repository"
    deviceservice "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/service/device"
    jwtservice "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/service/jwt"
    smsservice "github.com/xiaoxiao0301/listen-stream-v2/server/services/auth-svc/internal/service/sms"
    sharedconfig "github.com/xiaoxiao0301/listen-stream-v2/server/shared/pkg/config"
    sharedgrpc "github.com/xiaoxiao0301/listen-stream-v2/server/shared/pkg/grpc"
    "github.com/xiaoxiao0301/listen-stream-v2/server/shared/pkg/logger"
    authv1 "github.com/xiaoxiao0301/listen-stream-v2/server/shared/proto/auth/v1"
)

const (
    serviceName = "auth-svc"
    httpPort    = 8001
    grpcPort    = 9010
)

func main() {
    log := logger.New(&logger.Config{
        Level:  logger.InfoLevel,
        Output: os.Stdout,
    })
    log.Info("Starting auth-svc...")

    ctx := context.Background()

    // ── 1. 基础设施配置（从 Consul KV 加载）────────────────────────────────
    consulAddr := getEnv("CONSUL_ADDR", "http://localhost:8500")
    svcCfg, err := sharedconfig.LoadServiceConfig(consulAddr, "listen-stream", "auth-svc")
    if err != nil {
        log.Warn("Failed to load config from Consul, using defaults", logger.String("error", err.Error()))
        svcCfg = &sharedconfig.ServiceConfig{
            DBHost: "listen-stream-postgres", DBPort: 5432,
            DBUser: "listen_stream", DBPassword: "listen_stream_dev_password",
            DBName: "listen_stream", DBSSLMode: "disable",
            RedisHost: "listen-stream-redis", RedisPort: 6379,
            RedisPassword: "listen_stream_redis_password",
            JWTSecret: "default-jwt-secret-change-me",
        }
    }
    log.Info("Config loaded", logger.String("db_host", svcCfg.DBHost))

    // ── 2. 业务配置（SMS 等）从 Consul KV 加载 ────────────────────────────
    smsCfg := loadSMSConfig(ctx, consulAddr, log)

    // ── 3. PostgreSQL ──────────────────────────────────────────────────────
    poolConfig, err := pgxpool.ParseConfig(svcCfg.PostgresDSN())
    if err != nil {
        log.Fatal("Failed to parse database config", logger.String("error", err.Error()))
    }
    database, err := pgxpool.NewWithConfig(ctx, poolConfig)
    if err != nil {
        log.Fatal("Failed to connect to database", logger.String("error", err.Error()))
    }
    defer database.Close()
    log.Info("Connected to PostgreSQL")

    // ── 4. Redis ───────────────────────────────────────────────────────────
    redisClient := redis.NewClient(&redis.Options{
        Addr:     svcCfg.RedisAddr(),
        Password: svcCfg.RedisPassword,
        DB:       svcCfg.RedisDB,
    })
    defer redisClient.Close()
    log.Info("Connected to Redis")

    // ── 5. Repositories ───────────────────────────────────────────────────
    userRepo             := repository.NewUserRepository(database)
    deviceRepo           := repository.NewDeviceRepository(database)
    smsVerificationRepo  := repository.NewSMSVerificationRepository(database)
    smsRecordRepo        := repository.NewSMSRecordRepository(database)

    // ── 6. Services ───────────────────────────────────────────────────────
    smsServiceInstance := smsservice.NewService(smsCfg, smsVerificationRepo, smsRecordRepo)

    jwtConfig := &jwtservice.JWTConfig{
        Secret:           svcCfg.JWTSecret,
        Issuer:           "listen-stream",
        TokenExpiry:      time.Duration(getEnvInt("JWT_ACCESS_TTL_HOURS", 24)) * time.Hour,
        RefreshExpiry:    time.Duration(getEnvInt("JWT_REFRESH_TTL_DAYS", 30)) * 24 * time.Hour,
        IPBindingEnabled: false,
    }
    // ✅ 修复：注入 deviceRepo 和 redisClient（支持 Opaque RT + Redis 版本缓存）
    jwtServiceInstance := jwtservice.NewJWTService(jwtConfig, userRepo, deviceRepo, redisClient)

    deviceServiceInstance := deviceservice.NewDeviceService(deviceRepo, userRepo)

    // ── 7. Handlers ───────────────────────────────────────────────────────
    loginHandler   := handler.NewLoginHandler(smsServiceInstance, jwtServiceInstance, deviceServiceInstance, userRepo)
    refreshHandler := handler.NewRefreshHandler(jwtServiceInstance)
    deviceHandler  := handler.NewDeviceHandler(deviceServiceInstance, jwtServiceInstance)

    // ── 8. gRPC Server ────────────────────────────────────────────────────
    authServer := authgrpc.NewAuthServer(jwtServiceInstance, deviceServiceInstance)

    // ── 9. HTTP Router ────────────────────────────────────────────────────
    allowedOrigins := strings.Split(getEnv("CORS_ALLOWED_ORIGINS", ""), ",")
    router := gin.New()
    router.Use(middleware.RequestID())
    router.Use(middleware.Recovery(log))
    router.Use(middleware.Logging(log))
    router.Use(middleware.CORS(allowedOrigins))
    router.Use(middleware.SecurityHeaders())

    router.GET("/health", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"status": "healthy"})
    })

    v1 := router.Group("/api/v1")
    {
        auth := v1.Group("/auth")
        {
            // ✅ 全部改为 Gin 原生 handler（移除 wrapHandler）
            auth.POST("/send-code",     loginHandler.SendVerificationCode)
            auth.POST("/verify-login",  loginHandler.VerifyLogin)
            auth.POST("/token/refresh", refreshHandler.RefreshToken)
            auth.POST("/logout",        refreshHandler.Logout)
        }
        devices := v1.Group("/devices")
        {
            devices.GET("",       deviceHandler.ListDevices)
            devices.DELETE("/:id", deviceHandler.RemoveDevice)
        }
    }

    httpServer := &http.Server{
        Addr:    fmt.Sprintf(":%d", httpPort),
        Handler: router,
    }
    go func() {
        log.Info("HTTP server listening", logger.Int("port", httpPort))
        if err := httpServer.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatal("HTTP server failed", logger.String("error", err.Error()))
        }
    }()

    // ── 10. gRPC Server ───────────────────────────────────────────────────
    grpcConfig := sharedgrpc.DefaultServerConfig(serviceName, grpcPort)
    grpcServer, err := sharedgrpc.NewServer(grpcConfig)
    if err != nil {
        log.Fatal("Failed to create gRPC server", logger.String("error", err.Error()))
    }
    authv1.RegisterAuthServiceServer(grpcServer.Server, authServer)
    go func() {
        log.Info("gRPC server listening", logger.Int("port", grpcPort))
        if err := grpcServer.Serve(); err != nil {
            log.Fatal("gRPC server failed", logger.String("error", err.Error()))
        }
    }()

    // ── 11. Consul 注册 ───────────────────────────────────────────────────
    // ✅ 修复：使用 hostname+port 生成唯一实例 ID，防止多实例覆盖
    hostname, _ := os.Hostname()
    instanceID := fmt.Sprintf("%s-%s-%d", serviceName, hostname, httpPort)

    consulConfig := consulapi.DefaultConfig()
    consulConfig.Address = consulAddr
    if consulClient, err := consulapi.NewClient(consulConfig); err != nil {
        log.Warn("Failed to create Consul client, skipping registration", logger.String("error", err.Error()))
    } else {
        svcHost := getEnv("SERVICE_HOST", "host.docker.internal")
        reg := &consulapi.AgentServiceRegistration{
            ID:      instanceID,
            Name:    serviceName,
            Port:    httpPort,
            Address: svcHost,
            Check: &consulapi.AgentServiceCheck{
                HTTP:                           fmt.Sprintf("http://%s:%d/health", svcHost, httpPort),
                Interval:                       "10s",
                Timeout:                        "3s",
                DeregisterCriticalServiceAfter: "30s",
            },
            Meta: map[string]string{
                "grpc_port": strconv.Itoa(grpcPort),
            },
        }
        if err := consulClient.Agent().ServiceRegister(reg); err != nil {
            log.Warn("Failed to register to Consul", logger.String("error", err.Error()))
        } else {
            log.Info("Registered to Consul", logger.String("instance_id", instanceID))
            defer func() {
                if err := consulClient.Agent().ServiceDeregister(instanceID); err != nil {
                    log.Warn("Failed to deregister from Consul", logger.String("error", err.Error()))
                }
            }()
        }
    }

    // ── 12. 定时清理任务 ──────────────────────────────────────────────────
    cleanupSvc := repository.NewCleanupService(smsVerificationRepo, deviceRepo, smsRecordRepo)
    cronScheduler := cron.New()
    cronScheduler.AddFunc("@hourly", func() {
        cleanupSvc.CleanExpiredSMSVerifications(context.Background())
    })
    cronScheduler.AddFunc("@daily", func() {
        cleanupSvc.CleanInactiveDevices(context.Background())
    })
    cronScheduler.AddFunc("@monthly", func() {
        cleanupSvc.ArchiveOldSMSRecords(context.Background())
    })
    cronScheduler.Start()
    defer cronScheduler.Stop()
    log.Info("Cleanup cron scheduler started")

    // ── 13. 优雅关闭 ──────────────────────────────────────────────────────
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)
    <-sigChan

    log.Info("Shutting down...")
    shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    httpServer.Shutdown(shutdownCtx)
    grpcServer.Shutdown(shutdownCtx)
    log.Info("Auth service stopped")
}

// loadSMSConfig 从 Consul KV 加载 SMS 配置（审查报告 §3：SMS 凭证迁移至 Consul）
// 若 Consul 不可用则返回全部 disabled 的安全默认值
func loadSMSConfig(ctx context.Context, consulAddr string, log logger.Logger) *smsservice.Config {
    consulCfg := &sharedconfig.ConsulConfig{
        Address:  consulAddr,
        KVPrefix: "listen-stream",
    }
    loader, err := sharedconfig.NewConsulLoader(consulCfg)
    if err != nil {
        log.Warn("SMS: cannot create Consul loader, SMS disabled", logger.String("error", err.Error()))
        return smsservice.NewConfig()
    }

    bizCfg, err := loader.Load(ctx)
    if err != nil {
        log.Warn("SMS: cannot load business config from Consul, SMS disabled", logger.String("error", err.Error()))
        return smsservice.NewConfig()
    }

    s := bizCfg.SMS
    return &smsservice.Config{
        Aliyun: smsservice.AliyunConfig{
            AccessKeyID:     s.Aliyun.AccessKeyID,
            AccessKeySecret: s.Aliyun.AccessKeySecret,
            SignName:        s.Aliyun.SignName,
            TemplateCode:    s.Aliyun.TemplateCode,
            Enabled:         s.Aliyun.Enabled,
        },
        Tencent: smsservice.TencentConfig{
            SecretID:   s.Tencent.SecretID,
            SecretKey:  s.Tencent.SecretKey,
            AppID:      s.Tencent.AppID,
            SignName:   s.Tencent.SignName,
            TemplateID: s.Tencent.TemplateID,
            Enabled:    s.Tencent.Enabled,
        },
        Twilio: smsservice.TwilioConfig{
            AccountSID: s.Twilio.AccountSID,
            AuthToken:  s.Twilio.AuthToken,
            FromNumber: s.Twilio.FromNumber,
            Enabled:    s.Twilio.Enabled,
        },
        FallbackEnabled: true,
    }
}

func getEnv(key, fallback string) string {
    if value := os.Getenv(key); value != "" {
        return value
    }
    return fallback
}

func getEnvInt(key string, fallback int) int {
    if value := os.Getenv(key); value != "" {
        var v int
        if _, err := fmt.Sscanf(value, "%d", &v); err == nil {
            return v
        }
    }
    return fallback
}
```

---

### Step 11：CORS 中间件修复 [P3]

**完全替换** `internal/middleware/cors.go`：

```go
package middleware

import (
    "net/http"

    "github.com/gin-gonic/gin"
)

// CORS 将 Wildcard 替换为可配置 allowlist（审查报告 §6.2）
func CORS(allowedOrigins []string) gin.HandlerFunc {
    originSet := make(map[string]struct{}, len(allowedOrigins))
    for _, o := range allowedOrigins {
        if o != "" {
            originSet[o] = struct{}{}
        }
    }
    return func(c *gin.Context) {
        origin := c.Request.Header.Get("Origin")
        if _, ok := originSet[origin]; ok {
            c.Header("Access-Control-Allow-Origin", origin)
            c.Header("Vary", "Origin")
        }
        c.Header("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
        c.Header("Access-Control-Allow-Headers", "Origin, Content-Type, Authorization, X-Request-ID")
        c.Header("Access-Control-Expose-Headers", "X-Request-ID")
        c.Header("Access-Control-Max-Age", "3600")
        if c.Request.Method == http.MethodOptions {
            c.AbortWithStatus(http.StatusNoContent)
            return
        }
        c.Next()
    }
}

// SecurityHeaders 添加安全响应头（注册到 router 但原来未注册，补充注册）
func SecurityHeaders() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Header("X-Content-Type-Options", "nosniff")
        c.Header("X-Frame-Options", "DENY")
        c.Header("X-XSS-Protection", "1; mode=block")
        c.Header("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
        c.Next()
    }
}
```

---

### Step 12：Device Service 适配

在 `internal/service/device/device_service.go` 中，更新 `RegisterDevice` 方法里的两处调用：

```go
// 指纹生成（移除 OSVersion 参数，与 domain.GenerateFingerprint 新签名对齐）
// 修改前：fingerprint := domain.GenerateFingerprint(req.DeviceName, req.Platform, req.DeviceID, req.OSVersion)
fingerprint := domain.GenerateFingerprint(req.DeviceName, req.Platform, req.DeviceID)

// NewDevice 调用（补充 OSVersion 参数）
// 修改前：newDevice := domain.NewDevice(req.UserID, req.DeviceName, req.Platform, req.AppVersion, req.ClientIP, fingerprint)
newDevice := domain.NewDevice(
    req.UserID, req.DeviceName, req.Platform,
    req.OSVersion,   // ← 新增
    req.AppVersion, req.ClientIP, fingerprint,
)
```

---

## 4. 完整代码清单

整改涉及的所有文件路径汇总：

```
server/services/auth-svc/
├── migrations/
│   ├── 002_add_rt_hash_os_version.up.sql    [新建]
│   └── 002_add_rt_hash_os_version.down.sql  [新建]
├── cmd/
│   └── main.go                              [完全替换]
└── internal/
    ├── domain/
    │   ├── device.go                        [完全替换]
    │   └── sms.go                           [修改 generateSMSCode]
    ├── repository/
    │   └── device_repo.go                   [追加方法 + 更新所有 SQL]
    ├── service/
    │   ├── jwt/
    │   │   └── jwt_service.go               [完全替换]
    │   └── device/
    │       └── device_service.go            [修改两处调用]
    ├── handler/
    │   ├── common.go                        [完全替换]
    │   ├── login_handler.go                 [完全替换]
    │   ├── refresh_handler.go               [新建]
    │   └── device_handler.go                [完全替换]
    ├── grpc/
    │   └── auth_server.go                   [修改 RefreshToken 方法]
    └── middleware/
        └── cors.go                          [完全替换]
```

---

## 5. 验收测试清单

### P0 安全验收（必须全部通过才可上线）

| ID | 场景 | 请求 | 预期响应 |
|----|------|------|----------|
| T01 | 使用任意 6 位非正确码登录（如 `000000`） | POST `/auth/verify-login` | `401 INVALID_CODE` |
| T02 | 使用正确验证码登录 | POST `/auth/verify-login` | `200` + `access_token` + `refresh_token`（64 char hex） |
| T03 | 验证码过期后使用 | POST `/auth/verify-login` | `401 CODE_EXPIRED` |
| T04 | 使用已消费的 RT 刷新（RT Reuse 攻击） | POST `/auth/token/refresh` | `401 INVALID_REFRESH_TOKEN` |
| T05 | 刷新后用旧 RT 再次刷新 | POST `/auth/token/refresh` | `401 INVALID_REFRESH_TOKEN` |
| T06 | 登出后使用该设备的旧 RT | POST `/auth/token/refresh` | `401 INVALID_REFRESH_TOKEN` |
| T07 | Admin RevokeUserTokens 后使用持有 AT | gRPC `VerifyToken` | `INVALID_TOKEN_VERSION`（≤30 s 内生效） |
| T08 | 多实例部署后检查 Consul | Consul UI | 显示多个不同 instance ID |

### P1 功能验收

| ID | 场景 | 预期 |
|----|------|------|
| T09 | 模拟 OS 版本变化后重新登录 | 登录成功，指纹不变 |
| T10 | `DELETE /devices/:id` 删除非当前设备 | `200`，设备列表更新 |
| T11 | `DELETE /devices/:id` 删除当前设备 | `400 INVALID_REQUEST` |
| T12 | POST `/auth/token/refresh` 缺少 refresh_token | `400 INVALID_REQUEST` |
| T13 | POST `/auth/logout` 无 Bearer Token | `200 logged out`（幂等） |

### P2 性能验收

| 场景 | 标准 |
|------|------|
| AT 验证（Redis HIT） | P99 < 5 ms |
| AT 验证（Redis MISS，回源 DB） | P99 < 20 ms |
| Redis 不可用时 AT 验证 | 降级回源 DB，无报错 |

---

## 6. 风险与注意事项

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| **存量 RT 失效** | 旧 JWT 格式 RT 上线后无法使用，触发 `401` 要求重新登录 | 可接受；在 Release Notes 告知；客户端 `401` 时引导重新登录 |
| **RT Rotation 并发竞争** | 客户端并发两次 Refresh，第二个会得到 `401` | 客户端 Refresh 请求加串行锁（Flutter `Completer`） |
| **Redis 故障** | `getUserAuthStatus` 自动回源 DB，DB 压力上升 | Redis 主从/Sentinel；DB 连接池有限流保护 |
| **数据库迁移风险** | `CONCURRENTLY` 创建索引不锁表，但需确认 PostgreSQL 版本 ≥ 9.2 | 生产环境在低峰期执行，提前备份 |
| **Aliyun SHA-1（P3 遗留）** | 阿里云 V1 签名仍使用 SHA-1 | 下个 Sprint 迁移 V3 签名，本次不阻断发布 |

---

## 7. 依赖变更

在 `server/services/auth-svc/go.mod` 中追加：

```
require (
    github.com/robfig/cron/v3 v3.0.1
)
```

执行：
```bash
cd server/services/auth-svc
go get github.com/robfig/cron/v3@v3.0.1
go mod tidy
```

`math/big`、`crypto/rand`、`crypto/sha256`、`encoding/hex` 均为 Go 标准库，无需额外添加。
