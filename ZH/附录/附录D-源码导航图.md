# 附录 D：源码导航图

> **生成模型**：Claude Opus 5 (claude-opus-5[1m])
> **Token 消耗**：输入 ~355,000 tokens，输出 ~9,000 tokens
> **源码基线**：`v2026.3.9`（`v2026.3.8-170-g665f67726`），所有路径已逐条核对

---

本附录是"从代码找章节"和"从章节找代码"的双向索引。

配合使用：**第 43.2 节**有按行数排序的子系统规模表，**第 43.4 节**给了四条推荐的阅读路径。

## D.1 依赖关系图

```
                          ┌──────────────────┐
                          │   src/entry.ts   │
                          │    (进程入口)     │
                          └────────┬─────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
            ┌───────────┐  ┌──────────────┐  ┌──────────┐
            │  CLI 命令  │  │   Gateway    │  │   TUI    │
            │  src/cli/  │  │ src/gateway/ │  │ src/tui/ │
            └───────────┘  └──────┬───────┘  └────┬─────┘
                                  │                │
              ┌───────────────────┼────────────┐   │
              ▼                   ▼            ▼   │
      ┌───────────────┐  ┌───────────────┐ ┌─────┐ │
      │  入站流水线    │  │   通道系统     │ │HTTP │ │
      │src/auto-reply/│  │ src/channels/ │ │ 面  │ │
      │ + src/routing/│  │ + src/telegram│ └─────┘ │
      │ + src/sessions│  │   /discord/…  │         │
      └───────┬───────┘  └───────┬───────┘         │
              │                  │                 │
              ▼                  ▼                 │
      ┌──────────────────────────────────────┐     │
      │           Agent 运行时                │◄────┘
      │           src/agents/                 │
      │  ┌────────────────────┐ ┌──────────┐ │
      │  │ pi-embedded-runner/│ │  tools/  │ │
      │  │  (外层重试状态机 +  │ │ (工具族)  │ │
      │  │   attempt 装配)     │ │          │ │
      │  └─────────┬──────────┘ └────┬─────┘ │
      │            │                 │       │
      │  ┌─────────▼─────────────────▼─────┐ │
      │  │  @mariozechner/pi-*  (外部依赖)  │ │
      │  │  + src/providers/ (provider 认证) │ │
      │  └──────────────────────────────────┘ │
      └──────────────────────────────────────┘
              │        │         │        │
     ┌────────┘        │         │        └────────┐
     ▼                 ▼         ▼                 ▼
┌──────────┐  ┌──────────────┐ ┌────────────┐ ┌──────────┐
│ 记忆系统  │  │    技能       │ │  沙箱系统   │ │ 配置系统  │
│src/memory│  │src/agents/   │ │src/agents/ │ │src/config│
│          │  │  skills/     │ │  sandbox/  │ │          │
└──────────┘  └──────────────┘ └────────────┘ └──────────┘
```

> **一个容易看错的地方**：图里 `src/channels/` 是**抽象层与注册表**，各平台的实现在**顶层同名目录**里（`src/telegram/`、`src/discord/`、`src/slack/`……），而 `src/web/` 其实是 **WhatsApp**（Baileys web 协议的历史命名，见第 19.4.6 节）。

## D.2 数据流序列图：一条消息的完整路径

```
用户            Telegram      Gateway        入站流水线      Agent        LLM API      工具
 │                 │             │               │            │            │          │
 │  发送消息        │             │               │            │            │          │
 │───────────────►│             │               │            │            │          │
 │                 │  长轮询获取  │               │            │            │          │
 │                 │────────────►│               │            │            │          │
 │                 │             │  去抖/门禁/路由 │            │            │          │
 │                 │             │──────────────►│            │            │          │
 │                 │             │               │ 双层 lane 排队           │          │
 │                 │             │               │───────────►│            │          │
 │                 │             │               │            │  API 调用   │          │
 │                 │             │               │            │───────────►│          │
 │                 │             │               │            │ 返回(含工具调用)       │
 │                 │             │               │            │◄───────────│          │
 │                 │             │               │            │  执行工具   │          │
 │                 │             │               │            │──────────────────────►│
 │                 │             │               │            │  工具结果   │          │
 │                 │             │               │            │◄──────────────────────│
 │                 │             │               │            │ 再次 API 调用          │
 │                 │             │               │            │───────────►│          │
 │                 │             │               │            │  最终回复   │          │
 │                 │             │               │            │◄───────────│          │
 │                 │             │  ReplyDispatcher 串行链     │            │          │
 │                 │             │◄──────────────────────────│            │          │
 │                 │ sendMessage │               │            │            │          │
 │                 │◄────────────│               │            │            │          │
 │  收到回复        │             │               │            │            │          │
 │◄───────────────│             │               │            │            │          │
```

各环节的详细拆解：第 14.5 节（入站七道关）、第 13.6 节（排队）、第 15.5 节（Agent 运行）、第 18.6 节（出站）。

## D.3 源码目录 → 章节速查

**按本书第 45 章版结构编号。** 🔬 表示该章有「源码深读」小节。

| 目录 | 章节 | 核心文件 |
|---|---|---|
| `src/entry.ts` / `src/cli/` | 33 🔬 | `run-main.ts`、`route.ts`、`program/command-registry.ts` |
| `src/gateway/` | 11–12 🔬 | `server.impl.ts`、`server-methods.ts`、`protocol/schema/` |
| `src/gateway/server/ws-connection/` | 12 🔬 | `message-handler.ts`（1,242 行，四层鉴权汇合处） |
| `src/gateway/node-registry.ts` | 27 🔬 | 反向 RPC 与 pendingInvokes |
| `src/routing/` | 14 🔬 | `resolve-route.ts`、`session-key.ts`、`bindings.ts` |
| `src/auto-reply/` | 13–14、18 🔬 | `dispatch.ts`、`inbound-debounce.ts`、`command-auth.ts`、`reply/` |
| `src/auto-reply/commands-registry.data.ts` | 33 🔬 | 聊天命令单一事实源（777 行声明） |
| `src/sessions/` | 13 🔬 | `input-provenance.ts`、`send-policy.ts`、`session-key-utils.ts` |
| `src/process/command-queue.ts` | 13 🔬 | 全系统唯一的执行队列（双层 lane） |
| `src/agents/` | 15–17、22 🔬 | `pi-embedded-runner/`、`pi-tools.ts`、`pi-embedded-subscribe.ts` |
| `src/agents/pi-embedded-runner/run/attempt.ts` | 15 🔬 | 2,096 行装配现场（**别从这里开始读**） |
| `src/agents/pi-extensions/` | 17 🔬 | `compaction-safeguard.ts`、`context-pruning/pruner.ts` |
| `src/agents/auth-profiles/` | 16 🔬 | `order.ts`、`usage.ts`（轮换与冷却曲线） |
| `src/agents/model-fallback.ts` | 16 🔬 | `resolveCooldownDecision` |
| `src/providers/` | 16 | `github-copilot-auth.ts` 等各家 provider 认证 |
| `src/agents/tools/` | 22 🔬 | `message-tool.ts`、`browser-tool.ts`、`memory-tool.ts` |
| `src/agents/bash-tools.exec*.ts` | 22 🔬 | exec 三维度与两阶段审批 |
| `src/agents/sandbox/` | 22 🔬、32 | `docker.ts`、`fs-bridge.ts`、`validate-sandbox-security.ts` |
| `src/channels/` | 19 🔬 | `dock.ts`（轻）、`plugins/`（重）、`mention-gating.ts` |
| `src/telegram/` `src/discord/` `src/slack/` `src/web/`(=WhatsApp) `src/signal/` `src/imessage/` `src/line/` | 20 🔬 | `polling-session.ts`、`monitor/`、`draft-stream.ts` |
| `extensions/` | 21 🔬 | 40 个包；读 `mattermost` 或 `llm-task` 入门 |
| `src/plugins/` `src/plugin-sdk/` | 21 🔬 | `loader.ts`、`manifest.ts`、`types.ts` |
| `src/browser/` | 24 🔬 | `pw-session.ts`、`navigation-guard.ts`、`chrome.ts` |
| `src/canvas-host/` | 25 | `server.ts`、`a2ui.ts`、`file-resolver.ts` |
| `src/cron/` | 26 🔬 | `service/timer.ts`、`isolated-agent/run.ts`、`heartbeat-policy.ts` |
| `src/infra/heartbeat-runner.ts` | 26 🔬 | 心跳的让路与无痕设计 |
| `src/node-host/` | 27 🔬、附录 F | `runner.ts`、`exec-policy.ts`、`invoke-system-run.ts` |
| `src/memory/` | 28 🔬 | `manager.ts`、`hybrid.ts`、`search-manager.ts` |
| `src/agents/skills/` | 29 🔬 | `types.ts`、`config.ts`、`env-overrides.runtime.ts` |
| `src/hooks/` | 30 🔬 | `internal-hooks.ts`、`fire-and-forget.ts`、`bundled/` |
| `src/config/` | 31 🔬 | `io.ts`、`validation.ts`、`paths.ts`、`legacy*.ts` |
| `src/secrets/` | 32 🔬 | `resolve.ts`、`runtime.ts`（双快照）、`audit.ts` |
| `src/security/` | 32 🔬 | `audit.ts`、`dm-policy-shared.ts`、`external-content.ts` |
| `src/pairing/` | 32 🔬 | `pairing-store.ts`、`pairing-challenge.ts` |
| `src/logging/` | 34 | `redact.ts`、`subsystem.ts` |
| `src/media/` `src/media-understanding/` `src/link-understanding/` `src/tts/` | 34 🔬 | `apply.ts`、`runner.ts`、`detect.ts` |
| `ui/` | 35 | `ui/src/main.ts`、`ui/src/ui/gateway.ts`、`ui/src/ui/storage.ts` |
| `apps/` | 36 | `macos/`、`ios/`、`android/`、`shared/OpenClawKit/` |
| `src/daemon/` | 37、附录 F | `service.ts`、`launchd.ts`、`systemd.ts`、`schtasks.ts` |
| `src/agents/subagent-*.ts` | 39 🔬 | `subagent-spawn.ts`、`announce-idempotency.ts` |
| `src/acp/` | 40 🔬 | `server.ts`、`translator.ts`、`session-manager.ts` |
| `src/tui/` | 41 | `commands.ts`、`gateway-chat.ts` |

## D.4 仓库根目录的关键文档

读源码之前先读它们（第 43.4.1 节的"路径一"）：

| 文件 | 读它是为了 |
|---|---|
| `VISION.md` | 项目要什么、明确不要什么 |
| `docs/concepts/architecture.md` | Gateway 星型拓扑、控制面/数据面划分 |
| `docs/concepts/agent.md` | 人格文件、会话、工作区模型 |
| **`SECURITY.md`** | **必读**。信任模型决定了所有代码为什么这么写（第 44.4 节） |
| `AGENTS.md` | 理解这个仓库怎么被开发出来（第 43.3 节） |
| `docs/pi.md` | OpenClaw 与 pi 引擎的分工边界 |
| `docs/concepts/queue.md` | 三种排队语义的官方定义 |
| `CHANGELOG.md` | 查某个功能是什么时候加/删的（**很有用**，例如 `soul-evil` 的移除记录） |

## D.5 三条查证技巧

**一、用测试文件名当规格书。**
遇到看不懂的分支，先 `ls` 同目录的 `.test.ts`——1,935 个测试文件的名字被刻意写成行为描述（第 43.2.1、43.4.4 节）。

**二、用 `CHANGELOG.md` 查功能的生死。**
本书修订过程中就是这么发现 `soul-evil` 钩子已被移除的（第 32.5.2 节）。任何"文档里说有但代码里找不到"的东西，先搜 CHANGELOG。

**三、注意 `.js` 后缀的 import。**
源码是 TypeScript，但 ESM 的 import 语句写的是 `.js`：

```ts
import { resolveCommandAuthorization } from "../command-auth.js";  // 实际文件是 .ts
```

按 `.js` 去找文件会找不到——去掉后缀再找。

---

## 本附录小结

- **`src/channels/` 是抽象层，各平台实现在顶层同名目录**；`src/web/` 是 WhatsApp 不是 WebChat。
- 速查表按本书 45 章版结构编号，🔬 标记有「源码深读」的章节。
- 读代码前先读 `SECURITY.md`；查功能生死用 `CHANGELOG.md`；查分支存在理由用测试文件名。
