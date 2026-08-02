# 附录 G：Gateway 网络模型与协议速查

> **生成模型**：Claude Opus 5 (claude-opus-5[1m])
> **Token 消耗**：输入 ~200,000 tokens，输出 ~11,000 tokens
> **源码基线**：`v2026.3.9`（`v2026.3.8-170-g665f67726`）

---

本附录是**部署与接入时的运维速查**，回答"到底该怎么配"。第 11–12 章回答的是"代码里是怎么实现的"，两者对照阅读。

内容整理自 `docs/gateway/` 与 `docs/concepts/architecture.md` 共 13 篇官方文档，并与源码核对过。

## G.1 先行结论：最容易搞错的六件事

把这六条读完，能省掉大部分部署时的困惑。

**1. 默认端口 18789，WS + HTTP + canvas host 复用同一端口。**
默认只绑回环地址（`ws://127.0.0.1:18789`）。不是每个功能一个端口。

**2. Gateway 握手认证只有两种模式。**
`gateway.auth.mode = "token"`（设置了 `OPENCLAW_GATEWAY_TOKEN` 时的默认）或 `"password"`。
第三条特殊通道是 Tailscale Serve 的身份头免凭据（`gateway.auth.allowTailscale: true`），**仅对 Control UI / WS 生效**。

**3. `docs/gateway/authentication.md` 讲的不是 Gateway 握手认证。**
它讲的是**模型 provider 认证**（OAuth / API key / setup-token）。两者极易混淆。
Gateway 握手认证的权威定义在 `tailscale.md` 与两份 HTTP API 文档里。

**4. "bridge" 是遗留概念。**
早期给设备节点用的 TCP JSONL 传输（端口 18790）。**当前构建已不再启动它，`bridge.*` 配置键也已从 schema 移除**。现在节点与操作端走同一个 WS。（第 44.1 节把这次果断移除当作"网络面收敛"主题的例证。）

**5. mDNS 服务类型只有一个：`_openclaw-gw._tcp`，且只有 Gateway 广播。**
节点不广播。

**6. 存在两套 pairing，不要混淆。**

| 机制 | 作用 |
|---|---|
| **设备配对**（`connect` 握手中，role `node`） | **闸控 WS 握手** |
| `node.pair.*` 方法族 | 另一个独立的配对存储，**不**闸控 WS 握手 |

官方文档特别警告了这一点。第二套是给 UI 管理配对列表用的，不要以为配置了它就控制了接入。

## G.2 WS 协议要点

协议定位（文档原文）："the single control plane + node transport"。

**真源与生成链**：

```
src/gateway/protocol/schema/protocol-schemas.ts   (TypeBox, PROTOCOL_VERSION = 3)
                    │
        ┌───────────┴───────────┐
        ↓                       ↓
   JSON Schema              Swift 模型
   (运行时校验入站帧)        (pnpm protocol:gen)
```

### 握手三步

```
① Gateway → 客户端    connect.challenge  (nonce + ts)
② 客户端 → Gateway    connect            (min/maxProtocol、client 信息、role、
                                          scopes、caps、commands、auth、设备身份签名)
③ Gateway → 客户端    hello-ok           (协议版本 + tick 策略 + 可能的 deviceToken)
```

**首帧不是 `connect`、或者不是 JSON，一律硬断连。** 没有宽容处理。

### 角色与作用域

两种 role：

| role | 用途 | 典型客户端 |
|---|---|---|
| `operator` | 控制面 | CLI、macOS 应用、Web UI、TUI |
| `node` | 能力宿主 | iOS/Android 应用、无头节点 |

operator 有五级 scope：`read` / `write` / `admin` / `approvals` / `pairing`。

**两条重要提醒**：

- 文档强调 **"Method scope is only the first gate"**——方法级 scope 只是第一道门。`chat.send` 里的斜杠命令还有更严的命令级检查（例如 `/config set` 需要 `operator.admin`）。
- node 声明的 caps / commands / permissions **只是 claims（声称）**，服务端强制执行 allowlist。声明自己有某个能力不等于就能用。

### 可靠性语义

| 机制 | 规则 |
|---|---|
| **幂等键** | 副作用方法（`send`、`agent`）**必须**携带；服务端维护短期去重缓存，客户端可安全重试 |
| **事件不重放** | seq 出现缺口时，客户端必须**主动刷新快照** |

这是"结构化 RPC + 尽力而为事件流"的经典组合：把断线恢复的复杂度推给客户端的快照逻辑，换取服务端不必维护事件重放缓冲。

### 设备认证的六种失败与结构化错误

| 错误码 |
|---|
| `DEVICE_AUTH_NONCE_REQUIRED` |
| `DEVICE_AUTH_NONCE_MISMATCH` |
| `DEVICE_AUTH_SIGNATURE_INVALID` |
| `DEVICE_AUTH_SIGNATURE_EXPIRED` |
| `DEVICE_AUTH_DEVICE_ID_MISMATCH` |
| `DEVICE_AUTH_PUBLIC_KEY_INVALID` |

每种都带结构化 `details.code` / `details.reason`，错误响应还附 **`recommendedNextStep`**（如 `retry_with_device_token`）。

**错误即导航**——这是第 45.3 节讲的"错误信息该写给谁看"那组对照里，OpenClaw 的答案：教**客户端程序**怎么恢复。

配套的防风暴措施：`AUTH_TOKEN_MISMATCH` 时，受信客户端只允许用缓存的设备 token 做**一次**有界重试。

### 两个显式降级开关

| 开关 | 后果 |
|---|---|
| `gateway.controlUi.allowInsecureAuth` | 仅 localhost HTTP 兼容 |
| `dangerouslyDisableDeviceAuth` | 文档自己标注 **"severe security downgrade"** 的 break-glass |

注意命名——`dangerously` 前缀是第 44.4 节讲的"命名即契约"。

## G.3 发现与远程接入

### 传输选择的四级降级（客户端侧）

```
① 已配对的 direct endpoint
      ↓ 不可用
② Bonjour LAN 发现（"Use this gateway" 一键保存）
      ↓ 不可用
③ 配置的 tailnet DNS / IP 直连
      ↓ 不可用
④ SSH 隧道兜底
   ssh -N -L 18789:127.0.0.1:18789 user@host
```

又一条降级链（第 44.2 节）。

### Bonjour 定位为 LAN-only 便利层，不承载信任

TXT 记录里带 `lanHost` / `gatewayPort` / `gatewayTls` / `gatewayTlsSha256` / `sshPort` / `tailnetDns` / `cliPath` 等字段。

**但文档明确：mDNS TXT 未经认证。** 三条硬规则：

1. 路由要信 **SRV + A/AAAA 解析结果**，不信 TXT 里的地址；
2. **TLS pin 绝不允许被广播的指纹覆盖**——否则局域网内任何人都能中间人；
3. 移动端首次 pin 需要**带外确认**。

**wide-area DNS-SD**：`openclaw dns setup --apply` 会安装 CoreDNS（**仅在 Tailscale 接口监听 53**），配好 split DNS 后，iOS / Android 可以同时浏览 `local.` 与自定义域。

### Tailscale 三模式

`gateway.tailscale.mode`：

| 模式 | 行为 |
|---|---|
| `serve` | 仅 tailnet 可达。Gateway 自己仍绑 loopback；Tailscale 注入 `tailscale-user-login` 身份头，**OpenClaw 用本地 `tailscale whois` 对 `x-forwarded-for` 反查匹配后才接受** |
| `funnel` | 公网 HTTPS。**强制 password 模式，否则拒绝启动**；仅允许 443 / 8443 / 10000 三个端口；**不注入身份头** |
| `off` | 关闭 |

注意 `serve` 模式的身份头处理：不是"有这个头就信"，而是拿它去本地 `tailscale whois` 反查验证。**信任头字段而不验证，是反向代理场景最常见的漏洞。**

**HTTP API（`/v1/*`）在任何模式下都仍要 token/password。** 身份头通道只覆盖 Control UI / WS。

### 凭据优先级（文档里最细的部分）

几条硬规则，配错了会很困惑：

| 场景 | 规则 |
|---|---|
| CLI 传了 `--url` | **绝不**回退到 config/env 的隐式凭据，必须显式 `--token` |
| local 模式 token 链 | env → `gateway.auth.token` → `gateway.remote.token` |
| remote 模式 token 链 | `gateway.remote.token` 优先 |
| node-host 本地模式 | **忽略** `gateway.remote.*`（防止设备 token 回退被抑制） |
| SecretRef 解析失败 | 一律 fail-closed |

第四条与附录 F.5.1 的源码发现互相印证——文档承诺和实现一致。

第一条的设计意图值得体会：**显式指定了目标就必须显式指定凭据**，防止"我以为连的是测试机，结果带着生产 token 连过去了"。

### 多实例隔离

`--profile` 一键隔离 config / state / 服务名（实现见附录 F.1）。

**派生端口约定**：

```
browser control = base + 2
CDP            = browser.controlPort + 9 .. +108（自动分配）
```

因此文档建议：**多实例的 base 端口至少间隔 20**。

## G.4 节点配对

Gateway 是准入的唯一真源（文档称 "Option B 设计"）：

```
节点请求
   ↓
pending（5 分钟自动过期）
   ↓
CLI / UI 批准
   ↓
批准必发新 token（re-pair 即轮换）
   ↓
节点持 token 重连
```

**`node.pair.request` 永不返回 token**——token 只在批准动作里下发。

存储位置：`~/.openclaw/nodes/paired.json` 与 `pending.json`。**传输层完全无状态**。

**macOS 应用的静默批准有双重条件**：请求标记为 `silent` **且** app 能以同一用户 SSH 验证到 gateway 主机。

这个设计很巧妙：用"**能 SSH 登录这台机器**"作为物理信任的代理证明。能 SSH 上去的人本来就能改配置、读密钥，所以让他自动批准配对不降低安全等级。

## G.5 OpenAI 兼容 HTTP API

两个端点，同端口，**默认双双禁用**：

| 端点 | 开关 |
|---|---|
| `POST /v1/chat/completions` | `gateway.http.endpoints.chatCompletions.enabled` |
| `POST /v1/responses`（OpenResponses） | `gateway.http.endpoints.responses.enabled` |

**共同语义**：

- 底层就是**普通的 agent run**（与 `openclaw agent` 走同一代码路径）；
- 用 `model: "openclaw:<agentId>"` 或 header 选择 agent；
- 默认无状态；带 OpenAI 的 `user` 字段时派生出稳定的 session key。

**安全边界写得很直白**：

> Treat this endpoint as a full operator-access surface.
> （把这个端点当作完整的操作者访问面。）

意思是：**没有 per-user scope，过了 auth 就是受信操作者**。只应该放在 loopback / tailnet / 私有 ingress 后面。这与第 44.4 节的信任模型完全一致。

**限额与防御**：

| 项 | 限制 |
|---|---|
| body | 20 MB |
| 图片 | 10 MB（HEIC 规范化为 JPEG） |
| 文件 | 5 MB（内容进 system prompt 保持 ephemeral，**不进会话历史**） |
| PDF | 最多 4 页栅格化（pdfjs-dist 无 worker 版） |
| URL allowlist | 支持通配，但**不匹配 apex 域** |

最后一条特别注意：**"allowlist 不豁免内网 IP 拦截"**——即使某个域名在白名单里，如果它解析到内网 IP，仍然被拦。

**SSRF 防线与 allowlist 是正交的**，不是"白名单通过就放行"。这是很多 SSRF 漏洞的根源：把 allowlist 当成了唯一的门。

## G.6 端口与配置键速查

| 端口 / 配置键 | 值 / 说明 |
|---|---|
| Gateway WS + HTTP + canvas | **18789**（单端口 multiplex） |
| browser control | base + 2（仅 loopback） |
| CDP | 自动分配 base+9 .. +108 |
| legacy TCP bridge | 18790（**已移除**） |
| CoreDNS（wide-area 发现） | 53，仅 Tailscale 接口 |
| Funnel 允许端口 | 仅 443 / 8443 / 10000 |
| `gateway.bind` | `loopback`（默认）/ `lan` / `tailnet` / `custom` / `auto`；**非 loopback 必须配 token 或 password** |
| `gateway.auth.mode` | `token` / `password`（+ `allowTailscale` 身份头通道） |
| `gateway.remote.*` | **客户端**凭据，**不**配置服务端 auth |
| `gateway.controlUi.*` | 两个显式降级开关（insecure auth / disable device auth） |

**关键环境变量**：

```
OPENCLAW_GATEWAY_TOKEN
OPENCLAW_GATEWAY_PASSWORD
OPENCLAW_GATEWAY_URL
OPENCLAW_GATEWAY_PORT
OPENCLAW_CONFIG_PATH
OPENCLAW_STATE_DIR
OPENCLAW_PROFILE
OPENCLAW_ALLOW_INSECURE_PRIVATE_WS=1     ← break-glass
```

注意 `gateway.remote.*` 那一行：这是**客户端**用来连别人的凭据，不是配置本机服务端的认证。这是配置里最常见的误解。

## G.7 附录小结

把这批文档整体读下来，呈现的策略非常一致：

> **网络面收缩到极致，再在唯一入口上做深。**

- **收缩**：一个端口、一种传输（WS）、两种 auth 模式；legacy bridge 果断移除而非双轨并存。
- **发现机制全部定位为"便利层"，不承载信任**：TXT 不可信、TLS pin 不可被覆盖、Bonjour 只做 LAN 便利。
- **信任决策集中在两处**：设备配对（challenge 签名 + 元数据 pin + token 轮换）与 scope 体系。

与第 11–12 章的源码分析对照阅读，会发现**文档承诺与实现高度一致**——这在快速迭代的开源项目里并不常见。

这也解释了为什么 `SECURITY.md` 敢把"文档推荐之外的用法"整体列为 out of scope（第 44.4 节）：因为文档说的确实就是代码做的。
