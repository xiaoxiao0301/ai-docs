# admin-svc Refactor Implementation Document

> **Author**: Senior Backend Architect Review  
> **Date**: 2026-03-11  
> **Scope**: Full refactor of `server/services/admin-svc`  
> **Based on**: `p2.md` (v1 analysis), `listen-stream-redesign.md` (v2 proposal)  
> **Status**: Awaiting owner decisions on marked `[Decision Required]` items

---

## Table of Contents

1. [Summary of Key Problems in v1](#1-summary-of-key-problems-in-v1)
2. [Redesign Proposal Mapping to Code Changes](#2-redesign-proposal-mapping-to-code-changes)
3. [Step-by-Step Refactor Plan](#3-step-by-step-refactor-plan)
4. [Compatibility and Migration Considerations](#4-compatibility-and-migration-considerations)
5. [Testing Strategy](#5-testing-strategy)
6. [Final Deliverables](#6-final-deliverables)

---

## 1. Summary of Key Problems in v1

### 1.1 Critical: Security Vulnerabilities

#### P1-SEC-1 — JWT Middleware Entirely Commented Out

**File**: `cmd/main.go` lines 142–148  
**Evidence**:
```go
// api := router.Group("/api/v1")
// api.Use(middleware.JWTAuth(tokenManager))
// {
//   // 其他需要认证的路由...
// }
```
All routes except the four bootstrap endpoints (`/setup`, `/auth/login`, `/auth/refresh`, `/system/status`) should be protected. Because the middleware was never wired, any future handler registration on the base router would be unauthenticated by default.  
**Classification**: Architecture / Security  
**p2.md linkage**: Section 1.1-D, "权限分层" — role-based access control described but not enforced at routing level.

---

#### P1-SEC-2 — TOTP Validation Stub in Login Path

**File**: `internal/service/auth_service.go` lines 148–153  
**Evidence**:
```go
if user.TOTPEnabled {
    if req.TOTPCode == "" {
        return nil, ErrInvalidTOTPCode
    }
    // TODO: Implement TOTP validation
    // For now, we'll skip TOTP validation
}
```
A user with `totp_enabled = true` can supply any non-empty code string and pass 2FA. The `TOTPService` exists and is fully implemented in `internal/service/totp_service.go` but is never injected into `authService`.  
**Classification**: Security  
**p2.md linkage**: Section 1.1-D admin-svc "支持TOTP" — the feature is described as working.

---

#### P1-SEC-3 — Identical Secret for Access and Refresh Tokens

**File**: `cmd/main.go` line 104  
**Evidence**:
```go
tokenManager := jwt.NewTokenManager(
    appConfig.JWTSecret,
    appConfig.JWTSecret, // 使用相同的secret，实际环境应分开
)
```
Using the same HMAC secret for both token types means a compromised access token leaks enough information to forge refresh tokens. This undermines the security separation that refresh tokens are meant to provide.  
**Classification**: Security  
**p2.md linkage**: Authentication system security requirements.

---

#### P1-SEC-4 — Export Path Traversal Risk

**File**: `internal/handler/audit_handler.go` lines 91–104  
**Evidence**:
```go
filename := fmt.Sprintf("operation_logs_%s_%s.%s", startDate, endDate, format)
filepath := fmt.Sprintf("/tmp/%s", filename)
```
`startDate` and `endDate` are raw query parameters. A value like `../../etc/crontab` would resolve to an arbitrary path. Additionally, writing exports to `/tmp` on the server is insecure in multi-instance deployments (files are cross-visible and never cleaned up).  
**Classification**: Security (OWASP Path Traversal)

---

#### P1-SEC-5 — Wildcard CORS

**File**: `cmd/main.go` `corsMiddleware()`  
**Evidence**:
```go
c.Writer.Header().Set("Access-Control-Allow-Origin", "*")
c.Writer.Header().Set("Access-Control-Allow-Credentials", "true")
```
Setting both `Allow-Origin: *` and `Allow-Credentials: true` is rejected by browsers per the CORS spec, but also opens the admin API to CSRF-style attacks from any origin. The origin should be restricted to the known admin dashboard domain.  
**Classification**: Security

---

#### P1-SEC-6 — No Login Rate Limiting

**File**: `cmd/main.go`, `internal/handler/auth_handler.go`  
There is no rate limiter on `POST /auth/login`. The `middleware.go.old` file contains a `limiter` import from a shared package, but this file has a `.old` extension and the wrong module path (`github.com/xiaoxiao0301/listen-stream-v2/server/shared`) — it is never compiled.  
**Classification**: Security

---

### 1.2 Critical: Unimplemented Core Functionality

#### P1-FUNC-1 — All Handlers Except AuthHandler Are Unwired

**File**: `cmd/main.go`  
Only `authService` and `authHandler` are initialized and registered. `ConfigHandler`, `StatsHandler`, `AuditHandler`, and `AdminHandler` exist in the codebase but are never instantiated or routed. The services they depend on (`ConfigService`, `StatsService`, `ExportService`, `AuditService`, `TOTPService`) are also never created in `main.go`.  
**Classification**: Architecture / Completeness

---

#### P1-FUNC-2 — Audit Logs Not Written to Database

**File**: `internal/service/audit_service.go` line 31  
**Evidence**:
```go
// TODO: 实际应该写入数据库
// 这里简化实现，仅记录到Redis用于审计
```
Audit logs are written to a Redis list (`audit:logs`) with a cap of 1000 entries. The `operation_logs` PostgreSQL table exists with a full sqlc query set (`CreateOperationLog`, `ListOperationLogs`, etc.) but is never written to. Logs are ephemerally lost when Redis evicts data or is restarted.  
**Classification**: Data Persistence / Architecture

---

#### P1-FUNC-3 — Config History and Anomaly Records Not Persisted

**File**: `internal/handler/config_handler.go` line 92, `internal/service/audit_service.go` lines 120–127  
Config history is created in memory then discarded: `_ = history // TODO: 保存到数据库`. Anomaly records are published to Redis Pub/Sub but never inserted into the `anomalous_activities` table.  
**Classification**: Data Persistence

---

#### P1-FUNC-4 — All List/Query Handlers Return Hardcoded Mock Data

**Files**: `internal/handler/audit_handler.go`, `internal/handler/stats_handler.go`  
`ListOperationLogs`, `ListAnomalousActivities`, and `GetDailyStats` all return static placeholder data. The query infrastructure (sqlc) is implemented and correct, but service methods that call it are never written.  
**Classification**: Completeness

---

#### P1-FUNC-5 — Daily Stats Aggregation Cron Job Never Started

**File**: `cmd/main.go`  
`StatsService.AggregateDailyStats` exists and reads from Redis. However, no cron scheduler is started anywhere in the application. The `DailyStats` table will always be empty.  
**Classification**: Architecture / Completeness

---

### 1.3 Architecture Issues

#### P1-ARCH-1 — Three Redundant Data Model Layers

The codebase maintains three separate representations of the `AdminUser` entity:

| Layer | File | Driver | TOTPSecret Type |
|-------|------|--------|-----------------|
| Service/HTTP model | `internal/model/admin.go` | none | `*string` |
| Domain model | `internal/domain/admin_user.go` | none | `string` |
| sqlc-generated | `internal/repository/models.go` | pgx/v5 | `pgtype.Text` |

These are never reconciled. The `auth_repository.go` uses `internal/model.AdminUser`, while the sqlc-generated code in `admin_user.sql.go` uses `repository.AdminUser`. No mapping layer exists between them.  
**Classification**: Architecture / Maintainability  
**p2.md linkage**: Section 1.1 architecture analysis.

---

#### P1-ARCH-2 — Mixed Database Drivers (database/sql vs pgx/v5)

**Files**: `internal/repository/auth_repository.go`, `internal/repository/db.go`, `pkg/database/postgres.go`  
`auth_repository.go` uses `database/sql` (`*sql.DB`, `sql.ErrNoRows`). The sqlc-generated code (`db.go`, all `.sql.go` files) uses `pgx/v5` (`pgx.Rows`, `pgconn.CommandTag`). The `pkg/database/postgres.go` almost certainly returns a `*sql.DB` since `auth_repository.go` accepts one. This means the sqlc-generated `Querier` interface cannot be used with the current database connection — it is effectively dead code.  
**Classification**: Architecture / Runtime Error Risk

---

#### P1-ARCH-3 — Duplicate AdminHandler.Login vs. AuthHandler.Login

**Files**: `internal/handler/admin_handler.go`, `internal/handler/auth_handler.go`  
`AdminHandler` has its own `Login` method that hardcodes `admin_id: "admin-id"` and returns `"jwt-token"`. This is scaffolding that was never removed. `AuthHandler.Login` is the real implementation. Both types are registered in the same package, creating confusion about which is authoritative.  
**Classification**: Architecture / Maintainability

---

#### P1-ARCH-4 — Dead File with Wrong Module Path

**File**: `internal/middleware/middleware.go.old`  
This file imports `github.com/xiaoxiao0301/listen-stream-v2/server/shared/pkg/jwt` — a module path that does not exist in the current `go.mod`. It will not compile. The `.old` extension prevents it from being compiled today, but it is misleading and should be removed or rewritten.  
**Classification**: Maintainability / Technical Debt

---

#### P1-ARCH-5 — No Request ID / Tracing Middleware Active

**File**: `cmd/main.go`  
The router uses only `gin.Recovery()` and `gin.Logger()`. No `X-Request-ID` middleware is active. The `OperationLog.RequestID` field exists in the schema, but it will always be empty because nothing sets `request_id` in the Gin context.  
**Classification**: Observability

---

### 1.4 Logic Bugs

#### P1-BUG-1 — RefreshToken Looks Up User by UUID as Username

**File**: `internal/service/auth_service.go` lines 168–175  
```go
user, err := s.repo.FindByUsername(ctx, claims.UserID)
```
`claims.UserID` contains the UUID of the admin user. `FindByUsername` queries `WHERE username = $1`. This will always return `nil` (not found) for any refresh attempt, making token refresh completely broken.  
**Classification**: Logic Bug (Critical)

---

#### P1-BUG-2 — Anomaly Detection Goroutine Uses Request-Scoped Context

**File**: `internal/service/audit_service.go` line 46  
```go
go s.CheckAnomalousActivity(ctx, log)
```
`ctx` is the HTTP request context. Once the HTTP handler returns, this context is cancelled. Redis calls inside the goroutine (`ZAdd`, `ZRemRangeByScore`, `ZCard`) will silently fail with `context canceled`.  
**Classification**: Concurrency / Logic Bug

---

#### P1-BUG-3 — Sliding Window Sorted Set Uses Duration as Non-Unique Member

**File**: `internal/service/stats_service.go` `RecordResponseTime`  
```go
s.redis.ZAdd(ctx, key, redis.Z{
    Score:  float64(now.Unix()),
    Member: duration,  // e.g., integer 150 (ms)
})
```
Redis Sorted Set members must be unique. If two requests both have a duration of `150ms`, the second `ZAdd` updates the score of the existing member rather than inserting a new one. This causes systematic undercounting and an incorrect average.  
**Classification**: Logic Bug

---

#### P1-BUG-4 — ValidateWithWindow Does Not Actually Shift Time

**File**: `internal/service/totp_service.go` `ValidateWithWindow`  
```go
for i := -window; i <= window; i++ {
    if totp.Validate(code, secret) {
        return true
    }
}
```
`totp.Validate` is called with the same arguments in every iteration — the loop index `i` is never used. All iterations check the same current-time window. The function does not correctly implement multi-window tolerance.  
**Classification**: Logic Bug

---

### 1.5 Performance Issues

#### P1-PERF-1 — ConfigService.GetWithVersion Bypasses Cache

**File**: `internal/service/config_service.go` line 112  
The primary read path (`Get`) correctly uses Redis caching with 30s TTL. `GetWithVersion`, however, always queries Consul directly. `ConfigHandler.GetConfig` calls `GetWithVersion`, so every config read from the admin dashboard adds Consul round-trip latency.  
**Classification**: Performance

---

#### P1-PERF-2 — No Connection Pooling Configuration for PostgreSQL or Redis

**File**: `cmd/main.go`  
Redis client is created with `redis.NewClient` using only `Addr`/`Password`/`DB` — no pool size, timeouts, or connection limits configured. Similarly, no `pgxpool` is used for PostgreSQL. Under load, this will result in unbounded goroutine blocking.  
**Classification**: Performance / Reliability

---

### 1.6 Summary Table

| ID | Category | Severity | File(s) |
|----|----------|----------|---------|
| P1-SEC-1 | Security | Critical | `cmd/main.go` |
| P1-SEC-2 | Security | Critical | `service/auth_service.go` |
| P1-SEC-3 | Security | High | `cmd/main.go` |
| P1-SEC-4 | Security | High | `handler/audit_handler.go` |
| P1-SEC-5 | Security | Medium | `cmd/main.go` |
| P1-SEC-6 | Security | Medium | `cmd/main.go` |
| P1-FUNC-1 | Completeness | Critical | `cmd/main.go` |
| P1-FUNC-2 | Data Persistence | Critical | `service/audit_service.go` |
| P1-FUNC-3 | Data Persistence | High | `handler/config_handler.go`, `service/audit_service.go` |
| P1-FUNC-4 | Completeness | High | `handler/audit_handler.go`, `handler/stats_handler.go` |
| P1-FUNC-5 | Architecture | High | `cmd/main.go` |
| P1-ARCH-1 | Architecture | High | `model/`, `domain/`, `repository/models.go` |
| P1-ARCH-2 | Architecture | Critical | `repository/auth_repository.go`, `repository/db.go` |
| P1-ARCH-3 | Architecture | Medium | `handler/admin_handler.go` |
| P1-ARCH-4 | Technical Debt | Low | `middleware/middleware.go.old` |
| P1-ARCH-5 | Observability | Medium | `cmd/main.go` |
| P1-BUG-1 | Logic Bug | Critical | `service/auth_service.go` |
| P1-BUG-2 | Concurrency | High | `service/audit_service.go` |
| P1-BUG-3 | Logic Bug | High | `service/stats_service.go` |
| P1-BUG-4 | Logic Bug | Medium | `service/totp_service.go` |
| P1-PERF-1 | Performance | Medium | `service/config_service.go` |
| P1-PERF-2 | Performance | Medium | `cmd/main.go` |

---

## 2. Redesign Proposal Mapping to Code Changes

This section maps each improvement described in `listen-stream-redesign.md` (Section 2, Admin & Audit domain) to concrete changes required in admin-svc.

### 2.1 Dual-Factor Authentication (TOTP)

**Redesign requirement**: `AdminUser.TOTPSecret` encrypted at rest; TOTP enforced for sensitive operations; backup codes stored hashed.

| What changes | Affected modules / files | New components | Remove / Deprecate |
|---|---|---|---|
| Wire `TOTPService` into `authService` | `service/auth_service.go`, `cmd/main.go` | None (service exists) | Inline TOTP stub in `authService.Login` |
| Persist TOTP secret encrypted (AES-256-GCM) using shared crypto | `repository/admin_user.sql.go`, migration | `pkg/crypto` encryption call before DB write | Plain-text `totp_secret` column |
| Backup codes: store bcrypt-hashed codes in new `admin_totp_backup_codes` table | New migration `004_add_totp_backup_codes.up.sql`, new sqlc query | `BackupCodeRepository` | None |
| `AdminHandler.Enable2FA`, `Verify2FA`, `Disable2FA` complete implementations | `handler/admin_handler.go` | Inject `AdminRepository` into `AdminHandler` | Placeholder TODO blocks |
| Fix `ValidateWithWindow` loop logic | `service/totp_service.go` | None | Broken loop |

---

### 2.2 Operation Audit Log (Durable)

**Redesign requirement**: Structured JSON audit log in PostgreSQL; real-time Redis for dashboard counters only; anomaly detection writes to DB.

| What changes | Affected modules / files | New components | Remove / Deprecate |
|---|---|---|---|
| `AuditService.LogOperation` writes to PostgreSQL via `Querier.CreateOperationLog` | `service/audit_service.go` | Inject `Querier` (or dedicated `AuditRepository` interface) into `AuditService` | Redis-only `audit:logs` LPush path |
| Anomaly detection goroutine uses `context.Background()` (detached context) | `service/audit_service.go` line 46 | None | Request context propagation to goroutine |
| `createAnomaly` calls `Querier.CreateAnomalousActivity` | `service/audit_service.go` | None | Redis-only Publish path (keep Publish as secondary notification, not primary storage) |
| `AuditHandler.ListOperationLogs` calls real service method | `handler/audit_handler.go`, `service/audit_service.go` | `AuditService.ListLogs(ctx, filter)` method | Hardcoded mock return |
| `AuditHandler.ExportOperationLogs` streams directly to `http.ResponseWriter`; remove `/tmp` write | `handler/audit_handler.go`, `service/export_service.go` | `ExportService.StreamToCSV(ctx, logs, w io.Writer)`, `ExportService.StreamToExcel(...)` | File-based `/tmp` export |
| Input validation of date range params | `handler/audit_handler.go` | Sanitized date parsing helper | Raw `fmt.Sprintf` into filename |

---

### 2.3 Config History (Durable)

**Redesign requirement**: Every config mutation recorded in `config_histories` PostgreSQL table; rollback endpoint reads from this table.

| What changes | Affected modules / files | New components | Remove / Deprecate |
|---|---|---|---|
| `ConfigHandler.UpdateConfig` calls `Querier.CreateConfigHistory` after successful `configSvc.Set` | `handler/config_handler.go` | Inject `Querier` into `ConfigHandler` (or route through `ConfigService.SetWithHistory`) | `_ = history` discard |
| `ConfigHandler.GetConfigHistory` queries `Querier.ListConfigHistories` by key | `handler/config_handler.go` | None (query already generated) | Empty array stub |
| Add `ConfigService.Rollback(ctx, key, historyID)` | `service/config_service.go` | New method; reads old value from DB, calls `Set`, writes new history entry | N/A |
| `ConfigService.GetWithVersion` caches result in Redis with same TTL as `Get` | `service/config_service.go` | None | Direct Consul bypass |

---

### 2.4 Role-Based Access Control

**Redesign requirement**: `SUPER_ADMIN` / `ADMIN` / `AUDITOR` roles enforced at middleware layer for every protected route.

| What changes | Affected modules / files | New components | Remove / Deprecate |
|---|---|---|---|
| Implement `middleware.JWTAuth(tokenManager)` — extract admin_id and role from claims, set in Gin context | `internal/middleware/` (new file replaces `.old`) | `middleware/auth.go` | `middleware.go.old` |
| Implement `middleware.RequireRole(roles ...string)` | `internal/middleware/auth.go` | Returns 403 if role not in allowed set | None |
| Wire middlewares in `cmd/main.go` — uncomment protected route groups, add role guards | `cmd/main.go` | None | Commented-out block |
| Separate secrets for access and refresh JWT | `cmd/main.go`, Consul KV | New Consul keys `common/jwt_access_secret` and `common/jwt_refresh_secret` | Shared `JWTSecret` for both |
| Add `admin_id` claim to JWT (`Claims.UserID` renamed or `AdminID` field added) | `pkg/jwt/jwt.go` | None | Ambiguous `UserID` field name |

---

### 2.5 Daily Statistics Aggregation

**Redesign requirement**: Cron job at midnight aggregates Redis counters into `daily_stats` table; dashboard uses DB for historical and Redis for real-time.

| What changes | Affected modules / files | New components | Remove / Deprecate |
|---|---|---|---|
| Add cron scheduler (e.g., `robfig/cron`) to `cmd/main.go` | `cmd/main.go` | `go.mod` dependency: `robfig/cron/v3` | N/A |
| `StatsService.AggregateDailyStats` result passed to `Querier.UpsertDailyStats` | `service/stats_service.go`, `cmd/main.go` | Inject `Querier` into `StatsService` | N/A |
| `StatsHandler.GetDailyStats` calls `Querier.ListDailyStats` | `handler/stats_handler.go`, `service/stats_service.go` | `StatsService.GetHistoricalStats(ctx, start, end)` | Empty array stub |
| Fix `RecordResponseTime` sliding window: use composite unique member key | `service/stats_service.go` | Use `fmt.Sprintf("%s:%d", requestID, duration)` as member | Plain `duration` as member |

---

### 2.6 Unified Data Model (Remove Redundancy)

**Redesign requirement**: Single canonical data layer — sqlc-generated models as the source of truth.

| What changes | Affected modules / files | New components | Remove / Deprecate |
|---|---|---|---|
| Migrate `pkg/database/postgres.go` to return `*pgxpool.Pool` | `pkg/database/postgres.go` | `pgxpool.Connect` | `database/sql.Open` |
| Rewrite `internal/repository/auth_repository.go` using `Querier` pgx methods | `repository/auth_repository.go` | `AuthRepository` backed by `*Queries` | Hand-written `database/sql` queries |
| Define a single `AdminUser` type for services — map from `repository.AdminUser` to a clean DTO | `internal/service/` | `service.AdminUserDTO` struct with mapping function | `internal/model/admin.go`, `internal/domain/admin_user.go` (consolidate) |
| Remove `internal/model/admin.go` once all callers migrated | `internal/model/admin.go` | None | Entire file |
| Remove `internal/domain/admin_user.go` OR reconcile with repository model | `internal/domain/` | Keep non-entity domain types (`OperationLog`, `AnomalousActivity`, `DailyStats`) only in domain | `domain.AdminUser` duplicate |

**[Decision Required — DR-1]**  
The `internal/domain/` package currently mixes two concerns: (a) pure domain entities like `AdminUser` that duplicate `repository.AdminUser`, and (b) value-object-like types like `OperationLog`, `AnomalousActivity`, and `DailyStats` that are tightly aligned with both DB schema and HTTP responses.

**Option A — Keep `internal/domain/` as the canonical in-memory representation, map to/from `repository.*` at the repo boundary.** This is the cleanest DDD separation. Cost: mapping boilerplate for every entity.

**Option B — Use `repository.*` types directly in service and handler layers, adding JSON tags and helper methods directly to sqlc types.** Less boilerplate but couples service logic to database types (`pgtype.Text`, `pgtype.Timestamp`).

**Recommendation**: Option A for `AdminUser` (security-sensitive, needs field filtering before JSON serialization), Option B for read-only aggregates (`DailyStats`, `OperationLog` in list responses) to reduce mapping overhead.

---

### 2.7 Request ID and Observability

**Redesign requirement**: `X-Request-ID` propagated through all layers; structured logging.

| What changes | Affected modules / files | New components | Remove / Deprecate |
|---|---|---|---|
| Add `RequestID()` middleware to router | `cmd/main.go`, new `middleware/request_id.go` | Generates UUID if header absent; sets Gin context | `gin.Logger()` (replaced by structured logger) |
| Add structured logger middleware (`zap`) | `cmd/main.go` | `zap.NewProduction()`, middleware wraps gin with zap | `log.Printf` throughout codebase |
| Replace all `log.Printf` / `log.Fatalf` with `zap.Logger` | All files | Pass logger via dependency injection | stdlib `log` |

---

## 3. Step-by-Step Refactor Plan

### Phase 0 — Foundation and Cleanup (Est. 1–2 days)

**Goals**: Resolve blocking technical debt, unify the database driver, delete dead code. No functional changes visible to callers.

**Tasks**:

0.1 Delete `internal/middleware/middleware.go.old`. Create `internal/middleware/auth.go` as an empty package-level file to preserve the directory.

0.2 Migrate `pkg/database/postgres.go` from `database/sql` to `pgxpool.Pool`. Accept pool config struct (min/max connections, acquire timeout). Update `cmd/main.go` to unwrap `*pgxpool.Pool` for wiring to `repository.New(pool)`.

0.3 Remove `internal/model/admin.go`. All service types move to `internal/service/` DTOs or map from `repository.AdminUser` at the repository boundary.

0.4 Decide whether to keep `internal/domain/admin_user.go` (see **DR-1**). Remove `domain.AdminUser` if Option A selected and `service.AdminUserDTO` is introduced.

0.5 Rewrite `internal/repository/auth_repository.go` to use `*repository.Queries` (pgx-based sqlc). The `AuthRepository` interface remains; its implementation now delegates to `q.GetAdminUserByUsername`, `q.UpdateLastLogin`, etc. Remove all `database/sql` imports from the repository package.

0.6 Update `go.mod` / `go.sum` if `pgxpool` is promoted from indirect to direct dependency. Run `go mod tidy`.

**Expected output**: Clean build with no mixed-driver references. All sqlc-generated code is reachable via the active DB layer. `go vet ./...` passes.

**Risks**:
- `pgxpool.Pool` vs `*sql.DB` API differences require careful `Scan` call updates.
- Mitigation: The sqlc-generated code already uses `pgx.Rows` — only `auth_repository.go` needs rewriting.

---

### Phase 1 — Security Hardening (Est. 2–3 days)

**Goals**: Eliminate all critical and high security findings before any feature work.

**Tasks**:

1.1 **Separate JWT secrets**. Add `JWTAccessSecret` and `JWTRefreshSecret` to the `AppConfig` struct in `pkg/config/consul.go`. Read from Consul keys `listen-stream/common/jwt_access_secret` and `listen-stream/common/jwt_refresh_secret`. Wire distinct secrets in `cmd/main.go`.

1.2 **TOTP integration in authService**. Inject `*TOTPService` into `authService` constructor. In `authService.Login`, replace the stub with `s.totpSvc.Verify(req.TOTPCode, *user.TOTPSecret)` (decrypt secret first per DR-1 decision). If `TOTPEnabled` and `req.TOTPCode == ""`, return `ErrTOTPRequired` (new sentinel) rather than `ErrInvalidTOTPCode`, so the client can show the correct error.

1.3 **Fix RefreshToken user lookup (P1-BUG-1)**. In `auth_service.go RefreshToken`, replace `FindByUsername(ctx, claims.UserID)` with `FindByID(ctx, claims.UserID)`. Add `FindByID` to `AuthRepository` interface and implement with `q.GetAdminUser`.

1.4 **Implement JWT auth and role middleware**. Create `internal/middleware/auth.go`:
- `JWTAuth(tm *jwt.TokenManager) gin.HandlerFunc` — validates `Authorization: Bearer <token>`, sets `admin_id` and `admin_role` in context, returns 401 on failure.
- `RequireRole(roles ...string) gin.HandlerFunc` — reads `admin_role` from context, returns 403 if not in set.

1.5 **Wire protected routes in main.go**. Un-comment the protected API group. Apply `JWTAuth` to all non-public routes. Apply `RequireRole("SUPER_ADMIN")` to config mutation, JWT rotation, and admin creation endpoints. Apply `RequireRole("ADMIN", "SUPER_ADMIN")` to user management, audit log, and export endpoints.

1.6 **Fix CORS**. Replace wildcard origin with a configurable list read from Consul (`listen-stream/admin/allowed_origins`). Default in development to `http://localhost:3000`. Remove `Access-Control-Allow-Credentials: true` unless the admin frontend explicitly requires cookie-based auth.

1.7 **Add login rate limiter**. Use a Redis sliding window counter (reuse the `countRecentOperations` pattern from `AuditService`, but move it to middleware or a dedicated `RateLimiter` type). Limit: 10 attempts per IP per 10 minutes on the login endpoint. Return `429 Too Many Requests` with `Retry-After` header.

1.8 **Fix export path traversal (P1-SEC-4)**. Validate that `startDate` and `endDate` match `^\d{4}-\d{2}-\d{2}$` before use. Stream output directly to `c.Writer` rather than writing to a temp file.

**Expected output**: All seven security findings resolved. A curl with no Authorization header to any protected endpoint returns 401.

**Risks**:
- Enforcing auth middleware may break any existing clients (admin frontend) that are currently relying on unauthenticated access during development.
- Mitigation: If needed, introduce a `ADMIN_SVC_AUTH_BYPASS=true` env var as an escape hatch for local dev only.

---

### Phase 2 — Data Persistence Layer (Est. 2–3 days)

**Goals**: All domain data (audit logs, config history, anomaly records, daily stats) must be durably written to PostgreSQL.

**Tasks**:

2.1 **Refactor AuditService**. Inject `Querier` (the sqlc interface) into `AuditService`. In `LogOperation`:
- Call `q.CreateOperationLog(ctx, params)` as the primary write path.
- Keep the Redis `LPush` as a secondary write for real-time dashboard counters (not as the durable store). Set TTL on the Redis key to 24 hours.
- Launch anomaly check goroutine with `context.Background()` (detached), not the request context.

2.2 **Persist anomaly records**. In `createAnomaly`:
- Call `q.CreateAnomalousActivity(ctx, params)` synchronously (inside goroutine with background context).
- Keep `redis.Publish` as a side-channel notification for connected dashboard clients.
- Replace `fmt.Sprintf("anomaly-%d", time.Now().UnixNano())` with `uuid.New().String()`.

2.3 **Wire AuditService into all handlers**. Inject `AuditService` into `ConfigHandler` and `AdminHandler` (for login, user management, config changes). Every state-mutating handler must call `auditSvc.LogOperation` after success.

2.4 **Config history persistence**. In `ConfigHandler.UpdateConfig`:
- After successful `configSvc.Set`, call `q.CreateConfigHistory(ctx, params)` directly in the handler (or move to `ConfigService.SetWithHistory`).
- Implement `ConfigHandler.GetConfigHistory` by calling `q.ListConfigHistories(ctx, ListConfigHistoriesParams{ConfigKey: key})`.
- Implement `ConfigService.Rollback` (new method): read the target history row, call `Set` with the old value, write a new history row with `Reason: "rollback from " + historyID`.

2.5 **Stats aggregation wiring**. In `cmd/main.go`, after service initialization, start a cron scheduler:
```go
c := cron.New()
c.AddFunc("0 0 * * *", func() {
    stats, _ := statsSvc.AggregateDailyStats(context.Background(), time.Now().UTC().Truncate(24*time.Hour))
    queries.UpsertDailyStats(context.Background(), mapStatsToParams(stats))
})
c.Start()
defer c.Stop()
```
Implement `StatsHandler.GetDailyStats` by calling a new `StatsService.GetHistoricalStats(ctx, start, end)` method that calls `q.ListDailyStats`.

2.6 **Fix sliding window members (P1-BUG-3)**. In `StatsService.RecordResponseTime`, use a composite member that includes a unique ID component:
```go
Member: fmt.Sprintf("%d:%d", now.UnixNano(), duration)
```
This ensures uniqueness without losing any data samples.

**Expected output**: All database tables actively written to. No TODO stubs in persistence paths. Audit log queries return real data.

**Risks**:
- Stats data in Redis may be sparse if no other service is currently writing the `daily:{date}:*` counters.
- Mitigation: Document the Redis key contract expected from proxy-svc, auth-svc, and sync-svc. For the initial deploy, the cron job will produce zero-filled rows, which is acceptable.

---

### Phase 3 — Feature Completion (Est. 2–3 days)

**Goals**: Complete all handler implementations that currently return mock data or TODOs. Wire all services into `main.go`.

**Tasks**:

3.1 **Wire all services and handlers in main.go**. Add initialization of:
- `totpSvc := service.NewTOTPService("Listen Stream Admin")`
- `auditSvc := service.NewAuditService(queries, redisClient)` (inject sqlc `*queries`)
- `configSvc := service.NewConfigService(consulClient, redisClient, "listen-stream/")`
- `statsSvc := service.NewStatsService(queries, redisClient)`
- `exportSvc := service.NewExportService()`
- `configHandler := handler.NewConfigHandler(configSvc, auditSvc, queries)`
- `statsHandler := handler.NewStatsHandler(statsSvc, exportSvc)`
- `auditHandler := handler.NewAuditHandler(auditSvc, exportSvc)`
- `adminHandler := handler.NewAdminHandler(totpSvc, auditSvc, queries)`

Register all routes under the protected group with appropriate role guards.

3.2 **Implement AdminHandler.Login fully**. The handler currently duplicates auth logic. Decide whether to keep `AdminHandler.Login` at all (it duplicates `AuthHandler.Login`). Recommendation: remove `AdminHandler.Login` — `AuthHandler.Login` is the correct implementation. The `AdminHandler` should handle 2FA setup/teardown, not authentication.

3.3 **Implement AdminHandler for admin user management** (list, create, update, disable). Each operation must:
- Check role via `RequireRole("SUPER_ADMIN")`.
- Call the respective `Querier` method.
- Log to `auditSvc.LogOperation`.

3.4 **Complete AuditHandler.ListAnomalousActivities** using `q.ListAnomalousActivities` and `q.ResolveAnomalousActivity`. Remove hardcoded mock returns.

3.5 **Implement ExportService streaming**. Rewrite `ExportService.ExportToCSV` and `ExportToExcel` to accept an `io.Writer` parameter instead of a file path. In the handler, pass `c.Writer` directly to avoid temp file creation.

3.6 **Add RequestID middleware and structured logging**. Add `zap` dependency. Replace all `log.Printf` / `log.Fatalf` with zap logger passed by dependency injection through the call stack.

**[Decision Required — DR-2]**  
The current `cmd/main.go` has all initialization logic inline — approximately 200 lines of wiring code. As Phase 3 adds six more services and five more handlers, this will exceed 400 lines.

**Option A — Keep flat initialization in main.go**, accepting a long but explicit wiring file. This is readable and has no indirection.

**Option B — Introduce a `wire` provider file** (using Google Wire or `fx` from Uber) to manage dependency injection. Reduces boilerplate but adds a build step and learning curve.

**Recommendation**: Option A is sufficient given the single-binary, non-plugin architecture of this service. A well-organized `main.go` with clear section comments (`// --- Database ---`, `// --- Services ---`, `// --- Handlers ---`, `// --- Routes ---`) is maintainable without a DI framework.

**Expected output**: All handlers return real data. Administration operations are audited. The service behaves as described in `p2.md` Section 1.1-D.

---

### Phase 4 — Quality and Hardening (Est. 1–2 days)

**Goals**: Connection pool tuning, login rate limits (if not done in Phase 1), TOTP backup codes, config hot-reload watcher.

**Tasks**:

4.1 **Configure pgxpool connection limits**. Set `MaxConns: 10`, `MinConns: 2`, `MaxConnLifetime: 30 * time.Minute` in `pgxpool.Config`.

4.2 **Configure Redis connection pool**. Set `PoolSize: 10`, `MinIdleConns: 2`, `DialTimeout: 3 * time.Second`, `ReadTimeout: 3 * time.Second`.

4.3 **Implement TOTP backup codes** (migration + repository + handler). New table `admin_totp_backup_codes (id, admin_id, code_hash, used_at)`. On `Enable2FA` confirmed, generate 10 codes, hash each with bcrypt, store. On login with TOTP fail, try backup code path.

4.4 **Consul Watch for config hot-reload** (optional). Start a long-poll watch on the `listen-stream/` prefix in a goroutine. On change detected, invalidate the Redis cache key for the changed config. This replaces the current approach where stale cache must expire naturally.

4.5 **Add password complexity validation** beyond `min=8`. Enforce at least one uppercase, one digit, one special character in `SetupRequest` using a custom validator.

4.6 **Consul Watch integration for JWT key rotation**. When `listen-stream/common/jwt_access_secret` changes in Consul, `TokenManager` must be notified to update its in-memory secret. Implement via an atomic pointer swap: `atomic.Pointer[[]byte]`.

**[Decision Required — DR-3]**  
JWT key rotation (4.6) requires active tokens signed with the old key to remain valid during a transition period.

**Option A — Token version field**: Add a `version` int claim to the JWT. Store the current valid version in Consul/Redis. On validation, reject tokens with `version < current_version - 1` (keep one previous version valid for a grace period).

**Option B — Key rotation with grace period**: Keep two keys in memory (current and previous). Validate against both. After N minutes, drop the previous key. Consul stores only the current key.

**Option C — Immediate invalidation**: Rotate the key and force all admin sessions to re-login. Appropriate for emergency security response.

**Recommendation**: Option B for planned rotations (minimal user disruption), Option C exposed as a `POST /api/v1/admin/auth/rotate-key?force=true` endpoint for emergencies triggered by a `SUPER_ADMIN`.

**Expected output**: Production-grade connection pooling. TOTP backup code flow complete. Config changes propagate within 30 seconds without service restart.

---

### Phase 5 — Cleanup and Documentation (Est. 0.5–1 day)

**Goals**: Remove all dead code and remaining TODOs. Document decision outcomes.

**Tasks**:

5.1 Delete `internal/middleware/middleware.go.old`.

5.2 Delete stub `AdminHandler.Login` method.

5.3 Remove all `_ = someVar // TODO` patterns — each must be either wired or the function rewritten.

5.4 Remove or update `internal/model/admin.go` (per DR-1 resolution).

5.5 Update `api.md` in the `api/` directory to reflect actual admin-svc endpoints.

5.6 Update `QUICKSTART.md` with new Consul keys required (`jwt_access_secret`, `jwt_refresh_secret`, `admin/allowed_origins`).

**Expected output**: Zero TODO comments in production code paths. `grep -r "TODO" internal/` returns only comments in test helpers (if any).

---

## 4. Compatibility and Migration Considerations

### 4.1 Backward Compatibility

**HTTP API**: No breaking changes to existing endpoints. The four public endpoints (`/setup`, `/auth/login`, `/auth/refresh`, `/system/status`) and `/health` keep their current paths and request/response shapes. The JWT access token payload (`user_id`, `role`, standard claims) does not change structure — clients continue to work.

**Database**: All migrations are additive (`ADD COLUMN IF NOT EXISTS`, new tables). No columns are renamed or dropped. The `full_name` column added in migration 003 follows this pattern and can be the reference model for future migrations.

**JWT secrets**: After Phase 1 (separate secrets), the admin frontend must perform a one-time re-login because existing tokens were signed with the old unified secret. This is acceptable — tokens expire within 15 minutes anyway.

### 4.2 Data Migration

**Audit logs in Redis → PostgreSQL**: No migration needed for historical data. Logs stored in Redis will expire naturally. From the cutover moment (end of Phase 2), all new logs go to PostgreSQL. Accept a gap in audit history.

**Config history**: Config mutations prior to Phase 2 have no history records. Accept blank history for pre-refactor changes. Post-cutover, all mutations are recorded.

**TOTP secrets**: If any admin currently has `totp_enabled = true` with a plain-text secret in the DB, the Phase 4 encryption of the stored secret requires a one-time migration script:
```sql
-- Run ONCE after deploying encrypted TOTP storage:
UPDATE admin_users
SET totp_secret = encrypt_aes256gcm(totp_secret, $master_key)
WHERE totp_secret IS NOT NULL AND totp_enabled = TRUE;
```
This script must run before the new service binary is deployed, or TOTP logins will fail mid-rollout.

**[Decision Required — DR-4]**  
If any production admin users have TOTP enabled before Phase 4 deploys:

**Option A — Forced re-enrollment**: Disable all TOTP on deploy. Admins re-enroll with the new encrypted flow.  
**Option B — One-time migration script** as above, run as part of the deployment procedure.

**Recommendation**: Option B if TOTP is actively in use. Option A if no admin has yet enabled TOTP (likely, given the TODO stub).

### 4.3 Downstream Service Impact

**proxy-svc** reads configuration from Consul and does not call admin-svc directly. No impact.

**auth-svc** and **sync-svc** do not depend on admin-svc at runtime. They read JWT signing keys from Consul. After Phase 1 introduces separate `jwt_access_secret` and `jwt_refresh_secret` Consul keys, all services that validate JWTs (proxy-svc, sync-svc) must be updated to read the new key names.

**[Decision Required — DR-5]**  
The JWT secret Consul key rename affects proxy-svc and sync-svc simultaneously.

**Option A — Parallel key write**: During a transition window, write the JWT secret to BOTH the old key (`common/jwt_secret`) and the new keys (`common/jwt_access_secret`). Deploy services one by one. Drop the old key after all services are updated.

**Option B — Flag day**: Update all services in one coordinated deployment. Simpler but requires downtime coordination.

**Recommendation**: Option A (parallel key write) for a zero-downtime rollout. Estimated transition window: 1 deploy cycle (~hours).

---

## 5. Testing Strategy

### 5.1 Unit Tests

**Target files and proposed test coverage**:

| File | Tests to Add |
|------|-------------|
| `service/auth_service.go` | Login with correct password; Login with wrong password; Login with TOTP enabled + correct code; Login with TOTP enabled + wrong code; Login with TOTP enabled + empty code; RefreshToken with valid token; RefreshToken with expired token; RefreshToken with user not found |
| `service/audit_service.go` | `LogOperation` writes to DB (mock `Querier`); `countRecentOperations` sliding window; `CheckAnomalousActivity` bulk disable threshold; `CheckAnomalousActivity` off-hours sensitivity |
| `service/config_service.go` | `Get` cache hit path; `Get` cache miss + Consul fetch; `Set` writes to Consul + clears cache + publishes notification; `GetWithVersion` (verify caching after Phase 2 fix) |
| `service/stats_service.go` | `RecordResponseTime` unique member insertion; `calculateAvgResponseTime` correct average; `AggregateDailyStats` reads from correct Redis keys |
| `service/totp_service.go` | `Verify` with valid code; `Verify` with invalid code; `ValidateWithWindow` (after bug fix, verify adjacent windows) |
| `pkg/jwt/jwt.go` | Generate + validate access token; expired token returns `ErrExpiredToken`; wrong secret returns `ErrInvalidToken`; wrong signing method rejected |
| `pkg/crypto/password.go` | Hash and verify roundtrip; corrupt hash returns error; timing-safe comparison |

**Framework**: Use `testing` stdlib with `github.com/stretchr/testify/assert`. Mock `Querier` using `mockery` or a hand-written mock implementing the `Querier` interface.

**Mock pattern example for `Querier`**:
```go
type mockQuerier struct {
    mock.Mock
}
func (m *mockQuerier) CreateOperationLog(ctx context.Context, arg CreateOperationLogParams) (OperationLog, error) {
    args := m.Called(ctx, arg)
    return args.Get(0).(OperationLog), args.Error(1)
}
```

### 5.2 Integration Tests

Integration tests use a real PostgreSQL and Redis instance (via `testcontainers-go` or a local Docker Compose file at `infra/docker-compose.dev.yml`).

**Scenarios**:

1. **Setup flow**: Call `/setup` → verify `system_status.initialized = true` → verify super admin row in DB.
2. **Login + Token flow**: Setup → Login → decode JWT → validate claims → call protected endpoint with token → verify 200.
3. **Login rate limit**: POST login 11 times with wrong password → 11th returns 429.
4. **Config update + history**: Update config → verify Consul KV updated → verify Redis cache cleared → verify config_histories row inserted in DB.
5. **Audit log persistence**: Call any state-mutating endpoint → verify `operation_logs` row in DB matches request metadata.
6. **Anomaly detection**: Simulate 20 rapid user-disable calls within 1 hour → verify `anomalous_activities` row inserted with `type = bulk_disable`.
7. **Token refresh**: Login → get refresh token → call refresh endpoint → verify new access token → verify old access token still valid until expiry.
8. **TOTP flow**: Enable 2FA → generate QR → verify secret stored → login with TOTP code → verify success → login without TOTP code → verify `ErrTOTPRequired`.

### 5.3 Load Tests

Tool: `k6` or `hey`.

**Scenarios**:

1. **Login throughput**: 100 concurrent users, 10 req/s each, 60 seconds. Assert: p99 latency < 500ms, error rate < 0.1%.
2. **Config read (hot path)**: 1000 concurrent GET `/config/{key}` requests. Assert: Redis cache hit rate > 95%, p99 < 50ms.
3. **Audit log write throughput**: 500 concurrent requests that each trigger an audit log write. Assert: no database connection pool exhaustion (monitor `pgxpool.Stat().AcquiredConns()`).
4. **Export under load**: Trigger 5 concurrent CSV export requests for 90-day audit logs. Assert: streaming response, no temp file accumulation, server memory stable.

### 5.4 Failure Injection Tests

Simulate infrastructure failures to verify graceful degradation:

1. **Redis unavailable during login**: Kill Redis → POST `/auth/login` → should succeed (JWT generation does not require Redis), return 200 with tokens. Rate limitingwill fail open (acceptable) or hard-fail with 503 depending on Phase 1 design choice.

   **[Decision Required — DR-6]**: If Redis is unavailable, should the rate limiter fail open (allow the request) or fail closed (block it)?  
   - Fail open: better availability, higher abuse risk during outage.  
   - Fail closed: harder security posture, risks legitimate admins being locked out during Redis failure.  
   Recommendation: Fail open with a log warning for rate limiting only.

2. **Consul unavailable during config read**: Kill Consul → GET `/config/{key}` → should return cached value from Redis if available, or 503 with `{"error": "config service unavailable"}`.

3. **PostgreSQL unavailable during audit log write**: Kill PostgreSQL → POST any state-mutating endpoint → the primary action (e.g., user disable) should still succeed using read-only cache; the audit log write failure should be logged but must NOT roll back the primary action (audit log is append-only; losing one entry is preferable to blocking the operation).

   **[Decision Required — DR-7]**: Should audit log write failure block the primary operation or be best-effort?  
   Recommendation: Best-effort (log the failure, return success to caller). Audit logs are monitoring infrastructure, not transactional data.

4. **JWT key rotation under load**: While 100 concurrent API calls are in flight, rotate `jwt_access_secret` in Consul. Assert: no 500 errors (Option B grace period), at most 401 errors for tokens signed with the now-expired old key after the transition window passes.

### 5.5 Streaming Behavior Tests

Relevant only after Phase 3 (streaming export):

1. Export 10,000 audit log rows as CSV. Assert: response begins streaming within 1 second (first bytes arrive), total download completes without OOM.
2. Export 10,000 rows as Excel. Assert: response returns complete XLSX; file is valid (open in LibreOffice/Excel without error).
3. Client disconnects mid-export. Assert: server goroutine terminates; no goroutine leak (check `runtime.NumGoroutine()` before and after).

---

## 6. Final Deliverables

### 6.1 Target Architecture of Refactored admin-svc

```
admin-svc/
├── cmd/
│   ├── main.go                  # Wiring only: DB, Redis, Consul, Services, Handlers, Router
│   └── reset_admin/main.go      # CLI tool (unchanged)
├── internal/
│   ├── handler/
│   │   ├── auth_handler.go      # Setup, Login, RefreshToken, Logout (real impl)
│   │   ├── admin_handler.go     # Admin CRUD + 2FA management (no Login duplicate)
│   │   ├── config_handler.go    # Get, List, Update, Delete, History, Rollback, ClearCache
│   │   ├── stats_handler.go     # RealtimeStats, DailyStats (from DB), Export (streaming)
│   │   └── audit_handler.go     # ListLogs, ExportLogs (streaming), ListAnomalies, Resolve
│   ├── middleware/
│   │   ├── auth.go              # JWTAuth(), RequireRole()
│   │   └── request_id.go        # RequestID()
│   ├── domain/                  # Keep: OperationLog, AnomalousActivity, DailyStats, RealtimeStats
│   │   ├── operation_log.go     # (model + constants, no AdminUser)
│   │   ├── anomalous_activity.go
│   │   └── daily_stats.go
│   ├── repository/              # sqlc-generated (pgx/v5) — source of truth
│   │   ├── db.go
│   │   ├── models.go
│   │   ├── querier.go
│   │   ├── admin_user.sql.go
│   │   ├── operation_log.sql.go
│   │   ├── anomalous_activity.sql.go
│   │   ├── config_history.sql.go
│   │   ├── daily_stats.sql.go
│   │   └── auth_repository.go   # Interface + pgx impl (replaces database/sql impl)
│   └── service/
│       ├── auth_service.go      # Injects TOTPService; TOTP validated; separate secrets
│       ├── audit_service.go     # Writes to PostgreSQL first; goroutine uses background ctx
│       ├── config_service.go    # GetWithVersion caches; CreateHistory → DB; Rollback()
│       ├── stats_service.go     # Fixed sliding window; DB-backed historical query
│       ├── export_service.go    # Streaming io.Writer methods only
│       └── totp_service.go      # Fixed ValidateWithWindow; GenerateBackupCodes
├── migrations/
│   ├── 001_create_admin_tables.up.sql
│   ├── 002_create_system_status.up.sql
│   ├── 003_add_full_name_to_admin_users.up.sql
│   └── 004_add_totp_backup_codes.up.sql   # (Phase 4)
└── pkg/
    ├── config/consul.go         # LoadAppConfig: separate jwt_access/refresh secrets
    ├── crypto/password.go       # (unchanged)
    ├── database/postgres.go     # Returns *pgxpool.Pool
    ├── jwt/jwt.go               # Separate access/refresh secrets; atomic rotation support
    └── migration/migration.go   # (unchanged)
```

**Removed**:
- `internal/middleware/middleware.go.old`
- `internal/model/admin.go`
- Stub `AdminHandler.Login` method body

### 6.2 Expected Improvements

| Metric | v1 Baseline | Refactored Target |
|--------|------------|-------------------|
| Audit log durability | Redis-only, 1000-entry cap, volatile | PostgreSQL, append-only, unlimited |
| TOTP enforcement | Bypass: any non-empty code accepted | Cryptographically verified via `pquerna/otp` |
| Protected route coverage | 0% (middleware commented out) | 100% of non-public routes |
| Config history persistence | Lost on every restart | Durable in PostgreSQL with rollback support |
| Refresh token validity | Broken (UUID ≠ username lookup) | Correct ID-based lookup |
| Anomaly detection reliability | Goroutine context cancelled silently | Background context, DB persisted |
| Stats aggregation | Never runs (no cron) | Nightly cron, DB-backed history |
| Export security | Writes to `/tmp`, path traversal risk | Streaming response, no disk I/O |
| JWT secret security | One shared secret | Two independent secrets |
| p99 config read latency | Consul round trip on every call | Redis cache hit < 5ms |
| DB connection management | Unbounded, no pool config | pgxpool with min/max tuning |

### 6.3 Remaining Technical Debt After Refactor

The following items are out of scope for this refactor but should be tracked:

1. **gRPC server**: `cmd/main.go` logs "gRPC server not yet implemented." `listen-stream-redesign.md` does not specify inter-service gRPC for admin-svc. This can remain HTTP-only unless a specific inter-service need arises.

2. **Admin frontend API versioning**: All routes are currently `/api/v1/admin/...`. No versioning strategy exists. If the admin frontend and admin-svc are deployed independently, a version mismatch protocol should be defined.

3. **Distributed tracing (OpenTelemetry)**: `listen-stream-redesign.md` section 2 mentions OTel integration. This refactor adds `X-Request-ID` propagation (sufficient for log correlation) but not full distributed tracing spans. OTel instrumentation is a follow-on task.

4. **Admin user pagination and search in list endpoint**: The sqlc `ListAdminUsers` query supports pagination but `AdminHandler` does not yet implement pagination parameters in the response envelope. This is a cosmetic but important UX item.

5. **Audit log retention policy**: The `DeleteOldOperationLogs` sqlc query exists but is never scheduled. A cron job to purge logs older than 90 days (configurable) should be added alongside the daily stats cron in Phase 2.

6. **`anomalous_activity.Details` field**: Currently `string` (plain text or JSON). Should be `jsonb` in the DB and `json.RawMessage` in the Go model to enable structured filtering. The migration would require `ALTER TABLE anomalous_activities ALTER COLUMN details TYPE jsonb USING details::jsonb`.

---

## Appendix A — Open Decisions Summary

| ID | Description | Phase Blocked | Options | Default Recommendation |
|----|-------------|---------------|---------|----------------------|
| DR-1 | Domain model consolidation strategy | Phase 0 | A: DDD mapping layer / B: Use sqlc types directly | Option A for AdminUser, Option B for aggregates |
| DR-2 | Dependency injection approach in main.go | Phase 3 | A: Flat wiring / B: Wire/fx framework | Option A (flat) |
| DR-3 | JWT key rotation grace period strategy | Phase 4 | A: Version claim / B: Dual-key grace / C: Force invalidate | Option B for planned, Option C for emergencies |
| DR-4 | TOTP secret encryption migration | Phase 4 | A: Force re-enrollment / B: Migration script | Option B if TOTP in active use |
| DR-5 | JWT secret Consul key rename rollout | Phase 1 | A: Parallel write transition / B: Flag day | Option A |
| DR-6 | Rate limiter behavior when Redis is down | Phase 1 | Fail open / Fail closed | Fail open |
| DR-7 | Audit log write failure impact on primary operation | Phase 2 | Block primary / Best-effort | Best-effort |

---

*End of document.*
