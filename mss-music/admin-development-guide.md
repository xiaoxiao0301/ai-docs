# Listen Stream 管理后台开发规范与步骤指南

> **版本**: 1.0  
> **日期**: 2026-03-02  
> **状态**: 开发执行阶段  
> **基于**: admin-dashboard-design.md v2.0

---

## 📋 目录

1. [开发概述](#1-开发概述)
2. [技术栈与工具链](#2-技术栈与工具链)
3. [项目初始化](#3-项目初始化)
4. [开发阶段规划](#4-开发阶段规划)
5. [编码规范](#5-编码规范)
6. [组件开发标准](#6-组件开发标准)
7. [API集成规范](#7-api集成规范)
8. [测试策略](#8-测试策略)
9. [部署流程](#9-部署流程)
10. [项目检查清单](#10-项目检查清单)

---

## 1. 开发概述

### 1.1 项目目标

开发 Listen Stream 管理后台（Admin Dashboard），为系统管理员提供：
- 系统初始化与配置管理
- 用户与权限管理
- 运营数据统计与分析
- 系统监控与告警
- 操作审计与合规

### 1.2 功能范围

基于设计文档，按优先级实现以下功能：

**P0 核心功能（必须完成）**
- ✅ 首次初始化（3步向导）
- ✅ 登录认证（含2FA支持）
- ✅ 仪表盘（实时指标+趋势图表）
- ✅ 系统配置（API/JWT/SMS/功能开关）
- ✅ 用户管理（列表+详情+批量操作）

**P1 重要功能（第二阶段）**
- ✅ 操作审计日志（查询+导出）
- ✅ 数据统计分析（用户/内容/性能）
- ✅ 管理员管理（创建+权限分配）

**P2 可选功能（后续迭代）**
- 🔄 监控告警（规则配置+通知）
- 🔄 内容管理（Banner/歌单审核）
- 🔄 系统工具（缓存/数据库维护）

### 1.3 交付物清单

- [ ] 前端 React 应用（支持深色模式）
- [ ] 后端 admin-svc Go 服务
- [ ] API 文档（OpenAPI 3.0）
- [ ] 用户手册
- [ ] 部署脚本（Docker Compose）
- [ ] 测试报告（覆盖率 >70%）

---

## 2. 技术栈与工具链

### 2.1 前端技术栈

```yaml
核心框架:
  - React: 19.0.0
  - TypeScript: 5.7.3
  - Vite: 6.0.11

UI 组件:
  - Radix UI: 最新版（headless组件）
  - Tailwind CSS: 4.0
  - Lucide React: 图标库（替代 Material Symbols）

状态管理:
  - Zustand: 5.0.3（全局状态）
  - TanStack Query: 5.65.1（服务端状态）

路由:
  - React Router: 7.1.3

表单:
  - React Hook Form: 7.53.2
  - Zod: 3.24.1（验证schema）

图表:
  - Recharts: 2.15.0

HTTP 客户端:
  - Axios: 1.7.9

工具库:
  - date-fns: 日期处理
  - clsx/tailwind-merge: 样式合并
```

### 2.2 后端技术栈

```yaml
编程语言:
  - Go: 1.23.0+

Web 框架:
  - Gin: 1.10.0

数据库:
  - PostgreSQL: 15+
  - 连接池: pgx/v5
  - 迁移: golang-migrate/migrate

缓存:
  - Redis: 7+

认证:
  - JWT: golang-jwt/jwt/v5
  - 2FA: pquerna/otp

配置:
  - Viper: spf13/viper
  - Consul: hashicorp/consul/api

日志:
  - Zap: uber-go/zap

监控:
  - Prometheus: prometheus/client_golang
  - Tracing: OpenTelemetry
```

### 2.3 开发工具

```yaml
IDE:
  - VSCode（推荐插件：ESLint, Prettier, Tailwind IntelliSense）
  - GoLand / VSCode with Go extension

代码质量:
  - ESLint: 前端代码检查
  - Prettier: 代码格式化
  - golangci-lint: Go 代码检查

版本控制:
  - Git
  - GitHub / GitLab

CI/CD:
  - GitHub Actions（推荐）
  - GitLab CI

容器化:
  - Docker: 24+
  - Docker Compose: 2.0+

测试:
  - Vitest: 前端单元测试
  - Testing Library: React 组件测试
  - Playwright: E2E 测试
  - Go testing: 后端测试
```

---

## 3. 项目初始化

### 3.1 前端项目创建

```bash
# 创建 React + TypeScript 项目
cd /Users/aji/test
mkdir admin-web && cd admin-web

# 使用 Vite 初始化
npm create vite@latest . -- --template react-ts

# 安装核心依赖
npm install \
  react-router-dom@7.1.3 \
  zustand@5.0.3 \
  @tanstack/react-query@5.65.1 \
  axios@1.7.9 \
  react-hook-form@7.53.2 \
  zod@3.24.1 \
  recharts@2.15.0 \
  date-fns@4.1.0 \
  clsx@2.1.1 \
  tailwind-merge@2.6.0

# 安装 UI 组件
npm install \
  @radix-ui/react-dialog \
  @radix-ui/react-dropdown-menu \
  @radix-ui/react-select \
  @radix-ui/react-tabs \
  @radix-ui/react-toast \
  @radix-ui/react-tooltip \
  lucide-react@0.468.0

# 安装 Tailwind CSS
npm install -D tailwindcss@4.0 postcss autoprefixer
npx tailwindcss init -p

# 安装开发工具
npm install -D \
  @types/node \
  eslint@9 \
  @typescript-eslint/parser \
  @typescript-eslint/eslint-plugin \
  prettier \
  prettier-plugin-tailwindcss \
  vitest \
  @testing-library/react \
  @testing-library/jest-dom \
  @playwright/test

# 安装 Vite PWA 插件（可选）
npm install -D vite-plugin-pwa
```

### 3.2 前端项目结构

```
admin-web/
├── public/
│   └── favicon.ico
├── src/
│   ├── api/                    # API 客户端
│   │   ├── client.ts           # Axios 实例配置
│   │   ├── auth.ts             # 认证相关 API
│   │   ├── config.ts           # 配置管理 API
│   │   ├── users.ts            # 用户管理 API
│   │   ├── admins.ts           # 管理员 API
│   │   ├── audit.ts            # 审计日志 API
│   │   ├── analytics.ts        # 数据统计 API
│   │   └── types.ts            # API 类型定义
│   ├── assets/                 # 静态资源
│   │   └── logo.svg
│   ├── components/             # 通用组件
│   │   ├── ui/                 # UI 基础组件（基于 Radix）
│   │   │   ├── button.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── input.tsx
│   │   │   ├── select.tsx
│   │   │   ├── table.tsx
│   │   │   └── toast.tsx
│   │   ├── layout/             # 布局组件
│   │   │   ├── AppLayout.tsx   # 主布局容器
│   │   │   ├── Sidebar.tsx     # 侧边栏
│   │   │   ├── Header.tsx      # 顶部栏
│   │   │   └── Breadcrumb.tsx  # 面包屑
│   │   ├── charts/             # 图表组件
│   │   │   ├── LineChart.tsx
│   │   │   ├── BarChart.tsx
│   │   │   └── PieChart.tsx
│   │   └── common/             # 通用业务组件
│   │       ├── StatCard.tsx    # 统计卡片
│   │       ├── DataTable.tsx   # 数据表格
│   │       └── EmptyState.tsx  # 空状态
│   ├── features/               # 功能模块（按页面组织）
│   │   ├── auth/
│   │   │   ├── pages/
│   │   │   │   ├── SetupPage.tsx
│   │   │   │   └── LoginPage.tsx
│   │   │   ├── components/
│   │   │   │   ├── SetupSteps.tsx
│   │   │   │   └── TOTPInput.tsx
│   │   │   └── hooks/
│   │   │       └── useAuth.ts
│   │   ├── dashboard/
│   │   │   ├── pages/
│   │   │   │   └── DashboardPage.tsx
│   │   │   ├── components/
│   │   │   │   ├── MetricCards.tsx
│   │   │   │   ├── UsersChart.tsx
│   │   │   │   ├── HealthStatus.tsx
│   │   │   │   └── RecentAlerts.tsx
│   │   │   └── hooks/
│   │   │       └── useRealtimeStats.ts
│   │   ├── config/
│   │   │   ├── pages/
│   │   │   │   ├── ConfigPage.tsx
│   │   │   │   └── ConfigHistoryPage.tsx
│   │   │   ├── components/
│   │   │   │   ├── APIConfigForm.tsx
│   │   │   │   ├── JWTConfigForm.tsx
│   │   │   │   ├── SMSConfigForm.tsx
│   │   │   │   └── FeatureToggles.tsx
│   │   │   └── schemas/
│   │   │       └── configSchemas.ts
│   │   ├── users/
│   │   │   ├── pages/
│   │   │   │   ├── UsersPage.tsx
│   │   │   │   └── UserDetailPage.tsx
│   │   │   ├── components/
│   │   │   │   ├── UserTable.tsx
│   │   │   │   ├── UserFilters.tsx
│   │   │   │   ├── UserDetailModal.tsx
│   │   │   │   └── DeviceList.tsx
│   │   │   └── hooks/
│   │   │       └── useUsers.ts
│   │   ├── admins/
│   │   │   ├── pages/
│   │   │   │   └── AdminsPage.tsx
│   │   │   ├── components/
│   │   │   │   ├── AdminTable.tsx
│   │   │   │   ├── CreateAdminModal.tsx
│   │   │   │   └── PermissionMatrix.tsx
│   │   │   └── hooks/
│   │   │       └── useAdmins.ts
│   │   ├── audit/
│   │   │   ├── pages/
│   │   │   │   └── AuditLogsPage.tsx
│   │   │   ├── components/
│   │   │   │   ├── LogFilters.tsx
│   │   │   │   ├── LogTable.tsx
│   │   │   │   └── LogDetailModal.tsx
│   │   │   └── hooks/
│   │   │       └── useAuditLogs.ts
│   │   ├── analytics/
│   │   │   ├── pages/
│   │   │   │   └── AnalyticsPage.tsx
│   │   │   ├── components/
│   │   │   │   ├── UserStats.tsx
│   │   │   │   ├── ContentStats.tsx
│   │   │   │   └── PerformanceStats.tsx
│   │   │   └── hooks/
│   │   │       └── useAnalytics.ts
│   │   └── profile/
│   │       ├── pages/
│   │       │   └── ProfilePage.tsx
│   │       ├── components/
│   │       │   ├── BasicInfoForm.tsx
│   │       │   ├── PasswordForm.tsx
│   │       │   └── TOTPSetup.tsx
│   │       └── hooks/
│   │           └── useProfile.ts
│   ├── hooks/                  # 全局 Hooks
│   │   ├── useAuth.ts          # 认证状态
│   │   ├── useTheme.ts         # 主题切换
│   │   └── useDebounce.ts      # 防抖
│   ├── lib/                    # 工具函数
│   │   ├── utils.ts            # 通用工具
│   │   ├── cn.ts               # Tailwind 类名合并
│   │   ├── format.ts           # 格式化函数
│   │   └── validators.ts       # 验证函数
│   ├── stores/                 # Zustand 状态管理
│   │   ├── authStore.ts        # 认证状态
│   │   ├── themeStore.ts       # 主题状态
│   │   └── notificationStore.ts # 通知状态
│   ├── types/                  # 全局类型定义
│   │   ├── auth.ts
│   │   ├── user.ts
│   │   ├── admin.ts
│   │   └── common.ts
│   ├── App.tsx                 # 应用根组件
│   ├── main.tsx                # 应用入口
│   ├── router.tsx              # 路由配置
│   └── index.css               # 全局样式
├── .env.example                # 环境变量示例
├── .env.development            # 开发环境变量
├── .env.production             # 生产环境变量
├── .eslintrc.cjs               # ESLint 配置
├── .prettierrc                 # Prettier 配置
├── tailwind.config.js          # Tailwind 配置
├── tsconfig.json               # TypeScript 配置
├── vite.config.ts              # Vite 配置
└── package.json
```

### 3.3 后端项目创建

```bash
cd /Users/aji/test/server/services
mkdir admin-svc && cd admin-svc

# 初始化 Go 模块
go mod init github.com/listenstream/admin-svc

# 创建项目结构
mkdir -p {cmd/server,internal/{handler,service,repository,middleware,model,config},pkg/{jwt,crypto,logger}}

# 安装依赖
go get github.com/gin-gonic/gin@v1.10.0
go get github.com/lib/pq
go get github.com/redis/go-redis/v9
go get github.com/spf13/viper
go get github.com/golang-jwt/jwt/v5
go get github.com/pquerna/otp
go get go.uber.org/zap
go get github.com/golang-migrate/migrate/v4
go get github.com/prometheus/client_golang
```

### 3.4 后端项目结构

```
admin-svc/
├── cmd/
│   └── server/
│       └── main.go             # 应用入口
├── internal/
│   ├── handler/                # HTTP 处理器
│   │   ├── auth.go             # 认证接口
│   │   ├── config.go           # 配置管理
│   │   ├── user.go             # 用户管理
│   │   ├── admin.go            # 管理员管理
│   │   ├── audit.go            # 审计日志
│   │   ├── analytics.go        # 数据统计
│   │   └── health.go           # 健康检查
│   ├── service/                # 业务逻辑层
│   │   ├── auth_service.go
│   │   ├── config_service.go
│   │   ├── user_service.go
│   │   ├── admin_service.go
│   │   ├── audit_service.go
│   │   └── analytics_service.go
│   ├── repository/             # 数据访问层
│   │   ├── auth_repo.go
│   │   ├── config_repo.go
│   │   ├── user_repo.go
│   │   ├── admin_repo.go
│   │   └── audit_repo.go
│   ├── middleware/             # 中间件
│   │   ├── auth.go             # JWT 验证
│   │   ├── cors.go             # CORS
│   │   ├── logger.go           # 日志
│   │   ├── rate_limit.go       # 速率限制
│   │   └── recovery.go         # 错误恢复
│   ├── model/                  # 数据模型
│   │   ├── admin.go
│   │   ├── user.go
│   │   ├── config.go
│   │   ├── audit_log.go
│   │   └── stats.go
│   └── config/                 # 配置
│       └── config.go
├── pkg/                        # 可复用包
│   ├── jwt/
│   │   └── jwt.go              # JWT 工具
│   ├── crypto/
│   │   ├── hash.go             # 密码哈希
│   │   └── aes.go              # AES 加密
│   └── logger/
│       └── logger.go           # 日志工具
├── migrations/                 # 数据库迁移
│   ├── 001_init_schema.up.sql
│   ├── 001_init_schema.down.sql
│   └── ...
├── configs/                    # 配置文件
│   ├── config.yaml
│   └── config.example.yaml
├── scripts/                    # 脚本
│   ├── init-db.sh
│   └── run-migrations.sh
├── Dockerfile
├── Makefile
└── go.mod
```

---

## 4. 开发阶段规划

### 阶段 0: 项目准备（1天）

**目标**: 完成项目初始化和开发环境搭建

#### 前端任务
- [ ] 初始化 Vite + React + TypeScript 项目
- [ ] 配置 Tailwind CSS
- [ ] 配置 ESLint + Prettier
- [ ] 安装所有依赖包
- [ ] 创建项目目录结构
- [ ] 配置环境变量（.env.example）
- [ ] 设置 Git 仓库和 .gitignore

#### 后端任务
- [ ] 初始化 Go 模块
- [ ] 创建项目目录结构
- [ ] 编写数据库迁移文件
- [ ] 配置 Viper（配置管理）
- [ ] 配置 Zap（日志）
- [ ] 编写 Makefile
- [ ] 设置 Docker Compose（PostgreSQL + Redis）
- [ ] 编写 README.md

#### 验收标准
- [ ] 前端 `npm run dev` 能正常启动
- [ ] 后端 `go run cmd/server/main.go` 能正常启动
- [ ] 数据库连接成功
- [ ] Redis 连接成功

---

### 阶段 1: 基础设施（3天）

**目标**: 完成通用组件、API 客户端、认证系统

#### 前端任务（2天）

**1.1 UI 基础组件开发**
- [ ] Button 组件（基于 Radix）
- [ ] Input 组件
- [ ] Select 组件
- [ ] Dialog 组件
- [ ] Toast 组件
- [ ] Table 组件
- [ ] 主题切换功能（深色/浅色模式）

**1.2 布局组件**
- [ ] AppLayout 主布局
- [ ] Sidebar 侧边栏（可折叠）
- [ ] Header 顶部栏
- [ ] Breadcrumb 面包屑

**1.3 状态管理**
- [ ] authStore（Zustand）
- [ ] themeStore
- [ ] notificationStore

**1.4 API 客户端**
- [ ] Axios 实例配置
- [ ] 请求拦截器（注入 Token）
- [ ] 响应拦截器（401 自动刷新 Token）
- [ ] 错误处理

**1.5 路由配置**
- [ ] React Router 配置
- [ ] ProtectedRoute 组件
- [ ] 路由守卫（权限检查）

#### 后端任务（1天）

**1.6 核心中间件**
- [ ] CORS 中间件
- [ ] JWT 认证中间件
- [ ] 日志中间件（记录请求ID）
- [ ] Recovery 中间件
- [ ] Rate Limit 中间件

**1.7 JWT 工具包**
- [ ] JWT 签发
- [ ] JWT 验证
- [ ] Token 刷新逻辑

**1.8 加密工具**
- [ ] Argon2id 密码哈希
- [ ] AES-256-GCM 敏感数据加密

**1.9 数据库迁移**
- [ ] 创建 admin_users 表
- [ ] 创建 system_configs 表
- [ ] 创建 operation_logs 表
- [ ] 创建索引

#### 验收标准
- [ ] UI 组件可在 Storybook 中预览
- [ ] 主题切换功能正常
- [ ] API 客户端请求/响应拦截器正常工作
- [ ] JWT 签发和验证测试通过
- [ ] 数据库迁移成功

---

### 阶段 2: P0 核心功能（7天）

**目标**: 完成首次初始化、登录、仪表盘、系统配置、用户管理

#### Sprint 2.1: 首次初始化 + 登录（2天）

**前端**
- [ ] SetupPage 页面（3步向导）
  - [ ] Step 1: 系统检查（自动执行）
  - [ ] Step 2: 创建超级管理员表单
  - [ ] Step 3: 完成确认
- [ ] LoginPage 页面
  - [ ] 用户名+密码表单
  - [ ] TOTP 输入框（条件显示）
  - [ ] 登录状态处理
- [ ] 表单验证（Zod Schema）
- [ ] 密码强度检测

**后端**
- [ ] POST /admin/setup 初始化接口
  - [ ] 检查是否已初始化
  - [ ] 创建超级管理员
  - [ ] 生成 JWT 密钥
- [ ] POST /admin/auth/login 登录接口
  - [ ] 验证用户名密码
  - [ ] 验证 TOTP（如果启用）
  - [ ] 签发 Access Token
- [ ] POST /admin/auth/refresh 刷新 Token
- [ ] AuthService 业务逻辑
- [ ] AuthRepository 数据访问

**测试**
- [ ] 单元测试：JWT 工具函数
- [ ] 单元测试：登录表单验证
- [ ] 集成测试：登录流程

**设计参考**
- UI: `initialization_step_1/2/3/code.html`, `login_page/code.html`
- 文档: 4.1, 4.2 节

---

#### Sprint 2.2: 仪表盘（2天）

**前端**
- [ ] DashboardPage 页面
- [ ] MetricCards 组件（4个指标卡片）
  - [ ] 活跃用户
  - [ ] 今日播放
  - [ ] 请求总数
  - [ ] 错误率
- [ ] UsersChart 组件（用户增长趋势）
- [ ] HealthStatus 组件（系统健康状态）
- [ ] RecentAlerts 组件（最近告警）
- [ ] useRealtimeStats Hook（30秒轮询）

**后端**
- [ ] GET /admin/dashboard/stats 实时指标
- [ ] GET /admin/dashboard/trends 趋势数据
- [ ] GET /admin/dashboard/health 健康状态
- [ ] GET /admin/dashboard/alerts 最近告警
- [ ] AnalyticsService（从 Redis 读取实时数据）
- [ ] Cron 任务：定时聚合统计数据

**测试**
- [ ] 单元测试：统计数据计算
- [ ] E2E 测试：仪表盘加载

**设计参考**
- UI: `dashboard_overview_refined_charts/code.html`
- 文档: 4.3 节

---

#### Sprint 2.3: 系统配置（2天）

**前端**
- [ ] ConfigPage 页面（Tab 切换）
- [ ] APIConfigForm 组件
  - [ ] QQ Music 配置
  - [ ] Fallback 源配置
  - [ ] 测试连接按钮
- [ ] JWTConfigForm 组件
  - [ ] 密钥版本显示
  - [ ] Token 过期时间设置
  - [ ] 密钥轮换按钮
- [ ] SMSConfigForm 组件
  - [ ] 多厂商 Fallback 配置
  - [ ] 测试短信按钮
- [ ] FeatureToggles 组件（功能开关）
- [ ] ConfigHistoryPage 页面（可选）

**后端**
- [ ] GET /admin/config 获取所有配置
- [ ] PUT /admin/config/api 更新 API 配置
- [ ] PUT /admin/config/jwt 更新 JWT 配置
- [ ] POST /admin/config/jwt/rotate 密钥轮换
- [ ] PUT /admin/config/sms 更新 SMS 配置
- [ ] POST /admin/config/sms/test 测试短信
- [ ] PUT /admin/config/features 更新功能开关
- [ ] GET /admin/config/history 配置历史
- [ ] ConfigService（写入 Consul + PostgreSQL）
- [ ] Redis Pub/Sub 通知配置变更

**测试**
- [ ] 单元测试：配置验证
- [ ] 集成测试：配置更新流程
- [ ] E2E 测试：JWT 密钥轮换

**设计参考**
- UI: `system_configuration/code.html`
- 文档: 4.4 节

---

#### Sprint 2.4: 用户管理（1天）

**前端**
- [ ] UsersPage 页面
- [ ] UserTable 组件
- [ ] UserFilters 组件（搜索+筛选）
- [ ] UserDetailModal 组件
  - [ ] 基本信息 Tab
  - [ ] 设备管理 Tab
  - [ ] 收藏 Tab
  - [ ] 播放历史 Tab
- [ ] 批量操作功能
- [ ] 导出 Excel 功能

**后端**
- [ ] GET /admin/users 用户列表（分页+筛选）
- [ ] GET /admin/users/:id 用户详情
- [ ] PUT /admin/users/:id/disable 禁用用户
- [ ] DELETE /admin/users/:id 删除用户
- [ ] POST /admin/users/:id/revoke-tokens 撤销所有 Token
- [ ] GET /admin/users/:id/devices 获取设备列表
- [ ] POST /admin/users/export 导出用户数据
- [ ] UserService
- [ ] UserRepository

**测试**
- [ ] 单元测试：用户筛选逻辑
- [ ] E2E 测试：禁用用户流程

**设计参考**
- UI: `user_management/code.html`, `empty_state_user_management/code.html`
- 文档: 4.5 节

---

### 阶段 3: P1 重要功能（5天）

**目标**: 完成操作审计、数据统计、管理员管理

#### Sprint 3.1: 操作审计（2天）

**前端**
- [ ] AuditLogsPage 页面
- [ ] LogFilters 组件（时间/类型/管理员/严重程度）
- [ ] LogTable 组件
- [ ] LogDetailModal 组件（JSON 详情展示）
- [ ] 导出功能（CSV/Excel）

**后端**
- [ ] GET /admin/audit/logs 审计日志列表
- [ ] GET /admin/audit/logs/:id 日志详情
- [ ] POST /admin/audit/export 导出日志
- [ ] 审计日志记录中间件（所有操作自动记录）
- [ ] AuditService
- [ ] AuditRepository

**测试**
- [ ] 单元测试：日志筛选
- [ ] E2E 测试：查看和导出审计日志

**设计参考**
- UI: `audit_logs/code.html`
- 文档: 4.7 节

---

#### Sprint 3.2: 数据统计（2天）

**前端**
- [ ] AnalyticsPage 页面（Tab 切换）
- [ ] UserStats 组件
  - [ ] 用户增长趋势图
  - [ ] 留存率卡片
  - [ ] 活跃度指标
- [ ] ContentStats 组件
  - [ ] 热门歌曲 TOP 10
  - [ ] 热门歌单
- [ ] PerformanceStats 组件
  - [ ] API 响应时间（P50/P95/P99）
  - [ ] 缓存命中率
- [ ] 时间范围选择器

**后端**
- [ ] GET /admin/analytics/users 用户统计
- [ ] GET /admin/analytics/content 内容统计
- [ ] GET /admin/analytics/performance 性能统计
- [ ] GET /admin/analytics/errors 错误统计
- [ ] Cron 任务：每日凌晨聚合统计数据
- [ ] AnalyticsService
- [ ] AnalyticsRepository

**测试**
- [ ] 单元测试：统计计算逻辑
- [ ] E2E 测试：查看统计报表

**设计参考**
- UI: `data_statistics_analytics/code.html`
- 文档: 4.8 节

---

#### Sprint 3.3: 管理员管理（1天）

**前端**
- [ ] AdminsPage 页面（仅 SUPER_ADMIN 可访问）
- [ ] AdminTable 组件
- [ ] CreateAdminModal 组件
  - [ ] 用户名/密码/邮箱表单
  - [ ] 角色选择（ADMIN/AUDITOR）
  - [ ] 强制启用 2FA 选项
- [ ] PermissionMatrix 组件（权限矩阵展示）

**后端**
- [ ] GET /admin/admins 管理员列表
- [ ] POST /admin/admins 创建管理员（仅 SUPER_ADMIN）
- [ ] PUT /admin/admins/:id 更新管理员
- [ ] DELETE /admin/admins/:id 删除管理员
- [ ] PUT /admin/admins/:id/role 修改角色
- [ ] AdminService
- [ ] AdminRepository
- [ ] 权限检查中间件（基于角色）

**测试**
- [ ] 单元测试：权限检查逻辑
- [ ] E2E 测试：创建管理员流程

**设计参考**
- UI: **缺失**（需参考文档 4.6 节设计）
- 文档: 4.6 节

---

### 阶段 4: 个人设置 + 优化（3天）

**目标**: 完成个人设置页面，优化用户体验

#### Sprint 4.1: 个人设置（1天）

**前端**
- [ ] ProfilePage 页面
- [ ] BasicInfoForm 组件（邮箱修改）
- [ ] PasswordForm 组件（密码修改）
- [ ] TOTPSetup 组件（2FA 绑定/解绑）
- [ ] 偏好设置（语言/时区/主题/通知）

**后端**
- [ ] GET /admin/profile 获取个人信息
- [ ] PUT /admin/profile 更新个人信息
- [ ] POST /admin/profile/password 修改密码
- [ ] POST /admin/profile/totp/setup 启用 2FA
- [ ] DELETE /admin/profile/totp 禁用 2FA
- [ ] PUT /admin/profile/preferences 更新偏好设置

**设计参考**
- UI: `personal_settings/code.html`
- 文档: 4.10 节

---

#### Sprint 4.2: 用户体验优化（2天）

**前端优化**
- [ ] 加载状态优化（Skeleton）
- [ ] 错误处理优化（Toast 提示）
- [ ] 空状态设计（EmptyState 组件）
- [ ] 表单防抖优化
- [ ] 图表动画优化
- [ ] 响应式设计调整（Mobile 适配）
- [ ] 性能优化
  - [ ] React.lazy 代码分割
  - [ ] useMemo/useCallback 优化
  - [ ] 图片懒加载

**后端优化**
- [ ] API 响应时间优化
- [ ] 数据库查询优化（索引）
- [ ] 缓存策略优化
- [ ] 日志输出优化（结构化）
- [ ] 错误信息优化（友好提示）

---

### 阶段 5: 测试与部署（3天）

**目标**: 完成测试，部署到生产环境

#### Sprint 5.1: 测试（2天）

**单元测试**
- [ ] 前端组件测试（Vitest + Testing Library）
- [ ] 前端工具函数测试
- [ ] 后端服务层测试
- [ ] 后端工具函数测试
- [ ] 覆盖率目标 >70%

**集成测试**
- [ ] API 集成测试（Postman/Newman）
- [ ] 数据库事务测试

**E2E 测试**
- [ ] 登录流程
- [ ] 初始化流程
- [ ] 用户管理流程
- [ ] 配置更新流程
- [ ] 审计日志查询

**性能测试**
- [ ] Lighthouse CI（前端性能）
- [ ] 压力测试（后端 API）

**安全测试**
- [ ] OWASP ZAP 扫描
- [ ] JWT 安全性测试
- [ ] SQL 注入测试

---

#### Sprint 5.2: 部署（1天）

**容器化**
- [ ] Dockerfile（前端 + 后端）
- [ ] Docker Compose 配置
- [ ] Nginx 配置（反向代理 + SSL）

**CI/CD**
- [ ] GitHub Actions 工作流
  - [ ] 自动测试
  - [ ] 构建镜像
  - [ ] 部署到服务器

**生产部署**
- [ ] 配置环境变量
- [ ] 数据库迁移
- [ ] 启动服务
- [ ] 健康检查
- [ ] 监控配置（Prometheus + Grafana）

**文档**
- [ ] API 文档（Swagger）
- [ ] 用户手册
- [ ] 运维手册

---

## 5. 编码规范

### 5.1 前端编码规范

#### TypeScript 规范

```typescript
// ✅ 正确：使用显式类型注解
interface User {
  id: string;
  username: string;
  role: 'SUPER_ADMIN' | 'ADMIN' | 'AUDITOR';
}

function getUser(id: string): Promise<User> {
  return api.get(`/admin/users/${id}`);
}

// ❌ 错误：使用 any
function getUser(id: any): any {
  return api.get(`/admin/users/${id}`);
}

// ✅ 正确：使用枚举
enum UserRole {
  SUPER_ADMIN = 'SUPER_ADMIN',
  ADMIN = 'ADMIN',
  AUDITOR = 'AUDITOR',
}

// ✅ 正确：使用泛型
function fetchData<T>(url: string): Promise<T> {
  return api.get(url);
}
```

#### React 组件规范

```tsx
// ✅ 正确：使用函数组件 + TypeScript
interface ButtonProps {
  children: React.ReactNode;
  onClick?: () => void;
  variant?: 'primary' | 'secondary' | 'danger';
  disabled?: boolean;
}

export function Button({ 
  children, 
  onClick, 
  variant = 'primary',
  disabled = false 
}: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={cn(
        'px-4 py-2 rounded-lg font-medium',
        variant === 'primary' && 'bg-primary text-white',
        variant === 'secondary' && 'bg-gray-200 text-gray-800',
        variant === 'danger' && 'bg-red-500 text-white',
        disabled && 'opacity-50 cursor-not-allowed'
      )}
    >
      {children}
    </button>
  );
}

// ❌ 错误：内联样式
<button style={{ backgroundColor: 'blue', color: 'white' }}>
  Click me
</button>
```

#### 状态管理规范

```typescript
// ✅ 正确：Zustand Store
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface AuthState {
  token: string | null;
  user: AdminUser | null;
  isAuthenticated: boolean;
  login: (token: string, user: AdminUser) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      token: null,
      user: null,
      isAuthenticated: false,
      login: (token, user) => set({ token, user, isAuthenticated: true }),
      logout: () => set({ token: null, user: null, isAuthenticated: false }),
    }),
    {
      name: 'auth-storage',
      partialize: (state) => ({ token: state.token }),
    }
  )
);

// ✅ 正确：TanStack Query
import { useQuery, useMutation } from '@tanstack/react-query';

export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: () => api.users.getList(),
  });
}

export function useDisableUser() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (userId: string) => api.users.disable(userId),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}
```

#### 命名规范

```typescript
// 组件：PascalCase
export function UserTable() {}

// 函数/变量：camelCase
const getUserList = () => {};
const isAuthenticated = true;

// 常量：UPPER_SNAKE_CASE
const API_BASE_URL = 'https://api.example.com';
const MAX_RETRY_COUNT = 3;

// 类型/接口：PascalCase
interface UserData {}
type UserRole = 'ADMIN' | 'USER';

// 文件名
// - 组件：PascalCase.tsx
// - 工具函数：camelCase.ts
// - 常量：UPPER_SNAKE_CASE.ts
```

### 5.2 后端编码规范

#### Go 代码规范

```go
// ✅ 正确：明确的错误处理
func GetUser(ctx context.Context, id string) (*User, error) {
    user, err := repo.FindByID(ctx, id)
    if err != nil {
        if errors.Is(err, ErrNotFound) {
            return nil, ErrUserNotFound
        }
        return nil, fmt.Errorf("failed to get user: %w", err)
    }
    return user, nil
}

// ❌ 错误：忽略错误
func GetUser(id string) *User {
    user, _ := repo.FindByID(id)
    return user
}

// ✅ 正确：使用 context
func (s *UserService) DisableUser(ctx context.Context, userID string) error {
    // 检查 context 超时
    select {
    case <-ctx.Done():
        return ctx.Err()
    default:
    }
    
    // 开始事务
    tx, err := s.db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    defer tx.Rollback()
    
    // 业务逻辑
    if err := s.repo.UpdateStatus(ctx, tx, userID, StatusDisabled); err != nil {
        return err
    }
    
    if err := s.revokeTokens(ctx, tx, userID); err != nil {
        return err
    }
    
    return tx.Commit()
}
```

#### 分层架构规范

```go
// Handler 层：处理 HTTP 请求
func (h *UserHandler) DisableUser(c *gin.Context) {
    userID := c.Param("id")
    
    if err := h.userService.DisableUser(c.Request.Context(), userID); err != nil {
        h.logger.Error("failed to disable user", zap.Error(err))
        c.JSON(http.StatusInternalServerError, gin.H{
            "error": "Internal server error",
        })
        return
    }
    
    c.JSON(http.StatusOK, gin.H{
        "message": "User disabled successfully",
    })
}

// Service 层：业务逻辑
func (s *UserService) DisableUser(ctx context.Context, userID string) error {
    // 业务规则验证
    user, err := s.userRepo.FindByID(ctx, userID)
    if err != nil {
        return err
    }
    
    if user.Role == RoleSuperAdmin {
        return ErrCannotDisableSuperAdmin
    }
    
    // 执行业务操作
    if err := s.userRepo.UpdateStatus(ctx, userID, StatusDisabled); err != nil {
        return err
    }
    
    // 撤销 Token
    if err := s.authService.RevokeUserTokens(ctx, userID); err != nil {
        return err
    }
    
    // 记录审计日志
    s.auditLogger.Log(ctx, AuditLog{
        Action: "disable_user",
        UserID: userID,
    })
    
    return nil
}

// Repository 层：数据访问
func (r *UserRepository) UpdateStatus(ctx context.Context, userID string, status UserStatus) error {
    query := `UPDATE users SET status = $1, updated_at = NOW() WHERE id = $2`
    _, err := r.db.ExecContext(ctx, query, status, userID)
    return err
}
```

#### 命名规范

```go
// 包名：小写，简短
package handler
package service

// 接口：以 -er 结尾
type UserService interface {
    GetUser(ctx context.Context, id string) (*User, error)
}

// 结构体：PascalCase
type UserHandler struct {
    userService UserService
    logger      *zap.Logger
}

// 方法：PascalCase（公开），camelCase（私有）
func (h *UserHandler) GetUser(c *gin.Context) {}
func (h *UserHandler) validateRequest(req *Request) error {}

// 常量：PascalCase 或 UPPER_SNAKE_CASE
const (
    StatusActive   = "active"
    StatusDisabled = "disabled"
)

const MAX_RETRY_COUNT = 3
```

---

## 6. 组件开发标准

### 6.1 UI 组件开发流程

#### Step 1: 分析 UI 设计
- 查看对应的 HTML 文件（如 `dashboard_overview_refined_charts/code.html`）
- 提取颜色、间距、字体等设计 token
- 识别可复用的子组件

#### Step 2: 创建组件框架

```tsx
// src/components/ui/button.tsx
import * as React from 'react';
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-lg font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-primary text-white hover:bg-primary/90',
        secondary: 'bg-slate-100 text-slate-900 hover:bg-slate-200',
        danger: 'bg-red-500 text-white hover:bg-red-600',
        ghost: 'hover:bg-slate-100 text-slate-900',
      },
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-8 px-3 text-sm',
        lg: 'h-12 px-6',
        icon: 'h-10 w-10',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  }
);

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean;
}

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, ...props }, ref) => {
    return (
      <button
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        {...props}
      />
    );
  }
);
Button.displayName = 'Button';
```

#### Step 3: 添加 TypeScript 类型

```tsx
// src/types/common.ts
export type UserStatus = 'active' | 'disabled' | 'suspended';
export type UserRole = 'USER' | 'ADMIN' | 'SUPER_ADMIN' | 'AUDITOR';

export interface User {
  id: string;
  username: string;
  email: string;
  role: UserRole;
  status: UserStatus;
  createdAt: string;
  updatedAt: string;
}
```

#### Step 4: 编写单元测试

```tsx
// src/components/ui/button.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Button } from './button';

describe('Button', () => {
  it('renders correctly', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button')).toBeInTheDocument();
  });

  it('handles click events', async () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    await userEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('applies variant classes', () => {
    render(<Button variant="danger">Delete</Button>);
    expect(screen.getByRole('button')).toHaveClass('bg-red-500');
  });

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Disabled</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });
});
```

### 6.2 页面组件开发流程

#### Step 1: 创建页面文件

```tsx
// src/features/dashboard/pages/DashboardPage.tsx
import { MetricCards } from '../components/MetricCards';
import { UsersChart } from '../components/UsersChart';
import { HealthStatus } from '../components/HealthStatus';
import { RecentAlerts } from '../components/RecentAlerts';
import { useRealtimeStats } from '../hooks/useRealtimeStats';

export function DashboardPage() {
  const { data: stats, isLoading } = useRealtimeStats();

  if (isLoading) {
    return <DashboardSkeleton />;
  }

  return (
    <div className="p-8 space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">仪表盘</h1>
        <div className="text-sm text-slate-500">
          最后更新: {new Date().toLocaleString()}
        </div>
      </div>

      <MetricCards data={stats?.metrics} />
      
      <UsersChart data={stats?.trends} />
      
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <HealthStatus services={stats?.services} />
        <RecentAlerts alerts={stats?.alerts} />
      </div>
    </div>
  );
}
```

#### Step 2: 创建 Custom Hook

```tsx
// src/features/dashboard/hooks/useRealtimeStats.ts
import { useQuery } from '@tanstack/react-query';
import { api } from '@/api';

export function useRealtimeStats() {
  return useQuery({
    queryKey: ['dashboard', 'realtime-stats'],
    queryFn: () => api.dashboard.getRealtimeStats(),
    refetchInterval: 30000, // 30秒刷新一次
    staleTime: 20000, // 20秒内视为新鲜数据
  });
}
```

#### Step 3: 创建子组件

```tsx
// src/features/dashboard/components/MetricCards.tsx
import { TrendingUp, TrendingDown } from 'lucide-react';
import { cn } from '@/lib/utils';

interface MetricCardProps {
  title: string;
  value: number;
  change: number;
  icon: React.ReactNode;
}

function MetricCard({ title, value, change, icon }: MetricCardProps) {
  const isPositive = change >= 0;
  
  return (
    <div className="bg-white dark:bg-slate-900 rounded-xl p-6 shadow-sm border border-slate-200 dark:border-slate-800">
      <div className="flex items-start justify-between">
        <div>
          <p className="text-sm text-slate-500 dark:text-slate-400">{title}</p>
          <p className="text-3xl font-bold mt-2">{value.toLocaleString()}</p>
          <div className={cn(
            'flex items-center gap-1 mt-2 text-sm font-medium',
            isPositive ? 'text-green-600' : 'text-red-600'
          )}>
            {isPositive ? <TrendingUp className="w-4 h-4" /> : <TrendingDown className="w-4 h-4" />}
            {Math.abs(change)}%
          </div>
        </div>
        <div className="p-3 bg-primary/10 rounded-lg text-primary">
          {icon}
        </div>
      </div>
    </div>
  );
}

interface MetricCardsProps {
  data?: {
    activeUsers: { value: number; change: number };
    todayPlays: { value: number; change: number };
    totalRequests: { value: number; change: number };
    errorRate: { value: number; change: number };
  };
}

export function MetricCards({ data }: MetricCardsProps) {
  if (!data) return null;

  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      <MetricCard
        title="活跃用户"
        value={data.activeUsers.value}
        change={data.activeUsers.change}
        icon={<Users className="w-6 h-6" />}
      />
      <MetricCard
        title="今日播放"
        value={data.todayPlays.value}
        change={data.todayPlays.change}
        icon={<Disc className="w-6 h-6" />}
      />
      <MetricCard
        title="请求总数"
        value={data.totalRequests.value}
        change={data.totalRequests.change}
        icon={<Activity className="w-6 h-6" />}
      />
      <MetricCard
        title="错误率"
        value={data.errorRate.value}
        change={data.errorRate.change}
        icon={<AlertTriangle className="w-6 h-6" />}
      />
    </div>
  );
}
```

---

## 7. API 集成规范

### 7.1 API 客户端配置

```typescript
// src/api/client.ts
import axios, { AxiosError } from 'axios';
import { useAuthStore } from '@/stores/authStore';

const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || 'http://localhost:8005';

export const apiClient = axios.create({
  baseURL: API_BASE_URL,
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// 请求拦截器：注入 Token
apiClient.interceptors.request.use(
  (config) => {
    const token = useAuthStore.getState().token;
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// 响应拦截器：处理 401 自动刷新
apiClient.interceptors.response.use(
  (response) => response,
  async (error: AxiosError) => {
    const originalRequest = error.config;

    // 401 且未尝试刷新过
    if (error.response?.status === 401 && originalRequest && !originalRequest._retry) {
      originalRequest._retry = true;

      try {
        const refreshToken = localStorage.getItem('refresh_token');
        const { data } = await axios.post(`${API_BASE_URL}/admin/auth/refresh`, {
          refresh_token: refreshToken,
        });

        useAuthStore.getState().setToken(data.access_token);
        originalRequest.headers.Authorization = `Bearer ${data.access_token}`;

        return apiClient(originalRequest);
      } catch (refreshError) {
        // 刷新失败，跳转登录页
        useAuthStore.getState().logout();
        window.location.href = '/login';
        return Promise.reject(refreshError);
      }
    }

    return Promise.reject(error);
  }
);
```

### 7.2 API 模块化

```typescript
// src/api/auth.ts
import { apiClient } from './client';
import type { LoginRequest, LoginResponse, SetupRequest } from './types';

export const authApi = {
  // 系统初始化
  setup: (data: SetupRequest) =>
    apiClient.post<LoginResponse>('/admin/setup', data),

  // 登录
  login: (data: LoginRequest) =>
    apiClient.post<LoginResponse>('/admin/auth/login', data),

  // 刷新 Token
  refresh: (refreshToken: string) =>
    apiClient.post<{ access_token: string }>('/admin/auth/refresh', {
      refresh_token: refreshToken,
    }),

  // 登出
  logout: () =>
    apiClient.post('/admin/auth/logout'),
};

// src/api/users.ts
import { apiClient } from './client';
import type { User, UserFilters, PaginatedResponse } from './types';

export const usersApi = {
  // 获取用户列表
  getList: (params: UserFilters) =>
    apiClient.get<PaginatedResponse<User>>('/admin/users', { params }),

  // 获取用户详情
  getDetail: (id: string) =>
    apiClient.get<User>(`/admin/users/${id}`),

  // 禁用用户
  disable: (id: string) =>
    apiClient.put(`/admin/users/${id}/disable`),

  // 撤销用户所有 Token
  revokeTokens: (id: string) =>
    apiClient.post(`/admin/users/${id}/revoke-tokens`),

  // 导出用户数据
  export: (params: UserFilters) =>
    apiClient.post('/admin/users/export', params, {
      responseType: 'blob',
    }),
};

// src/api/index.ts
export const api = {
  auth: authApi,
  users: usersApi,
  admins: adminsApi,
  config: configApi,
  audit: auditApi,
  analytics: analyticsApi,
  dashboard: dashboardApi,
};
```

### 7.3 API 类型定义

```typescript
// src/api/types.ts
export interface LoginRequest {
  username: string;
  password: string;
  totp_code?: string;
}

export interface LoginResponse {
  access_token: string;
  refresh_token: string;
  user: AdminUser;
}

export interface AdminUser {
  id: string;
  username: string;
  email: string;
  role: 'SUPER_ADMIN' | 'ADMIN' | 'AUDITOR';
  totp_enabled: boolean;
  created_at: string;
}

export interface PaginatedResponse<T> {
  data: T[];
  total: number;
  page: number;
  page_size: number;
  total_pages: number;
}

export interface ApiError {
  code: string;
  message: string;
  details?: Record<string, string>;
}
```

---

## 8. 测试策略

### 8.1 前端测试

#### 单元测试（Vitest）

```typescript
// src/lib/utils.test.ts
import { describe, it, expect } from 'vitest';
import { formatPhoneNumber, calculatePercentage } from './utils';

describe('formatPhoneNumber', () => {
  it('formats Chinese phone numbers correctly', () => {
    expect(formatPhoneNumber('13812345678')).toBe('138****5678');
  });

  it('handles invalid input', () => {
    expect(formatPhoneNumber('')).toBe('');
    expect(formatPhoneNumber('123')).toBe('123');
  });
});

describe('calculatePercentage', () => {
  it('calculates percentage correctly', () => {
    expect(calculatePercentage(50, 100)).toBe(50);
    expect(calculatePercentage(1, 3)).toBeCloseTo(33.33);
  });

  it('handles edge cases', () => {
    expect(calculatePercentage(0, 100)).toBe(0);
    expect(calculatePercentage(100, 0)).toBe(0);
  });
});
```

#### 组件测试（Testing Library）

```typescript
// src/components/ui/button.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Button } from './button';

describe('Button', () => {
  it('renders with children', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button')).toHaveTextContent('Click me');
  });

  it('calls onClick handler when clicked', async () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    await userEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Disabled</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });
});
```

#### E2E 测试（Playwright）

```typescript
// e2e/login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Login Flow', () => {
  test('should login successfully with valid credentials', async ({ page }) => {
    await page.goto('/login');

    await page.fill('input[name="username"]', 'admin');
    await page.fill('input[name="password"]', 'Password123!');
    await page.click('button[type="submit"]');

    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('h1')).toContainText('仪表盘');
  });

  test('should show error for invalid credentials', async ({ page }) => {
    await page.goto('/login');

    await page.fill('input[name="username"]', 'admin');
    await page.fill('input[name="password"]', 'wrong-password');
    await page.click('button[type="submit"]');

    await expect(page.locator('[role="alert"]')).toContainText('用户名或密码错误');
  });

  test('should require TOTP when enabled', async ({ page }) => {
    // Mock API response with require_totp: true
    await page.route('**/admin/auth/login', (route) => {
      route.fulfill({
        status: 200,
        body: JSON.stringify({ require_totp: true }),
      });
    });

    await page.goto('/login');
    await page.fill('input[name="username"]', 'admin');
    await page.fill('input[name="password"]', 'Password123!');
    await page.click('button[type="submit"]');

    await expect(page.locator('input[name="totp_code"]')).toBeVisible();
  });
});
```

### 8.2 后端测试

#### 单元测试

```go
// internal/service/auth_service_test.go
package service

import (
	"context"
	"testing"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/mock"
)

type mockAuthRepository struct {
	mock.Mock
}

func (m *mockAuthRepository) FindByUsername(ctx context.Context, username string) (*model.AdminUser, error) {
	args := m.Called(ctx, username)
	if args.Get(0) == nil {
		return nil, args.Error(1)
	}
	return args.Get(0).(*model.AdminUser), args.Error(1)
}

func TestAuthService_Login(t *testing.T) {
	mockRepo := new(mockAuthRepository)
	service := NewAuthService(mockRepo)

	t.Run("success", func(t *testing.T) {
		ctx := context.Background()
		username := "admin"
		password := "Password123!"

		expectedUser := &model.AdminUser{
			ID:           "user-id",
			Username:     username,
			PasswordHash: hashPassword(password),
		}

		mockRepo.On("FindByUsername", ctx, username).Return(expectedUser, nil)

		token, err := service.Login(ctx, username, password, "")
		assert.NoError(t, err)
		assert.NotEmpty(t, token)
	})

	t.Run("invalid password", func(t *testing.T) {
		ctx := context.Background()
		username := "admin"
		password := "wrong-password"

		expectedUser := &model.AdminUser{
			ID:           "user-id",
			Username:     username,
			PasswordHash: hashPassword("correct-password"),
		}

		mockRepo.On("FindByUsername", ctx, username).Return(expectedUser, nil)

		_, err := service.Login(ctx, username, password, "")
		assert.Error(t, err)
		assert.Equal(t, ErrInvalidCredentials, err)
	})
}
```

#### 集成测试

```go
// internal/handler/auth_test.go
package handler_test

import (
	"bytes"
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"testing"
	"github.com/gin-gonic/gin"
	"github.com/stretchr/testify/assert"
)

func TestAuthHandler_Login(t *testing.T) {
	// Setup
	gin.SetMode(gin.TestMode)
	router := setupRouter()

	t.Run("success", func(t *testing.T) {
		reqBody := map[string]string{
			"username": "admin",
			"password": "Password123!",
		}
		body, _ := json.Marshal(reqBody)

		req := httptest.NewRequest("POST", "/admin/auth/login", bytes.NewBuffer(body))
		req.Header.Set("Content-Type", "application/json")
		w := httptest.NewRecorder()

		router.ServeHTTP(w, req)

		assert.Equal(t, http.StatusOK, w.Code)

		var response map[string]interface{}
		json.Unmarshal(w.Body.Bytes(), &response)
		assert.NotEmpty(t, response["access_token"])
	})

	t.Run("missing username", func(t *testing.T) {
		reqBody := map[string]string{
			"password": "Password123!",
		}
		body, _ := json.Marshal(reqBody)

		req := httptest.NewRequest("POST", "/admin/auth/login", bytes.NewBuffer(body))
		req.Header.Set("Content-Type", "application/json")
		w := httptest.NewRecorder()

		router.ServeHTTP(w, req)

		assert.Equal(t, http.StatusBadRequest, w.Code)
	})
}
```

---

## 9. 部署流程

### 9.1 Docker 配置

#### 前端 Dockerfile

```dockerfile
# admin-web/Dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Stage 2: Production
FROM nginx:1.25-alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

#### 后端 Dockerfile

```dockerfile
# admin-svc/Dockerfile
# Stage 1: Build
FROM golang:1.23-alpine AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o admin-svc ./cmd/server

# Stage 2: Production
FROM alpine:3.19

RUN apk --no-cache add ca-certificates

WORKDIR /root/

COPY --from=builder /app/admin-svc .
COPY --from=builder /app/configs/config.yaml ./configs/

EXPOSE 8005

CMD ["./admin-svc"]
```

### 9.2 Docker Compose

```yaml
# docker-compose.yml
version: '3.9'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: listenstream
      POSTGRES_USER: listenstream
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"

  admin-svc:
    build:
      context: ./server/services/admin-svc
      dockerfile: Dockerfile
    environment:
      DATABASE_URL: postgres://listenstream:${POSTGRES_PASSWORD}@postgres:5432/listenstream
      REDIS_URL: redis://redis:6379
      JWT_SECRET: ${JWT_SECRET}
    depends_on:
      - postgres
      - redis
    ports:
      - "8005:8005"

  admin-web:
    build:
      context: ./admin-web
      dockerfile: Dockerfile
    ports:
      - "80:80"
    depends_on:
      - admin-svc

volumes:
  postgres_data:
  redis_data:
```

### 9.3 CI/CD 配置

```yaml
# .github/workflows/deploy.yml
name: Deploy Admin Dashboard

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: admin-web/package-lock.json
      
      - name: Install dependencies
        working-directory: ./admin-web
        run: npm ci
      
      - name: Run linter
        working-directory: ./admin-web
        run: npm run lint
      
      - name: Run tests
        working-directory: ./admin-web
        run: npm run test
      
      - name: Build
        working-directory: ./admin-web
        run: npm run build

  test-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.23'
      
      - name: Run tests
        working-directory: ./server/services/admin-svc
        run: go test -v -race -coverprofile=coverage.out ./...
      
      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: ./server/services/admin-svc/coverage.out

  deploy:
    needs: [test-frontend, test-backend]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to server
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /opt/listen-stream
            git pull
            docker-compose down
            docker-compose up -d --build
```

---

## 10. 项目检查清单

### 10.1 P0 功能检查清单

#### 首次初始化
- [ ] 系统检查自动执行
- [ ] 创建超级管理员表单
- [ ] 密码强度检测
- [ ] 初始化成功提示
- [ ] 自动跳转登录页

#### 登录认证
- [ ] 用户名密码登录
- [ ] TOTP 验证（条件显示）
- [ ] JWT Token 存储
- [ ] 自动刷新 Token
- [ ] 登出功能

#### 仪表盘
- [ ] 4个实时指标卡片
- [ ] 用户增长趋势图
- [ ] 系统健康状态
- [ ] 最近告警列表
- [ ] 30秒自动刷新

#### 系统配置
- [ ] API 配置（QQ Music + Fallback）
- [ ] JWT 配置（密钥轮换）
- [ ] SMS 配置（多厂商）
- [ ] 功能开关
- [ ] 测试连接功能
- [ ] 配置保存即生效

#### 用户管理
- [ ] 用户列表（分页）
- [ ] 搜索功能
- [ ] 筛选功能
- [ ] 用户详情弹窗
- [ ] 禁用用户
- [ ] 批量操作
- [ ] 导出 Excel

### 10.2 P1 功能检查清单

#### 操作审计
- [ ] 审计日志列表
- [ ] 时间范围筛选
- [ ] 操作类型筛选
- [ ] 严重程度筛选
- [ ] 日志详情查看
- [ ] 导出 CSV/Excel

#### 数据统计
- [ ] 用户统计（增长/留存）
- [ ] 内容统计（热门TOP10）
- [ ] 性能统计（响应时间）
- [ ] 时间范围选择
- [ ] 图表动画

#### 管理员管理
- [ ] 管理员列表
- [ ] 创建管理员
- [ ] 角色分配
- [ ] 权限矩阵展示
- [ ] 强制 2FA 选项
- [ ] 仅 SUPER_ADMIN 可访问

#### 个人设置
- [ ] 修改邮箱
- [ ] 修改密码
- [ ] 2FA 绑定/解绑
- [ ] 偏好设置（主题/语言）

### 10.3 代码质量检查清单

#### 前端
- [ ] ESLint 无错误
- [ ] Prettier 格式化
- [ ] TypeScript 类型覆盖 100%
- [ ] 单元测试覆盖率 >70%
- [ ] E2E 测试核心流程
- [ ] Lighthouse 分数 >90

#### 后端
- [ ] golangci-lint 无错误
- [ ] 单元测试覆盖率 >70%
- [ ] 集成测试通过
- [ ] API 文档完整
- [ ] 数据库索引优化
- [ ] 日志结构化

### 10.4 安全检查清单

- [ ] JWT 签名验证
- [ ] TOTP 验证正确
- [ ] 密码 Argon2id 哈希
- [ ] 敏感数据 AES 加密
- [ ] CORS 配置正确
- [ ] CSRF 防护
- [ ] XSS 防护
- [ ] SQL 注入防护
- [ ] Rate Limit 配置
- [ ] HTTPS 强制

### 10.5 部署检查清单

- [ ] 环境变量配置
- [ ] 数据库迁移成功
- [ ] Redis 连接正常
- [ ] 健康检查接口
- [ ] 日志输出正常
- [ ] 监控配置（Prometheus）
- [ ] 告警配置（AlertManager）
- [ ] 备份策略
- [ ] SSL 证书有效

---

## 附录：常用命令

### 前端开发

```bash
# 安装依赖
npm install

# 开发模式
npm run dev

# 构建生产版本
npm run build

# 预览生产构建
npm run preview

# 运行测试
npm run test

# 运行 E2E 测试
npm run test:e2e

# 代码检查
npm run lint

# 代码格式化
npm run format

# 类型检查
npm run type-check
```

### 后端开发

```bash
# 运行开发服务器
go run cmd/server/main.go

# 运行测试
go test ./...

# 运行测试（带覆盖率）
go test -cover ./...

# 代码检查
golangci-lint run

# 数据库迁移（向上）
migrate -path migrations -database "postgres://..." up

# 数据库迁移（回滚）
migrate -path migrations -database "postgres://..." down 1

# 构建
go build -o admin-svc cmd/server/main.go
```

### Docker

```bash
# 构建镜像
docker-compose build

# 启动服务
docker-compose up -d

# 查看日志
docker-compose logs -f admin-svc

# 停止服务
docker-compose down

# 清理所有数据
docker-compose down -v
```

---

**文档结束**

完成开发后，请确保所有检查清单项目都已勾选 ✅
