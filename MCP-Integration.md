# MCP 集成

NeoSerial 内嵌一个 MCP server（`rmcp` 3.1，`Cargo.lock` 锁定 3.4.0，streamable HTTP，支持 `2026-07-28` 协议并兼容旧客户端），让 Claude Code 这类 AI agent 直接操作串口。核心不是"给 agent 一个串口 API"，而是**agent 与人共享同一个串口连接**——agent 发的命令显示在 GUI 窗口里，人手动发的命令 agent 也能从历史里读到。

- [快速接入](#快速接入)
- [共享连接语义](#共享连接语义)
- [多实例发现](#多实例发现)
- [知识库指令查询](#知识库指令查询)
- [工具调用记录与活动摘要](#工具调用记录与活动摘要)
- [MCP 设置](#mcp-设置)
- [典型工作流](#典型工作流)
- [排查](#排查)

完整的工具参数与返回值见 [MCP 工具参考](MCP-Tools)。

## 快速接入

MCP server 默认随应用启动，仅绑定 `127.0.0.1:34594/mcp`（不对外暴露；建议用 `127.0.0.1` 而非 `localhost`，避免个别环境把 `localhost` 解析成 `::1` 后连不上）。

Claude Code 一次接入（用户级配置，可在设置 → 扩展 → MCP 服务里按客户端与生效范围复制）：

```bash
claude mcp add --scope user --transport http neoserial http://127.0.0.1:34594/mcp
```

其它客户端（Codex / Cursor / VS Code Copilot / 通用 Streamable HTTP 客户端）可在**设置 → 扩展 → MCP 服务**的接入向导里直接选对应客户端并复制配置片段（如 `~/.codex/config.toml`、`~/.cursor/mcp.json`、`.vscode/mcp.json`）。server name 报为 `NeoSerial`，版本号取自 crate 版本。

**协议校验与并发闸门**：

- **Origin 强制校验**：服务端不设 Origin 白名单，任何带 `Origin` 头的请求一律 **403**——挡的是浏览器通过 DNS rebinding 调本机串口 MCP 的路径。原生 MCP 客户端（Claude Code / Codex / Cursor / VS Code 等）不发 Origin，照常通过；**浏览器内嵌的 MCP 客户端、网页端 agent 接不上**，只能走本机原生客户端。
- **`2026-07-28` 协议头与 `_meta`**：走现代单请求路径时需带 `MCP-Protocol-Version` 与 `_meta` 协议字段，缺失 `_meta` 会返回 `-32602`（Invalid params）。
- **并发上限与专用恢复配额**：普通调用并发上限 **32**；另有 **4** 个专用槽位留给轻量诊断与紧急恢复工具（`list_ports` / `get_status` / `get_sequence_status` / `disconnect` / `sequence_stop`），防止主通道占满时无法恢复。超限返回 **HTTP 429** + `Retry-After: 1`。

端口不是死的：首选 34594，被占时**向上递增最多 +20** 找空闲（34594–34613；最常见占用原因是已经开着另一个 NeoSerial 实例）。实际端口写进注册表，也能在设置 → 扩展 → **MCP 服务** 看到完整服务地址，并可使用**本机服务自检**验证协议与 19 个工具列表是否就绪。

## 共享连接语义

一个端口在 NeoSerial 里最多存在一个连接，GUI 与 agent 操作的是同一个 `ConnectionHandle`。谁先连、谁后连决定的只是"事件显示在哪个窗口"。

| 场景 | 行为 |
|------|------|
| agent `connect` 一个已连的端口 | **复用**，返回 `{ ok, reused: true, baud }`。不重开串口。若传入的 `baud_rate` 与实际不符 → 报错并提示先 `disconnect` |
| GUI 连接一个 agent 已连的端口 | **接管**：归属窗口改成本 GUI 窗口，串口不重开，UI 回填**实际**波特率 |
| GUI 连接另一个 GUI 窗口已连的端口 | 报 `端口 X 已连接` |
| 连接正在被打开中 | 报 `端口 X 正在连接中，请稍后重试` |
| 端口在表里但 running=false（拔线） | 按僵尸处理：清掉旧 handle 重建 |

agent 建的连接初始归属虚拟 label `mcp-{port}`，没有窗口显示它。这种连接会在所有窗口标题栏 `+` 号上打红点，点一下 = 开新窗口并接管。详见 [多窗口与连接归属](Multi-Window#接管-agent-的连接)。

发送与历史上的两个细节：

- agent 的 `send` 走与 GUI 手动发送同一条路径（`emit_tx_line` + `SendSilent`），会带时间戳出现在 GUI 日志区。
- 设置里关闭"记录发送"（`ui.log_send=false`）时，Tx 行既不回显、不进历史、也不落盘——agent 的 `get_history_since` 也就看不到任何 Tx 行。

## 多实例发现

NeoSerial 用 `tauri-plugin-single-instance` 阻止了"同一个 exe 双击两次起两个进程"——二次启动只会把已有窗口拉到前台。但用户确实可能从不同安装位置或不同时刻装多个版本并存。注册表让 agent 找到该连哪个。

`%APPDATA%\neoserial\mcp-registry.json`（**固定位置**，不跟便携模式/自定义数据目录走）：

```json
[
  {
    "pid": 12345,
    "port": 34594,
    "connections": [ { "com": "COM3", "baud": 115200 } ],
    "started_at": 1755600000,
    "heartbeat_at": 1755600120
  }
]
```

推荐发现策略：

1. 读注册表，优先选 **已连接目标 COM 口且心跳新鲜（30s 内）** 的实例。
2. 没有就选一个空闲实例（`connections` 为空）。
3. 都没有/注册表不可用 → 启动一个 NeoSerial，等它写注册表。
4. 实在不行退化为从 34594 起逐端口 `get_status` 探测。

维护机制：

- 心跳每 5s 刷新 `heartbeat_at`。
- `connections` 是**完整快照**，connect/disconnect/被动断开后整体替换。
- 启动时清理死 pid 条目（Windows 用 `OpenProcess` 判存活）；正常退出（`cleanup_and_exit`）时会先断开所有连接（**包括 agent 建立的连接**），再停存盘并注销自己。
- 写入是临时文件 + rename，临时文件名带 pid。多实例并发写最坏"后写者胜"丢一次更新，下一次心跳自愈。
- 条目被并发覆盖丢失时，心跳与 `update_connections` 会**补登记**自己——最坏丢 5s 可见性，不是丢到进程重启。

心跳 `heartbeat_at` 是 Unix 秒，判断"新鲜"请用 30s 阈值（心跳周期本身就是 5s）。

## 知识库指令查询

`kb_search` / `kb_get` / `kb_manuals` 三个工具面向**本地缓存**的指令库。它们**只读缓存、不发网络请求、不耗 rpm 与日配额**——因此独立调用非常便宜，也常配合 `send`/`send_and_read` 用："先发指令前先查语法"。

缓存的来源是设置 → 扩展 → 指令联想里的"刷新指令库"（或启动时自动刷新）。三个工具对这个缓存的态度：

- **有缓存** → 正常返回（内容含手册名与页码）。
- **缓存空且从未配过知识库地址** → `ok:false`、文案"未配置"。
- **缓存空但配了地址** → `ok:false`、文案"还没刷新过"（让用户去设置里点刷新）。

`kb_search` 匹配指令名/中文名/摘要，多关键词空格分隔、全命中才算；返回指令 + 中文名 + 来源手册 + 页码 + 同名手册数（`also_in_count`）。

`kb_get` 按完整指令名取一条记录：语法、参数表、示例、摘要、来源、以及"也见于"其它手册的版本（**每个版本带自己的语法/参数/示例**，不是只列出名字）。

`kb_manuals` 列缓存里所有手册（标题/本地缓存条数/服务器条数/提取状态/分组）——用来了解"能查到什么范围"；本地与服务器条数不一致时给出警示，提示用户去单本刷新。

agent 查手册**不受"参与联想的手册"勾选影响**——那个勾选是输入框联想的减噪开关，agent 应该能查到缓存里的全部。

## 工具调用记录与活动摘要

每次 MCP 工具调用（`call_tool` 的分发路径）都会进一个**进程级环形缓冲**（上限 200 条，仅内存不持久化），内容包括 `{ts, tool, args(截断 500 字符), ok, error, duration_ms}`。

- **底部状态栏「AI/MCP 活动摘要」**：`mcp/activity.rs`（每端口保留最近一条结果，上限 `RECENT_PORT_LIMIT = 64`）实时推送 `mcp-activity` 事件，按当前窗口端口展示执行中的工具与耗时或最近一次结果；点击可直达「MCP 日志」tab（未启用该 tab 时跳到设置 → 扩展 → MCP 服务）。
- **侧栏「MCP 日志」tab**（默认关，设置 → 扩展 → MCP 服务里开）：实时显示全部调用明细，后端写入时同步 emit `mcp-call` 广播事件。

清空记录的方式：

- 侧栏"MCP 日志"右键 → 清除 → 广播 `mcp-call-log-cleared`（所有窗口同步）。
- 或直接调 `clear_mcp_call_log` Tauri command。

## MCP 设置

在设置 → 扩展启用/停用「MCP 服务」（修改后需重启应用），点开进入子页可配：

| 项 | 说明 |
|----|------|
| 端口 | 首选端口，默认 34594，被占自动向上最多 +20。改后需重启 + 更新客户端配置 |
| 显示 MCP 日志标签页 | 即时生效 |
| 本机服务自检 | 向当前运行端口发送 `server/discover` 与 `tools/list`，校验 `2026-07-28` 协议、`NeoSerial` 服务名及 19 个工具（不操作串口） |
| 客户端接入 | 选择客户端与生效范围（当前用户 / 当前项目），一键复制服务地址、命令或配置片段及验证提示词 |

状态行实时显示`服务运行中 · Streamable HTTP · 仅本机`或未运行提示，下方文本框展示完整服务地址。

## 典型工作流

**让 agent 跑一轮 AT 命令并读响应**

```
list_ports                                    → 找到 COM3
connect  { port: "COM3", baud_rate: 115200 }  → 已被 GUI 连着也 ok，reused:true
send_and_read { port: "COM3", text: "AT", timeout_ms: 300 }
              → { responses: ["AT", "OK"], timed_out: true, seq0, seq1 }
```

`send_and_read` 的超时是**静默间隙**超时（每收到一行重置计时），持续输出会让阻塞远超 `timeout_ms`；`timed_out: true` 是正常结束路径。

**跟踪异步上报（URC）**

```
get_status { port: "COM3" }               → 记下 seq 基准
… 让设备跑一会 …
get_history_since { port: "COM3", seq }   → { lines, latest_seq, truncated, dropped }
```

每次把 `latest_seq` 当下次的 `seq`。`truncated: true` 说明还有更多行被 `max_lines` 挡住、立刻续拉。`dropped: true` 说明 10,000 行环形容量把游标后的行挤出去了——这段历史不完整，别当完整流用。

**批量配置 / 自动化测试**

```
sequence_run { port: "COM3", commands: [...], run_count: 10, loop_interval: 500 }
get_sequence_status { port: "COM3" }      → { running, completed, current_index, total }
sequence_stop { port: "COM3" }
```

同端口不并发、跨端口互不影响。**断开（主动或拔线）会让序列立即中止**，`current_index` 停在最后发出的那条，agent 可据此续跑。

**烧录 / 传二进制**

```
send_file { port: "COM3", path: "C:\\fw\\app.bin" }   → 1024 字节分块，等真正写完才返回
```

**先发指令前查语法**

```
kb_search { query: "CSQ 信号" }                  → 找到 AT+CSQ 与所在手册页码
kb_get    { command: "AT+CSQ" }                  → 拿到完整语法/参数/示例/来源
send_and_read { port: "COM3", text: "AT+CSQ", timeout_ms: 300 }
```

**存盘**

```
start_logging { path: "D:\\logs\\run1.log" }   → 新建/覆盖
start_logging {}                                → 不传 path 续写上次文件
stop_logging {}
```

存盘是**全局单份**：所有连接的收发进同一文件，与 GUI 的存盘开关共享同一份状态。

## 排查

**agent 连不上**

- 设置 → 扩展 → MCP 服务看 server 是否在跑、服务地址与实际端口（被占时递增了），并可点「本机服务自检」。
- 多实例场景下固定 URL 只命中首选端口的实例；其余按注册表里的实际端口连。
- 若使用 `localhost` 连不上，改用 `127.0.0.1`；若通过网页/浏览器内嵌客户端访问，会因带 `Origin` 头被 403 拒绝。
- `auto_start` 关掉了的话本进程根本没起 server。

**agent 读到空响应**

- `get_history_since` 默认返回 ASCII；纯 hex 数据在 ASCII 下显示为空，传 `is_hex: true` 拿 hex dump。
- 读不到 Tx 行 → 检查"记录发送"开关。
- `send_and_read` 返回空且 `timed_out: true` → 设备真没回，或连接已断。

**agent 的数据显示在别的窗口**

事件定向到连接的归属窗口。agent 新建的连接归属 `mcp-{port}`，点 `+` 号接管即可。

**agent 跑文件发送等很久才返回**

`send_file` **等写线程把最后一块真正写完才返回**——100% 的意思是"驱动已收下全部字节"，不是塞满队列。大文件 + 低波特率就是会慢，它本来就在真实等待。

**agent 用 kb_* 返回 `ok:false`**

看文案是被划为"未配置"还是"没刷新过"——前者让用户去设置 → 扩展 → 指令联想 → 知识库服务器填地址和 Key；后者点"刷新指令库"即可。

## 相关页面

- [MCP 工具参考](MCP-Tools) — 19 个工具的参数、返回、语义
- [多窗口与连接归属](Multi-Window)
- [架构](Architecture)
