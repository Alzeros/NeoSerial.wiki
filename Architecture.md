# 架构

NeoSerial 的组织原则是**连接为中心**：每个 `ConnectionHandle` 是自包含单元（串口句柄 + 读/写线程 + per-connection 收发历史 + 归属窗口 label），GUI 窗口和 MCP agent 都只是它的视图。理解这一点，后面的多窗口、接管、共享连接就都是自然推论。

- [模块结构](#模块结构)
- [数据通路](#数据通路)
- [线程模型](#线程模型)
- [连接生命周期](#连接生命周期)
- [并发要点](#并发要点)
- [事件系统](#事件系统)
- [per-connection 收发历史](#per-connection-收发历史)

## 模块结构

```
src-tauri/src/
├── lib.rs                 # Tauri Builder、启动 MCP、窗口生命周期、command 注册
├── state.rs               # AppState：connections / connecting / file_logger / settings / registry
├── connection/
│   ├── mod.rs             # ConnectionHandle、spawn_connection、ConnectingGuard、事件结构体
│   ├── reader.rs          # 读线程：阻塞 read → 切行 → 批量 emit
│   ├── writer.rs          # 写线程：从 channel 取命令 → write_all
│   ├── line_assembler.rs  # 跨 read 拼行（\r\n / \n / \r）
│   └── port_wrapper.rs    # PortReader/PortWriter：Owned 或 Shared(Arc<Mutex>)
├── buffer/
│   ├── log_line.rs        # LogLine：预存 raw/ascii/hex
│   ├── ring_buffer.rs     # 定容环形缓冲
│   └── rx_history.rs      # per-conn 收发历史（seq + Notify）
├── commands/              # Tauri command：connection / send / config / logging / sequence
├── mcp/
│   ├── server.rs          # rmcp streamable HTTP、15 个工具的 schema、端口绑定
│   ├── tools.rs           # 工具实现
│   ├── state.rs           # McpShared：与 AppState 共享同一批 Arc
│   └── registry.rs        # 多实例注册表（供 agent 发现）
├── config/                # settings.json 读写、命令组
├── logging/file_logger.rs # 存盘线程
└── util/                  # codec / hex_fmt / log_format / time_fmt

src/                       # Svelte 5 前端
├── App.svelte             # 布局 + 事件订阅
├── components/            # TitleBar / ConnectionBar / LogView / BottomPanel / ScriptSequencer / SettingsDialog / StatusBar / UpdaterCard
└── lib/                   # stores.svelte.ts（$state store）、tauri.ts（invoke 封装）、types.ts
```

## 数据通路

接收方向：

```
设备 → serialport read(50ms 超时) → LineAssembler(跨 read 拼行)
     → LogLine(预存 raw/ascii/hex) ──┬─→ emit_to(window_label, "rx-line") → 该窗口 logLines[]
                                     ├─→ per-conn RxHistory(供 MCP 阻塞读/历史查询)
                                     └─→ FileLogger channel → 存盘线程写文件
```

发送方向：

```
GUI 输入 / 脚本序列 / MCP send ──→ emit_tx_line(乐观回显 + push RxHistory(Tx) + 文件日志)
                              └─→ crossbeam channel(cap 64) → 写线程 write_all
```

发送是**发起即回显**：串口写入受驱动延迟影响（USB 延迟定时器实测每条 20–60 ms，极端情况下 `flush` 可阻塞十几秒），所以时间戳与回显在入队时打，写线程静默把字节交给驱动。`write_all` 后不主动 `flush()`——数据进驱动缓冲区硬件即开始发送，`FlushFileBuffers` 会等物理发送完成，实测能把连续发送拖成几秒一条。

## 线程模型

每个连接三条常驻线程 + 一条监控线程：

| 线程 | 职责 | 关键参数 |
|------|------|----------|
| 读线程 | 阻塞 `read` → `LineAssembler` 按 `\r\n`/`\n`/`\r` 切行 → 构造 `LogLine` → 批量 `emit_to` + push `RxHistory` | 读缓冲 1024 B、读超时 50 ms、攒够 16 行或超过 5 ms 就 flush |
| 写线程 | 从 `crossbeam-channel` 取 `WriteCommand`，`write_all` + `emit_to` tx-update | channel 容量 64、`recv_timeout` 100 ms 用于检查 `running` |
| 存盘线程 | `FileLogger` 独立线程 + `BufWriter`，全局单份（所有连接的收发进同一文件） | 见 [日志存盘](User-Guide#日志存盘) |
| 监控线程 | join 读/写线程 → 置 `running=false` → 通知 `exit` 条件变量 → 从 `connections` 移除僵尸 handle → 更新 registry → 通知窗口断开 | — |

读超时（50 ms 到点无数据）不只是空转：此刻通常意味着设备输出告一段落，读线程会把 `LineAssembler` 里**不换行的残尾**（如 shell 的 `> ` 提示符）补打成一行，否则它会一直等不到换行符而滞留。

`WriteCommand` 有三种：

- `Send(data)` — 写 + 由写线程 emit `tx-line`。用于文件发送。
- `SendSilent(data)` — 只写不 emit，调用方已自行回显。用于手动发送、脚本序列、MCP `send`。脚本序列这样做是为了按 `delay_ms` 的节奏发起下一条，不被写阻塞拖慢。
- `Close` — 写线程退出。

## 连接生命周期

### 建立连接不阻塞其它端口

`serialport::open()` 与随后的 DTR/RTS 拉高是阻塞驱动调用（Windows 实测可卡数百毫秒到十几秒）。如果为防 TOCTOU 而全程持 `connections` 全局锁，打开一个坏端口期间，其它已连端口的 send/disconnect/get_status/reset_stats 全会被挡住——正好违背"并发收发不阻塞"。

所以拆成三段：

1. **持锁**：检查 `connections` 里有没有该 port，往 `connecting` 集合插入占位（`ConnectingGuard`）。
2. **锁外**：执行阻塞的 `open()` + DTR/RTS 拉高 + spawn 线程。
3. **重取锁**：`insert` 进 `connections`，然后释放占位。

占位守住 TOCTOU：并发的第二个 connect 即使看到 `connections` 里没有该 port，也会在 `ConnectingGuard::acquire` 处被挡回（报"端口正在连接中，请稍后重试"），不会二次 spawn 造成连接泄漏。`ConnectingGuard` 用 RAII 而非手动 remove——`spawn_connection` 有多条失败早返回分支，漏掉任一条都会留下永久幽灵占位，该端口从此再也连不上。

锁序固定为 `connections` → `connecting`，不可反向。

MCP 侧的 `connect` 另外经 `tokio::task::spawn_blocking` 执行，否则阻塞的 open 会占死一个 tokio worker，期间整个 MCP server 的其它工具调用一起卡住。

### DTR/RTS 为什么必须拉高

通信模组的 USB 虚拟串口常以 DTR/RTS 作为"DTE 已连接"信号。未拉高时部分模组认为主机未就绪、拒绝处理收到的数据，表现为 `write_all` 被驱动阻塞数秒（实测 4–14 s）。连接建立后显式 `write_data_terminal_ready(true)` + `write_request_to_send(true)`。

### 连接模式自动降级

1. 首选 `port.try_clone()` → **独立句柄模式**：读线程与写线程各持一个端口句柄，无锁，性能最优。
2. 克隆失败（部分 USB 转串口芯片不支持）→ **共享端口模式**：`Arc<Mutex<Box<dyn SerialPort>>>`，读写互斥，前端收到 `connection-mode` 事件弹提示。

共享模式下的锁错误（`ErrorKind::Other`）不致命，读/写线程 emit `error` 事件后继续跑。

### 僵尸连接

拔线等被动断开时读线程报错退出，但监控线程还没来得及从 `connections` 移除 handle。此时 handle 的 `running=false` 却仍在 map 中——重连若命中它会误报"端口已连接"而卡死。所以 connect 命中已有 entry 时先判 `running`：`false` 即僵尸，`remove` 后走正常 spawn 重建。

监控线程的 remove 用 **Arc 地址比较**兜底（比 `window_label` 的 `Arc::as_ptr`）：只有 map 里那条仍是自己 spawn 的 handle 才 remove，避免把 disconnect 后用同 port 新建的连接误删。

### 断开

`disconnect_port` 先从 map 取出 handle 并**放掉 `connections` 锁**，再等线程退出——持全局锁等 1 s 会阻塞所有其他操作。等待用 handle 自带的 `exit`（`Mutex<bool>` + `Condvar`），超时 1 s。等到线程退净才返回，消掉"断开后立刻重连撞到未释放端口"的竞态。

## 并发要点

| 共享状态 | 类型 | 说明 |
|----------|------|------|
| `connections` | `Arc<Mutex<HashMap<String, ConnectionHandle>>>` | GUI 与 MCP 必须共享**同一个 Arc**，否则"人和 agent 操作同一条数据流"不成立 |
| `connecting` | `Arc<Mutex<HashSet<String>>>` | 同上；各持一份就防不住跨来源的并发 connect |
| `window_label` | `Arc<RwLock<String>>` | 连接归属窗口。GUI 接管 MCP 连接时改这个值，读/写线程下次 emit 自动用新 label，无需重启线程 |
| `running` / `tx_bytes` / `rx_bytes` / `line_index` | `Arc<Atomic*>` | 无锁 |
| `SEQUENCE_RUNNING` | `static Mutex<HashSet<String>>` | per-port 序列运行标记：同 port 不可重复运行，不同 port 可并行 |
| `RxHistory.inner` | `std::sync::Mutex<RingBuffer>` | 临界区纳秒级，不跨 `await` 持锁；等待用 `tokio::sync::Notify` |

## 事件系统

所有连接相关事件都用 `emit_to(window_label, ...)` **定向**到归属窗口，前端用 `getCurrentWebview().listen` 接收，多窗口不串流。少数全局状态用广播 `emit`。

| 事件 | 方向 | 说明 |
|------|------|------|
| `rx-line` / `tx-line` | 定向 | 一行收/发数据（`LogLine`） |
| `rx-update` / `tx-update` | 定向 | 累计字节数 |
| `connection-state` | 定向 | `{ connected, port, baud_rate }` |
| `connection-mode` | 定向 | `independent` / `shared` |
| `error` | 定向 | 读写错误文案 |
| `file-send-progress` | 定向 | `{ sent, total }` |
| `sequence-progress` / `sequence-done` | 定向 | 序列进度 / 结束（带 `aborted`） |
| `mcp-connections-changed` | 广播 | 待接管的 MCP 连接集合变化，所有窗口刷新 chip |
| `sequence-changed` | 广播 | 快捷指令自动保存后通知其它窗口 reload（带 `source` label，前端跳过自己） |

Tauri capability（`capabilities/default.json`）用 `"windows": ["main", "win-*"]` 通配符给所有窗口授权监听、窗口控制、dialog、fs 读写、updater、process restart。

## per-connection 收发历史

每个 `ConnectionHandle` 持一个 `Arc<RxHistory>`：容量 10,000 行的环形缓冲，存 `(seq, Dir, LogLine)`，**tx 与 rx 共用同一个序号计数器**（从 1 开始单调递增）。读线程 push Rx，`emit_tx_line` 与写线程 push Tx。

这份历史是 MCP 侧 `send_and_read`（阻塞读）与 `get_history_since`（历史查询）的数据源，per-connection 隔离，多连接不串数据。它也解释了 `send_and_read` 的断连语义：连接断开后该 history 不再被 push，`Notify` 不再触发，调用最终静默超时返回空 `responses`，不会死锁。

游标契约（`latest_seq` / `truncated` / `dropped`）见 [MCP 工具参考 · get_history_since](MCP-Tools#get_history_since)。

注意 `log_send=false`（"记录发送"关闭）时，Tx 既不回显、也不进 history、也不落盘——尊重"不记录发送"的语义，代价是 agent 也看不到这些 Tx 行。

## 相关页面

- [多窗口与连接归属](Multi-Window)
- [MCP 集成](MCP-Integration)
- [开发指南](Development)
