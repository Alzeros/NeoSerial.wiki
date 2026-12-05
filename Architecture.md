# 架构

组织原则是**连接为中心**：每个 `ConnectionHandle` 是自包含单元（串口句柄 + 读/写/监视/监控线程 + per-connection 收发历史 + window_label），GUI 窗口与 MCP agent 都只是它的视图。理解这一点，多窗口、接管、共享连接都是自然推论。

- [模块结构](#模块结构)
- [数据通路](#数据通路)
- [Windows I/O（overlapped）](#windows-iooverlapped)
- [线程模型](#线程模型)
- [连接生命周期](#连接生命周期)
- [按窗口自动重连](#按窗口自动重连)
- [前端诊断与回放](#前端诊断与回放)
- [并发要点](#并发要点)
- [事件系统](#事件系统)
- [per-connection 收发历史](#per-connection-收发历史)
- [退出路径](#退出路径)

## 模块结构

```
src-tauri/src/
├── lib.rs                    # Tauri Builder、启动 MCP、单实例、CLI、CloseRequested、退出路径
├── state.rs                  # AppState：connections / connecting / auto_connect_bindings / file_logger / settings / registry / mcp_port / mcp_call_log / pending_settings
├── tray.rs                   # background_mode 判定、close_plan、托盘菜单/tooltip、keepalive、首次提示
├── main.rs                   # 入口、WebView2 user data folder 初始化
├── window_sizing.rs          # Win32 子类化 WM_GETMINMAXINFO 硬约束最小尺寸
├── settings_open.rs          # 设置窗口隐藏复用、准备锁与超时应答
├── settings_diagnostics.rs   # 设置窗口打开流程诊断打点
├── connection/
│   ├── mod.rs                # ConnectionHandle、spawn_connection、detached_label、ConnectingGuard、modem_status
│   ├── win_port.rs           # WinPort（Windows overlapped I/O），全文件 #![cfg(target_os = "windows")]
│   ├── port_wrapper.rs       # PortReader/PortWriter 的 Owned / Win(cfg(windows)) / Shared 变体
│   ├── reader.rs             # 读线程：overlapped read → LineAssembler → LogLine → 批量 emit
│   ├── writer.rs             # 写线程：从 channel 取 WriteCommand → write_all（短写补写、零进展 3s 判死）
│   ├── file_send.rs          # FileSendTracker（按实际写出字节报进度）
│   └── line_assembler.rs     # 跨 read 拼行（\r\n / \n / \r）
├── buffer/
│   ├── log_line.rs           # LogLine：预存 raw/ascii/hex + is_error 判定
│   ├── ring_buffer.rs        # 定容环形缓冲
│   └── rx_history.rs         # per-conn 收发历史（seq + Notify + dropped 检测）
├── commands/                 # Tauri command：connection / auto_connect / send / config / logging(+_tests) / sequence / command_index / data_processing / mcp_log
├── mcp/
│   ├── server.rs             # rmcp 3.1（Cargo.lock 3.4.0）streamable HTTP，19 个工具 schema + 并发闸门 + 分发
│   ├── tools.rs              # 工具实现
│   ├── call_log.rs           # MCP 调用记录（进程级环形 200 条）
│   ├── activity.rs           # MCP 活动状态（在途调用 + 每端口最近结果，RECENT_PORT_LIMIT = 64）
│   ├── diagnostics.rs        # 本机服务自检（check_mcp_connection）
│   ├── registry.rs           # 多实例注册表（心跳 5s、30s 新鲜度、tmp+pid rename）
│   └── state.rs              # McpShared：与 AppState 共享同一批 Arc
├── config/
│   ├── mod.rs                # 数据目录解析（NEOSERIAL_DATA_DIR / neoserial.portable / 标准）
│   ├── settings.rs           # Settings 结构、patch_settings 深合并、编译期注入读取、tray_hint_shown
│   ├── secret.rs             # kb-credential.dat（DPAPI + 固定熵加密）
│   ├── migrate.rs            # 启动时迁移（缓存搬家 + 明文 Key 加密 + WebView2 备份清理）
│   ├── command_index.rs      # 知识库缓存类型、增量刷新可复用判定
│   ├── send_history.rs       # send-history.json（默认上限 200、去重挪前）
│   └── command_group.rs      # 命令组
├── dataproc/
│   ├── checksum.rs           # CRC16 系列 / CRC32 / SUM8 / XOR8
│   └── frame.rs              # 四段式 build_frame 纯函数
├── logging/
│   ├── file_logger.rs        # 串口数据存盘线程（8KB BufWriter、50ms 空闲 flush、停止最多等 2s 写完）
│   └── frontend.rs / replay.rs / runtime.rs / cdp.rs / webview.rs / webview_hooks.rs / window.rs  # 前端诊断日志、rrweb 分段录制与卡死观测
└── util/                     # codec / hex_fmt / log_format / time_fmt / port_names（SetupAPI 友好名）

src/                          # Svelte 5 前端
├── App.svelte                # 按窗口 label 分发：主/副窗口、theme-editor、settings
├── components/               # TitleBar / ConnectionBar / LogView / LogToolbar / BottomPanel / StatusBar
│                             # ScriptSequencer（视图分发器）/ QuickCommands / SequencePersistence / DataProcessingPanel
│                             # FrameBuilder / CodecTool / SmsTool / SendSuggest / CommandDetail
│                             # SettingsDialog / ThemeEditor / UpdaterCard / UpdateNotice / FrontendDiagnostics
│                             # McpCallLog / McpSetup / McpActivityStatus / Notifications
├── components/ui/            # CustomSelect / Select / Button / Checkbox / Collapsible / ConnectionButton
│                             # CopyFeedback / Input / Progress / SettingsGroup / SettingsHelp
└── lib/                      # stores.svelte.ts / types.ts / tauri.ts / suggest.ts / commandIndex.svelte.ts
                              # dataProcessing.ts / codec.ts / sms.ts / customTheme.ts / logSelection.ts
                              # logRetention.ts / logDiagnostics.ts / connectionPorts.ts / startup.ts
                              # mcpSetup.ts / mcpActivity.ts / notifications.svelte.ts / notificationModel.ts
                              # updates.svelte.ts / updateReminder.ts / settingsTimeout.ts
                              # frontendDiagnostics*.ts / frontendDomDiagnostics.ts / frontendReplay.ts
                              # replayPrivacy.ts / diagnosticBridge.ts / diagnosticNetwork.ts / diagnosticState.ts / diagnosticSummary.ts
```

## 数据通路

接收方向：

```
设备 → WinPort overlapped read（20ms 驱动超时）
     → LineAssembler（跨 read 拼行）
     → LogLine（预存 raw/ascii/hex；Rx 方向用 error_keywords 判 is_error）
     → 批量 emit_to(window_label, "rx-lines")（Vec<LogLine>）→ 该窗口 logLines[]
     → 喂 per-conn RxHistory（供 MCP 阻塞读/历史查询）
     → FileLogger channel → 存盘线程写文件
```

发送方向：

```
GUI 输入 / 快捷指令 / MCP send ──→ emit_tx_line（乐观回显 + RxHistory(Tx) + 文件日志）
                              └─→ crossbeam channel（cap 64）→ 写线程 write_all
```

发送是**发起即回显**：串口写入受 USB 驱动延迟定时器影响（实测 20–60ms/条，flush 可阻塞十几秒），时间戳与回显在入队时打。`write_all` 后不主动 `FlushFileBuffers`——数据进驱动缓冲区硬件即开始发送，主动 flush 会等物理发送完成、把连续发送拖成几秒一条。

## Windows I/O（overlapped）

`WinPort::open()` 用 `CreateFileW("\\\\.\\COMx", FILE_FLAG_OVERLAPPED)` + `BuildCommDCBAndTimeoutsW` 按字串配 baud/parity/data/stop，然后**直改 DCB 位域**：`fBinary=1`、`fDtrControl=DTR_CONTROL_ENABLE`、硬件流控 `fRtsControl=RTS_CONTROL_HANDSHAKE` + `fOutxCtsFlow=1`，否则 `fRtsControl=RTS_CONTROL_ENABLE`。之后显式 `EscapeCommFunction(SETDTR)` +（非硬件流控）`SETRTS`。

关键约束：

- **reader/writer/status/watcher 各持 `DuplicateHandle(DUPLICATE_SAME_ACCESS)` 出的独立句柄**，读写无锁。
- 读 COMMTIMEOUTS：`Interval=Multiplier=MAXDWORD, Constant=20`——有字节立即返回、无则最多等 20ms。
- 驱动级写超时全 0 关闭；写兜底由 `WaitForSingleObject` 的超时控制，长度按 `len*10*1000/baud*2 + 500ms` 推算。
- overlapped 收尾：超时先 `CancelIo`，**必须** `GetOverlappedResult(bWait=TRUE)` 等到真正完成才关 event——否则驱动往已释放的栈帧写 Internal/InternalHigh，use-after-return。
- 取消前已写出的部分按短写返回，上层 writer `write_all` 循环补写；**零进展连续 3s**（`WRITE_STALL_LIMIT`）或 running=false 才放弃。

非 Windows 回退走 `serialport` 4.9（20ms 超时、`write_data_terminal_ready(true)`、`write_request_to_send(true)`、`try_clone` 失败降级共享）：`port_wrapper.rs` 实际有 **`Owned` / `Win`（`#[cfg(target_os = "windows")]`）/ `Shared`** 三种变体，`StatusPort` 在非 Windows 恒 `Option<()>=None`。

## 线程模型

| 线程 | 职责 | 关键参数 |
|------|------|----------|
| 读线程 | overlapped read → LineAssembler 切行 → LogLine → 批量 emit + push RxHistory + 错误关键词每秒重取 | 读缓冲 4096B、20ms 超时、攒够 16 行或 >5ms 就 flush |
| 写线程 | 从 crossbeam channel 取 `WriteCommand` → `write_all` + emit tx-update | channel 容量 64 |
| **监视（watch）线程**（仅 Windows 且硬件流控） | `SetCommMask(EV_CTS|EV_DSR)` + `WaitCommEvent` 事件驱动，先报初始态、变化时 `GetCommModemStatus` | 停止检查 100ms 周期；`CancelIoEx` 精确取消在途 Wait |
| 监控线程 | join 读/写（+watch）线程 → running=false → exit condvar 通知 → Arc 地址比较清僵尸 → 被动断开时 `sequence_abort` → registry 更新 → emit `connection-state:false` + `mcp-connections-changed` | — |
| 存盘线程 | FileLogger 独立线程 + 8KB BufWriter | 50ms 空闲 flush、停止最多等 2s 写完 |
| keepalive webview | 后台运行时撑住 WebView2 进程组防二次拉起延迟 | 隐藏 about:blank、不算"窗口" |

`WriteCommand` 三种：

- `FileChunk(Vec<u8>, Arc<FileSendTracker>)` — 文件发送：写完累加实际字节，进度按"驱动已收下"算，某块写失败则同文件后续块丢弃。
- `SendSilent(Vec<u8>)` — 调用方已乐观回显、只写不 emit（手动发送、序列、MCP send）。
- `Close` — 写线程退出。

读超时 20ms 到点不只是空转：意味着设备输出告一段落，把 LineAssembler 里**不换行的残尾**（如 shell 的 `>` 提示符）补打成一行。

## 连接生命周期

### 建立连接不阻塞其它端口

open 与 DTR/RTS 拉高是阻塞驱动调用（Windows 实测可卡数秒）。拆成三段：

1. **持锁**：检查 `connections` 是否已含该 port；往 `connecting` 集合插入占位（`ConnectingGuard`）。
2. **锁外**：执行阻塞的 open + DTR/RTS + spawn 线程。
3. **重取锁**：`insert` 进 `connections`，释放占位。

`ConnectingGuard` 用 RAII——`spawn_connection` 有多条失败早返回分支，手动 remove 漏一条都是幽灵占位。锁序固定 `connections` → `connecting`。MCP connect 另外经 `tokio::task::spawn_blocking`。

### DTR/RTS 为什么必须拉高

通信模组的 USB 虚拟串口常以 DTR/RTS 作"DTE 已连接"信号。不拉高时部分模组认为主机未就绪、拒绝处理收到的数据，表现为 `write_all` 阻塞数秒（实测 4–14s）。连接建立后显式拉高。

### 硬件流控的 CTS/DSR 监视

只有 Windows + `flow_control==Hardware` 时 spawn 额外的 **watcher 线程**：它用事件驱动方式盯 `EV_CTS|EV_DSR`，变化时读 `GetCommModemStatus` 并 emit `modem-status {port, cts, dsr}` 到归属窗口。非硬件流控/非 Windows 时状态栏/MCP `get_status` 的 cts/dsr 为 null。

### 僵尸连接

拔线后读线程报错退出，handle 的 running=false 却还在 map 中。重连命中它时先判 `running`：false 即僵尸，remove 重建。监控线程用 **Arc 地址比较**兜底（不是比 window_label），避免误删 disconnect 后用同 port 新建的连接。

### 断开

`disconnect_port` 先 `sequence_stop_inner`（立即唤醒 delay 睡眠）→ 从 map remove → 发 `WriteCommand::Close` → running=false → `exit` condvar 等最多 1s 等监控线程 join 完读写线程 → emit `connection-state:false` + `mcp-connections-changed`。**先放锁再等线程退出**——持全局锁等 1s 会阻塞所有其他操作。

### 序列 run_id 代际号

`SEQUENCE_RUN_SEQ: AtomicU64` 单调分配（0 保留），新 run 顶替旧 run 后旧线程不再发 `sequence-done`、不再清状态。`RunningGuard` Drop 只在本 run 仍是 current 时置 running=false——避免 stop 后立刻 run 新一轮时被旧线程误标。

## 按窗口自动重连

`commands/auto_connect.rs` 与 `AppState.auto_connect_bindings` 按窗口 label 维护自动连接绑定（带递增 `binding_id` 防过期试连竞态）：

- 不允许两个窗口对同一个端口同时开启自动重连；关闭窗口时 `cancel_window` 自动清除绑定。
- 端口轮询检测到目标端口存在且当前未连接时触发 `auto_connect_once`（`spawn_blocking` 打开串口，先用 `auto-connect-pending-{id}` 临时 label 避免在绑定取消后残留已连窗口），连接成功再将 `window_label` 切回窗口并 emit `connection-state`。
- 掉线后静默重试且期间不弹出读中断错误通知；手动点断开会同时清除绑定。

## 前端诊断与回放

`logging/{frontend,replay,runtime,cdp,webview,webview_hooks,window}.rs` 配合前端 `frontendDiagnostics*.ts` / `frontendReplay.ts` 提供独立于串口日志的应用诊断链路（仅存本机）：

- **诊断事件流**：持续写 `frontend.jsonl`（单文件上限 4 MiB、8 个文件轮转）。
- **操作回放**：基于 `@rrweb/record` 按分段写 `.jsonl`（单段 8 MiB、磁盘总量上限 64 MiB，按整段淘汰）；`replayPrivacy.ts` 利用编译期注入的公开 UI 文案清单对用户输入与动态文本做脱敏。
- **渲染进程卡死观测**：`runtime.rs` 跟踪页面心跳，超过 10 秒未收到心跳即记一条卡死诊断记录。
- **导出流程**：设置 → 关于 →「应用诊断日志」或托盘右键「导出诊断文件」会广播 `frontend-diagnostics-flush` 收集各窗口在途缓冲（最多等 6 秒，未响应窗口仍保留其已落盘记录）并导出为单个 JSON 文件。

## 并发要点

| 共享状态 | 类型 | 说明 |
|----------|------|------|
| `connections` | `Arc<Mutex<HashMap<String, ConnectionHandle>>>` | GUI 与 MCP 必须共享同一 Arc |
| `connecting` | `Arc<Mutex<HashSet<String>>>` | 同上 |
| `window_label` | `Arc<RwLock<String>>` | 接管时改这个值，线程下次 emit 跟过去 |
| `running` / `tx_bytes` / `rx_bytes` / `line_index` | `Arc<Atomic*>` | 无锁 |
| `SEQUENCE_RUNNING` | `static Mutex<HashMap<port, SequenceState>>` | 同 port 互斥，带 run_id 代际 |
| `RxHistory.inner` | `std::sync::Mutex<RingBuffer>` | 临界区纳秒级，不跨 await 持锁；等待用 `tokio::sync::Notify` |
| `REFRESHING`（指令缓存） | `AtomicBool` | 进程级一次只能一个刷新任务；撞上返回"正在刷新，请稍候" |
| `mcp_call_log` | 进程级 `VecDeque` 环形上限 200 | 仅内存，不持久化 |

## 事件系统

连接相关事件用 `emit_to(window_label, ...)` **定向**，少数全局状态用广播 `emit`。前端用 `getCurrentWebview().listen` 接收。

| 事件 | 方向 | 说明 |
|------|------|------|
| `rx-lines` | 定向 | **批量**数据（`Vec<LogLine>`），攒够 16 行或超过 5ms 发一批 |
| `tx-line` | 定向 | 一行数据（LogLine） |
| `rx-update` / `tx-update` | 定向 | 累计字节数 |
| `connection-state` | 定向 | `{ connected, port, baud_rate }` |
| `connection-mode` | 定向 | `independent` / `shared` |
| `error` | 定向 | 读写错误文案 |
| `file-send-progress` | 定向 | `{ sent, total }` |
| `sequence-progress` / `sequence-done` | 定向 | 进度 / 结束（带 `aborted`） |
| `modem-status` | 定向 | `{ port, cts, dsr }` 硬件流控时 |
| `mcp-connections-changed` | 广播 | 待接管/后台连接集合变化，所有窗口刷新 chip + 托盘 |
| `sequence-changed` | 广播 | 脚本配置自动保存后通知其它窗口 reload（带来源 label） |
| `settings-changed` | 广播 | 设置被任意源头（窗口/主题编辑器/MCP patch）保存，其它窗口刷新快照 |
| `send-history-changed` | 广播 | 发送历史被追加 / 清空 |
| `logging-changed` | 广播 | 存盘开始/停止/写失败 |
| `mcp-call` | 广播 | 一次 MCP 工具调用（工具名/入参/耗时） |
| `mcp-call-log-cleared` | 广播 | MCP 调用记录被清空 |
| `mcp-activity` | 广播 | MCP 活动状态快照（在途调用与各端口最近结果） |
| `auto-connect-changed` | 定向 | 当前窗口的自动重连绑定变化（`AutoConnectBinding \| null`） |
| `command-index-changed` | 广播 | 本地指令库缓存刷新完成 |
| `frontend-diagnostics-flush` | 广播 | 导出诊断文件前通知各窗口刷新在途记录 |
| `close-guard` | 定向 | 轻量模式关最后一个窗口且 agent 连着时，给该窗口弹确认 |
| `theme-preview` / `theme-highlight` | 定向 | 主题编辑器 → 主窗口预览/定位 |
| `settings-preview` | 定向 | 设置窗 → 主窗口即时预览主题/字号等 |
| `settings-open-request` | 定向 | 设置窗已开着时的"跳转"事件 |

Tauri capability（`capabilities/default.json`）授权给 `["main", "win-*", "theme-editor", "settings"]`，含 drag / close / minimize / toggle-maximize / always-on-top / dialog / updater / process restart。

## per-connection 收发历史

每个 `ConnectionHandle` 持 `Arc<RxHistory>`：容量 **10,000 行**的环形缓冲（**与 UI 行数上限独立**），存 `(seq, Dir, LogLine)`，tx 与 rx 共用同一个 seq 计数器。

这份历史是 `send_and_read`（阻塞读）与 `get_history_since`（历史查询）的数据源。连接断开后 history 不再 push、`Notify` 不再触发——这解释了 `send_and_read` 断连语义：走到超时自然返回空。

游标契约（`latest_seq` / `truncated` / `dropped`）见 [MCP 工具参考 · get_history_since](MCP-Tools#get_history_since)。

`log_send=false` 时 Tx 既不回显、不进 history、不落盘——agent 也看不到这些 Tx 行。

## 退出路径

所有退出路径汇入唯一出口 `cleanup_and_exit`：

1. 逐端口 `disconnect_port`（先断连接，后停存盘——顺序反了 FileLogger 会漏最后一行的写）
2. `stop_logging_impl`（等 BufWriter 把缓冲写完，最多 2s）
3. registry `unregister`
4. `app_handle.exit(0)`

调用方：托盘"退出" / 设置 → 通用 → 后台与退出 → "退出 NeoSerial"（3s 二次确认）/ 轻量模式关最后一个窗口 / `resolve_last_close("exit")`。`RunEvent::Exit` 另兜底一次：再 `stop_logging_impl` + unregister——覆盖更新器 relaunch 等没走 cleanup 的路径。

MCP HTTP server（axum）没有独立关停逻辑，随 `exit(0)` 进程终止。MCP 调用记录、keepalive、托盘 icon 都是进程级资源，随进程消失。

## 相关页面

- [多窗口与连接归属](Multi-Window)
- [MCP 集成](MCP-Integration)
- [开发指南](Development)
