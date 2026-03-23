# Listen Stream 管理后台 (dashboard-admin) 落地实施计划

> **基于**: admin-dashboard-design.md v2.0 & admin-development-guide.md v1.0  
> **版本**: v1.0  
> **制定日期**: 2026-03-18  
> **项目**: dashboard-admin（React 19 + TypeScript + Vite）  
> **当前完成度**: 约 38/100（UI 框架已就绪，API 集成与测试均缺失）

---

## 一、执行总览

### 1.1 阶段划分

```
Sprint 1（1周）  ──► 安全修复 + API 层建立 + 路由保护         [阻塞上线]
Sprint 2（1周）  ──► 核心页面接入真实 API（用户/管理员/配置）  [功能完整性]
Sprint 3（1.5周）──► 高级功能（统计/审计/个人）+ UI 细化      [产品完整性]
Sprint 4（1周）  ──► 测试补全 + 文档 + 验收                   [交付质量]
```

### 1.2 任务总量

| 优先级 | 任务数 | 预估工时 |
|-------|-------|---------|
| P0 安全/阻塞 | 4 | ~12h |
| P1 核心 API 集成 | 6 | ~28h |
| P2 功能补全 | 7 | ~30h |
| P3 测试与文档 | 5 | ~16h |
| **合计** | **22** | **~86h** |

### 1.3 前置依赖关系

```
B1（API 基础 URL 修复）────► B3（所有 API 模块建立）────► Sprint 2 全部任务
B2（ProtectedRoute 启用）──► Sprint 2 各页面（权限验证前置依赖）
B4（角色枚举统一）─────────► B3、B2（类型系统前置依赖）
API 模块（users/config）──► F1（用户管理真实数据）
API 模块（admins）────────► F2（管理员管理真实数据）
API 模块（audit/stats）──► F3（统计页面）、F4（审计页面）
```

---

## 二、当前完成度评估

### 2.1 基础设施完成度

| 模块 | 状态 | 备注 |
|------|------|------|
| Vite + React 19 + TS 工程 | ✅ 完整 | 工程结构、构建配置就绪 |
| Tailwind CSS 主题系统 | ✅ 完整 | 深色/浅色模式、品牌色 `#ec5b13` 已对齐设计稿 |
| React Router 路由框架 | ✅ 完整（⚠️ 认证有缺） | 所有路由声明完毕，但 `ProtectedRoute` 被注释掉 |
| Zustand 状态管理 | ✅ 完整 | `authStore`、`themeStore`、`notificationStore` 均已建立 |
| Axios 客户端 | ⚠️ 部分 | 实例已建立，但 API base URL 缺少 `/api/v1` 前缀 |
| TanStack Query | ⚠️ 仅安装 | 依赖已在 `package.json`，但未实际用于任何页面 |
| 布局组件 | ✅ 完整 | `AppLayout`、`Sidebar`、`Header`、`Breadcrumb` 已实现 |

### 2.2 页面完成度（UI vs 功能）

| 页面 | UI 完成度 | API 集成 | 设计对齐度 |
|------|----------|---------|-----------|
| Setup（初始化向导） | ✅ 完整 | ✅ 已接入 | ✅ 高度对齐 |
| Login（登录） | ✅ 完整 | ✅ 已接入 | ✅ 高度对齐 |
| Dashboard（仪表盘） | ✅ 完整 | ❌ 纯 Mock | ✅ 高度对齐（已按 design 目录对齐） |
| Users（用户管理） | ✅ 完整（列表） | ❌ 纯 Mock | ✅ 基本对齐 |
| Analytics（数据统计） | ✅ 完整（图表） | ❌ 纯 Mock | ✅ 基本对齐 |
| Audit（审计日志） | ✅ 完整（列表+筛选） | ❌ 纯 Mock | ✅ 基本对齐 |
| Admins（管理员管理） | ✅ 完整（列表+创建Modal） | ❌ 纯 Mock | ⚠️ 角色不一致 |
| Config（系统配置） | ✅ 完整（4个Tab） | ❌ 纯 Mock | ✅ 基本对齐 |
| Profile（个人设置） | ✅ 完整 | ❌ 纯 Mock | ✅ 基本对齐 |
| 403 / 404 | ✅ 完整 | — | — |

**缺失页面**（设计文档要求但未实现）:
- `UserDetailPage`（用户详情 + 设备列表）
- `ConfigHistoryPage`（配置变更历史与回滚）
- 监控告警页（P2，设计文档有完整草图）
- 内容管理页（P2）
- 系统工具页（P2）

### 2.3 API 模块完成度

| API 模块文件 | 状态 | 覆盖接口 |
|-------------|------|---------|
| `api/auth.ts` | ✅ 已实现 | setup、login、refresh、logout、systemStatus |
| `api/client.ts` | ⚠️ URL 前缀错误 | 基础 Axios 实例 |
| `api/users.ts` | ❌ 缺失 | ListUsers、GetUser、DisableUser、EnableUser、RevokeTokens |
| `api/admins.ts` | ❌ 缺失 | ListAdmins、CreateAdmin、UpdateAdmin、DeleteAdmin、2FA 管理 |
| `api/config.ts` | ❌ 缺失 | GetConfig、ListConfigs、UpdateConfig、GetHistory、Rollback |
| `api/audit.ts` | ❌ 缺失 | ListOperationLogs、ExportLogs、ListAnomalies、ResolveAnomaly |
| `api/stats.ts` | ❌ 缺失 | GetRealtimeStats、GetDailyStats、ExportDailyStats |

### 2.4 测试覆盖情况

基于对 `dashboard-admin/src/` 目录的完整扫描：

- **单元测试文件数量**: 0
- **集成测试文件数量**: 0
- **E2E 测试文件数量**: 0（`@playwright/test` 已安装但无任何测试文件）
- **当前测试覆盖率**: **0%**

`vitest` 与 `@playwright/test` 均已作为 devDependency 声明，但 `vitest.config.ts` 缺失，无任何 `__tests__`、`*.test.ts`、`*.spec.ts` 文件。

### 2.5 当前风险汇总

| 风险 | 严重程度 | 详情 |
|------|---------|------|
| ProtectedRoute 被注释掉 | 🔴 严重 | `router/index.tsx` 中认证保护逻辑被注释，任何人可访问所有页面 |
| API URL 前缀缺失 | 🔴 严重 | 前端调用 `/admin/auth/login`，服务器响应 `/api/v1/admin/auth/login`，所有 API 调用均会 404 |
| 全量 Mock 数据 | 🔴 严重 | 除 Login/Setup 外，所有页面仅展示静态 Mock，无法反映真实业务状态 |
| 角色枚举不一致 | 🟠 高 | `Admins.tsx` 使用 `MODERATOR/SUPPORT/ANALYST`，后端定义为 `SUPER_ADMIN/ADMIN/AUDITOR` |
| Access Token 存储在 localStorage | 🟠 高 | 存在 XSS 风险（OWASP A02），应迁移至内存 + HttpOnly Cookie |
| Refresh Token 双重持久化 | 🟡 中 | `authStore`（Zustand persist）与 `axios client.ts` 均独立维护 token，存在不一致风险 |
| 0% 测试覆盖 | 🟡 中 | 关键认证逻辑、权限验证、API Layer 均无测试保障 |
| 缺失 User Detail 页面 | 🟡 中 | 设计文档 P0 功能，当前仅有列表视图 |

---

## 三、功能架构

### 3.1 功能域划分

```
dashboard-admin
│
├── 🔐 身份认证域（Auth Domain）
│   ├── Setup（首次初始化，3步向导）
│   ├── Login（用户名 + 密码 + TOTP）
│   └── ProtectedRoute（认证 + 角色权限守卫）
│
├── 📊 仪表盘域（Dashboard Domain）
│   ├── 实时指标卡片（活跃用户、今日播放、总请求数、错误率）
│   ├── 用户增长趋势图（7天/30天 AreaChart，接入 /stats/daily）
│   ├── 系统健康状态（各微服务 uptime + 响应时间）
│   └── 最近告警列表（接入 /audit/anomalies）
│
├── 👥 用户管理域（Users Domain）
│   ├── UsersPage（列表 + 搜索 + 状态筛选 + 分页）
│   ├── UserDetailPage（基本信息 + 设备列表 + 操作历史）
│   └── 批量操作（禁用/启用/吊销 Token）
│
├── 👨‍💼 管理员管理域（Admins Domain）
│   ├── AdminsPage（列表 + 创建 + 编辑 + 删除）
│   ├── CreateAdminModal（表单 + 角色分配）
│   └── 2FA 管理（启用/禁用 TOTP）
│
├── ⚙️ 配置管理域（Config Domain）
│   ├── ConfigPage（API/JWT/SMS/功能开关 4个Tab）
│   │   ├── API 配置（QQ Music / NetEase / Kuwo 切换）
│   │   ├── JWT 配置（密钥、过期时间、轮换策略）
│   │   ├── SMS 配置（主备 Provider）
│   │   └── Feature Toggles（功能开关）
│   └── ConfigHistoryPage（变更记录 + 回滚）
│
├── 📝 审计日志域（Audit Domain）
│   ├── AuditLogsPage（日志列表 + 多维筛选 + 详情弹窗）
│   ├── AnomaliesSection（异常活动列表 + 处置）
│   └── 导出（Excel/CSV 流式下载）
│
├── 📈 数据统计域（Analytics Domain）
│   ├── 用户统计 Tab（增长趋势 + 会员分布 + 设备分布）
│   ├── 内容统计 Tab（曲风播放排行 BarChart）
│   └── 性能统计 Tab（请求量 + 平均响应时间趋势）
│
└── 🧑 个人设置域（Profile Domain）
    ├── 基本信息编辑
    ├── 密码修改
    ├── TOTP 2FA 绑定（QR Code + 验证码激活）
    └── 通知 + 偏好设置
```

### 3.2 页面路由结构

```typescript
const routes = [
  { path: '/setup',    element: <Setup />,    guard: 'public-only' },
  { path: '/login',    element: <Login />,    guard: 'public-only' },
  { path: '/403',      element: <Forbidden /> },
  {
    path: '/',
    element: <ProtectedRoute />,  // ← 当前被注释，需恢复
    children: [
      { element: <AppLayout />, children: [
        { path: 'dashboard',           element: <Dashboard /> },
        { path: 'users',               element: <Users /> },
        { path: 'users/:id',           element: <UserDetail /> },     // ← 待建
        { path: 'analytics',           element: <Analytics /> },
        { path: 'audit',               element: <Audit /> },
        { path: 'admins',              element: <Admins />,           requiredRole: ['SUPER_ADMIN'] },
        { path: 'config',              element: <Config />,           requiredRole: ['SUPER_ADMIN', 'ADMIN'] },
        { path: 'config/history/:key', element: <ConfigHistory /> },  // ← 待建
        { path: 'profile',             element: <Profile /> },
      ]}
    ]
  }
];
```

---

## 四、API 集成计划

### 4.1 服务端 API 全量清单（admin-svc）

服务器基础地址: `http://localhost:8005/api/v1`

| API 端点 | 方法 | 权限要求 | 前端状态 | 对应页面 |
|---------|------|---------|---------|---------|
| `/admin/system/status` | GET | Public | ✅ 已集成 | Setup |
| `/admin/setup` | POST | Public | ✅ 已集成 | Setup |
| `/admin/auth/login` | POST | Public | ⚠️ URL 错误 | Login |
| `/admin/auth/refresh` | POST | Public | ⚠️ URL 错误 | Auto |
| `/admin/auth/logout` | POST | JWT | ⚠️ URL 错误 | Header |
| `/admin/admins` | GET | SUPER_ADMIN | ❌ 未集成 | Admins |
| `/admin/admins` | POST | SUPER_ADMIN | ❌ 未集成 | Admins |
| `/admin/admins/:id` | GET | SUPER_ADMIN | ❌ 未集成 | Admins |
| `/admin/admins/:id` | PUT | SUPER_ADMIN | ❌ 未集成 | Admins |
| `/admin/admins/:id` | DELETE | SUPER_ADMIN | ❌ 未集成 | Admins |
| `/admin/admins/2fa/enable` | POST | JWT (own) | ❌ 未集成 | Profile |
| `/admin/admins/2fa/verify` | POST | JWT (own) | ❌ 未集成 | Profile |
| `/admin/admins/2fa/disable` | POST | JWT (own) | ❌ 未集成 | Profile |
| `/admin/users` | GET | ADMIN+ | ❌ 未集成 | Users |
| `/admin/users/:id` | GET | ADMIN+ | ❌ 未集成 | UserDetail |
| `/admin/users/:id/disable` | PUT | SUPER_ADMIN | ❌ 未集成 | Users |
| `/admin/users/:id/enable` | PUT | SUPER_ADMIN | ❌ 未集成 | Users |
| `/admin/users/:id/revoke-tokens` | POST | SUPER_ADMIN | ❌ 未集成 | UserDetail |
| `/admin/configs` | GET | ADMIN+ | ❌ 未集成 | Config |
| `/admin/configs/:key` | GET | ADMIN+ | ❌ 未集成 | Config |
| `/admin/configs/:key` | PUT | ADMIN+ | ❌ 未集成 | Config |
| `/admin/configs/:key` | DELETE | ADMIN+ | ❌ 未集成 | Config |
| `/admin/configs/:key/history` | GET | ADMIN+ | ❌ 未集成 | ConfigHistory |
| `/admin/configs/history/:id/rollback` | POST | ADMIN+ | ❌ 未集成 | ConfigHistory |
| `/admin/audit/logs` | GET | All JWT | ❌ 未集成 | Audit |
| `/admin/audit/logs/export` | GET | All JWT | ❌ 未集成 | Audit |
| `/admin/audit/anomalies` | GET | All JWT | ❌ 未集成 | Audit / Dashboard |
| `/admin/audit/anomalies/:id/resolve` | POST | All JWT | ❌ 未集成 | Audit |
| `/admin/stats/realtime` | GET | All JWT | ❌ 未集成 | Dashboard |
| `/admin/stats/daily` | GET | All JWT | ❌ 未集成 | Analytics / Dashboard |
| `/admin/stats/daily/export` | GET | All JWT | ❌ 未集成 | Analytics |

**统计**: 总计 31 个端点，已正确集成 2 个（Setup），URL 有误 3 个（Login/Refresh/Logout），未集成 26 个。

### 4.2 关键数据模型

**`AdminUser`（已定义于 `types/auth.ts`，需与后端对齐）**

```typescript
interface AdminUser {
  id: string;
  username: string;
  email: string;
  full_name: string;
  role: 'SUPER_ADMIN' | 'ADMIN' | 'AUDITOR';  // ← 当前 Admins.tsx 中错误使用了 MODERATOR/SUPPORT/ANALYST
  status: 'active' | 'disabled';
  totp_enabled: boolean;
  last_login_at?: string;
  created_at: string;
}
```

**`AppUser`（后端 user_handler 返回，前端暂未定义）**

```typescript
interface AppUser {
  id: string;
  phone: string;        // 用户以手机号注册，无 email/username
  is_active: boolean;
  token_version: number;
  created_at: string;
  updated_at: string;
}
```

**`OperationLog`（audit_handler 返回）**

```typescript
interface OperationLog {
  id: string;
  admin_id: string;
  admin_name: string;
  operation: string;
  resource: string;
  resource_id?: string;
  action: string;
  details?: Record<string, unknown>;
  request_id?: string;
  ip: string;
  user_agent?: string;
  status: 'success' | 'failed';
  error_msg?: string;
  duration: number;       // 毫秒
  created_at: string;
}
```

**`DailyStats`（stats_handler 返回）**

```typescript
interface DailyStats {
  date: string;           // YYYY-MM-DD
  total_users: number;
  new_users: number;
  active_users: number;
  total_requests: number;
  success_requests: number;
  failed_requests: number;
  error_rate: number;     // 百分比 decimal
  avg_response_time: number; // 毫秒
  total_favorites: number;
  total_playlists: number;
  total_plays: number;
}
```

### 4.3 权限模型与路由守卫对应关系

| 角色 | 可访问路由 | 特殊限制 |
|------|----------|---------|
| `SUPER_ADMIN` | 全部路由 | 无 |
| `ADMIN` | dashboard、users(只读)、analytics、audit、config(读写) | 不可访问 `/admins` |
| `AUDITOR` | dashboard、audit(只读)、analytics | 不可访问 users、admins、config |

---

## 五、UI/UX 实施要求

### 5.1 已落地设计规范

以下规范已在当前代码中正确实施，须在后续迭代中保持：

- **品牌主色**: `#ec5b13`（橙色）— 已一致应用于按钮、链接、激活状态
- **暗色模式**: Tailwind `dark:` 变体全面覆盖，通过 `themeStore` 切换
- **布局结构**: Sidebar（可折叠，w-64/w-16）+ Header（sticky，backdrop-blur）+ 主内容区
- **间距规范**: 卡片 `p-6`、主内容 `mb-8`、栅格 `gap-6`
- **字体层次**: 页面标题 `text-3xl font-black`、卡片标题 `text-lg font-bold`、标签 `text-sm font-semibold`
- **圆角规范**: 卡片 `rounded-xl`、按钮 `rounded-xl`、输入框 `rounded-lg`
- **阴影规范**: 卡片 `shadow-sm`、主操作按钮 `shadow-lg shadow-[#ec5b13]/20`

### 5.2 待完善 UI 细节

**交互状态补全**（当前 Mock 场景下缺失）:
- 所有数据加载阶段需添加 Skeleton Loading 动效（替换当前空白或 spinner）
- API 操作失败后须在对应操作按钮旁展示错误信息，而非仅 toast
- 表格行 hover 状态、选中状态已有框架，需确保真实选中后批量操作按钮正确激活

**用户管理页面**:
- 加入 `UserDetailModal` 或独立 `UserDetailPage`（设计文档 P0 要求）
- 用户 `phone` 字段需脱敏展示（如 `138 **** 5678`，`formatPhoneNumber()` 已在 `utils.ts` 提供）
- 批量禁用 → 弹出确认 Dialog，展示影响用户数

**Config 页面**:
- 密钥类字段（API Key、JWT Secret）需遮码展示，提供"点击查看/复制"交互
- 保存前需展示变更预览对比（old value → new value）
- 配置更新成功后触发 `notificationStore.addNotification()`

**审计日志页面**:
- 日志详情弹窗需格式化展示 `details` JSON 字段（当前 Mock 只展示字符串）
- 异常活动（Anomalies）需单独区块或 Tab 展示，支持"已处置/未处置"分类

**Dashboard 页面**:
- 系统健康状态卡片接入真实数据后，`status` 字段需处理 `degraded`/`unhealthy` 视觉状态（当前仅 `healthy`）
- 告警列表接入 `/audit/anomalies` 接口后需处理"无告警"空状态

### 5.3 与 client 端（lis-client）风格对齐

| 设计维度 | lis-client 风格 | dashboard-admin 现状 | 对齐动作 |
|---------|----------------|---------------------|---------|
| 品牌色 | `primary = #ec5b13` | ✅ 一致 | 无需调整 |
| 字体方案 | Inter / System | ✅ 一致 | 无需调整 |
| 深色模式 | 支持 | ✅ 支持 | 无需调整 |
| 组件库基础 | Radix UI | ✅ 一致 | 无需调整 |
| 图表库 | Recharts | ✅ 一致 | 无需调整 |
| 动画风格 | 微动效（transition-all） | ✅ 已应用 | 保持一致 |

---

## 六、开发计划与里程碑

### M1 — 安全修复 + API 层建立（Sprint 1，1周）

> **目标**: 消除安全漏洞，建立前端 API 层，确保 Login/Setup 流程端到端可用。  
> **验收标准**: 未登录用户无法访问任何受保护页面；Login/Setup 使用真实后端；API URL 路径正确。

---

#### Task B1 ｜修复 API Base URL 前缀缺失

**优先级**: P0 | **工时**: 0.5h | **风险**: 低

**问题**: `api/client.ts` 中 `BASE_URL` 仅指向 `http://localhost:8005`，而服务端所有路由均挂载在 `/api/v1` 前缀下，导致全部 API 请求 404。

**实施步骤**:

1. 修改 `src/api/client.ts`，在 `baseURL` 后拼接 `/api/v1`：
   ```typescript
   const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || 'http://localhost:8005';
   
   export const apiClient = axios.create({
     baseURL: `${API_BASE_URL}/api/v1`,
     // ...
   });
   ```

2. 更新 `src/api/auth.ts`，同步修正 axios 内部直接调用的路径（refresh token 处）：
   ```typescript
   const response = await axios.post(`${API_BASE_URL}/api/v1/admin/auth/refresh`, {
   ```

**验收标准**:
- [ ] `POST http://localhost:8005/api/v1/admin/auth/login` 返回 200 而非 404
- [ ] `GET http://localhost:8005/api/v1/admin/system/status` 正常响应

---

#### Task B2 ｜恢复 ProtectedRoute 认证守卫

**优先级**: P0 | **工时**: 1h | **风险**: 低

**问题**: `src/router/index.tsx` 中 `ProtectedRoute` 被注释，任何未登录用户均可访问全部受保护页面，违反 OWASP A01（访问控制失效）。

**实施步骤**:

1. 恢复 `router/index.tsx` 中的 `ProtectedRoute` 包裹：
   ```tsx
   {
     path: '/',
     element: <ProtectedRoute />,  // 取消注释
     children: [/* ... */]
   }
   ```

2. 为管理员管理页面添加角色守卫：
   ```tsx
   {
     path: 'admins',
     element: (
       <Suspense fallback={<LoadingFallback />}>
         <ProtectedRoute requiredRole={['SUPER_ADMIN']} />
       </Suspense>
     ),
     children: [{ index: true, element: <Admins /> }]
   }
   ```

3. 验证 `ProtectedRoute` 正确读取 `authStore` 中的 `isAuthenticated`（当前已实现，确认 `useAuth` hook 路径正确）。

**验收标准**:
- [ ] 未登录访问 `/dashboard` 自动跳转到 `/login`
- [ ] 已登录访问 `ADMIN` 角色操作 `/admins` 跳转到 `/403`
- [ ] 已登录的 `SUPER_ADMIN` 正常访问全部页面

---

#### Task B3 ｜建立完整 API 模块层

**优先级**: P0 | **工时**: 4h | **风险**: 低

**问题**: `src/api/` 目录仅有 `auth.ts`、`client.ts`、`types.ts` 三个文件，用户管理、配置、审计、统计等所有业务模块均无对应 API 封装，导致所有页面使用 Mock 数据。

**实施步骤**:

**Step 1 — 补全 `api/types.ts`** 中缺失的类型（AppUser、OperationLog、DailyStats、ConfigItem、ConfigHistory、AnomalousActivity 等，详见第四章 4.2 节）。

**Step 2 — 创建 `src/api/users.ts`**:
```typescript
export const usersApi = {
  list: (params: { page?: number; size?: number; status?: string }) =>
    apiClient.get<PaginatedResponse<AppUser>>('/admin/users', { params }),
  get: (id: string) =>
    apiClient.get<AppUser>(`/admin/users/${id}`),
  disable: (id: string) =>
    apiClient.put(`/admin/users/${id}/disable`),
  enable: (id: string) =>
    apiClient.put(`/admin/users/${id}/enable`),
  revokeTokens: (id: string) =>
    apiClient.post(`/admin/users/${id}/revoke-tokens`),
};
```

**Step 3 — 创建 `src/api/admins.ts`**:
```typescript
export const adminsApi = {
  list: (params: { page?: number; size?: number; status?: string }) =>
    apiClient.get('/admin/admins', { params }),
  create: (data: CreateAdminRequest) =>
    apiClient.post('/admin/admins', data),
  get: (id: string) =>
    apiClient.get(`/admin/admins/${id}`),
  update: (id: string, data: UpdateAdminRequest) =>
    apiClient.put(`/admin/admins/${id}`, data),
  delete: (id: string) =>
    apiClient.delete(`/admin/admins/${id}`),
  enable2FA: () => apiClient.post('/admin/admins/2fa/enable'),
  verify2FA: (code: string) => apiClient.post('/admin/admins/2fa/verify', { code }),
  disable2FA: (code: string) => apiClient.post('/admin/admins/2fa/disable', { code }),
};
```

**Step 4 — 创建 `src/api/config.ts`**:
```typescript
export const configApi = {
  list: (prefix?: string) =>
    apiClient.get<{ configs: ConfigItem[]; count: number }>('/admin/configs', {
      params: { prefix },
    }),
  get: (key: string) =>
    apiClient.get<ConfigItem>(`/admin/configs/${key}`),
  update: (key: string, value: string, reason?: string) =>
    apiClient.put(`/admin/configs/${key}`, { value, reason }),
  delete: (key: string) =>
    apiClient.delete(`/admin/configs/${key}`),
  getHistory: (key: string, params?: { page?: number; size?: number }) =>
    apiClient.get<ConfigHistory[]>(`/admin/configs/${key}/history`, { params }),
  rollback: (historyId: string) =>
    apiClient.post(`/admin/configs/history/${historyId}/rollback`),
};
```

**Step 5 — 创建 `src/api/audit.ts`**:
```typescript
export const auditApi = {
  listLogs: (params: AuditLogParams) =>
    apiClient.get<AuditLogListResponse>('/admin/audit/logs', { params }),
  exportLogs: (params: AuditExportParams) =>
    apiClient.get('/admin/audit/logs/export', {
      params,
      responseType: 'blob',
    }),
  listAnomalies: () =>
    apiClient.get<AnomalyListResponse>('/admin/audit/anomalies'),
  resolveAnomaly: (id: string) =>
    apiClient.post(`/admin/audit/anomalies/${id}/resolve`),
};
```

**Step 6 — 创建 `src/api/stats.ts`**:
```typescript
export const statsApi = {
  getRealtime: () =>
    apiClient.get<RealtimeStats>('/admin/stats/realtime'),
  getDaily: (params: { start_date: string; end_date: string }) =>
    apiClient.get<{ stats: DailyStats[]; count: number }>('/admin/stats/daily', { params }),
  exportDaily: (params: { start_date: string; end_date: string }) =>
    apiClient.get('/admin/stats/daily/export', {
      params,
      responseType: 'blob',
    }),
};
```

**验收标准**:
- [ ] 所有 6 个 API module 文件建立完毕
- [ ] TypeScript 无任何类型错误
- [ ] 通过浏览器 Network 面板确认各 API 调用路径正确

---

#### Task B4 ｜统一角色枚举

**优先级**: P0 | **工时**: 1h | **风险**: 低

**问题**: `Admins.tsx` 中的 Mock 数据和 `rolePermissions` 使用 `MODERATOR/SUPPORT/ANALYST`，与后端 `admin_users` 表中 `role` 字段（`SUPER_ADMIN/ADMIN/AUDITOR`）不一致，接入真实 API 后将导致角色渲染错误。

**实施步骤**:

1. 修正 `Admins.tsx` 中的 Mock 数据和 `rolePermissions` 对象，使其与 `types/auth.ts` 中已定义的 `AdminUser.role` 保持一致：
   ```typescript
   const rolePermissions: Record<string, string[]> = {
     SUPER_ADMIN: ['全部权限'],
     ADMIN: ['用户管理', '内容审核', '查看日志', '配置管理（读写）'],
     AUDITOR: ['查看日志', '导出报表', '查看统计'],
   };
   ```

2. 更新角色 Badge 的颜色映射和 CreateAdminModal 中的 `<select>` 选项。

**验收标准**:
- [ ] `Admins.tsx` 中角色显示与后端定义完全一致
- [ ] `src/api/types.ts` 与 `src/types/auth.ts` 中的 role 枚举定义一致，消除重复定义

---

### M2 — 核心页面接入真实 API（Sprint 2，1周）

> **目标**: 所有 P0 核心页面（Dashboard、Users、Admins、Config）连通真实后端数据，用 TanStack Query 管理服务端状态。  
> **验收标准**: 页面加载展示真实数据；增删改查操作立即反映在列表；Loading/Error 状态正确呈现。

---

#### Task F1 ｜用户管理页面接入真实 API

**优先级**: P1 | **工时**: 5h | **风险**: 低 | **依赖**: B1、B3

**实施步骤**:

**Step 1** — 在 `Users.tsx` 中引入 TanStack Query，用 `useQuery` 替换 `mockUsers`：
```typescript
const { data, isLoading, error } = useQuery({
  queryKey: ['users', page, statusFilter, searchTerm],
  queryFn: () => usersApi.list({ page, size: 10, status: statusFilter !== 'all' ? statusFilter : undefined }),
  staleTime: 30_000,
});
```

**Step 2** — 添加 Skeleton Loading 组件（参考 Dashboard 卡片样式，使用 `animate-pulse`）。

**Step 3** — 为"禁用"/"启用"操作接入 `useMutation`，操作成功后调用 `queryClient.invalidateQueries(['users'])`。

**Step 4** — 建立 `UserDetailPage`（`src/pages/UserDetail.tsx`）并在 router 中注册 `/users/:id`，展示 `AppUser` 字段。注意 `phone` 使用 `formatPhoneNumber()` 脱敏。

**验收标准**:
- [ ] 用户列表展示真实手机号数据（脱敏）
- [ ] 分页功能与后端 total/page 正确联动
- [ ] 禁用用户后列表自动刷新，状态正确变更
- [ ] 搜索（服务端）无 XSS 风险（Axios 自动 encode，无需手动处理）

---

#### Task F2 ｜管理员管理页面接入真实 API

**优先级**: P1 | **工时**: 5h | **风险**: 中（需 SUPER_ADMIN 权限测试）| **依赖**: B1、B3、B4

**实施步骤**:

1. 用 `useQuery(['admins'], adminsApi.list)` 替换 `mockAdmins`。
2. CreateAdminModal 表单提交改用 `adminsApi.create()`，成功后关闭 Modal 并刷新列表。
3. 为删除操作添加二次确认 Dialog（使用已存在的 `components/ui/Dialog.tsx`）。
4. 接入 `adminsApi.update()` 实现在线编辑角色/状态。

**验收标准**:
- [ ] 管理员列表展示真实数据，`AUDITOR` 角色等正确显示
- [ ] 创建管理员后列表自动更新
- [ ] 删除操作有二次确认，误操作保护正常
- [ ] 非 SUPER_ADMIN 访问此页面重定向到 403

---

#### Task F3 ｜系统配置页面接入真实 API

**优先级**: P1 | **工时**: 6h | **风险**: 中（Consul KV 数据结构需与前端 Tab 对应）| **依赖**: B1、B3

**实施步骤**:

1. 页面加载时调用 `configApi.list('listen-stream/')` 获取全部配置键值。
2. 根据配置 `key` 前缀（如 `listen-stream/api/`、`listen-stream/jwt/`）分发到对应 Tab 的状态。
3. 保存操作改用 `configApi.update(key, value, reason)`，必须传入 `reason` 字段以满足审计要求。
4. 密钥字段（apiKey、secretKey、jwtSecret）使用 `••••` 遮码展示，提供"眼睛"图标切换（已有 Login 页面实现可复用）。
5. 新建 `ConfigHistoryPage`：调用 `configApi.getHistory(key)`，展示变更记录，每条记录提供"回滚"按钮。

**验收标准**:
- [ ] 配置页加载 Consul KV 中的真实值
- [ ] 修改 JWT 过期时间后变更记录出现在 `/config/history/jwt.access_expiry`
- [ ] 回滚操作成功后，Config 页面值恢复为历史版本
- [ ] 敏感字段默认遮码，不可被截图直接获取

---

#### Task F4 ｜Dashboard 接入真实统计数据

**优先级**: P1 | **工时**: 4h | **风险**: 低 | **依赖**: B1、B3

**实施步骤**:

1. 实时指标卡片（Active Users、Today's Plays、Total Requests、Error Rate）接入 `statsApi.getRealtime()`，设置 `refetchInterval: 30_000`（30秒轮询）。
2. User Growth 趋势图接入 `statsApi.getDaily({ start_date, end_date })`，根据日期选择器（Last 7 Days / Last 30 Days）动态计算日期范围。
3. Recent Alerts 接入 `auditApi.listAnomalies()`，展示最近 5 条未处置记录。
4. System Health 版块暂保留静态展示（admin-svc 未提供健康检查聚合端点），添加注释标记待接入。

**验收标准**:
- [ ] 仪表盘展示真实的 `total_users`、`new_users`、`error_rate` 等指标
- [ ] 30秒后指标自动刷新，无需手动操作
- [ ] 告警列表展示真实异常活动，点击可定位到 `/audit`

---

### M3 — 高级功能补全 + 质量提升（Sprint 3，1.5周）

> **目标**: 完成 P1 功能（审计、统计、Profile 2FA），并消除遗留的代码质量问题。  
> **验收标准**: 所有 P0/P1 功能均接入真实 API；2FA 绑定完整可用；测试覆盖率 ≥ 60%。

---

#### Task F5 ｜审计日志页面接入真实 API

**优先级**: P1 | **工时**: 4h | **风险**: 低 | **依赖**: B1、B3

**实施步骤**:

1. 用 `auditApi.listLogs()` 接入真实日志，筛选参数（admin_id、operation、status、start_date、end_date）作为 `useQuery` key 的一部分。
2. 导出 CSV/Excel 改用 `auditApi.exportLogs()` + `responseType: 'blob'`，通过 `URL.createObjectURL()` 触发浏览器下载。
3. 添加"异常活动"Tab，调用 `auditApi.listAnomalies()`，支持"标记已处置"操作。
4. 日志详情 Modal 使用 JSON 格式化组件展示 `details` 字段（可使用 `<pre>` + `JSON.stringify(..., null, 2)`）。

---

#### Task F6 ｜数据统计页面接入真实 API

**优先级**: P1 | **工时**: 4h | **风险**: 低 | **依赖**: B1、B3

**实施步骤**:

1. User Analytics Tab：接入 `statsApi.getDaily()` 获取用户增长趋势；`new_users`/`active_users` 映射到 BarChart。
2. Performance Tab：接入 `statsApi.getDaily()` 中的 `avg_response_time`/`total_requests`/`error_rate`。
3. Content Analytics Tab：该统计（曲风播放分布）admin-svc 当前暂未提供专项端点，保留 Mock 并打标注释，列入 API 扩展计划。
4. 导出报表接入 `statsApi.exportDaily()`，blob 下载方式同审计日志。

---

#### Task F7 ｜Profile 2FA 绑定完整实现

**优先级**: P1 | **工时**: 3h | **风险**: 低 | **依赖**: B1、B3

**问题**: `Profile.tsx` 中 2FA 的 QR Code 使用了第三方公共 URL（`api.qrserver.com`），存在信息泄露风险（TOTP secret 通过第三方服务器生成二维码）。

**实施步骤**:

1. 启用 2FA 时调用 `adminsApi.enable2FA()`，后端返回 `{ secret, qr_uri }` 格式数据。
2. 使用前端库（如 `qrcode.react`）在本地将 `qr_uri` 渲染为 QR Code，不再调用第三方 CDN API。
3. 验证 TOTP code 后调用 `adminsApi.verify2FA(code)` 完成绑定。
4. 禁用 2FA 需传入当前 TOTP code 验证，调用 `adminsApi.disable2FA(code)`。

**验收标准**:
- [ ] QR Code 在本地渲染，无任何外部 CDN 依赖
- [ ] 绑定后 `AdminUser.totp_enabled` 状态正确更新到 UI
- [ ] 禁用 2FA 要求输入验证码确认

---

#### Task Q1 ｜修复 Token 存储安全隐患

**优先级**: P1 | **工时**: 2h | **风险**: 低

**问题**:
- Access Token 存储在 `localStorage`，受 XSS 攻击影响（OWASP A02）
- `authStore`（Zustand persist → localStorage）与 `client.ts`（直接 `localStorage.getItem`）双重持久化，可能导致不一致

**实施步骤**:

1. 将 `authStore` 的 persist 存储**仅保存 `isAuthenticated` 和 `user` 信息**，不持久化 token 字符串；token 改为仅存于内存（Zustand state，不含 persist）。
2. `client.ts` 的请求拦截器改为从 Zustand store 读取内存中的 token，移除 `localStorage.getItem('access_token')` 调用。
3. 页面刷新时 token 丢失属于预期行为，由 refresh token（可存 HttpOnly Cookie，如需后端配合）或重新登录恢复，当前阶段添加注释说明安全权衡。

---

### M4 — 测试补全 + 文档 + 验收（Sprint 4，1周）

> **目标**: 达到最低测试覆盖率要求，完成交付文档，通过功能验收。  
> **验收标准**: 测试覆盖率 ≥ 60%；操作手册可独立指导部署；所有 P0/P1 功能验收通过。

---

## 七、风险分析与缓解措施

### 7.1 技术风险

| 风险 | 可能性 | 影响 | 缓解措施 |
|------|--------|------|---------|
| Consul KV 配置键结构与前端 Tab 映射不吻合 | 中 | 高 | Sprint 2 开始前联调 admin-svc 的 `GetConfig` 响应，确认 `listen-stream/api/`、`listen-stream/jwt/` 等前缀约定 |
| TanStack Query 引入后状态管理与 Zustand 职责重叠 | 低 | 中 | 明确分工：Zustand 仅管理 Auth/Theme/Notification 等客户端状态；TanStack Query 管理全部服务端状态 |
| 页面 Blob 下载在不同浏览器兼容性 | 低 | 低 | 测试 Chrome + Firefox + Safari，使用 `URL.revokeObjectURL()` 防止内存泄漏 |

### 7.2 设计落地风险

| 风险 | 可能性 | 影响 | 缓解措施 |
|------|--------|------|---------|
| 用户数据仅有 `id` + `phone`，设计文档期望展示 `username`/`email` | 高 | 中 | user-svc 的 users 表仅含 `phone` 字段，前端 `UserDetail` 需调整展示字段，放弃展示 email/username |
| Config 页面的"功能开关"与 Consul KV 实际 key 对应关系未定义 | 中 | 中 | 在 Sprint 2 前联调 configSvc，明确每个 feature toggle 对应的 Consul key |

### 7.3 API 依赖风险

| 风险 | 可能性 | 影响 | 缓解措施 |
|------|--------|------|---------|
| admin-svc 实时统计端点 `/stats/realtime` 数据源未完整实现 | 中 | 高 | Sprint 2 联调期间确认 `StatsService.GetRealtimeStats()` 数据来源；如只有历史快照，调整 refetch 间隔为 5min |
| Content Analytics（曲风分布）admin-svc 无对应端点 | 高 | 低 | 标记为 Mock，列入 admin-svc 后续迭代，不阻塞当前 Sprint |
| 监控告警（Alertmanager webhook）配置后与 anomalies API 重叠 | 低 | 低 | 当前阶段以 anomalies 表作为告警数据源，Alertmanager 通道为 P2 |

### 7.4 测试覆盖风险

| 风险 | 可能性 | 影响 | 缓解措施 |
|------|--------|------|---------|
| 认证流程（Setup/Login/ProtectedRoute）无测试保障 | 高 | 高 | Sprint 4 优先覆盖认证路径的单元测试 |
| ProtectedRoute 角色逻辑更新后未回归测试 | 中 | 高 | 为 ProtectedRoute 建立专项测试套件，覆盖所有角色场景 |
| Blob 下载（导出功能）难以在 Vitest 中模拟 | 中 | 低 | 使用 E2E（Playwright）覆盖导出场景 |

---

## 八、测试策略

### 8.1 当前现状

- `vitest`（^4.0.18）和 `@playwright/test`（^1.58.2）均已作为 devDependency 声明
- `vitest.config.ts` 文件尚未创建
- 无任何 `*.test.ts`、`*.spec.ts` 文件
- 当前测试覆盖率：**0%**

### 8.2 单元测试规划（Vitest）

**优先覆盖范围**:

```
src/
├── api/                         # 覆盖重点：所有 API 模块
│   ├── auth.test.ts             # setup()、login()、refresh() 逻辑
│   ├── users.test.ts            # list()、disable()、enable() 参数构造
│   └── config.test.ts           # update() 必须携带 reason 字段验证
├── lib/
│   └── utils.test.ts            # calculatePasswordStrength()、formatPhoneNumber()
├── stores/
│   ├── authStore.test.ts        # setAuth()、logout() 状态正确性
│   └── notificationStore.test.ts
└── components/
    └── ProtectedRoute.test.tsx  # 角色鉴权逻辑所有分支
```

**vitest.config.ts 最小配置**:
```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import { resolve } from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test-setup.ts'],
    globals: true,
    coverage: {
      reporter: ['text', 'lcov'],
      threshold: { lines: 60, functions: 60 },
    },
  },
  resolve: {
    alias: { '@': resolve(__dirname, 'src') },
  },
});
```

**Mock 策略**:
- `axios` 实例使用 `vi.mock('@/api/client')` + `vi.mocked()` 拦截
- Zustand store 在每个测试前使用 `useXxxStore.setState()` 重置

### 8.3 集成测试规划（Vitest + React Testing Library）

**关键测试场景**:

| 测试场景 | 文件路径 | 重点验证 |
|---------|---------|---------|
| Login 表单提交 → 成功跳转 | `Login.integration.test.tsx` | API 调用参数、token 写入 store、跳转路由 |
| Login 返回 `require_totp: true` → 展示 TOTP 输入 | `Login.integration.test.tsx` | 二阶段表单切换 |
| ProtectedRoute 未登录 → 重定向 | `ProtectedRoute.integration.test.tsx` | Navigate 组件被调用 |
| ProtectedRoute 角色不足 → 403 | `ProtectedRoute.integration.test.tsx` | Forbidden 页面渲染 |
| Config 保存 → 必须传 reason | `Config.integration.test.tsx` | 拦截 `configApi.update()` 调用参数 |

### 8.4 E2E 测试规划（Playwright）

**playwright.config.ts 配置基础**:
```typescript
export default defineConfig({
  testDir: './e2e',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
  },
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI,
  },
});
```

**核心 E2E 场景**（`e2e/` 目录，Sprint 4 实施）:

| 测试文件 | 覆盖场景 |
|---------|---------|
| `auth.e2e.ts` | 登录成功、登录失败、2FA 流程、注销 |
| `users.e2e.ts` | 列表加载（MSW mock）、搜索、禁用用户确认 |
| `audit-export.e2e.ts` | 点击导出 → 验证文件下载触发 |
| `config.e2e.ts` | 修改配置 → 填写 reason → 保存成功 |

### 8.5 Mock 数据与测试环境要求

**API Mock 方案**: 推荐在 E2E 层使用 [MSW（Mock Service Worker）](https://mswjs.io/) 拦截 HTTP 请求，避免测试依赖真实的 admin-svc 服务。

**环境变量（`.env.test`）**:
```env
VITE_API_BASE_URL=http://localhost:8005
VITE_APP_ENV=test
```

**测试账号（需与后端 admin-svc 测试环境预置）**:

| 账号 | 角色 | 用途 |
|------|------|------|
| `e2e_super@test.com` | SUPER_ADMIN | E2E 全功能测试 |
| `e2e_admin@test.com` | ADMIN | 权限限制测试 |
| `e2e_auditor@test.com` | AUDITOR | 只读权限测试 |

---

## 九、交付物

### 9.1 文档交付物

- [ ] 本实施计划文档（`dashboard-admin-implementation-plan-2026-03-18.md`）
- [ ] API 集成对照表（可从本文档第四章导出，Sprint 2 开始前确认与后端对齐）
- [ ] 用户操作手册（管理员日常操作流程，Sprint 4 输出）

### 9.2 代码交付物

**Sprint 1**:
- [ ] `src/api/client.ts` — 修复 `/api/v1` 前缀
- [ ] `src/router/index.tsx` — 恢复 ProtectedRoute
- [ ] `src/api/users.ts` — 用户管理 API 模块
- [ ] `src/api/admins.ts` — 管理员 API 模块
- [ ] `src/api/config.ts` — 配置 API 模块
- [ ] `src/api/audit.ts` — 审计 API 模块
- [ ] `src/api/stats.ts` — 统计 API 模块
- [ ] `src/api/types.ts` — 类型定义补全，消除与 `types/auth.ts` 的重复
- [ ] `src/pages/Admins.tsx` — 角色枚举修正

**Sprint 2**:
- [ ] `src/pages/Users.tsx` — 接入真实 API + TanStack Query
- [ ] `src/pages/UserDetail.tsx` — 用户详情新页面
- [ ] `src/pages/Admins.tsx` — 接入真实 API
- [ ] `src/pages/Config.tsx` — 接入 Consul KV
- [ ] `src/pages/ConfigHistory.tsx` — 配置历史新页面
- [ ] `src/pages/Dashboard.tsx` — 接入 stats/anomalies 真实数据

**Sprint 3**:
- [ ] `src/pages/Audit.tsx` — 接入审计日志真实数据 + 导出
- [ ] `src/pages/Analytics.tsx` — 接入每日统计真实数据 + 导出
- [ ] `src/pages/Profile.tsx` — 2FA 绑定完整实现（本地 QR 渲染）
- [ ] `src/stores/authStore.ts` — Token 存储安全加固
- [ ] `vitest.config.ts` — 测试配置文件

**Sprint 4**:
- [ ] `src/**/__tests__/*.test.ts(x)` — 单元测试 + 集成测试
- [ ] `e2e/*.e2e.ts` — E2E 测试套件
- [ ] `playwright.config.ts` — E2E 运行配置

### 9.3 最终验收标准

| 验收维度 | 验收标准 |
|---------|---------|
| **功能完整性** | 所有 P0 页面（Dashboard/Users/Admins/Config/Audit）均展示真实数据，增删改查通过联调测试 |
| **安全合规** | ProtectedRoute 守卫覆盖全部受保护路由；TOTP 流程完整可用；敏感字段不在 UI 明文展示 |
| **错误处理** | API 调用失败时展示友好提示（toast + 页面级错误状态），不暴露服务器内部错误信息 |
| **测试覆盖** | Vitest 单元/集成测试覆盖率 ≥ 60%（lines + functions）；E2E 覆盖认证/导出/权限三大核心路径 |
| **构建质量** | `npm run build` 零 TypeScript 错误；`npm run lint` 零 ESLint Error |
| **角色权限** | 三种角色（SUPER_ADMIN/ADMIN/AUDITOR）的访问限制按第四章权限模型正确执行 |
| **性能基线** | Dashboard 首屏 LCP ≤ 2s（开发环境）；分页列表每次加载 ≤ 1s 响应 |

---

## 附录 A — admin-svc 接口对齐确认清单

在 Sprint 2 开始前，需与 admin-svc 维护者确认以下事项：

1. **Stats Realtime**: `GET /api/v1/admin/stats/realtime` 返回的字段是聚合当日数据还是滚动窗口近实时数据？
2. **Config Key 规范**: Consul KV 下 `listen-stream/` 前缀后各业务配置的 key 命名约定是什么？（例如 `listen-stream/api/provider` 还是 `listen-stream/api.provider`？）
3. **Setup 响应格式**: `POST /admin/setup` 当前返回 `{ message: "..." }`，不含 `access_token`/`refresh_token`，而前端 `Setup.tsx` 的 `setAuth()` 调用会失败。需确认是补充 token 在响应中，还是前端在 setup 成功后自动调用 login。
4. **Full Name 字段**: admin-svc migration `003` 添加了 `full_name`，但 `auth.ts` 中的 `SetupRequest` 类型是否已同步更新？
5. **Content Analytics**: 曲风播放量统计由哪个服务提供？是否在当前 admin-svc 的规划范围内？

---

## 附录 B — 开发环境本地启动流程

```bash
# 1. 确保 admin-svc 服务已启动（默认端口 8005）
# 详见 test/server/services/admin-svc/QUICKSTART.md

# 2. 启动前端开发服务器
cd /Users/aji/dashboard-admin
npm install
npm run dev
# → 访问 http://localhost:5173

# 3. 首次使用需完成初始化
# 访问 http://localhost:5173/setup
# 填写超级管理员信息后跳转到登录页

# 4. 运行测试（Sprint 4 后可用）
npm run test           # 单元测试
npm run test:coverage  # 覆盖率报告
npx playwright test    # E2E 测试
```
