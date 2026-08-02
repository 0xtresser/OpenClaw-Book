# 附录 F：守护进程与设备节点深读

> **生成模型**：Claude Opus 5 (claude-opus-5[1m])
> **Token 消耗**：输入 ~200,000 tokens，输出 ~13,000 tokens
> **源码基线**：`v2026.3.9`（`v2026.3.8-170-g665f67726`），行号以此为准

---

本附录深读两个在正文中只作概览的模块：`src/daemon/`（跨平台服务安装，4,377 行）与 `src/node-host/`（设备节点运行时，2,966 行）。

选它们单独成篇有两个理由：**跨平台守护进程安装是全书信息密度最高的一块"平台踩坑知识"**，几乎每条注释都是一次事故的化石；而 node-host 的 exec 安全设计是全系统攻击面最锐利的地方，防御密度值得单独看。

配合阅读：第 27 章（节点系统）、第 37 章（部署方案）、第 45.2 节（风险清单）。

## F.1 两类长驻进程，一套安装抽象

OpenClaw 有两种可以装成系统服务的进程：

| 进程 | 命令 | 角色 |
|---|---|---|
| **Gateway** | `openclaw gateway --port N` | 中枢。跑 WS 服务端、Agent、通道连接 |
| **Node Host** | `openclaw node run --host H --port N` | 设备节点。作为 WS **客户端**反向连到 Gateway，把本机 shell/浏览器能力出借给 Agent |

注意方向：Gateway 是服务端，Node Host 是客户端。但两者都需要"开机自启、崩溃重拉、日志落盘"，所以复用同一套 `src/daemon` 抽象。

`src/daemon/service.ts:69-106` 按 `process.platform` 从一张注册表里选实现：

| 平台 | 机制 | 服务标签 |
|---|---|---|
| macOS | launchd（LaunchAgent） | `ai.openclaw.gateway` |
| Linux | systemd user unit | `openclaw-gateway` |
| Windows | Scheduled Task | `OpenClaw Gateway` |

不支持的平台直接抛错，不做静默降级。

三平台实现同构，接口统一为：`install` / `uninstall` / `stop` / `restart` / `isLoaded` / `readCommand` / `readRuntime`。

**多实例隔离**：`OPENCLAW_PROFILE` 环境变量会联动一整套命名——服务 label、systemd unit 名、Windows 任务名、状态目录（`~/.openclaw-<profile>`）全部带上 profile 后缀。这就是第 45.2 节提到的"profile 隔离的 rescue 实例"的实现基础。

还有一段容易被忽略的代码：**旧品牌服务名的迁移清理**。Clawdbot / Moltbot 时代装的服务会被识别并清除，避免升级后留下孤儿进程。这类"照顾历史用户"的代码是项目成熟度的标志（43.1 节）。

## F.2 三平台各自的"怪癖补丁"

这是本附录最有价值的部分。统一接口之下，每个平台实现都为自己的坑埋了针对性补丁，**而且都写了解释注释**。

### macOS：`launchd.ts` + `launchd-plist.ts`

| 补丁 | 原因 |
|---|---|
| `ThrottleInterval=1` | launchd 对任何快速重启都限流，**包括你有意执行的 CLI 重启**。压到 1 秒，否则强制重装会卡上一分钟 |
| `Umask=63` | 即 `0o077` 的十进制——**plist 只认十进制**。效果是服务产物仅属主可读 |
| 安装序列 `bootout → unload → enable → bootstrap → kickstart` | 注释点明关键：launchd 会在 bootout **且删除 plist 之后**仍然持久化 "disabled" 状态，所以必须有独立的 `enable` 一步先清除它 |
| SSH/无头环境的结构化修复指引 | `gui/$UID` 域在没有图形会话时不可用，给出"登录桌面会话后重跑"的明确指引而不是原始错误 |
| 卸载不删 plist，改名挪进 `~/.Trash` | 误卸载可恢复 |
| restart 轮询等待旧 PID 真正退出（10s / 200ms） | launchd 的 stop 是异步的，不等就会撞上端口占用 |

那条 `enable` 的注释尤其值得记住：**"删除了配置文件"不等于"清除了系统状态"**。launchd 把 disabled 标记存在别处，只删 plist 会导致下次安装后服务装上了但不启动——一个极难排查的故障。

### Linux：`systemd.ts` 系列

| 补丁 | 原因 |
|---|---|
| user unit 写入 `~/.config/systemd/user/` | 不需要 root |
| `Restart=always` | 崩溃自动重拉 |
| `KillMode=control-group` | 注释：防止重启时遗留孤儿 ACP / runtime 工作进程 |
| 写入前强制校验环境变量无 CR/LF（`systemd-unit.ts:6-10`） | **防 unit 文件注入**——环境变量里的换行会被解析成新的 unit 指令 |
| **双 scope 回退**（`systemd.ts:387-417`） | sudo 场景优先 `--machine user@ --user`；直连 `--user` 失败且错误匹配 "failed to connect to bus" 等特征时自动回退 |
| `loginctl enable-linger` 集成 | 保证用户登出后服务仍在运行 |
| 读 unit 时完整展开 `EnvironmentFile=` | 支持 `-` 前缀（文件可选）、`%h` specifier、相对路径；每个 env 键标注来源是 inline 还是 file |

那条"防 unit 文件注入"值得单独拎出来：这是一个真实的注入攻击面。如果某个环境变量的值里含有 `\nExecStart=/bin/evil`，写进 unit 文件后就成了一条新指令。校验换行符是唯一可靠的防线。

**这里也是 45.2 节那个已核实缺陷的所在地**（`:484` / `:528` 忽略 unit 名 override），详见 F.4。

### Windows：`schtasks.ts`

| 补丁 | 原因 |
|---|---|
| 先生成 `.cmd` 包装脚本再注册 ONLOGON 任务 | schtasks 的命令行长度和转义能力都有限 |
| `/TR` 与 `.cmd` 内容用**两套引号策略** | 注释说明：`/TR` 由 schtasks 解析，`.cmd` 行由 cmd.exe 解析，**规则不同，不可混用** |
| 带 `/RU user /NP /IT` 注册失败时降级重试 | 某些账户类型不支持这组参数 |
| 运行状态判定用数字码 `0x41301` 而非本地化文本 | **避开多语言 Windows 的输出差异**——中文系统上 schtasks 输出"正在运行"，英文系统上是 "Running" |

最后一条是跨平台开发的通用教训：**永远不要解析可能被本地化的输出文本**。

### 服务环境重建：`service-env.ts`

launchd 和 systemd 都**不继承登录 shell 的环境**。这意味着你在 `.zshrc` 里配的一切——PATH、代理、Node 版本管理器——在服务里全都没有。

所以要手工重建：

| 变量 | 处理 |
|---|---|
| `HOME` / `TMPDIR` | 显式设置 |
| 代理变量 | 从当前环境捕获并写入 |
| `NODE_EXTRA_CA_CERTS` | **macOS 特判**，默认 `/etc/ssl/cert.pem`——launchd 下 Node 的 fetch 找不到系统 CA，会导致所有 HTTPS 请求失败 |
| `PATH` | 用户目录优先，且**认识 pnpm / fnm / nvm / volta 的版本管理器路径** |

Windows 的处理反过来：**刻意不把 PATH 冻结进 `.cmd`**，让它继承任务运行时的 PATH。理由是避免把安装时的快照焊死——用户后来装了新版 Node，服务不应该还指着旧的。

**一个精妙的决策**（`program-args.ts:24-37`）：**故意保留 symlink 路径而不做 realpath 解析**。

pnpm 的目录结构是 `node_modules/openclaw -> .pnpm/openclaw@X.Y.Z/...`。这个符号链接会随着版本更新自动改指向。如果安装服务时把它 realpath 展开成 `.pnpm/openclaw@2026.3.9/...` 写死，**下次升级后服务就指向了一个不存在的目录**。

保留 symlink，升级自动生效。这是那种"看起来不规范但实际是对的"的决策，注释里写清了理由。

## F.3 Node 服务 = Gateway 服务的环境变量装饰器

`node-service.ts` 全文只有 **66 行**。

它不是第四套平台实现，而是对 `resolveGatewayService()` 的**装饰**——注入 6 个 override 环境变量，然后复用三平台的全部安装代码：

```
OPENCLAW_LAUNCHD_LABEL        → macOS 服务标签
OPENCLAW_SYSTEMD_UNIT         → Linux unit 名
OPENCLAW_WINDOWS_TASK_NAME    → Windows 任务名
（外加日志前缀等）
```

这些变量同时写进两个地方：**安装参数**（用于定位服务文件路径）和**服务环境**（供进程自省"我是谁"）。

极致的 DRY。**代价是：每个 override 必须被三个平台实现的每一条路径逐一尊重**——而这正是下一节那个缺陷的成因。

### 另一个亮点：服务文件既是写入目标，也是配置真相源

三个平台都实现了 `readCommand`——

| 平台 | 反解方式 |
|---|---|
| macOS | 正则解析 plist |
| Linux | 逐行解析 unit 文件 |
| Windows | 反解 `.cmd` 包装脚本 |

于是 `service-audit.ts` 可以**直接读服务文件做诊断**，不需要任何额外的状态记录：

- token 被内联进了 unit 文件（安全问题）
- 运行时指向了过期的 node 路径（升级后的经典故障）

这就是第 45.1 节列的第 9 条模式："服务文件即配置真相源"。它消灭了"记录的状态与实际状态不一致"这一整类 bug。

## F.4 已核实缺陷：systemd install/uninstall 忽略 unit 名 override

**本书已在源码层面独立核实此问题属实。**

**正确的部分**：`resolveSystemdServiceName(env)`（`systemd.ts:40-46`）正确处理 `OPENCLAW_SYSTEMD_UNIT` override，`resolveSystemdUnitPath` 用它计算路径——所以 **unit 文件写对了**（`openclaw-node.service`）。

**出错的部分**：`installSystemdService` 在 enable/restart 时（`:484-485`）与 `uninstallSystemdService` 在 disable 时（`:528-529`）都直接调用了 `resolveGatewaySystemdServiceName(env.OPENCLAW_PROFILE)`，**绕过 override**：

```ts
// systemd.ts:484（install 与 uninstall 各有一份）
const serviceName = resolveGatewaySystemdServiceName(env.OPENCLAW_PROFILE);
const unitName = `${serviceName}.service`;
// ...
const enable  = await execSystemctlUser(env, ["enable",  unitName]);
const restart = await execSystemctlUser(env, ["restart", unitName]);
```

**后果**：

| 命令 | 预期 | 实际 |
|---|---|---|
| `openclaw node install` | 写入并启用 `openclaw-node.service` | unit 写对了，但 enable/restart 的是 `openclaw-gateway.service`——**node 服务根本没被启用** |
| `openclaw node uninstall` | 停用并删除 node 服务 | 执行 `disable --now openclaw-gateway.service`——**卸载 node 反而把 gateway 停掉了**，然后才删 node 的 unit 文件 |

**确认是遗漏而非有意**：同一文件的 `:549`（service action）、`:593`（isEnabled）、`:617`（readRuntime）三处**都正确使用了** `resolveSystemdServiceName(env)`。macOS（`launchd.ts:405` 全程用 `resolveLaunchAgentLabel`）与 Windows（`schtasks.ts:242` 用 `resolveTaskName`）无此问题。

**为什么测试没抓到**：现有测试（`systemd.test.ts:384-404`）只覆盖了 unit **路径**解析的 override，没覆盖 install/uninstall 里的 **unitName**。

**修复方向**：两处改用 `resolveSystemdServiceName(env)`，并补一个"override 场景下 enable/restart/disable 目标名"的回归测试。

## F.5 node-host：设备节点的运行时与安全模型

### F.5.1 连接与能力声明（`runner.ts:144-231`）

节点身份存在 `~/.openclaw/node.json`：

```
version / nodeId / token / displayName / gateway
```

写入方式是 **0o600 原子写**；`nodeId` 缺失时用 `crypto.randomUUID()` 生成。

启动流程：

```
1. 读配置
2. 组装 ws(s)://host:port（默认 127.0.0.1:18789）
3. 以 role: "node" 连接，声明：
     caps:     ["system", ...browser]
     commands: system.run / system.run.prepare / system.which
               system.execApprovals.get / .set
               （可选）browser.proxy
4. 只监听一种事件：node.invoke.request → 分发处理
5. await new Promise(() => {})   ← 永不退出
```

最后一行值得说明：进程主动挂起，**重连完全交给 GatewayClient 处理**。节点本身不管理连接生命周期，这让重连逻辑只有一份实现。

两个实现细节：

- **本地模式会克隆配置并抹掉 `gateway.remote.token/password`**。注释言明理由：继承远程凭据会抑制设备 token 回退，造成本地 token 不匹配。（这一点与附录 G 里文档层面的凭据优先级规则互相印证。）
- **技能可执行清单靠反向 RPC `skills.bins` 拉取**，TTL 90 秒缓存。

Gateway 侧（`node-registry.ts`）把 caps/commands 存进 `NodeSession`；`invoke()` 生成 requestId 挂 pending、默认 30 秒超时、**节点断开立即 reject**（不等超时）。

### F.5.2 exec 安全：默认拒绝 + 多点重验

这是全系统攻击面最锐利的地方——设备节点在把 shell 能力出借给远端 Gateway。防御密度与之匹配。

**策略核心：`exec-policy.ts`，134 行纯函数**

无 IO、返回可辨识联合类型（discriminated union）、配 143 行测试。两个维度各三档：

| `security` | 含义 |
|---|---|
| `deny` | 一律拒绝 |
| `allowlist` | **默认**。只放行白名单命令 |
| `full` | 全放行 |

| `ask` | 含义 |
|---|---|
| `off` | 不询问 |
| `on-miss` | **默认**。未命中白名单时询问 |
| `always` | 每次都询问 |

**关键规则**：allowlist 模式下，`sh -c` / `bash -c` / `zsh -c` / `cmd.exe /c` 这类 **shell wrapper 一律视为未命中**并强制降级。

理由很直接：否则攻击者只要把 `sh` 加进白名单，就能用 `sh -c "任意命令"` 把一切走私进来。**白名单校验的是"命令名"，而 shell wrapper 让命令名失去了意义。**

**执行路径再叠四道关卡（`invoke-system-run.ts`）**

策略通过之后，执行时还有四层，构成对 TOCTOU 与运行时漂移的纵深防御：

| # | 关卡 | 防的是 |
|---|---|---|
| 1 | shell wrapper 二次 fail-closed | 注释原文：`Fail closed if policy/runtime drift re-allows unapproved shell wrappers` |
| 2 | 审批时快照 cwd 与脚本操作数，执行前重验，漂移即拒 | 审批与执行之间状态变化 |
| 3 | execution-plan-miss：实际 argv 与白名单命中的 argv 不一致则拒 | 参数被调包 |
| 4 | env 双层净化（含 `blockPathOverrides: true`） | 通过覆盖 PATH 劫持命令解析 |

**配套机制同样克制**：

- `system.run.prepare` / `system.run` **拆成两段 RPC**——让审批 UI 绑定到已经校验过的命令，而不是绑定到用户输入的原始文本；
- `execApprovals.set` 要求 **`baseHash` 乐观锁**，防止多端并发覆盖审批配置；
- `allow-always` **仅在静态分析通过时**才写入白名单；
- 输出治理：上限 200KB（边收边截），事件只带 20KB 尾部；
- Windows 用 `chcp` 探测代码页，按 936/950/932 等解码防乱码。

**`browser.proxy` 的边界独立收口**：`nodeHost.browserProxy.enabled` 总开关 + `allowProfiles` 白名单、单文件 10MB 上限、20s 超时且超时错误附带 0.75s 状态探针结果。

## F.6 附录小结

这两个模块是 OpenClaw "runs on your devices" 愿景的工程底座，呈现三个特征：

1. **跨平台服务管理的知识密度极高。** launchd 的 disabled 状态持久化、systemd 的 bus 双 scope 回退、schtasks 的本地化文本陷阱——这些平台怪癖大多没有官方文档，每条注释都是踩坑记录。**这部分代码可以直接当作跨平台守护进程安装的参考实现。**

2. **node exec 的安全设计明显强于 daemon 的工程复杂度。** 纯函数策略核 + 执行期四道重验 + 两段式审批 RPC + 乐观锁——防御密度与"这是全系统最锐利的攻击面"这个判断相匹配，也与 `SECURITY.md` "信任边界必须可执行"的立场一致（第 44.4 节）。

3. **F.4 的已核实缺陷印证了极致 DRY 的隐性成本。** "66 行装饰器复用三平台实现"很优雅，但 override 契约**没有类型系统保障**，只靠每个调用点自觉遵守。一处遗漏就产生"卸载 node 停掉 gateway"级别的行为错误，且现有测试恰好没盖住。

第三条值得记成一个 review 启发式：**看到"用环境变量/字符串键做参数化来复用一大块代码"，就该逐个调用点核对契约。** 类型系统在这类复用点上帮不上忙。
