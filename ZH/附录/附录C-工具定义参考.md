# 附录 C：工具定义参考

> **生成模型**：Claude Opus 5 (claude-opus-5[1m])
> **Token 消耗**：输入 ~365,000 tokens，输出 ~9,000 tokens
> **源码基线**：`v2026.3.9`（`v2026.3.8-170-g665f67726`）
> **真源**：`src/agents/pi-tools.ts`（总装线）、`src/agents/tools/`、`src/agents/bash-tools.*.ts`——工具名已逐个核对

---

配套阅读：**第 22 章**（工具系统总览）、**第 22.5 节**（源码深读：装配流水线与沙箱）。

> **重要前提**：工具集不是固定的。`createOpenClawCodingTools()` 每次运行时按七层策略过滤动态生成——同一个工具在 owner 主会话、群聊、沙箱子代理三种场景下的可用性完全不同（第 22.5.1 节）。下表是**全集**，不是任一次运行的实际工具集。

## C.1 文件与 Shell

| 工具名 | 说明 | 关键参数 | 来源 |
|---|---|---|---|
| `read` | 读取文件 | `filePath, offset?, limit?` | pi 基础工具，被 OpenClaw 换成带**图像消毒 + 窗口感知输出预算**的版本 |
| `write` | 写入文件 | `filePath, content` | 沙箱下换成走 fs-bridge 的版本 |
| `edit` | 查找替换编辑 | `filePath, oldString, newString, replaceAll?` | 同上 |
| `apply_patch` | 应用补丁 | `filePath, patch` | **仅 OpenAI 系模型且显式启用** |
| `exec` | 执行命令 | `command, host?, security?, ask?, workdir?, timeout?, yieldMs?` | OpenClaw 自有；**pi 的 `bash` 被直接移除** |
| `process` | 进程管理 | `action(list/poll/log/write/kill), id?` | 接管 `exec` 后台化的进程 |

> `exec` 的三个正交维度（host / security / ask）与两阶段审批协议见第 22.5.2 节。**进程注册表按 sessionKey 隔离**，防止跨会话看到或杀掉别人的进程。

## C.2 会话与子代理

| 工具名 | 说明 | 关键参数 |
|---|---|---|
| `sessions_spawn` | 派生子代理 / ACP | `task, runtime?, agentId?, model?, label?, cleanup?` |
| `sessions_list` | 列出会话 | `limit?` |
| `sessions_history` | 查看会话历史 | `sessionKey, limit?` |
| `sessions_send` | 向会话发消息（含 A2A 变体） | `sessionKey, message` |
| `session_status` | 查看当前会话状态 | — |
| `subagents` | 列出 / 终止子代理 | `action, id?` |
| `agents_list` | 列出已配置的 Agent | — |

可见性受 `sessions-access.ts` 策略约束。子代理的深度限制与推模式通知见第 39.4 节。

## C.3 记忆

| 工具名 | 说明 | 关键参数 |
|---|---|---|
| `memory_search` | 混合检索（向量 + BM25） | `query, limit?` |
| `memory_get` | 按路径与行号精读 | `path, startLine?, endLine?` |

> **注意是 `memory_get` 不是 `memory_save`。** OpenClaw 的记忆**没有专门的写入工具**——写记忆走普通的 `write` 工具直接改 Markdown 文件（第 44.3 节的"文件即事实源"）。
>
> 两个工具由 memory 类插件注册（默认 `memory-core`），`plugins.slots.memory = "none"` 可整体关闭。安全边界：`memory_get` 只允许读 `MEMORY.md` 与 `memory/` 前缀。详见第 28.5 节。

## C.4 外设与多媒体

| 工具名 | 说明 | 关键参数 |
|---|---|---|
| `browser` | 浏览器控制 | `action(snapshot/act/screenshot/tabs/pdf...), ref?, url?, fields?` |
| `canvas` | A2UI 画布 | `action(present/hide/navigate/eval/snapshot), html?, js?` |
| `image` | 图像处理 | `action, path?, url?` |
| `pdf` | PDF 处理 | `action, path?` |
| `tts` | 文本转语音 | `text, provider?` |

`browser` 的核心动作是 `snapshot`（**可访问性文本树，不是截图**）+ `act`（用快照返回的 `ref` 引用节点）——先语义后视觉，token 效率高一个量级（第 24.5.3 节）。

**`tts` 在 voice 通道被硬性禁用**（语音通道再转语音是循环）。

## C.5 Web

| 工具名 | 说明 |
|---|---|
| `web_search` | 网络搜索（**xAI 模型下被禁用**，与其原生同名工具冲突） |
| `web_fetch` | 抓取网页，经 `web-guarded-fetch.ts` 做 SSRF 防护与可见性过滤 |

## C.6 消息与通道动作

| 工具名 | 说明 |
|---|---|
| `message` | **统一的跨通道发送入口**（792 行），支持 sendMessage / threadReply / react 等 |
| `react` / `poll` / `reminder` / `alerts` / `member` / `role` / `edited` / `media` | 通道特定动作工具，按平台能力动态注册 |

通道能力（能否发投票、能否置顶）由 `channel-tools.ts` 在**系统提示词里声明**给模型，而不是靠模型试错。

> 早期版本曾把这些叫作 `telegram` / `discord` 这样的按平台命名工具；当前实现是**按动作命名 + 按通道能力过滤**。

## C.7 系统

| 工具名 | 说明 |
|---|---|
| `cron` | 定时任务管理 |
| `nodes` | 远程节点控制 |
| `gateway` | **Agent 调用网关内部 RPC 的桥**——`exec` 审批就是走它 |

## C.8 工具集是怎么被裁剪的

一次运行的实际工具集 = 全集经过**七层策略过滤**（`applyToolPolicyPipeline`，`pi-tools.ts:568-588`）：

```
1. profile 策略
2. provider profile
3. 全局策略
4. agent 策略
5. 群组策略
6. 沙箱工具策略
7. 子代理工具策略
```

**任何一层都能砍掉工具。** 外加若干硬规则：

- voice 通道禁 `tts`；
- xAI 禁自带 `web_search`；
- **非 owner 发送者砍掉 owner-only 工具**——注释原文：**"unknown/undefined 一律视为未授权，opt-in 不是 opt-out"**。

### 关于沙箱策略

沙箱会话的工具裁剪由 `sandbox-tool-policy.ts`（第六层）完成，典型是**砍掉宿主 browser 控制，只保留容器内的**。

**具体允许/禁止清单由配置决定，没有硬编码的"沙箱默认清单"**——它取决于 `agents.defaults.sandbox.*` 与各级 tool policy 的组合。想知道某次运行实际拿到了哪些工具，看第 15.5.4 节讲的**系统提示词账单**（`/context list` / `/context detail`）。

## C.9 一个实用提醒：工具 schema 是上下文预算的头号支出

工具 schema 动辄 3 万字符（约 8k token）。这就是为什么：

- 工具集要按场景裁剪（七层过滤）；
- `optional: true` 的插件工具默认不进工具集（第 21.5.5 节）；
- 系统提示词报告要把 schema 体积单列出来（第 15.5.4 节）。

**减少工具数量是最直接的上下文优化手段**，比调 `maxTokens` 有效得多。

---

> 完整的 JSON Schema 定义见 `src/agents/tools/` 各文件；总装线在 `src/agents/pi-tools.ts:198` 的 `createOpenClawCodingTools()`。

## 本附录小结

1. **工具集不是固定的**——每次运行按七层策略动态生成；本表是全集。
2. **`memory_get` 不是 `memory_save`**：OpenClaw 没有专门的记忆写入工具，写记忆走普通 `write` 改 Markdown。
3. **pi 的 `bash` 被直接移除**，由 OpenClaw 自有的 `exec` + `process` 代替。
4. 通道动作工具**按动作命名 + 按能力过滤**，不是按平台命名。
5. **减少工具数量是最直接的上下文优化手段**——schema 是上下文预算的头号支出。
