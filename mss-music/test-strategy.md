# 客户端测试策略

> **适用项目**: lis-client（Flutter）  
> **版本**: v1.0  
> **日期**: 2026-03-18

---

## 1. 测试分层

```
test/
├── unit/           # 单元测试（纯 Dart，无 Flutter 框架依赖）
│   ├── lyric/
│   ├── player/
│   ├── auth/
│   └── api/
├── widget/         # Widget 测试（Flutter 渲染，pump mock）
│   ├── song_tile_test.dart
│   ├── player_page_test.dart
│   └── ...
└── integration_test/   # 集成测试（真实设备 / 模拟器）
    ├── ws_reconnect_test.dart
    ├── auth_refresh_test.dart
    └── playback_test.dart
```

---

## 2. 单元测试优先级

### 2.1 LyricParser（高优先级）

文件：`test/unit/lyric/lyric_parser_test.dart`

| 测试场景 | 预期结果 |
|---------|---------|
| 标准 LRC 格式（`[mm:ss.cc]`） | 正确解析时间戳和文本 |
| 3 位毫秒格式（`[mm:ss.mmm]`） | 正确转换为 ms |
| 每行多时间标签（`[01:00.00][02:00.00]text`） | 生成两条记录 |
| `[offset:500]` 标签 | 所有时间戳整体偏移 500ms |
| 空行/仅标签无文本行 | 跳过，不生成记录 |
| 空字符串输入 | 返回空列表 |

### 2.2 findCurrentLyricIndex 二分搜索（高优先级）

文件：`test/unit/lyric/find_lyric_index_test.dart`

| 测试场景 | 预期结果 |
|---------|---------|
| 位置在所有歌词之前 | 返回 -1 |
| 位置恰好等于第一行时间戳 | 返回 0 |
| 位置介于两行之间 | 返回较早一行的索引 |
| 位置在最后一行之后 | 返回最后一行索引 |
| 空歌词列表 | 返回 -1 |
| 当前行为空文本 → 向前找最近非空行 | 返回前一非空行索引 |
| 300 行歌词性能测试 | 单次调用 < 1ms |

### 2.3 TokenManager（高优先级）

文件：`test/unit/auth/token_manager_test.dart`

| 测试场景 | 预期结果 |
|---------|---------|
| 并发刷新 → singleflight 只发一次请求 | 网络请求次数 = 1 |
| 刷新成功 → 新 AT 写入 SecureStorage | Storage 中 AT 更新 |
| 刷新失败（401）→ 清除所有 Token | AT/RT 均被清空 |
| SecureStorage 不可用 → fallback 读写 | 回退到 SharedPreferences + 安全警告日志 |
| 旧版 SharedPreferences 迁移 → 写入 SecureStorage | 迁移后 SharedPreferences 清空 |

### 2.4 PlayerNotifier（高优先级）

文件：`test/unit/player/player_notifier_test.dart`

| 测试场景 | 预期结果 |
|---------|---------|
| `skipNext()` — 正常模式 | queueIndex + 1 |
| `skipNext()` — 列表末尾 + repeatAll | 跳回 index 0 |
| `skipNext()` — 列表末尾 + repeatOff | 停留原位 |
| `skipNext()` — repeatOne | seek(0) 不切歌 |
| `skipNext()` — shuffleOn | 按 shuffleOrder 取下一个 |
| `toggleShuffle()` 开启 | shuffleOrder 长度 == queue 长度，当前曲目在首位 |
| `toggleShuffle()` 关闭 | shuffleOrder 清空 |
| `toggleRepeat()` 循环 | off → repeatAll → repeatOne → off |
| prewarm 范围 | 最多预热 index+1 ~ index+2（不超出队列长度）|
| `addPlayHistory` albumName | 传入 `track.albumName`，非空字符串 |

### 2.5 ApiClient 缓存（中优先级）

文件：`test/unit/api/api_client_cache_test.dart`

| 测试场景 | 预期结果 |
|---------|---------|
| 首次请求 → 写入 L1 + L2 | L1 命中，L2 写入 |
| L1 命中 → 不发网络请求 | 网络调用次数 = 0 |
| L1 过期，L2 命中 → 回填 L1 | L1 有值，网络调用次数 = 0 |
| TTL=0 路径（`/song/stream`）→ 绕过缓存 | L1/L2 均无写入 |
| L1 达到 200 条 → 淘汰前 50 条 | `_cache.length <= 200` |
| App 重启（L1 清空）→ L2 命中 | 网络调用次数 = 0 |

---

## 3. Widget 测试

文件位置：`test/widget/`

### SongTile 渲染测试

```dart
// test/widget/song_tile_test.dart
testWidgets('isPlaying=true shows equalizer icon and primary color title', (tester) async {
  await tester.pumpWidget(
    MaterialApp(
      home: SongTile(
        title: '测试歌曲',
        artist: '测试歌手',
        isPlaying: true,
        onTap: () {},
      ),
    ),
  );
  expect(find.byIcon(Icons.equalizer_rounded), findsOneWidget);
  // 标题颜色应为 AppColors.primary（通过 RichText 或 Text widget 检查）
});

testWidgets('isPlaying=false shows cover image area', (tester) async {
  // 验证无 equalizer icon
  expect(find.byIcon(Icons.equalizer_rounded), findsNothing);
});
```

### PlayerPage 控件测试

| 测试项 | 验证内容 |
|--------|---------|
| shuffle 按钮存在 | `find.byIcon(Icons.shuffle_rounded)` |
| repeat 按钮存在 | `find.byIcon(Icons.repeat_rounded)` |
| 封面图 errorWidget | 网络异常时显示 `Icons.music_note_rounded` |
| 歌词列表渲染 | lyrics 非空时 `ListView` 存在 |
| 骨架屏 | lyrics 加载中时骨架屏容器存在 |

---

## 4. 集成测试

文件位置：`integration_test/`

> 集成测试在真实设备或模拟器上运行，需要启动本地服务器。

### 4.1 WebSocket 重连测试

```
场景：
1. App 启动，用户已登录，WS 连接建立
2. 模拟网络断开（断开 WiFi 或使用网络代理截断连接）
3. 等待 3s
4. 恢复网络
5. 验证：WS 在 10s 内自动重连，能正常收到推送事件
```

### 4.2 401 Token 自动刷新测试

```
场景：
1. 设置 AT 为过期 token（mock 返回 401）
2. 发起任意 API 请求
3. 验证：
   a. JwtInterceptor 触发刷新
   b. 新 AT 写入 SecureStorage
   c. 原请求使用新 AT 重试成功
   d. 并发两个请求只刷新一次
```

### 4.3 退出登录 → 重登录 → WS 重连

```
场景：
1. 用户登录，WS 建立
2. 退出登录，验证 WS 关闭
3. 重新登录，验证 WS 在 2s 内重连
4. 重复 3 次（确认无内存泄漏/状态残留）
```

---

## 5. 端到端验收清单

完成所有 Sprint 后，执行以下端到端验收：

### 安全验收
- [ ] Charles/Proxyman 抓包：WS 连接 URL 不含 `access_token`，token 在 Authorization 头中
- [ ] 多次登录/退出循环（≥5 次）：WS 每次均正常重连
- [ ] SecureStorage 失效场景：Logcat 出现安全警告日志

### 功能验收
- [ ] **随机播放**：开启随机后播放 10 首，确认无连续顺序
- [ ] **单曲循环**：开启后曲目结束自动重播
- [ ] **歌词滚动**：歌词与进度同步，当前行高亮居中
- [ ] **后台播放**：按 Home 键后音乐继续，通知栏有控件（Android）
- [ ] **锁屏控制**：锁屏界面媒体播放控件可操作（iOS）
- [ ] **冷启动缓存**：关闭 App 再打开，首页无 Loading（L2 命中）
- [ ] **专辑名历史**：播放专辑内歌曲，历史记录中专辑名非空
- [ ] **isPlaying 高亮**：列表中正在播放的歌曲显示均衡器图标和主题色标题
- [ ] **Library 体验**：未登录显示引导；歌单加载失败显示重试而非"暂无"

### 性能验收
- [ ] 300 行歌词文件：歌词滚动无掉帧（Profile 模式帧率 > 50fps）
- [ ] 连续播放 20 首歌：内存无持续增长（Android Studio Memory Profiler）
- [ ] 首页冷启动（有 L2 缓存）：内容渲染时间 < 500ms

### 兼容性验收
- [ ] Android 10+ 真机
- [ ] iOS 16+ 真机（或模拟器）
- [ ] macOS Desktop
- [ ] Android TV（遥控器操作）

---

## 6. 运行测试

```bash
# 单元测试 + Widget 测试（快速，无需设备）
cd lis-client
flutter test

# 集成测试（需连接设备或模拟器）
flutter test integration_test/

# 带覆盖率报告
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```
