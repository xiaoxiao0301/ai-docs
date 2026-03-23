# Listen Stream 客户端项目系统性分析报告

> **分析日期**: 2026-03-15  
> **分析对象**: `/Users/aji/lis-client`（Flutter 客户端 v2.0.0+2）  
> **参考文档**: p2.md / listen-stream-redesign.md / client-design.md  
> **分析师**: 资深架构师 + PMP 视角

---

## 目录

1. [项目完成度评估](#一项目完成度评估)
2. [文档与代码一致性](#二文档与代码一致性)
3. [代码质量与架构分析](#三代码质量与架构分析)
4. [风险与问题点](#四风险与问题点)
5. [下一步建议](#五下一步建议)

---

## 一、项目完成度评估

### 1.1 综合评分

| 维度 | 评分 | 说明 |
|------|------|------|
| 功能覆盖率 | 75/100 | 主要功能模块已到位，但部分关键功能未实现 |
| 代码完成度 | 70/100 | 骨架完整，多处存在空实现（no-op 回调） |
| 架构质量 | 80/100 | 整体分层清晰，存在若干依赖注入违规 |
| 测试覆盖 | 5/100 | 几乎零测试（仅 1 个 smoke test） |
| 文档对齐 | 72/100 | 主结构对齐，细节有偏差 |
| **综合** | **72/100** | |

---

### 1.2 已实现功能（✅ 全部完成）

| 模块 | 功能 |
|------|------|
| **认证** | 手机号 + 短信验证码登录；60s 倒计时；`from=` 跳转后登录；TV 端登录页 |
| **Token 管理** | AT 仅内存、RT 存 SecureStorage；SharedPreferences 降级 fallback；冷启动自动刷新；主动 60s 预刷新；singleflight 防重复刷新；遗留数据迁移 |
| **网络层** | Dio + JWT 拦截器（401 自动刷新重试 + force-logout）；统一错误拦截器（超时/离线/业务错 映射 AppError）；可配置 BaseURL（--dart-define）|
| **离线检测** | `ConnectivityService` + `isOnlineProvider`；`OfflineBanner` 组件常驻提示 |
| **首页** | 轮播图；推荐歌单；每日推荐；新歌；新专辑；排行榜入口；电台；歌手 |
| **搜索** | 热搜词；防抖搜索；歌曲/歌手/专辑/MV 四标签页 |
| **播放列表** | 分类浏览；歌单详情；用户歌单（增删改）；创建歌单列表 |
| **歌手** | 歌手筛选（地区/分类/性别）；歌手详情（歌曲/专辑/MV 三标签）|
| **专辑** | 专辑详情 + 歌曲列表 |
| **排行榜** | 分组排行榜主页；排行榜详情 |
| **电台** | 电台分类；电台歌曲列表 |
| **MV** | MV 列表（分类筛选）；MV 播放页 |
| **音频播放** | just_audio 封装；队列管理；历史上报；URL 磁盘缓存（LRU 500MB）；下一曲预热（2首）；跳回开头逻辑（<3s 才上一首）|
| **歌词** | LRC 解析（厘秒/毫秒双格式）；`offset:` 全局偏移；多时间戳行；当前行追踪 |
| **动态主题** | palette_generator 从封面提取主色调；平滑颜色过渡；自动计算文字色（亮度） |
| **WebSocket 同步** | 连接 sync-svc；指数退避重连（1s→32s）；30s 心跳；退出时断开 |
| **同步事件** | 收藏增删、播放历史、歌单增删改、设备踢出、心跳 |
| **我的音乐** | 收藏歌曲；播放历史（最近 10 首）；用户歌单 |
| **缓存** | L1 内存 TTL（ApiClient）+ L2 SQLite（CacheRepository，字段完整但未连线） |
| **Desktop 布局** | 240px 左侧导航；deterministic 头像/昵称；DesktopPlayer（mini 80px / 全屏 88% 动画）|
| **TV 支持** | TvAppShell；TV 首页/搜索/音乐库/设置/播放；FocusMemory 焦点记忆 |
| **共享组件** | SongTile；SkeletonLoader；GlassContainer；AddToPlaylistSheet；HorizontalListSection；OfflineBanner；PageBackButton |

---

### 1.3 部分实现功能（⚠️ 骨架存在但不完整）

| 功能 | 现状 | 缺失部分 |
|------|------|---------|
| **播放模式** | 界面按钮已有（随机/循环）| `onPressed: () {}` 空回调，逻辑完全未实现 |
| **歌词展示** | 解析逻辑完善 | PlayerPage 仅显示当前行 ±1 行（共 3 行），无滚动歌词卡拉 OK 效果 |
| **播放器分享/更多** | 按钮已渲染 | 两个按钮均 no-op |
| **"最近播放"** 全量 | 列表组件存在 | 仅展示 10 条，无「查看全部」入口 |
| **历史播放专辑名** | 上报机制完整 | `albumName` 字段始终传空字符串 |
| **错误重试** | `hasError: true` 已记录 | 无 retry() 方法，错误后只能重新选歌 |
| **L2 缓存** | SQLite 表结构完整、冷启动清理到位 | ApiClient 从未读写 CacheRepository，L2 缓存实际失效 |
| **未登录历史提示** | 收藏区域有 LoginHint | 最近播放区域在未登录时直接隐藏，无引导 |

---

### 1.4 未实现功能（❌ 设计有但代码无）

| 功能 | 来源文档 | 说明 |
|------|---------|------|
| **随机/循环播放模式** | client-design.md §4.1、player_page | 无 `shuffleMode`/`repeatMode` 字段，无逻辑 |
| **播放队列持久化** | listen-stream-redesign.md 领域4 | 队列仅存内存，重启丢失 |
| **离线消息队列** | listen-stream-redesign.md §领域4 | WsManager 不处理 Redis 离线消息下发 |
| **消息 ACK 机制** | listen-stream-redesign.md §领域4 | WebSocket 事件无确认回执 |
| **`core/responsive/` 模块** | client-design.md §2、p2.md §1.2 | 无专用 `DeviceType` 枚举；响应式判断直接写死 `width >= 1024`（inline）|
| **tablet 布局** | client-design.md §3 | 600~1024dp 使用与 mobile 相同布局，无 tablet 专项适配 |
| **智能播放队列（SmartPlayQueue）** | client-design.md §2 | 无独立文件，无去重逻辑，无交叉淡入 |
| **WS 重登录后重连** | ws_manager.dart 设计意图 | 登出后 `_disposed=true`，重新登录后 WebSocket 永久死亡 |
| **播放历史「查看全部」页** | client-design.md 音乐库推导 | 无 `/library/history` 路由 |
| **MV 收藏** | p2.md §B.路由 `/api/mv` | 无 MV 收藏接口调用 |
| **音量条（Desktop）** | client-design.md §4.1 | DesktopPlayer 未见音量滑块 |
| **单元测试** | 工程惯例 | 仅 1 个空 smoke test |

---

## 二、文档与代码一致性

### 2.1 对应关系总览

| 文档描述 | 代码状态 |
|---------|---------|
| `core/auth/` AuthNotifier + TokenManager | ✅ 完全对应 |
| `core/network/` Dio + JWT + 错误拦截器 | ✅ 完全对应 |
| `core/player/` PlaybackService + LyricService + UrlCache | ✅ 基本对应（名称略变：lyric_service→lyric_provider） |
| `core/sync/` ws_manager | ✅ 基本对应（有严重 bug，见第三章） |
| `core/responsive/` DeviceType + ResponsiveBuilder | ❌ **未建立模块**，逻辑散落在 app.dart |
| `data/models/` freezed 生成模型 | ⚠️ 文档称用 freezed，实际无 freezed 依赖，模型为手写简单类 |
| `data/local/cache_repository.dart` ETag 缓存 | ⚠️ 实现为 TTL，非 ETag；且未与 ApiClient 连线 |
| `data/local/user_data_service.dart` | ❌ **文件不存在**；功能合并到 TokenManager |
| SmartPlayQueue 独立模块 | ❌ **不存在** |
| `shared/widgets/` 完整组件库 | ✅ 基本对应 |
| TV Shell + TV 页面 | ✅ 完全对应（含 FocusMemory） |
| Desktop 双模播放器 | ✅ 完全对应 |

### 2.2 文档描述但代码缺失

1. **`core/responsive/device_type.dart`** — 设计文档明确要求 `mobile / tablet / desktop / tv` 四值枚举，代码无此抽象，宽度阈值写死在多处。
2. **`data/remote/api_service.dart`**（单文件 API 服务）— p2.md 描述集中在此；代码演进为 15 个 Repository 文件（更合理，但和文档不符）。
3. **`data/local/user_data_service.dart`** — 文档专列此文件，代码无对应，功能拆散到 TokenManager 和各 Repo。
4. **`core/player/smart_play_queue.dart`** — client-design.md §2 明确列出，代码中无此文件。
5. **`shared/examples/`** — p2.md 提及示例目录，不存在。
6. **Tablet 布局** — client-design.md §3 有 600~1024dp 专项描述，代码无实现。
7. **音量控制（Desktop）** — client-design.md §4.1 Desktop Mini Bar 明确包含 `[🔊]`。

### 2.3 代码存在但文档未覆盖

1. **`core/cache/` 目录**（`AudioCacheManager`, `CacheProgress`）— 音频文件磁盘 LRU 缓存（500MB），客户端设计文档有提及但架构图未标出。
2. **`core/favorites/entity_favorites_provider.dart`**（分实体类型收藏状态）— 文档未说明此粒度。
3. **`core/errors/app_error.dart`** 统一错误模型 — 文档未说明客户端错误分类方案。
4. **`shell/` 目录** — 文档架构图无此层级，代码有独立 Shell 目录（与 features/tv 并列）。
5. **`player_track.dart`** 多类型 factory 构造器 — 设计只提到 PlaybackService，未说明统一 track 模型的工厂方法策略。
6. **`shared/utils/playback_actions.dart`** — 跨页面播放操作工具类，文档未提。

### 2.4 冲突与不一致

| 编号 | 文档描述 | 代码实际 | 性质 |
|------|---------|---------|------|
| C1 | freezed 生成数据模型 | 无 freezed，手写简单类 | 偏差（代码更简单？） |
| C2 | ETag 缓存（cache_repository） | TTL 缓存（无 ETag 字段） | 设计变更未文档化 |
| C3 | go_router ^14.x | pubspec 用 ^12.0.0 | 版本滞后 |
| C4 | flutter_riverpod ^2.6.1 | pubspec 用 ^2.4.0 | 版本滞后 |
| C5 | WS 连接 sync-svc (8003) | ws_manager 默认连 localhost:**8004** | 端口配置错误 |
| C6 | 音频服务包含 audio_service（bg play）| pubspec 无 audio_service 依赖 | 后台播放能力缺失 |
| C7 | p2.md 接口路由 `/api/song/url?id=` | song_repository 实现为 `/api/song/stream` | 路由名称不一致（后端需对应确认）|

---

## 三、代码质量与架构分析

### 3.1 架构合理性

**优点**：
- Riverpod 贯穿全局，状态管理清晰，`AsyncNotifierProvider` 用于异步场景，`NotifierProvider` 用于同步场景。
- Repository 模式分层边界清楚，UI 不直接调用 Dio。
- 路由守卫逻辑集中在 `routerProvider` 的 `redirect`，维护方便。
- TV Shell 与 Mobile Shell 独立，互不干扰，是正确的架构决定。
- PlayerTrack 统一领域模型，来自不同 API 类型通过工厂构造器归一化，优雅。

**缺陷**：
- `core/responsive/` 模块缺失，响应式判断散落在 `app.dart`（inline `width >= 1024`），不可复用、不可测试。
- 大量 Repository 通过 `SomeRepository()` 直接实例化（`HomeRepository`, `SongRepository`, `UserPlayHistoryRepository` 等），绕过 Riverpod DI 体系，导致：
  - 无法 mock 进行单元测试
  - 生命周期不受 provider 控制（潜在内存泄漏）
  - 无法在不同 Provider 间共享实例

### 3.2 关键 Bug 列表

#### 🔴 严重（影响核心功能）

| ID | 文件 | 描述 |
|----|------|------|
| **BUG-01** | `ws_manager.dart` | **登出后 WebSocket 永久死亡**：`stop()` 设 `_disposed=true` 且关闭 StreamController；重新登录后 `start()` 因 `_disposed` 检查立即返回，同时已关闭的 `_controller` 无法再调用 `.add()`。多账号切换场景完全失效。 |
| **BUG-02** | `api_client.dart` + `cache_repository.dart` | **L2 缓存完全失效**：`CacheRepository` 表结构完整、冷启动清理逻辑存在，但 `ApiClient.get()` 从未读写 SQLite，L2 缓存形同虚设。每次冷启动所有数据均重新请求。 |

#### 🟠 高（影响用户体验）

| ID | 文件 | 描述 |
|----|------|------|
| **BUG-03** | `player_provider.dart` | **预热超量**：`_urlCache.prewarm(queue.sublist(index + 1))` 传入队列剩余全部，注释说 "next 2 tracks" 但实际预热所有剩余曲目，可能触发大量后台网络请求和磁盘写入。 |
| **BUG-04** | `ws_manager.dart` | **AT 以 query param 传输**：`ws?access_token=$at` 将 token 暴露在服务器日志、代理日志、Android Logcat URL 日志中，违反 OWASP A02（加密失败）。 |
| **BUG-05** | `token_manager.dart` | **RT 明文降级存储**：`_writeFallbackStorage` 将 Refresh Token 写入未加密的 SharedPreferences，在 SecureStorage 不可用设备上造成 token 泄露风险。 |
| **BUG-06** | `jwt_interceptor.dart` | **直接修改共享 RequestOptions 对象**：`err.requestOptions..extra['_retried'] = true` 在原对象上 mutate，若有并发重试则竞争条件可能导致请求被错标为"已重试"而提前 force-logout。 |
| **BUG-07** | `player_provider.dart` | **播放历史 `albumName` 永远为空**：`addPlayHistory(albumName: '')` 硬编码空字符串，PlayerTrack 模型无 albumName 字段，历史中专辑信息丢失。 |

#### 🟡 中（功能缺陷）

| ID | 文件 | 描述 |
|----|------|------|
| **BUG-08** | `player_provider.dart` | `_init()` 以 `async void` 在 `build()` 中调用，初始化异常静默丢失，播放器状态可能停留在不一致状态。 |
| **BUG-09** | `player_provider.dart` | `copyWith` 无法将 `currentTrack` 置 null（`?? this.currentTrack` 语义），停止播放场景受影响。 |
| **BUG-10** | `player_provider.dart` | `_init()` 的三个 StreamSubscription 未保存引用，`ref.onDispose` 调用 `_player.dispose()` 后，回调仍可能在 GC 期间执行。 |
| **BUG-11** | `token_manager.dart` | `_doRefreshInBackground()` fire-and-forget：后台刷新失败导致内部调用 `clear()` 时，AuthNotifier 内存状态不更新，UI 仍显示已登录。 |
| **BUG-12** | `api_client.dart` | L1 `_cache` 为 `static final Map`，条目只增不减，长时间运行内存无限增长（无 LRU、无 TTL 自动清理）。 |
| **BUG-13** | `player_page.dart` | `CachedNetworkImage` 无 `errorWidget`，专辑封面加载失败时显示空白圆形，无降级。 |
| **BUG-14** | `lyric_provider.dart` | `currentLyricIndexProvider` 每次 position tick 触发 O(n) 线性扫描，300 行歌词每秒 4-10 次扫描，低端设备可能卡顿。 |

### 3.3 技术债务

| 债务项 | 数量 | 影响 |
|-------|------|------|
| Repository 直接 `new()` 无 DI | 7 处 | 不可测试，生命周期不受控 |
| `async void` 顶层调用 | 3 处 | 异常永久丢失 |
| `onPressed: () {}` 空回调（shuffle/repeat/share/more） | 4 处 | 功能承诺但不可用，UX 误导 |
| `StateNotifier` 仍在使用（已废弃 API） | lyric_provider | 与代码库其余 Notifier 风格不一致 |
| 无任何单元测试 | — | 回归风险极高 |
| `_cache` static 字段跨 provider 实例共享 | api_client | Provider dispose 后缓存仍驻留 |

### 3.4 可扩展性与可维护性

**正面**：
- 数据层 Repository 分离，API 变更只需修改对应 Repository。
- 功能模块独立目录，新功能能以 feature slice 方式添加。
- GoRouter 路由集中管理，路由表清晰。

**负面**：
- 响应式判断逻辑散落（app.dart 行内 `width >= 1024`），增加新断点需要多处修改。
- 播放队列无抽象（无 `PlayQueue` 类），未来添加随机/循环/智能推荐将全部挤压到 `PlayerNotifier`，已显臃肿趋势。
- `AppShell._buildSidebar()` 约 160 行，包含 UI 逻辑、用户信息计算、路由判断，应拆分。

---

## 四、风险与问题点

### 4.1 高风险项（可能导致功能失效）

| 风险 | 影响范围 | 触发条件 |
|------|---------|---------|
| **WS 重连死亡**（BUG-01） | 多设备同步、设备踢出通知、收藏实时同步 | 任意一次用户退出登录 |
| **L2 缓存未连接**（BUG-02） | 冷启动性能、离线降级 | 每次 App 重启 |
| **WS Token 泄露**（BUG-04） | 用户 token 安全 | 每次 WS 连接建立 |
| **RT 明文 fallback**（BUG-05） | 部分设备 token 安全 | SecureStorage 不可用时 |
| **WS 端口配置（8004 vs 8003）** | WebSocket 同步完全失效 | 生产环境未覆盖 `--dart-define=WS_BASE_URL` 时 |
| **`audio_service` 缺失** | iOS/Android 锁屏播放控制、通知栏控制、车载/蓝牙媒体键 | iOS / Android 后台场景 |

### 4.2 关键缺失功能（用户可见）

| 功能 | 严重程度 |
|------|---------|
| 随机/循环播放（按钮可见但无效） | 高 —— 基础音乐 App 预期功能 |
| 歌词滚动展示（仅 3 行静态） | 中 —— 用户体验严重受损 |
| 播放队列持久化（重启丢失） | 中 —— 续播体验断裂 |
| 后台播放 / 锁屏控制（无 audio_service） | 高 —— iOS/Android 核心功能 |

### 4.3 未来开发阻塞点

1. **随机/循环需要重构 PlayerState** — 添加 `shuffleMode`/`repeatMode` 会影响 `skipNext/skipPrev/playAll` 逻辑，范围较大。
2. **测试隔离困难** — 7 处直接 `new Repository()` 使单元测试无法 mock 网络层，需大规模重构才能有效测试播放/同步逻辑。
3. **WsManager 重连架构缺陷** — 修复 BUG-01 需要重新设计 `WsManager` 的生命周期（autoDispose provider 或 factory 模式），影响所有依赖 `wsManagerProvider` 的消费者。
4. **L2 缓存接入** — 需要修改 `ApiClient.get()` 逻辑，引入异步 SQLite 查询，可能影响现有同步缓存 API 签名。

---

## 五、下一步建议

### P0 — 必须修复（阻塞上线/安全）

| 编号 | 任务 | 涉及文件 |
|------|------|---------|
| F1 | **修复 WS 登出后永久死亡**：将 WsManager 改为 `autoDispose` provider，每次登录重新创建实例；或在 `start()` 中重置 `_disposed=false` 并重建 StreamController。 | `ws_manager.dart` |
| F2 | **修复 WS token 传输**：改为 WS 连接建立后发送 `{"type":"auth","token":"..."}` 首帧认证，移除 query param。 | `ws_manager.dart` |
| F3 | **修复 WS 默认端口**：`localhost:8004` → `localhost:8003`（sync-svc 端口）。 | `ws_manager.dart` |
| F4 | **修复 RT 明文 fallback 安全警告**：在 `_writeFallbackStorage` 中记录安全警告日志，并在生产环境考虑加密 key derivation。 | `token_manager.dart` |
| F5 | **接入 `audio_service`**：添加依赖，包装锁屏/通知栏控制，否则 iOS 后台播放直接中断。 | `pubspec.yaml`, `player_provider.dart` |

### P1 — 必须补齐（核心功能）

| 编号 | 任务 | 涉及文件 |
|------|------|---------|
| F6 | **实现随机/循环播放**：PlayerState 添加 `ShuffleMode`/`RepeatMode` 枚举，修改 `skipNext/skipPrev` 逻辑，连接 PlayerPage 按钮。 | `player_provider.dart`, `player_page.dart` |
| F7 | **实现歌词滚动**：PlayerPage `_buildLyrics` 改为 `ListView`/`ScrollController` 滚动歌词，高亮当前行，平滑滚动。 | `player_page.dart` |
| F8 | **接通 L2 缓存**：`ApiClient.get()` 先查 `CacheRepository`，命中返回；未命中后写入 L2；同时添加 L1 条目上限（如 200 条 LRU）防内存泄漏。 | `api_client.dart`, `cache_repository.dart` |
| F9 | **修复 prewarm 超量**：`queue.sublist(index + 1)` → `queue.sublist(index + 1, min(index + 3, queue.length))`。 | `player_provider.dart` |
| F10 | **修复 albumName 丢失**：PlayerTrack 添加 `albumName` 字段，各 factory 构造器填充，addPlayHistory 传入正确值。 | `player_track.dart`, `player_provider.dart` |

### P2 — 应该修复（质量改善）

| 编号 | 任务 |
|------|------|
| Q1 | **建立 `core/responsive/` 模块**：`DeviceType` 枚举（mobile/tablet/desktop/tv），`ResponsiveBuilder` 组件或 extension，替换 app.dart 和各页面中的 inline `width >= 1024`。 |
| Q2 | **统一 Repository DI**：将 7 处 `Repository()` 直接实例化改为 `ref.watch(xxxRepositoryProvider)`，建立对应 `Provider`。 |
| Q3 | **迁移 LyricNotifier 到 Notifier API**：弃用 `StateNotifier`，与代码库其余 Notifier 风格对齐。 |
| Q4 | **歌词二分查找**：`findCurrentLyricIndex` 改为二分搜索，减少每 tick O(n) 开销。 |
| Q5 | **修复 RequestOptions mutation**：jwt_interceptor 中 clone RequestOptions 而非直接 mutate。 |
| Q6 | **SongTile 添加 `isPlaying` 状态**：高亮当前播放曲目（动态均衡器图标 + 标题色变）。 |
| Q7 | **Library 页面路由/状态统一**：最近播放未登录时显示 LoginHint；History「查看全部」路由；错误与空状态区分显示。 |
| Q8 | **PlayerPage 封面图错误降级**：`CachedNetworkImage` 添加 `errorWidget`（使用音乐图标占位）。 |

### P3 — 补充/修订文档

| 编号 | 任务 |
|------|------|
| D1 | **更新 client-design.md**：标注 freezed 未使用（手写模型）；标注 ETag 改为 TTL；补充 `core/cache/`, `core/favorites/`, `core/errors/` 模块说明；更正 sync-svc 端口为 8003。 |
| D2 | **补充 WS 认证协议文档**：描述首帧 auth 消息格式（修复 F2 后）。 |
| D3 | **补充缓存架构说明**：当前为 L1（内存 ApiClient）+ L2（SQLite CacheRepository）+ 音频文件 LRU；说明各层的 TTL、容量上限、连通关系。 |
| D4 | **测试策略文档**：明确哪些模块需要单元测试（TokenManager, PlayerNotifier, LyricParser），哪些需要集成测试。 |
| D5 | **补充 `--dart-define` 配置项清单**：`API_BASE_URL`, `WS_BASE_URL` 的格式、默认值、各环境填写规范。 |

---

## 附录：代码文件与文档对照矩阵

| client-design.md 路径 | 实际代码路径 | 状态 |
|----------------------|------------|------|
| `core/auth/auth_notifier.dart` | `core/auth/auth_provider.dart` | ✅ 匹配（名称变化）|
| `core/auth/token_manager.dart` | `core/auth/token_manager.dart` | ✅ |
| `core/network/dio_provider.dart` | `core/network/dio_provider.dart` | ✅ |
| `core/network/jwt_interceptor.dart` | `core/network/jwt_interceptor.dart` | ✅ |
| `core/network/connectivity_service.dart` | `core/network/connectivity_service.dart` | ✅ |
| `core/player/playback_service.dart` | `core/player/player_provider.dart` | ✅（名称变化）|
| `core/player/smart_play_queue.dart` | — | ❌ 不存在 |
| `core/player/lyric_service.dart` | `core/player/lyric_provider.dart` | ✅（名称变化）|
| `core/sync/ws_manager.dart` | `core/sync/ws_manager.dart` | ⚠️ BUG-01 |
| `core/responsive/device_type.dart` | — | ❌ 不存在 |
| `core/responsive/responsive_builder.dart` | — | ❌ 不存在 |
| `data/remote/api_service.dart` | `data/api/` (15个 Repository) | ✅（架构更合理）|
| `data/local/cache_repository.dart` | `data/local/cache_repository.dart` | ⚠️ 未连线 |
| `data/local/user_data_service.dart` | — | ❌ 功能分散到 TokenManager |
| `data/models/` freezed 模型 | `data/models/models.dart` 手写模型 | ⚠️ 无 freezed |

---

*报告生成于 2026-03-15，基于代码库快照分析。*
