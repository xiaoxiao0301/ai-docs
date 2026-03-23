# WebSocket 认证与连接协议

> **适用服务**: sync-svc（端口 8003）  
> **版本**: v1.0  
> **日期**: 2026-03-18

---

## 1. 背景

为避免 Access Token 明文暴露于服务器访问日志（OWASP A02），WebSocket 连接采用 HTTP `Authorization: Bearer` 头部传递 token，而非 URL 查询参数。

**实现方式**：客户端使用 `IOWebSocketChannel.connect(uri, headers: {'Authorization': 'Bearer $token'})` 在 HTTP 握手阶段传递认证信息。

---

## 2. 连接流程

```
客户端                                    sync-svc
  │                                          │
  │── HTTP GET /ws                           │
  │   Headers:                               │
  │     Upgrade: websocket                   │
  │     Authorization: Bearer <access_token> │
  │ ──────────────────────────────────────► │
  │                                          │  验证 JWT
  │◄── HTTP 101 Switching Protocols ─────── │  (握手阶段鉴权)
  │                                          │
  │   ─── 连接建立，开始正常消息收发 ───    │
  │                                          │
  │── {"type":"ping"} ────────────────────► │  （每 30s）
  │◄── {"type":"pong"} ──────────────────── │
  │                                          │
  │◄── {"type":"favorite.added", ...} ───── │  （服务端推送事件）
  │                                          │
  │── close(1000) ────────────────────────► │  （用户退出登录）
```

---

## 3. 鉴权说明

| 方式 | 说明 |
|------|------|
| **HTTP 握手头部** | `Authorization: Bearer <access_token>`，随 WebSocket 升级请求发送 |
| Token 类型 | JWT，与 REST API 使用同一套 JWT 签名 |
| Token 来源 | `authProvider` 中的 `accessToken` 字段 |
| 失效处理 | 401 响应 → 客户端刷新 AT → 重新建立 WS 连接 |

---

## 4. 心跳机制

客户端每 **30 秒**发送一次 ping 帧，保持连接活跃，防止 NAT/代理超时断开。

```json
// 客户端 → 服务端
{"type": "ping"}

// 服务端 → 客户端
{"type": "pong"}
```

超时阈值：客户端发送 ping 后 **10 秒**内未收到 pong，视为连接中断，触发重连流程。

---

## 5. 服务端推送事件格式

```json
{
  "type": "<domain>.<action>",
  "data": { ... }
}
```

### 事件类型清单

| `type` 字段 | 含义 | `data` 字段 |
|-------------|------|------------|
| `favorite.added` | 收藏新歌曲 | `{ "song_id": "...", "song_name": "..." }` |
| `history.added` | 播放历史新增 | `{ "song_id": "...", "played_at": "..." }` |
| `playlist.updated` | 歌单信息变更 | `{ "playlist_id": "..." }` |
| `playlist.song.added` | 歌单添加歌曲 | `{ "playlist_id": "...", "song_id": "..." }` |
| `playlist.song.removed` | 歌单移除歌曲 | `{ "playlist_id": "...", "song_id": "..." }` |
| `ping` | 心跳请求 | 无 |
| `pong` | 心跳响应 | 无 |

> **注意**: 事件类型使用**点号分隔**（`domain.action`），客户端解析时务必使用 `'favorite.added'` 等完整字符串匹配，而非下划线形式。

---

## 6. 断线重连策略

客户端使用**指数退避**策略自动重连：

| 重试次数 | 等待时间 |
|--------|--------|
| 第 1 次 | 2s |
| 第 2 次 | 4s |
| 第 3 次 | 8s |
| 第 4+ 次 | 30s（上限） |

**触发重连的条件**：
- 网络连接中断（`WebSocketChannelException`）
- 收到非正常关闭码（非 1000/1001）
- ping 超时（10s 内未收到 pong）

**不触发重连的条件**：
- 用户主动退出登录（调用 `stop()`，发送 close code 1000）
- `authProvider` 返回 null（未登录状态）

---

## 7. 客户端实现位置

| 功能 | 文件 |
|------|------|
| WS 连接管理 | `lib/core/sync/ws_manager.dart` |
| 事件类型解析 | `lib/core/sync/sync_event.dart` |
| Provider 注册 | `lib/core/sync/ws_manager.dart`（`wsManagerProvider`） |

---

## 8. 错误处理

| 场景 | 客户端处理 |
|------|----------|
| HTTP 401（token 无效） | 刷新 AT → 重建 WS 连接 |
| HTTP 403（权限不足） | 弹出错误提示，不重连 |
| 网络不可达 | 按退避策略重连，最长间隔 30s |
| 连续 4 次重连失败 | 停止重连，等待用户手动操作或网络恢复 |
