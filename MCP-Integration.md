# MCP 集成

NeoSerial 内嵌一个 MCP server（rmcp 3.1，streamable HTTP），让 Claude Code 这类 AI agent 直接操作串口。核心不是"给 agent 一个串口 API"，而是**agent 与人共享同一个串口连接**：agent 发的命令显示在 GUI 窗口里，人手动发的命令 agent 也能从历史里读到。

- [快速接入](#快速接入)
- [共享连接语义](#共享连接语义)
- [多实例发现](#多实例发现)
- [MCP 设置](#mcp-设置)
- [典型工作流](#典型工作流)
- [排查](#排查)

完整的工具参数与返回值见 [MCP 工具参考](MCP-Tools)。

## 快速接入

MCP server 默认在应用启动时自动运行，监听 `127.0.0.1:34594/mcp`。

Claude Code：

```bash
claude mcp add --transport http neoserial http://localhost:34594/mcp
```

其它支持 streamable HTTP 的 MCP 客户端填同一个 URL 即可。server name 报为 `NeoSerial`，版本号取自 crate 版本。

端口不是死的：如果 34594 被占用（最常见的原因是**已经开着另一个 NeoSerial 实例**），程序会从 34594 起向上递增最多 20 个端口找空闲的（34594–34613），实际端口写进注册表。设置 → MCP 页能看到本实例的实际端口和对应的 `claude mcp add` 命令。固定 URL 的配置只会命中绑到首选端口的那个实例。

只监听 `127.0.0.1`，不对外暴露。

## 共享连接语义

一个端口在 NeoSerial 里最多存在一个连接，GUI 与 agent 操作的是同一个 `ConnectionHandle`。谁先连、谁后连决定的只是"事件显示在哪个窗口"。

| 场景 | 行为 |
|------|------|
| agent `connect` 一个 GUI 已连的端口 | **复用**，返回 `ok`，不报冲突、不重开串口。agent 从此收发的都是这条连接 |
| agent `connect` 一个 agent 已连的端口 | 同上，复用 |
| GUI 连接一个 agent 已连的端口 | **接管**：连接的归属窗口改成该 GUI 窗口，事件从此显示在这里。串口不重开，因此 UI 回填的是该连接**实际**的波特率，不是你在下拉框里选的值 |
| GUI 连接另一个 GUI 窗口已连的端口 | 报 `端口 X 已连接`（防两个窗口抢同一端口） |
| 任一方 connect 一个正在打开中的端口 | 报 `端口 X 正在连接中，请稍后重试` |
| 端口存在但读写线程已退出（拔线） | 按僵尸处理：清掉旧 handle 后重建 |

agent 建的连接初始归属是虚拟 label `mcp-{port}`——没有窗口在显示它。这种"仅 agent 持有"的连接会在所有窗口的标题栏 `+` 号旁显示成一个 chip，点一下就开新窗口并接管它，把 agent 的会话拉到眼前。详见 [多窗口与连接归属](Multi-Window)。

发送与历史上的两个细节：

- agent 的 `send` 走的是和 GUI 手动发送同一条路径（`emit_tx_line` + `SendSilent`），所以 agent 发的命令会带时间戳出现在 GUI 日志区。
- 设置里关闭"记录发送"（`ui.log_send=false`）时，Tx 行既不回显、不进历史、也不落盘——agent 的 `get_history_since` 也就看不到任何 Tx 行。排查 agent"读不到自己发的命令"先看这个开关。

## 多实例发现

NeoSerial 允许同时开多个进程（每个进程一个 MCP server、一个端口）。注册表让 agent 找到"该连哪一个"：

`%APPDATA%\neoserial\mcp-registry.json`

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

推荐的发现策略：

1. 读注册表，优先选 **已连接目标 COM 口且心跳新鲜（30 s 内）** 的实例。
2. 没有就选一个空闲实例（`connections` 为空）。
3. 注册表不可用时退化为从 34594 起逐端口调 `get_status` 探测。

维护机制：

- 心跳每 5 s 刷新 `heartbeat_at`。
- `connections` 是**完整快照**，connect/disconnect/被动断开后整体替换。
- 启动时清理死 pid 条目（Windows 用 `OpenProcess` 判存活）；正常退出时注销自己。
- 写入是"写临时文件 + rename"，临时文件名带 pid。多实例并发写最坏是"后写者胜"（丢一次更新），下一次心跳自愈，不会写出撕裂的 JSON。
- 条目被并发写覆盖丢失时，心跳与 `update_connections` 会**补登记**自己——最坏丢 5 s 可见性，而不是丢到进程重启。

心跳 `heartbeat_at` 是 Unix 秒。判断"新鲜"请用 30 s 阈值，别用 5 s：心跳周期本身就是 5 s。

## MCP 设置

设置 → MCP：

| 项 | 说明 |
|----|------|
| 启动时自动启动 MCP server | 关掉后本进程不起 server、不登记注册表。改后需重启应用 |
| 监听端口 | 首选端口，默认 34594。改后需重启应用，并重新 `claude mcp add` |

也可以由 agent 自己经 `get_settings` / `save_settings` 改（同样需重启生效）。

## 典型工作流

**让 agent 跑一轮 AT 命令并读响应**

```
list_ports                                   → 找到 COM3
connect  { port: "COM3", baud_rate: 115200 } → 已被 GUI 连着也没关系，复用
send_and_read { port: "COM3", text: "AT", timeout_ms: 300 }
             → { responses: ["AT", "OK"], timed_out: true, seq0, seq1 }
```

`send_and_read` 的超时是**静默间隙**超时：每收到一行就重置计时，持续有数据时实际阻塞可远超 `timeout_ms`；`timed_out: true` 只表示"最后是等静默等到点了返回"，不是失败。

**跟踪异步上报（URC）**

```
get_status { port: "COM3" }              → 记下 seq 作为基准
… 让设备跑一会 …
get_history_since { port: "COM3", seq }  → { lines, latest_seq, truncated, dropped }
```

每次把返回的 `latest_seq` 当下次的 `seq`。`truncated: true` 说明还有更多行被 `max_lines` 挡住了，立刻用新游标再拉一次直到 `false`。`dropped: true` 说明游标之后有行已被 10,000 行容量挤出、取不回来——这段历史不完整，要在结论里说明，别当完整数据用。

**批量配置 / 自动化测试**

```
sequence_run { port: "COM3", commands: [...], run_count: 10, loop_interval: 500 }
sequence_stop { port: "COM3" }
```

同一端口的序列不能并发（报"该端口序列已在运行"），不同端口可以各跑一份。

**烧录 / 传二进制**

```
send_file { port: "COM3", path: "C:\\fw\\app.bin" }   → 1024 字节分块，二进制安全
```

**存盘**

```
start_logging { path: "D:\\logs\\run1.log" }   → 传 path 新建/覆盖
start_logging {}                                → 不传 path 续写上次文件
stop_logging {}
```

存盘是**全局**的：所有连接的收发都进同一个文件，与 GUI 的存盘开关是同一份状态。

## 排查

**agent 连不上**

- 设置 → MCP 看 server 是否在跑、实际端口是多少（被占时会递增）。
- 多实例场景下固定 URL 只命中首选端口的实例，其余实例要按注册表里的实际端口连。
- `auto_start` 关了的话本进程根本没起 server。

**agent 读到空响应**

- `get_history_since` 默认返回 ASCII 文本；**纯 hex 数据在 ASCII 模式下会显示为空**，要传 `is_hex: true` 拿 hex dump。
- 读不到 Tx 行 → 检查"记录发送"开关。
- `send_and_read` 返回空且 `timed_out: true` → 设备真的没回，或连接已断（断连后该连接的历史静默，纯超时返回空）。

**agent 的数据显示在别的窗口**

事件定向到连接的归属窗口。agent 新建的连接归属 `mcp-{port}`（不在任何窗口显示），点标题栏的 chip 接管即可。

## 相关页面

- [MCP 工具参考](MCP-Tools) — 15 个工具的参数、返回、语义细节
- [多窗口与连接归属](Multi-Window)
- [架构](Architecture)
