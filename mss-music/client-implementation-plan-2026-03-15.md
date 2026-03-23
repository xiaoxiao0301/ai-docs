# Listen Stream 客户端落地实施计划

> **基于**: client-review-2026-03-15.md  
> **版本**: v1.0  
> **制定日期**: 2026-03-15  
> **项目**: lis-client（Flutter v2.0.0+2）  
> **当前完成度**: 72/100

---

## 一、执行总览

### 1.1 阶段划分

```
Sprint 1（1周）  ──► 安全修复 + 致命 Bug 修复          [阻塞上线]
Sprint 2（1周）  ──► 核心功能补齐（播放/歌词/缓存）    [用户体验]
Sprint 3（1.5周）──► 代码质量重构（DI/响应式/测试）    [可维护性]
Sprint 4（1周）  ──► 文档同步 + 验收                   [交付质量]
```

### 1.2 任务总量

| 优先级 | 任务数 | 预估工时 |
|-------|-------|---------|
| P0 安全/阻塞 | 5 | ~16h |
| P1 核心功能 | 5 | ~24h |
| P2 质量改善 | 8 | ~32h |
| P3 文档更新 | 5 | ~8h |
| **合计** | **23** | **~80h** |

### 1.3 前置依赖关系

```
F3（端口）─────► F1（WS 生命周期）─────► F2（Token 认证首帧）
F5（audio_service）─────────────────────► F6（随机/循环）
F8（L2 缓存）──────────────────────────► Q2（Repository DI）
Q1（responsive 模块）──────────────────► tablet 布局（范围外）
```

---

## 二、Sprint 1 — 安全修复与致命 Bug（建议 1 周内完成）

> **目标**：消除安全漏洞，修复导致核心功能静默失效的 Bug。  
> **验收标准**：退出再登录后 WebSocket 正常工作；iOS/Android 后台播放不中断；无 token 泄露。

---

### Task F3 ｜修复 WS 端口配置错误

**优先级**: P0 | **工时**: 0.5h | **风险**: 低

**问题**: `ws_manager.dart` 默认连接 `localhost:8004`，sync-svc 实际端口为 `8003`。

**实施步骤**:

1. 打开 `lib/core/sync/ws_manager.dart`
2. 找到 `_wsBaseUrl()` 方法，将默认值从 `8004` 改为 `8003`：
   ```dart
   // 修改前
   String _wsBaseUrl() =>
       const String.fromEnvironment('WS_BASE_URL', defaultValue: 'ws://localhost:8004');
   
   // 修改后
   String _wsBaseUrl() =>
       const String.fromEnvironment('WS_BASE_URL', defaultValue: 'ws://localhost:8003');
   ```

**验收标准**:
- [ ] 未配置 `--dart-define=WS_BASE_URL` 时，WS 连接发往 `ws://localhost:8003`
- [ ] 已配置 `--dart-define` 时覆盖值仍生效

---

### Task F1 ｜修复 WS 登出后永久死亡

**优先级**: P0 | **工时**: 3h | **风险**: 中（需重新设计 WsManager 生命周期）| **依赖**: F3

**问题**: `stop()` 将 `_disposed=true` 且关闭 `StreamController`；重新登录后 `start()` 因 `_disposed` 检查立即返回，WebSocket 永不恢复。

**根本原因**: `WsManager` 被设计为一次性对象但被当作可重用对象使用。

**实施方案**：改用 `autoDispose` Provider，每次用户登录时重建 `WsManager` 实例。

**实施步骤**:

1. 修改 `lib/core/sync/ws_manager.dart`，移除 `_disposed` 字段，`stop()` 只负责取消连接：
   ```dart
   // 移除 _disposed 字段和相关判断
   // stop() 改为只执行清理，不设置 _disposed
   Future<void> stop() async {
     _heartbeatTimer?.cancel();
     _reconnectTimer?.cancel();
     _retryCount = 0;
     await _channel?.sink.close();
     _channel = null;
     // 不关闭 _controller，让 provider dispose 时自然关闭
   }
   
   @override
   void dispose() {
     stop();
     _controller.close();
   }
   ```

2. 将 `wsManagerProvider` 改为 `autoDispose`，并在 `authProvider` 变化时按需创建：
   ```dart
   // lib/core/sync/ws_manager.dart 末尾
   final wsManagerProvider = Provider.autoDispose<WsManager>((ref) {
     final manager = WsManager(ref);
     ref.onDispose(manager.dispose);
     return manager;
   });
   ```

3. 在监听 `authProvider` 的位置（通常是 `app.dart` 或 `ws_manager.dart` 内部），当 AT 存在时调用 `start()`，AT 变为 null 时调用 `stop()`：
   ```dart
   // WsManager.build() 或调用方
   ref.listen<AsyncValue<AuthState>>(authProvider, (prev, next) {
     final at = next.asData?.value.accessToken;
     if (at != null) {
       start();
     } else {
       stop();
     }
   });
   ```

**验收标准**:
- [ ] 用户退出登录后，WS 连接正常断开
- [ ] 用户重新登录后，WS 在 2s 内自动重连
- [ ] 重连后能正常收到 `favoriteAdded` 等同步事件
- [ ] 多次退出/登录循环测试（≥3次）均正常

---

### Task F2 ｜修复 WS Token 以 Query Param 传输（安全漏洞）

**优先级**: P0 | **工时**: 2h | **风险**: 中（需后端配合） | **依赖**: F1

**问题**: `ws?access_token=xxx` 将 token 明文暴露在服务器访问日志中，违反 OWASP A02。

**实施方案**: 建立 WS 连接后立即发送认证首帧，URL 中移除 token。

> ⚠️ **需与后端协商**: sync-svc 需支持 WS 首帧认证协议。协商内容见文末附录 A。

**客户端实施步骤**:

1. 修改 `ws_manager.dart` 的连接 URL，移除 query param：
   ```dart
   // 修改前
   final uri = Uri.parse('${_wsBaseUrl()}/ws?access_token=$at');
   
   // 修改后
   final uri = Uri.parse('${_wsBaseUrl()}/ws');
   ```

2. 连接建立后立即发送认证帧：
   ```dart
   Future<void> _connect() async {
     // ...建立连接...
     _channel = WebSocketChannel.connect(uri);
     
     // 发送认证首帧
     final at = ref.read(authProvider).asData?.value.accessToken;
     if (at != null) {
       _channel!.sink.add(jsonEncode({'type': 'auth', 'token': at}));
     }
     
     // 等待服务端 auth_ok 确认后再订阅消息流
     // ...
   }
   ```

**验收标准**:
- [ ] WS 连接 URL 中不含 `access_token` 参数
- [ ] 抓包确认 token 仅出现在 WS 消息帧中
- [ ] 后端 sync-svc 正确处理首帧认证并响应

---

### Task F4 ｜修复 RT 明文降级存储安全风险

**优先级**: P0 | **工时**: 1h | **风险**: 低

**问题**: `_writeFallbackStorage` 将 Refresh Token 写入未加密的 `SharedPreferences`（Android 明文存储）。

**实施步骤**:

1. 在 `lib/core/auth/token_manager.dart` 的 `_writeFallbackStorage` 方法中添加安全警告日志：
   ```dart
   Future<void> _writeFallbackStorage(String rt) async {
     debugPrint(
       '[SECURITY WARNING] TokenManager: SecureStorage unavailable, '
       'falling back to unencrypted SharedPreferences. '
       'This device may not support hardware-backed keystore.',
     );
     final prefs = await SharedPreferences.getInstance();
     await prefs.setString(_kFallbackRtKey, rt);
   }
   ```

2. 在 `_readFallbackStorage` 中增加同样的警告：
   ```dart
   Future<String?> _readFallbackStorage() async {
     debugPrint('[SECURITY WARNING] TokenManager: Reading RT from unencrypted fallback storage.');
     final prefs = await SharedPreferences.getInstance();
     return prefs.getString(_kFallbackRtKey);
   }
   ```

3. 在 README 或部署文档中标注：不支持 AndroidKeystore 的极老设备存在 RT 存储安全风险，建议在生产包启用 ProGuard + 证书绑定作为补偿控制。

**验收标准**:
- [ ] 在不支持 SecureStorage 的模拟器上触发 fallback 时，Logcat 出现安全警告
- [ ] 正常设备上不触发 fallback

---

### Task F5 ｜接入 audio_service（后台播放/锁屏控制）

**优先级**: P0 | **工时**: 8h | **风险**: 高（平台原生集成，需测试 iOS + Android）

**问题**: 缺少 `audio_service` 依赖，iOS/Android 后台播放直接中断，无锁屏控制。

**实施步骤**:

**Step 1 — 添加依赖**（`pubspec.yaml`）:
```yaml
dependencies:
  audio_service: ^0.18.15   # 添加
  just_audio: ^0.9.40       # 已存在，保持
  audio_session: ^0.1.21    # 已存在，保持
```

**Step 2 — 创建 AudioHandler**（`lib/core/player/audio_handler.dart`）:
```dart
class ListenStreamAudioHandler extends BaseAudioHandler with QueueHandler, SeekHandler {
  final PlayerNotifier _notifier;
  
  ListenStreamAudioHandler(this._notifier);
  
  @override
  Future<void> play() => _notifier.resume();
  
  @override
  Future<void> pause() => _notifier.pause();
  
  @override
  Future<void> skipToNext() => _notifier.skipNext();
  
  @override
  Future<void> skipToPrevious() => _notifier.skipPrev();
  
  @override
  Future<void> seek(Duration position) => _notifier.seekTo(position);
  
  // 当 PlayerNotifier 状态变化时，更新 MediaItem 和 PlaybackState
  void syncState(PlayerState state) {
    if (state.currentTrack != null) {
      mediaItem.add(MediaItem(
        id: state.currentTrack!.mid,
        title: state.currentTrack!.name,
        artist: state.currentTrack!.artist,
        artUri: Uri.parse(state.currentTrack!.coverUrl ?? ''),
      ));
    }
    playbackState.add(PlaybackState(
      controls: [
        MediaControl.skipToPrevious,
        state.isPlaying ? MediaControl.pause : MediaControl.play,
        MediaControl.skipToNext,
      ],
      playing: state.isPlaying,
      processingState: state.isLoading 
          ? AudioProcessingState.loading 
          : AudioProcessingState.ready,
      updatePosition: state.position,
    ));
  }
}
```

**Step 3 — 在 main.dart 初始化 AudioService**:
```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await AudioService.init(
    builder: () => ListenStreamAudioHandler(...),
    config: const AudioServiceConfig(
      androidNotificationChannelId: 'com.listenstream.audio',
      androidNotificationChannelName: 'Listen Stream',
      androidNotificationOngoing: true,
    ),
  );
  runApp(const ProviderScope(child: MyApp()));
}
```

**Step 4 — 配置 Android**（`android/app/src/main/AndroidManifest.xml`）:
```xml
<service android:name="com.ryanheise.audioservice.AudioService"
    android:foregroundServiceType="mediaPlayback"
    tools:ignore="Instantiatable">
  <intent-filter>
    <action android:name="android.media.browse.MediaBrowserService" />
  </intent-filter>
</service>
```

**Step 5 — 配置 iOS**（`ios/Runner/Info.plist`）:
```xml
<key>UIBackgroundModes</key>
<array>
  <string>audio</string>
</array>
```

**验收标准**:
- [ ] Android：按 Home 键后歌曲继续播放，通知栏出现播放控件
- [ ] Android：通知栏暂停/下一首按钮功能正常
- [ ] iOS：锁屏界面出现播放控件（封面、歌名、进度）
- [ ] iOS：耳机线控（暂停/下一首）正常响应
- [ ] 蓝牙设备媒体键（暂停/下一首）正常响应

---

## 三、Sprint 2 — 核心功能补齐（建议 1 周内完成）

> **目标**: 补齐用户可感知的缺失功能，修复数据准确性问题。  
> **验收标准**: 随机/循环播放可用；歌词滚动流畅；缓存实际生效；无空数据。

---

### Task F9 ｜修复 Prewarm 超量（5min）

**优先级**: P1 | **工时**: 0.5h | **风险**: 极低

**实施步骤**:

1. 打开 `lib/core/player/player_provider.dart`
2. 找到调用 `_urlCache.prewarm` 的位置，修改参数：
   ```dart
   // 修改前
   if (index + 1 < queue.length) {
     _urlCache.prewarm(queue.sublist(index + 1));
   }
   
   // 修改后
   if (index + 1 < queue.length) {
     _urlCache.prewarm(
       queue.sublist(index + 1, (index + 3).clamp(0, queue.length)),
     );
   }
   ```

**验收标准**:
- [ ] 播放第 1 首时，仅预热第 2、3 首
- [ ] 播放最后一首时，不触发越界异常

---

### Task F10 ｜修复播放历史 albumName 丢失

**优先级**: P1 | **工时**: 1.5h | **风险**: 低

**实施步骤**:

1. 修改 `lib/core/player/player_track.dart`，添加 `albumName` 字段：
   ```dart
   class PlayerTrack {
     final String mid;
     final String name;
     final String artist;
     final String albumMid;
     final String albumName;    // 新增
     final int durationSeconds;
     final String? coverUrlOverride;
     
     const PlayerTrack({
       required this.mid,
       required this.name,
       required this.artist,
       required this.albumMid,
       this.albumName = '',      // 新增，默认空
       required this.durationSeconds,
       this.coverUrlOverride,
     });
   ```

2. 更新所有 factory 构造器，传入 albumName（各 API 模型字段名参考实际响应）：
   ```dart
   factory PlayerTrack.fromPlaylistSong(PlaylistSong s) => PlayerTrack(
     mid: s.mid,
     name: s.name,
     artist: s.singer,
     albumMid: s.albumMid,
     albumName: s.albumName ?? '',   // 新增
     durationSeconds: s.duration,
   );
   // 其余 factory 同理
   ```

3. 修改 `lib/core/player/player_provider.dart` 中 `addPlayHistory` 调用：
   ```dart
   await _historyRepo.addPlayHistory(
     songMid: track.mid,
     songName: track.name,
     singerName: track.artist,
     albumName: track.albumName,    // 修改：原为 ''
   );
   ```

**验收标准**:
- [ ] 播放专辑内歌曲后，历史记录中专辑名正确显示
- [ ] 播放歌单内歌曲后，历史记录中专辑名正确显示

---

### Task F6 ｜实现随机/循环播放模式

**优先级**: P1 | **工时**: 6h | **风险**: 中（涉及播放逻辑重构）| **依赖**: F5（audio_service 需同步更新 PlaybackState）

**实施步骤**:

**Step 1 — 在 `player_track.dart` 或新文件中定义枚举**:
```dart
enum ShuffleMode { off, on }
enum RepeatMode { off, repeatAll, repeatOne }
```

**Step 2 — 修改 `PlayerState`**（`player_provider.dart`）:
```dart
class PlayerState {
  // ... 现有字段 ...
  final ShuffleMode shuffleMode;
  final RepeatMode repeatMode;
  final List<int> _shuffleOrder;   // 随机播放顺序（洗牌后的索引）
  
  const PlayerState({
    // ... 现有 ...
    this.shuffleMode = ShuffleMode.off,
    this.repeatMode = RepeatMode.off,
    List<int>? shuffleOrder,
  }) : _shuffleOrder = shuffleOrder ?? const [];
```

**Step 3 — 修改 `skipNext()` 逻辑**:
```dart
Future<void> skipNext() async {
  final s = state;
  if (s.queue.isEmpty) return;
  
  // 单曲循环
  if (s.repeatMode == RepeatMode.repeatOne) {
    await seekTo(Duration.zero);
    return;
  }
  
  int nextIndex;
  if (s.shuffleMode == ShuffleMode.on && s._shuffleOrder.isNotEmpty) {
    // 找当前在 shuffleOrder 中的位置，取下一个
    final pos = s._shuffleOrder.indexOf(s.queueIndex);
    final nextPos = (pos + 1) % s._shuffleOrder.length;
    nextIndex = s._shuffleOrder[nextPos];
  } else {
    nextIndex = s.queueIndex + 1;
  }
  
  // 列表末尾
  if (nextIndex >= s.queue.length) {
    if (s.repeatMode == RepeatMode.repeatAll) {
      nextIndex = 0;
    } else {
      return; // 停在末尾
    }
  }
  
  await _playAtIndex(nextIndex);
}
```

**Step 4 — 添加 `toggleShuffle()` 和 `toggleRepeat()` 方法**:
```dart
void toggleShuffle() {
  final newMode = state.shuffleMode == ShuffleMode.off 
      ? ShuffleMode.on 
      : ShuffleMode.off;
  
  List<int> order = [];
  if (newMode == ShuffleMode.on) {
    order = List.generate(state.queue.length, (i) => i)..shuffle();
    // 确保当前曲目排在首位
    order.remove(state.queueIndex);
    order.insert(0, state.queueIndex);
  }
  
  state = state.copyWith(shuffleMode: newMode, shuffleOrder: order);
}

void toggleRepeat() {
  final modes = RepeatMode.values;
  final next = modes[(state.repeatMode.index + 1) % modes.length];
  state = state.copyWith(repeatMode: next);
}
```

**Step 5 — 连接 `player_page.dart` 按钮**:
```dart
// 随机播放按钮（原 onPressed: () {}）
onPressed: () => ref.read(playerProvider.notifier).toggleShuffle(),
color: playerState.shuffleMode == ShuffleMode.on 
    ? theme.accent 
    : Colors.white54,

// 循环播放按钮
onPressed: () => ref.read(playerProvider.notifier).toggleRepeat(),
icon: _repeatIcon(playerState.repeatMode),
```

**验收标准**:
- [ ] 随机按钮激活后，`skipNext()` 不按原顺序播放
- [ ] 单曲循环时，曲目结束后自动重播当前曲
- [ ] 列表循环时，最后一首结束后跳回第一首
- [ ] 关闭随机后，恢复原始队列顺序
- [ ] 按钮图标颜色反映当前激活状态

---

### Task F7 ｜实现歌词滚动展示

**优先级**: P1 | **工时**: 5h | **风险**: 低

**问题**: `PlayerPage._buildLyrics` 仅渲染 3 行静态文字，无滚动、无平滑过渡。

**实施步骤**:

1. 在 `player_page.dart` 中，为歌词列表创建 `ScrollController`：
   ```dart
   class _PlayerPageState extends ConsumerState<PlayerPage> {
     final _lyricsScrollController = ScrollController();
     static const double _lyricLineHeight = 44.0;
     // ...
     
     @override
     void dispose() {
       _lyricsScrollController.dispose();
       super.dispose();
     }
   ```

2. 监听当前歌词索引变化，自动滚动：
   ```dart
   void _scrollToCurrentLyric(int index, int total) {
     if (!_lyricsScrollController.hasClients) return;
     final target = (index * _lyricLineHeight)
         - (_lyricsScrollController.position.viewportDimension / 2)
         + (_lyricLineHeight / 2);
     _lyricsScrollController.animateTo(
       target.clamp(0, _lyricsScrollController.position.maxScrollExtent),
       duration: const Duration(milliseconds: 300),
       curve: Curves.easeOut,
     );
   }
   ```

3. 重写 `_buildLyrics` 为可滚动列表：
   ```dart
   Widget _buildLyrics(List<LyricLine> lyrics, int currentIdx) {
     if (lyrics.isEmpty) {
       return const Center(
         child: Text('暂无歌词', style: TextStyle(color: Colors.white38)),
       );
     }
     
     // 触发滚动（在 didChangeDependencies 或 ref.listen 中）
     WidgetsBinding.instance.addPostFrameCallback((_) {
       _scrollToCurrentLyric(currentIdx, lyrics.length);
     });
     
     return ListView.builder(
       controller: _lyricsScrollController,
       itemCount: lyrics.length,
       itemBuilder: (context, index) {
         final isActive = index == currentIdx;
         return AnimatedDefaultTextStyle(
           duration: const Duration(milliseconds: 200),
           style: TextStyle(
             fontSize: isActive ? 17 : 14,
             fontWeight: isActive ? FontWeight.w600 : FontWeight.normal,
             color: isActive ? Colors.white : Colors.white38,
             height: 1.8,
           ),
           child: Container(
             height: _lyricLineHeight,
             alignment: Alignment.center,
             child: Text(
               lyrics[index].text,
               textAlign: TextAlign.center,
             ),
           ),
         );
       },
     );
   }
   ```

**验收标准**:
- [ ] 歌词随播放进度自动居中滚动
- [ ] 当前行高亮（更大字号 + 白色），其余行半透明
- [ ] 用户手动滑动 3s 后自动恢复自动滚动
- [ ] 无歌词时显示"暂无歌词"提示
- [ ] 歌词加载中显示骨架屏占位

---

### Task F8 ｜接通 L2 SQLite 缓存

**优先级**: P1 | **工时**: 4h | **风险**: 中（修改核心 API 请求链路）

**问题**: `CacheRepository`（SQLite）已实现但 `ApiClient` 从未调用，L2 缓存实际失效。

**实施步骤**:

**Step 1 — 修改 `ApiClient.get()` 接入 L2**（`lib/data/api/api_client.dart`）:

```dart
class ApiClient {
  // 注入 CacheRepository（需通过构造器或 Riverpod 传入）
  final CacheRepository _l2Cache;
  
  ApiClient(this._dio, this._l2Cache);
  
  Future<Map<String, dynamic>> get(String path, {
    Map<String, dynamic>? params,
    Duration? ttl,
  }) async {
    final cacheKey = _buildCacheKey(path, params);
    final effectiveTtl = ttl ?? _defaultTtl(path);
    
    // 1. 查 L1（内存）
    final l1 = _getFromL1(cacheKey);
    if (l1 != null) return l1;
    
    // 2. 查 L2（SQLite）
    if (effectiveTtl.inSeconds > 0) {
      final l2 = await _l2Cache.get(cacheKey);
      if (l2 != null) {
        _setToL1(cacheKey, l2, effectiveTtl);   // 回填 L1
        return l2;
      }
    }
    
    // 3. 网络请求
    final response = await _dio.get(path, queryParameters: params);
    final data = response.data as Map<String, dynamic>;
    
    // 4. 写入 L1 + L2
    _setToL1(cacheKey, data, effectiveTtl);
    if (effectiveTtl.inSeconds > 0) {
      await _l2Cache.set(cacheKey, data, effectiveTtl);
    }
    
    return data;
  }
```

**Step 2 — 为 L1 添加容量上限（防内存泄漏）**:
```dart
// 简单 LRU：超过 200 条时移除最早的 50 条
static const _maxL1Entries = 200;
static const _l1EvictBatch = 50;

void _setToL1(String key, Map<String, dynamic> data, Duration ttl) {
  if (_cache.length >= _maxL1Entries) {
    // 移除最早插入的 50 条（Map 保持插入顺序）
    _cache.keys.take(_l1EvictBatch).toList().forEach(_cache.remove);
  }
  _cache[key] = _CacheEntry(data, DateTime.now().add(ttl));
}
```

**Step 3 — 更新 `apiClientProvider`**（注入 `CacheRepository`）:
```dart
final apiClientProvider = Provider<ApiClient>((ref) {
  final dio = ref.watch(dioProvider);
  final l2 = ref.watch(cacheRepositoryProvider).asData?.value;
  return ApiClient(dio, l2 ?? NullCacheRepository());
});
```

**验收标准**:
- [ ] 首次请求写入 SQLite（可通过 DB Browser 查看）
- [ ] App 重启后，请求命中 L2 缓存（不发出网络请求，Charles 抓包验证）
- [ ] TTL 为 0 的路径（`song/stream`）不写入任何缓存
- [ ] L1 条目达 200 时，旧条目被逐出（内存不无限增长）

---

## 四、Sprint 3 — 代码质量重构（建议 1.5 周）

> **目标**: 补齐架构层缺失，消除技术债务，建立基础测试。  
> **注意**: 本 Sprint 风险最高，建议每个任务单独 PR，逐项合并。

---

### Task Q5 ｜修复 RequestOptions Mutation（30min）

**优先级**: P2 | **工时**: 0.5h | **风险**: 极低

**实施步骤**:

1. 修改 `lib/core/network/jwt_interceptor.dart`：
   ```dart
   // 修改前
   final opts = err.requestOptions
     ..extra['_retried'] = true
     ..headers['Authorization'] = 'Bearer ${newState.accessToken}';
   
   // 修改后
   final opts = err.requestOptions.copyWith(
     extra: {...err.requestOptions.extra, '_retried': true},
     headers: {
       ...err.requestOptions.headers,
       'Authorization': 'Bearer ${newState.accessToken}',
     },
   );
   ```

**验收标准**:
- [ ] 并发两个请求同时收到 401 时，两者均能完成 token 刷新和重试（不互相干扰）

---

### Task Q8 ｜PlayerPage 封面图错误降级（20min）

**优先级**: P2 | **工时**: 0.5h | **风险**: 极低

**实施步骤**:

1. 在 `lib/features/player/player_page.dart` 的 `_buildAlbumArt` 中增加 `errorWidget`：
   ```dart
   CachedNetworkImage(
     imageUrl: track.coverUrl ?? '',
     placeholder: (_, __) => _buildAlbumArtPlaceholder(),
     errorWidget: (_, __, ___) => _buildAlbumArtPlaceholder(),  // 新增
     fit: BoxFit.cover,
   )
   
   Widget _buildAlbumArtPlaceholder() => Container(
     decoration: BoxDecoration(
       color: Colors.white12,
       borderRadius: BorderRadius.circular(12),
     ),
     child: const Icon(Icons.music_note, size: 80, color: Colors.white38),
   );
   ```

**验收标准**:
- [ ] 断网后打开播放器，封面区域显示音乐图标（不显示空白）
- [ ] 无效图片 URL 场景同上

---

### Task Q7 ｜修复 Library 页面体验问题

**优先级**: P2 | **工时**: 2h | **风险**: 低

**实施步骤**:

1. **未登录最近播放：显示 LoginHint 而非静默隐藏**
   ```dart
   // library_page.dart 最近播放区域
   if (!isLoggedIn)
     _LoginHint(message: '登录后查看播放历史')   // 与收藏区域一致
   else
     // ... 显示历史列表
   ```

2. **History 添加「查看全部」入口** — 在 `HorizontalListSection` 的 header 添加 action，路由到新建的 `/library/history` 页面（此页面在 Sprint 3 中可简单实现为无限滚动的历史列表）：
   ```dart
   HorizontalListSection(
     title: '最近播放',
     actionText: '全部',
     onAction: () => context.push('/library/history'),
     // ...
   )
   ```

3. **歌单加载错误与空状态区分**
   ```dart
   // 在 _loadSupplementData catch 块中记录错误状态
   catch (e) {
     setState(() {
       _playlistLoadError = true;
       _playlists = [];
     });
   }
   
   // UI 中区分两种情况
   if (_playlistLoadError)
     _ErrorHint(message: '歌单加载失败，点击重试', onRetry: _loadSupplementData)
   else if (_playlists.isEmpty)
     _EmptyHint(message: '还没有创建歌单')
   ```

4. **在 `app.dart` routerProvider 中注册 `/library/history` 路由**

**验收标准**:
- [ ] 未登录时，最近播放区域显示引导文字（非空白）
- [ ] 有历史记录时，「全部」按钮可见，点击进入历史全量页面
- [ ] 网络错误时，歌单区域显示"加载失败，点击重试"（非"暂无歌单"）

---

### Task Q6 ｜SongTile 添加 isPlaying 状态

**优先级**: P2 | **工时**: 1.5h | **风险**: 低

**实施步骤**:

1. 修改 `lib/shared/widgets/song_tile.dart`，添加 `isPlaying` 参数：
   ```dart
   class SongTile extends StatelessWidget {
     final bool isPlaying;   // 新增
     
     const SongTile({
       // ...
       this.isPlaying = false,
       // ...
     });
   ```

2. 当 `isPlaying = true` 时，将序号/封面位置替换为动态均衡器图标，标题文字使用主题强调色：
   ```dart
   Widget _buildLeading() {
     if (isPlaying) {
       return SizedBox(
         width: 40,
         child: AnimatedEqualizerIcon(color: Theme.of(context).colorScheme.primary),
       );
     }
     // 原有 leading 逻辑
   }
   
   TextStyle _titleStyle(BuildContext context) => TextStyle(
     color: isPlaying 
         ? Theme.of(context).colorScheme.primary 
         : null,
     fontWeight: isPlaying ? FontWeight.w600 : null,
   );
   ```

3. 在使用 `SongTile` 的所有列表页面传入 `isPlaying` 参数（通过 `ref.watch(playerProvider).currentTrack?.mid == song.mid`）。

**验收标准**:
- [ ] 播放中的歌曲在列表中用均衡器动画图标 + 强调色标题显示
- [ ] 切换到下一首后，上一首恢复普通样式

---

### Task Q3 ｜迁移 LyricNotifier 到 Notifier API

**优先级**: P2 | **工时**: 1.5h | **风险**: 低

**实施步骤**:

1. 修改 `lib/core/player/lyric_provider.dart`，将 `class LyricNotifier extends StateNotifier<List<LyricLine>>` 改为：
   ```dart
   class LyricNotifier extends Notifier<List<LyricLine>> {
     @override
     List<LyricLine> build() {
       // 监听当前 track 变化
       final track = ref.watch(playerProvider.select((s) => s.currentTrack));
       if (track != null) {
         Future.microtask(() => _load(track.mid, track.name));
       }
       return [];
     }
     
     // ... _load 等方法保持不变
   }
   
   final lyricProvider = NotifierProvider<LyricNotifier, List<LyricLine>>(
     LyricNotifier.new,
   );
   ```

**验收标准**:
- [ ] 切换歌曲后歌词正常更新
- [ ] 无 `StateNotifier` 相关 deprecation 警告

---

### Task Q4 ｜歌词查找二分搜索优化

**优先级**: P2 | **工时**: 1h | **风险**: 极低 | **依赖**: Q3

**实施步骤**:

1. 修改 `lib/core/player/lyric_provider.dart` 的 `findCurrentLyricIndex`：
   ```dart
   int findCurrentLyricIndex(List<LyricLine> lyrics, int positionMs) {
     if (lyrics.isEmpty) return -1;
     
     int lo = 0, hi = lyrics.length - 1, result = -1;
     while (lo <= hi) {
       final mid = (lo + hi) >> 1;
       if (lyrics[mid].startMs <= positionMs) {
         result = mid;
         lo = mid + 1;
       } else {
         hi = mid - 1;
       }
     }
     return result;
   }
   ```

**验收标准**:
- [ ] 300 行歌词文件，歌词追踪无明显卡顿
- [ ] 歌词高亮时间点与播放位置误差 < 200ms

---

### Task Q1 ｜建立 core/responsive/ 模块

**优先级**: P2 | **工时**: 3h | **风险**: 低（新增代码，不修改现有逻辑）

**实施步骤**:

1. 新建 `lib/core/responsive/device_type.dart`：
   ```dart
   enum DeviceType { mobile, tablet, desktop, tv }
   
   extension DeviceTypeX on BuildContext {
     DeviceType get deviceType {
       final width = MediaQuery.of(this).size.width;
       if (width >= 1280) return DeviceType.tv;    // 非触控大屏
       if (width >= 1024) return DeviceType.desktop;
       if (width >= 600)  return DeviceType.tablet;
       return DeviceType.mobile;
     }
     
     bool get isDesktop  => deviceType == DeviceType.desktop || deviceType == DeviceType.tv;
     bool get isMobile   => deviceType == DeviceType.mobile || deviceType == DeviceType.tablet;
     bool get isTV       => deviceType == DeviceType.tv;
   }
   ```

2. 新建 `lib/core/responsive/responsive_builder.dart`：
   ```dart
   class ResponsiveBuilder extends StatelessWidget {
     final Widget Function(BuildContext, DeviceType) builder;
     const ResponsiveBuilder({required this.builder, super.key});
     
     @override
     Widget build(BuildContext context) =>
         builder(context, context.deviceType);
   }
   ```

3. 将 `app.dart` 中的 `width >= 1024` inline 判断替换为 `context.isDesktop`，并更新各功能页面中的相同 inline 判断（**统计实际散落处并全部替换**）。

**验收标准**:
- [ ] 代码库中无 `width >= 1024` 的 inline 判断（grep 验证）
- [ ] 600dp 宽度（平板模拟器）路由至 tablet 布局分支（可先等同于 mobile）
- [ ] TV 模拟器正确路由至 TV Shell

---

### Task Q2 ｜统一 Repository DI（Riverpod Provider 化）

**优先级**: P2 | **工时**: 5h | **风险**: 中（7 处修改，需全量回归）

**需要改造的 7 处 `Repository()` 直接实例化**:

| 文件 | 直接实例化 | 目标 Provider |
|------|----------|--------------|
| `library_page.dart` | `HomeRepository()` | `homeRepositoryProvider` |
| `lyric_provider.dart` | `SongRepository()` | `songRepositoryProvider` |
| `player_provider.dart` | `UserPlayHistoryRepository()` | `playHistoryRepoProvider` |
| `home_page.dart`（如有）| `HomeRepository()` | `homeRepositoryProvider` |
| 其余位置 | 逐一检查 | 对应 Provider |

**实施步骤**:

1. 在各 Repository 文件末尾添加对应 Provider（以 `HomeRepository` 为例）：
   ```dart
   // lib/data/api/home_repository.dart 末尾
   final homeRepositoryProvider = Provider<HomeRepository>((ref) {
     final client = ref.watch(apiClientProvider);
     return HomeRepository(client);
   });
   ```

2. 修改消费方改用 `ref.watch`/`ref.read`：
   ```dart
   // 修改前（library_page.dart）
   final _homeRepo = HomeRepository();
   
   // 修改后
   late final HomeRepository _homeRepo;
   
   @override
   void initState() {
     super.initState();
     _homeRepo = ref.read(homeRepositoryProvider);  // or move to build()
   }
   ```

**验收标准**:
- [ ] 代码库中无 `= SomeRepository()` 直接实例化（grep 验证）
- [ ] 所有功能页面正常加载数据（全量手动回归）
- [ ] `ref.invalidate(homeRepositoryProvider)` 等缓存失效操作生效

---

## 五、Sprint 4 — 文档同步与验收（建议 1 周）

---

### Task D5 ｜补充 --dart-define 配置项清单

**优先级**: P3 | **工时**: 1h

在 `docs/` 目录下创建或更新 `deployment-guide.md`，添加以下章节：

```markdown
## --dart-define 环境变量

| 变量名 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `API_BASE_URL` | String | `http://localhost:8002/api` | Proxy-svc HTTP API 基础地址 |
| `WS_BASE_URL` | String | `ws://localhost:8003` | Sync-svc WebSocket 基础地址 |

### 各环境配置示例

# 开发（本机 Android 模拟器）
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8002/api \
            --dart-define=WS_BASE_URL=ws://10.0.2.2:8003

# 生产构建
flutter build apk \
  --dart-define=API_BASE_URL=https://api.yourdomain.com/api \
  --dart-define=WS_BASE_URL=wss://api.yourdomain.com
```

---

### Task D2 ｜补充 WS 认证协议文档

**优先级**: P3 | **工时**: 1h | **依赖**: F2 完成后

创建 `docs/ws-auth-protocol.md`，内容包括：
- WS 握手流程（连接 → 首帧认证 → auth_ok → 正常消息）
- 首帧格式：`{"type":"auth","token":"<access_token>"}`
- 服务端响应格式：`{"type":"auth_ok"}` / `{"type":"auth_error","message":"..."}`
- 认证失败处理：客户端关闭连接，按退避策略重试，两次失败后 force-logout
- 心跳帧格式：`{"type":"ping"}` / `{"type":"pong"}`

---

### Task D3 ｜补充缓存架构文档

**优先级**: P3 | **工时**: 1h

在 `docs/client-design.md` 中补充缓存架构章节：

```markdown
## 缓存架构

### 三层缓存结构

| 层级 | 实现 | 容量上限 | TTL策略 | 使用场景 |
|------|------|---------|---------|---------|
| L1 内存 | `ApiClient._cache` (Map) | 200 条 LRU | 按路径配置（10min首页，15min歌单） | 进程内热数据 |
| L2 磁盘 | `CacheRepository` (SQLite) | 无上限（冷启动清过期） | 同 L1 | 跨重启持久化 |
| 音频磁盘 | `AudioCacheManager` (LRU) | 500MB | 永不过期（LRU淘汰） | 已播放音频文件 |

### 各路径 TTL 配置（`ApiConfig.ttlForPath`）

| 路径前缀 | TTL | 说明 |
|---------|-----|------|
| `/recommend/banner` | 30分钟 | 轮播图不频繁变化 |
| `/playlist/detail` | 15分钟 | 歌单内容相对稳定 |
| `/home/*` | 10分钟 | 首页推荐数据 |
| `/song/stream` | 0（不缓存）| 播放URL有时效性 |
| 其他 | 5分钟 | 默认 |
```

---

### Task D1 ｜更新 client-design.md 与代码现状同步

**优先级**: P3 | **工时**: 2h

需要在 `client-design.md` 中修正以下内容：

1. **数据模型**：将 "freezed 生成" 改为 "手写不可变类"，删除 `freezed` 依赖说明
2. **ETag 缓存**：改为 "SQLite TTL 缓存"，并说明 ETag 方案已弃用
3. **新增模块说明**：
   - `core/cache/`（`AudioCacheManager`：音频文件 500MB LRU 磁盘缓存）
   - `core/favorites/`（`FavoritesProvider`：分实体类型收藏状态管理）
   - `core/errors/`（`AppError`：统一错误类型层级）
4. **端口**：sync-svc 端口从 8004 改为 8003
5. **go_router 版本**：更正为 ^12.0.0
6. **flutter_riverpod 版本**：更正为 ^2.4.0

---

### Task D4 ｜测试策略文档

**优先级**: P3 | **工时**: 1h

创建 `docs/test-strategy.md`，内容包括：

```markdown
## 客户端测试策略

### 单元测试（lib/ → test/unit/）

| 模块 | 测试优先级 | 测试重点 |
|------|----------|---------|
| `LyricParser.parseLrc()` | 高 | 各种 LRC 格式、边界时间戳、offset 标签 |
| `TokenManager` | 高 | 刷新逻辑、singleflight、迁移、fallback |
| `PlayerNotifier` | 高 | skipNext 各模式、prewarm 上限、history上报 |
| `findCurrentLyricIndex()` | 中 | 二分正确性、边界值 |
| `ApiClient` L1/L2 缓存 | 中 | TTL 过期、容量上限、L2 回填 |

### 集成测试（integration_test/）

- WS 重连（模拟网络断开 → 重连 → 事件接收）
- 401 自动刷新（模拟过期 AT → 刷新 → 重试）
- 登出 → 重登录 → WS 重连

### Widget 测试（test/widget/）

- SongTile 渲染：isPlaying=true / false
- OfflineBanner 显示条件
- PlayerPage 控件存在性（shuffle/repeat 按钮）
```

---

## 六、验收检查清单

完成所有 Sprint 后，执行以下端到端验收：

### 安全验收
- [ ] Charles/Proxyman 抓包：WS 连接 URL 不含 `access_token`
- [ ] 多次登录/退出循环（≥5次）：WS 每次均正常重连
- [ ] SecureStorage 失效场景：Logcat 出现安全警告日志

### 功能验收
- [ ] **随机播放**：开启随机后播放 10 首，确认无连续顺序
- [ ] **单曲循环**：开启后曲目结束自动重播
- [ ] **歌词滚动**：歌词与进度同步，当前行高亮居中
- [ ] **后台播放**：按 Home 键后音乐继续，通知栏有控件（Android）
- [ ] **锁屏控制**：锁屏界面媒体播放控件可操作（iOS）
- [ ] **冷启动缓存**：关闭 App 再打开，首页无 Loading（L2 命中）
- [ ] **专辑名历史**：播放专辑内歌曲，历史记录中专辑名非空

### 性能验收
- [ ] 300 行歌词文件：歌词滚动无掉帧（Profile 模式帧率 > 50fps）
- [ ] 连续播放 20 首歌：内存无持续增长（Android Studio Memory Profiler）

### 兼容性验收
- [ ] Android 10+ 真机
- [ ] iOS 16+ 真机（或模拟器）
- [ ] macOS Desktop
- [ ] Android TV（遥控器操作）

---

## 附录 A：WS 首帧认证协议（需与 sync-svc 后端协商）

**背景**: 实施 F2（移除 query param token）前，需后端 sync-svc 支持首帧认证。

**协议草案**:

```
客户端                          sync-svc
  |                               |
  |── WebSocket握手 /ws ─────────►|
  |◄── HTTP 101 Switching ────────|
  |── {"type":"auth","token":"…"} ►|
  |◄── {"type":"auth_ok"} ────────|（成功）
       或
  |◄── {"type":"auth_error","message":"invalid token"} ─|（失败，服务端关闭连接）
  |
  |── 正常业务消息收发 ─────────────|
  |── {"type":"ping"} ─────────►  |（每30s）
  |◄── {"type":"pong"} ─────────  |
```

**超时约定**: 连接建立后 5s 内未收到认证帧，服务端关闭连接（4001 close code）。

**错误码**:
| Close Code | 含义 | 客户端处理 |
|-----------|------|----------|
| 4001 | 认证超时 | 重试（按退避策略） |
| 4002 | Token 无效 | 刷新 Token 后重试 |
| 4003 | Token 已过期 | 刷新 Token 后重试 |
| 4004 | 设备被踢出 | force-logout |

---

## 附录 B：Sprint 任务总表

| Sprint | 任务 | 优先级 | 预估工时 | 风险 | 依赖 |
|--------|------|-------|---------|------|------|
| Sprint 1 | F3 WS 端口修复 | P0 | 0.5h | 极低 | — |
| Sprint 1 | F1 WS 生命周期重设计 | P0 | 3h | 中 | F3 |
| Sprint 1 | F2 WS Token 首帧认证 | P0 | 2h | 中 | F1+后端 |
| Sprint 1 | F4 RT 明文 fallback 警告 | P0 | 1h | 低 | — |
| Sprint 1 | F5 audio_service 接入 | P0 | 8h | 高 | — |
| Sprint 2 | F9 prewarm 超量修复 | P1 | 0.5h | 极低 | — |
| Sprint 2 | F10 albumName 修复 | P1 | 1.5h | 低 | — |
| Sprint 2 | F6 随机/循环播放 | P1 | 6h | 中 | F5 |
| Sprint 2 | F7 歌词滚动 | P1 | 5h | 低 | — |
| Sprint 2 | F8 L2 缓存接通 | P1 | 4h | 中 | — |
| Sprint 3 | Q5 RequestOptions 修复 | P2 | 0.5h | 极低 | — |
| Sprint 3 | Q8 封面图错误降级 | P2 | 0.5h | 极低 | — |
| Sprint 3 | Q7 Library 体验修复 | P2 | 2h | 低 | — |
| Sprint 3 | Q6 SongTile isPlaying | P2 | 1.5h | 低 | — |
| Sprint 3 | Q3 LyricNotifier 迁移 | P2 | 1.5h | 低 | — |
| Sprint 3 | Q4 歌词二分查找 | P2 | 1h | 极低 | Q3 |
| Sprint 3 | Q1 responsive 模块 | P2 | 3h | 低 | — |
| Sprint 3 | Q2 Repository DI 统一 | P2 | 5h | 中 | Q1 |
| Sprint 4 | D5 dart-define 配置清单 | P3 | 1h | 无 | — |
| Sprint 4 | D2 WS 认证协议文档 | P3 | 1h | 无 | F2 |
| Sprint 4 | D3 缓存架构文档 | P3 | 1h | 无 | F8 |
| Sprint 4 | D1 client-design.md 更新 | P3 | 2h | 无 | — |
| Sprint 4 | D4 测试策略文档 | P3 | 1h | 无 | — |
| **合计** | | | **~51.5h** | | |

---

*计划制定于 2026-03-15，基于 client-review-2026-03-15.md 分析结果。*
