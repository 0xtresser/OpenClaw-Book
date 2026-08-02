# 附录 B：Gateway WebSocket 协议参考

> **生成模型**：Claude Opus 5 (claude-opus-5[1m])
> **Token 消耗**：输入 ~360,000 tokens，输出 ~10,000 tokens
> **源码基线**：`v2026.3.9`（`v2026.3.8-170-g665f67726`）
> **真源**：`src/gateway/protocol/schema/frames.ts`、`protocol-schemas.ts`、`src/gateway/server-methods-list.ts`——本附录内容已逐条与之核对

---

配套阅读：**第 12 章**（协议与类型系统）、**第 12.5 节**（源码深读：三种帧、握手与四层鉴权）、**附录 G**（网络模型与部署速查）。

## B.1 协议版本

```
PROTOCOL_VERSION = 3        // src/gateway/protocol/schema/protocol-schemas.ts:301
```

握手时客户端声明能接受的区间 `minProtocol` / `maxProtocol`，服务端在 `hello-ok` 里回协商结果。

## B.2 帧格式

顶层只有**三种帧**，全部 `additionalProperties: false`（未知字段直接拒绝）。

```jsonc
// 请求帧（客户端 → Gateway）
{ "type": "req", "id": "req-001", "method": "chat.send", "params": { } }

// 响应帧（Gateway → 客户端）
{ "type": "res", "id": "req-001", "ok": true,  "payload": { } }
{ "type": "res", "id": "req-001", "ok": false, "error": { } }

// 事件帧（Gateway → 客户端，服务端推送）
{ "type": "event", "event": "chat", "payload": { }, "seq": 42, "stateVersion": { } }
```

> **注意响应帧用 `ok` + `payload`，不是 `result`。** 这一点常被写错——`ok` 是必填布尔字段，成功时带 `payload`，失败时带 `error`。

### 错误结构（`ErrorShapeSchema`）

```typescript
{
  code: string;            // 必填
  message: string;         // 必填
  details?: unknown;       // 结构化细节，如 { code: "SIGNATURE_EXPIRED", reason: "..." }
  retryable?: boolean;
  retryAfterMs?: number;
}
```

设备认证失败时，`details` 里还会带 `recommendedNextStep`（如 `retry_with_device_token`）——**错误即导航**，详见第 12.5.3 节。

### 可靠性语义

| 机制 | 规则 |
|---|---|
| **幂等键** | 副作用方法（`send`、`agent`、`chat.send`）**必须**带 `idempotencyKey`；服务端维护短期去重缓存 |
| **事件不重放** | `seq` 出现缺口时，客户端必须**主动刷新快照**，服务端不补发 |
| `stateVersion` | presence / health 两个单调版本号，用于判断本地快照是否过期 |

**读靠快照，写靠幂等**——这是弱网重连的正确性基础。

## B.3 握手：`connect`（不是 `hello`）

**服务端先推挑战，客户端再握手。** 首帧不是 `connect`、或不是 JSON，一律 1008 断连。

```jsonc
// ① Gateway 主动下发（连接建立后立即）
{ "type": "event", "event": "connect.challenge",
  "payload": { "nonce": "…", "ts": 1737264000000 } }

// ② 客户端握手（必须是首个 req 帧）
{ "type": "req", "id": "c1", "method": "connect", "params": {
    "minProtocol": 3,
    "maxProtocol": 3,
    "client":  { "id": "openclaw-control-ui", "version": "…",
                 "platform": "web", "mode": "webchat" },
    "role":    "operator",
    "scopes":  ["operator.read", "operator.write"],
    "device":  { "id": "…", "publicKey": "…", "signature": "…",
                 "signedAt": 1737264001000, "nonce": "…" },
    "auth":    { "token": "…" } } }

// ③ 握手成功
{ "type": "res", "id": "c1", "ok": true, "payload": {
    "type": "hello-ok",
    "protocol": 3,
    "auth":   { "deviceToken": "…", "role": "operator", "scopes": ["…"] },
    "policy": { "maxPayload": …, "maxBufferedBytes": …, "tickIntervalMs": 15000 } } }
```

`hello-ok` **一帧完成三件事**：能力协商（`features.methods` / `events` 全量清单）+ 状态快照（presence、health、`stateVersion`）+ 凭证轮换（新设备令牌）。

### `auth` 三选一

```
{ "token": "…" }  |  { "deviceToken": "…" }  |  { "password": "…" }
```

### 节点握手的差异

```jsonc
"role": "node",
"caps": ["system", "camera", "canvas", "screen"],
"commands": ["system.run", "system.run.prepare", "system.which"],
"permissions": { "camera.capture": true }
```

**`caps` / `commands` / `permissions` 只是 claims**，服务端按平台白名单强制过滤（第 11.5.3 节）。

## B.4 请求方法速查

共 **110 个**方法（`src/gateway/server-methods-list.ts` 的 `BASE_METHODS`；通道插件可再贡献）。按域分组：

### 会话与对话

| 方法 | 说明 |
|---|---|
| `chat.send` | 发送消息给 Agent（**需 `idempotencyKey`**） |
| `chat.abort` | 中止当前运行 |
| `chat.history` | 获取会话历史 |
| `sessions.list` / `sessions.preview` | 列出 / 预览会话 |
| `sessions.patch` | 修改会话属性（model、thinkingLevel、label…） |
| `sessions.reset` / `sessions.delete` / `sessions.compact` | 重置 / 删除 / 压缩 |

### Agent

| 方法 | 说明 |
|---|---|
| `agent` | 直接发起一次 Agent 运行（**需 `idempotencyKey`**） |
| `agent.wait` | 等待运行完成 |
| `agent.identity.get` | 读取 Agent 身份 |
| `agents.list` / `create` / `update` / `delete` | Agent 管理 |
| `agents.files.list` / `get` / `set` | 工作区引导文件读写 |

### 通道与发送

`channels.status`、`channels.logout`、`send`、`talk.config`、`talk.mode`、`tts.convert` / `enable` / `disable` / `providers` / `setProvider` / `status`

### 节点

`node.list`、`node.describe`、`node.invoke`、`node.rename`、`node.event`、`node.canvas.capability.refresh`
`node.pair.request` / `approve` / `reject` / `list` / `verify`
`node.pending.pull` / `ack` / `drain` / `enqueue`

### 设备准入

`device.pair.list` / `approve` / `reject` / `remove`、`device.token.rotate` / `revoke`

### 执行审批

`exec.approval.request` / `resolve` / `waitDecision`、`exec.approvals.get` / `set`、`exec.approvals.node.get` / `set`

### 配置与运维

| 方法 | 说明 |
|---|---|
| `config.get` / `set` / `patch` / `apply` | 读写配置（**`apply` / `patch` 受写预算限制：3 次/60 秒**） |
| `config.schema` / `config.schema.lookup` | 配置 schema 查询 |
| `secrets.resolve` / `secrets.reload` | 密钥解析与重载 |
| `update.run` | 触发更新（**同样受写预算限制**） |
| `logs.tail`、`health`、`status`、`presence`、`doctor.memory.status` | 诊断 |
| `usage.status` / `usage.cost` | 用量与成本 |
| `shutdown` | 关闭网关 |

### 定时与唤醒

`cron`、`cron.add` / `list` / `update` / `remove` / `run` / `runs` / `status`、`wake`、`heartbeat`、`tick`

### 其他

`models.list`、`tools.catalog`、`browser.request`、`skills.status` / `install` / `update` / `bins`、`voicewake.get` / `set`、`wizard.start` / `next` / `cancel` / `status`

> **几个容易写错的名字**（本书早期版本曾误写，已修正）：
>
> | 常见误写 | 实际方法 |
> |---|---|
> | `sessions.history` | **`chat.history`** |
> | `config.reload` | **`config.apply`** / `config.patch`（密钥用 `secrets.reload`） |
> | `skills.list` | **`skills.status`** |
> | `sessions.resolve` | 不存在 |
> | `events.subscribe` | 不存在——**事件是服务端推送的，没有订阅方法** |

最后一条值得强调：连上并握手成功后，**你自动收到所有该角色可见的事件**。没有 subscribe/unsubscribe 的概念，过滤在服务端按 role 与 scope 完成。

## B.5 事件类型

完整列表（`GATEWAY_EVENTS`，`server-methods-list.ts:112`）：

| 事件 | 说明 |
|---|---|
| `connect.challenge` | **握手前置**，下发 nonce |
| `chat` | 聊天状态变更（delta / final / aborted / error） |
| `agent` | Agent 活动流（`stream: "tool" \| "lifecycle" \| "thinking"`） |
| `presence` | 在线状态变更 |
| `health` | 健康状态变更 |
| `tick` | 心跳节拍（间隔由 `hello-ok` 的 `policy.tickIntervalMs` 给出） |
| `heartbeat` | 心跳回合事件 |
| `cron` | 定时任务事件 |
| `talk.mode` | 语音模式变更 |
| `shutdown` | 网关关闭通知 |
| `node.pair.requested` / `node.pair.resolved` | 节点配对请求 / 结果 |
| `node.invoke.request` | **反向 RPC**：Gateway 调用节点（第 27.4 节） |
| `device.pair.requested` / `device.pair.resolved` | 设备配对请求 / 结果 |
| `exec.approval.requested` / `exec.approval.resolved` | exec 审批请求 / 结果 |
| `voicewake.changed` | 语音唤醒状态变更 |
| `update.available` | 有新版本可用 |

## B.6 设备认证错误码

六种失败，都带结构化 `details.code` / `details.reason` 与 `recommendedNextStep`：

```
DEVICE_AUTH_NONCE_REQUIRED
DEVICE_AUTH_NONCE_MISMATCH
DEVICE_AUTH_SIGNATURE_INVALID
DEVICE_AUTH_SIGNATURE_EXPIRED
DEVICE_AUTH_DEVICE_ID_MISMATCH
DEVICE_AUTH_PUBLIC_KEY_INVALID
```

另有 `AUTH_TOKEN_MISMATCH`：受信客户端只允许用缓存的设备令牌做**一次**有界重试（防重连风暴）。

## B.7 作用域

**角色两种**：`operator`（控制面）/ `node`（能力宿主）——**双向隔离**，node 只能调节点方法，operator 反而不能调它们。

**operator 五档 scope**：

```
operator.read
operator.write
operator.admin
operator.approvals
operator.pairing
```

> 文档强调 **"Method scope is only the first gate"**——`chat.send` 里的斜杠命令还有更严的命令级检查（如 `/config set` 需要 `operator.admin`）。
>
> 没有设备身份绑定的连接，**自报的 scopes 会被直接清空**（默认拒绝）。

---

## 本附录小结

1. **协议版本 3**；三种帧，响应用 **`ok` + `payload`**（不是 `result`），全部拒绝未知字段。
2. **握手是 `connect` 不是 `hello`**，且**服务端先推 `connect.challenge`**；`hello-ok` 一帧完成能力协商 + 状态快照 + 凭证轮换。
3. **读靠快照，写靠幂等**：事件不重放（seq 缺口自行刷新），副作用方法必须带幂等键。
4. 110 个方法按域分组；注意四个常见误写（`chat.history` / `config.apply` / `skills.status`），以及**没有 `events.subscribe`——事件是推送的**。
5. 事件共 19 种，`node.invoke.request` 是反向 RPC 的载体。
6. **角色双向隔离**，operator 五档 scope，**方法级 scope 只是第一道门**。
