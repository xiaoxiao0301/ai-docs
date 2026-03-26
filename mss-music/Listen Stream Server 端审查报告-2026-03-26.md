# Listen Stream — Server 审查报告

**审查日期**: 2026-03-26  
**代码路径**: `services`  
**对比基准**: `server-review-2026-03-15.md`, `server-phaseC-roadmap.md`, `sync-svc-audit.md`, `user-svc-audit.md`

---

## 一、总体评分

| 维度 | 上次（2026-03-15） | 本次 | 变化 |
|---|---:|---:|---:|
| 核心功能完成度 | 78 | **93** | +15 |
| 架构升级完成度 | 85 | **96** | +11 |
| 代码质量 | 72 | **80** | +8 |
| 测试覆盖 | 45 | **48** | +3 |
| **综合得分** | 75 | **88** | +13 |

> 说明：所有 P0 安全问题及 P1 功能缺陷已修复，Phase I/II/III 主体任务已落地。

---

## 二、proxy-svc

### ✅ 已修复（摘要）

- `token_version` 校验已添加（本地 30s 缓存 + Redis 回查，失败时降级允许通过）
- 配置加载失败时使用 `DefaultAppConfig()` 降级启动
- `RateLimiter.cleanup()` 改为 LRU 驱逐（evictOldest，2000 条）并修正锁粒度
- `/auth/*` 和 `/devices/*` 通过 `AuthProxyHandler` 反向代理到 `auth-svc`（路径重写）
- 缓存预热 (`warmUpHotData`) 已启用并注册定期预热任务
- 健康检查增强：`HealthChecker.Check` 注册在 `/api/health`（检查 Redis/gRPC 依赖）
- Consul 配置热更新 watcher 已激活（30s 轮询）
- 歌词降级 URL 从 Consul 注入（不再硬编码）

### ✅ 本次已修复

| 编号 | 问题 | 修复方式 |
|---|---|---|
| P-1 | CORS 回显任意 Origin | `cors.go` 改为白名单模式，`allowedOrigins` 从 `AppConfig.CorsOrigins` 传入，不在列表中的 Origin 不设置跨域头 |
| P-2 | IP 绑定使用 `RemoteIP` | `auth.go` IP 绑定检查改为 `c.ClientIP()`，正确尊重 `SetTrustedProxies` 配置 |
| P-3 | Consul instanceID 硬编码 | `main.go` 改为 `proxy-svc-<svcHost>-<port>` 动态生成，与 sync-svc 保持一致 |
| TECH-DEBT | `config.go` 使用标准库 `log` | `config.go` 注入 `shared/pkg/logger`，所有 `log.Printf`/`Println` 替换为结构化日志 |
| TECH-DEBT | `AppConfig` 无 CORS 字段 | `AppConfig` 新增 `CorsOrigins []string`， Consul key `proxy-svc/cors_origins`，`DefaultAppConfig` 提供开发默认白名单 |

---

## 三、auth-svc

### ✅ 已修复与状态

- SMS 发送频率限制已改为 Redis 原子 `SETNX`（60s TTL），兼容降级逻辑
- 四级 SMS 提供商 fallback、JWT + Opaque RT、设备管理均运行正常

### ✅ 本次已修复

| 编号 | 问题 | 修复方式 |
|---|---|---|
| A-3 | gRPC `VerifyToken` 不校验 `token_version` | `VerifyToken` 在 JWT 签名验证通过后新增 Redis 回查：读取 `ls:user:{uid}:token_version`，若 Redis 版本大于 Claim 版本则返回 `VERSION_MISMATCH`；Redis 不可用时降级放行 |

---

## 四、user-svc

### ✅ P0 / P1 修复（要点）

- JWT 中间件已切换为 `sharedjwt.Manager.ValidateToken()`，不再使用硬编码 `test-user-id`
- 错误处理：401/403 区分，500 不再泄露底层 DB 错误
- 仓储 `GetByID` 在找不到记录时返回 `nil`，上层 Service 映射为对应的 `ErrNotFound`
- 歌单/收藏等路由参数修正并增加边界校验（page_size 上限等）
- `favorites` 唯一索引迁移已加 `WHERE deleted_at IS NULL`，并清理重复项
- 播放历史新增 `position_seconds` 字段与 `UpdatePlayProgress`（10s 节流）已就绪

### ✅ 本次已修复

| 编号 | 问题 | 修复方式 |
|---|---|---|
| U-1 | gRPC `ListPlaylists` 硬编码 1000 | `PlaylistService` 新增 `GetAllUserPlaylists`，内部分页次查询 + 安全上限 500 条；gRPC handler 改用新方法 |
| U-2 | `gin.Default()` 引入双重日志 | `startHTTPServer` 改为 `gin.New()` + `gin.Recovery()` + `middleware.CORS()`，边界清晰 |
| U-3 | 标准库 `log` 散见 4 处 | `event/publisher.go`、`handler/errors.go`、`repository/history_repo.go`、`service/cleanup_service.go` 均替换为 `shared/pkg/logger`；平台统一 |

---

## 五、sync-svc

### ✅ 审计问题修复（要点）

- gRPC 默认地址修正为 `auth-svc` 的 Consul 值，缺省 `localhost:9010`
- WebSocket 与 HTTP 路由的认证改为通过 auth-svc gRPC（带 5s LRU 缓存）
- 内部事件 API 增加 `X-Internal-Token` 校验中间件
- CORS 改为白名单模式，WebSocket origin 校验已启用（允许 Flutter 原生无 Origin）
- Consul instance id 改为 `sync-svc-<hostname>-<port>`，优雅关闭顺序修正，Prometheus 指标等已注册

### 状态

- sync-svc 状态良好，在线管理/离线消息/ACK 逻辑齐全，未发现阻塞性遗留问题。

---

## 六、admin-svc

### ✅ 已补全功能

- 管理员用户管理、配置管理、审计导出、异常检测（anomaly.Detector）已实现
- 禁用/撤销用户令牌会将 `token_version` 同步至 Redis，proxy-svc 可在 30s 内生效

### ✅ 本次已修复

| 编号 | 问题 | 修复方式 |
|---|---|---|
| A-1 | Consul 不可达硬终止 | `cmd/main.go` 改为先尝试 Consul，失败时降级到 `DefaultAppConfig()`，不再 Fatal |
| A-2 | 内部 crypto 与 shared crypto 边界不明 | `pkg/crypto/aes.go` 添加包级隔离文档注释，明确仅用于 admin-svc 自身字段加密，禁止与 shared 数据交叉 |
| AD-1 | 全程标准库 `log` | 新增 `pkg/logger`（zap），`cmd/main.go` 全量替换；`pkg/config/consul.go` 内部警告替换为 zap |
| AD-2 | Consul 热更新 Watcher 未集成 | `pkg/config/consul.go` 新增 `Watcher` 类型；`cmd/main.go` 启动并在 defer 中 Stop |

---

## 七、优先级清单（建议顺序）

| 优先级 | 编号 | 服务 | 问题 |
|---:|---|---|---|
| ~~🔴 高~~ | ~~A-1~~ | ~~admin-svc~~ | ~~Consul 不可达导致硬终止，需降级启动~~ ✅ 已修复 |
| ~~🟠 中~~ | ~~A-2~~ | ~~admin-svc~~ | ~~admin-svc 内部 crypto 与 shared crypto 差异~~ ✅ 已明确边界 |
| ~~🟠 中~~ | ~~P-1~~ | ~~proxy-svc~~ | ~~CORS 回显任意 Origin + Credentials，需改为白名单~~ ✅ 已修复 |
| ~~🟠 中~~ | ~~U-1~~ | ~~user-svc~~ | ~~gRPC `ListPlaylists` 忽略分页，硬编码 1000 条~~ ✅ 已修复 |
| ~~🟡 低~~ | ~~P-2~~ | ~~proxy-svc~~ | ~~IP 绑定使用 `c.RemoteIP()`~~ ✅ 已修复 |
| ~~🟡 低~~ | ~~P-3~~ | ~~proxy-svc~~ | ~~Consul 注册 instanceID 硬编码~~ ✅ 已修复 |
| ~~🟡 低~~ | ~~U-2~~ | ~~user-svc~~ | ~~`gin.Default()` 与日志不一致~~ ✅ 已修复 |
| ~~🟡 低~~ | ~~U-3~~ | ~~user-svc~~ | ~~若干处使用标准库 `log`~~ ✅ 已修复 |
| ~~🟡 低~~ | ~~A-3~~ | ~~auth-svc~~ | ~~gRPC `VerifyToken` 未校验 `token_version`~~ ✅ 已修复 |
| ~~🟡 低~~ | ~~AD-1~~ | ~~admin-svc~~ | ~~全服务统一结构化日志未完成~~ ✅ 已修复 |
| ~~🟡 低~~ | ~~AD-2~~ | ~~admin-svc~~ | ~~Consul 热更新 Watcher 未集成~~ ✅ 已修复 |

---

## 八、结论

代码库整体质量显著提升；审查报告列出的全部 P0/P1 安全和功能缺降已修复，路线图 Phase I（安全修复）、Phase II（功能补全）和 Phase III（架构稳定）的主体任务已全部落地。审查报告中所有 11 项遗留问题均已修复，第一次实现跨服务的 `token_version` 完整镢锁链路（proxy-svc 缓存回查 + auth-svc gRPC 直接拦截）。建议后续覆盖关键流程的集成数据库/单元测试。
