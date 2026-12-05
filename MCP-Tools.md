# MCP 工具参考

19 个工具，全部经 `http://127.0.0.1:34594/mcp`（默认端口）暴露。接入方式见 [MCP 集成](MCP-Integration)。

**通用约定**

- 返回同时提供 `content[0].text`（JSON 字符串）与 `structuredContent`（同构 JSON 对象），成功 `{ "ok": true, ... }`，业务失败 `{ "ok": false, "error": "中文错误说明" }` 且标记 `isError: true`。**业务失败**不走 MCP 协议级 error，agent 从结果里读可操作的错误信息。
- 每个工具都在 `tools/list` 中声明了 `inputSchema`、`outputSchema` 与 `annotations`（`2026-07-28` 响应还附带 `ttlMs: 0`、`cacheScope: "private"`）。
- 除 `list_ports` / `start_logging` / `stop_logging` / `get_settings` / `save_settings` / `kb_search` / `kb_get` / `kb_manuals` 外都需 `port` 参数（如 `COM3`）。
- 参数解析失败（缺字段、类型不对）或工具名不认识，返回 **JSON-RPC 协议级错误 `-32602`（Invalid params）**，没有工具 result——只有业务失败才落到 `{ ok: false, error }` 的结果文本里。
- 阻塞操作（connect/disconnect/list_ports/send_file/start_logging/stop_logging/save_settings/kb_*）经 `spawn_blocking`，不会占死 tokio worker。
- **并发上限**：普通请求最多 **32** 并发，另有 **4** 个专用槽位留给轻量诊断与紧急恢复工具（`list_ports` / `get_status` / `get_sequence_status` / `disconnect` / `sequence_stop`）；超过上限回 **HTTP 429** + `Retry-After: 1`（文案"MCP 服务忙..."）。

| 工具 | 一句话 |
|------|--------|
| [`list_ports`](#list_ports) | 列可用串口 |
| [`connect`](#connect) / [`disconnect`](#disconnect) | 连接/断开（已连则复用；波特率不一致报错） |
| [`get_status`](#get_status) | 连接状态 + Rx 序号 + CTS/DSR 电平 |
| [`send`](#send) | 发数据（不读） |
| [`send_and_read`](#send_and_read) | 发数据并阻塞读响应 |
| [`get_history_since`](#get_history_since) | 拉收发历史（游标契约） |
| [`reset_stats`](#reset_stats) | 清零累计字节 |
| [`send_file`](#send_file) | 发送文件（等真正写完才返回） |
| [`start_logging`](#start_logging) / [`stop_logging`](#stop_logging) | 开始/停止存盘（全局） |
| [`sequence_run`](#sequence_run) / [`sequence_stop`](#sequence_stop) | 跑/停脚本序列 |
| [`get_sequence_status`](#get_sequence_status) | 查序列运行状态 |
| [`get_settings`](#get_settings) / [`save_settings`](#save_settings) | 读/写配置 |
| [`kb_search`](#kb_search) / [`kb_get`](#kb_get) / [`kb_manuals`](#kb_manuals) | 知识库指令查询（只读本地缓存） |

## list_ports

无参数。

```json
{ "ok": true, "ports": ["COM3", "COM7"] }
```

列的是系统当前可用串口，不含"是否已被 NeoSerial 连接"。

## connect

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `port` | string | ✓ | — | 如 `COM3` |
| `baud_rate` | integer | ✓ | — | 如 `115200` |
| `data_bits` | `Five`\|`Six`\|`Seven`\|`Eight` | | `Eight` | 大小写不敏感 |
| `parity` | `None`\|`Odd`\|`Even` | | `None` | |
| `stop_bits` | `1`\|`2` | | `1` | |
| `flow_control` | `None`\|`Software`\|`Hardware` | | `None` | 硬件流控时另启 CTS/DSR 监视 |

```json
{ "ok": true, "mode": "overlapped", "reused": false, "baud": 115200, "owner": null }
```

`mode` 取值：

- `overlapped` — Windows 原生 overlapped I/O（读写独立句柄，无锁）
- `independent` — 非 Windows 时 `try_clone()` 成功后的独立句柄模式
- `shared` — 克隆失败后的降级共享模式（读写互斥）
- `reused` — 连接被复用时（与 `reused: true` 同现）

`reused: true` 时传入的串口参数不生效（`baud` 返回的是该连接**实际**在跑的值），`owner` 为 `"gui"` 或 `"agent"` 表示建立方。

**波特率不一致即报错**：复用场景下传入的 `baud_rate` 与实际不符 → 返回错误并提示先 `disconnect`。防"按错波特率排查串口"的坑。

agent 建的连接归属虚拟 label `mcp-{port}`，会在 GUI 标题栏 `+` 号显示待接管 chip。

## disconnect

| 参数 | 类型 | 必填 |
|------|------|------|
| `port` | string | ✓ |

```json
{ "ok": true }
```

断开是整条连接——GUI 窗口同样显示断开。端口本来就没连时也返回 `ok`。断开会先唤醒正在跑的序列（标记 `aborted`）。

## get_status

| 参数 | 类型 | 必填 |
|------|------|------|
| `port` | string | ✓ |

```json
{
  "ok": true,
  "connected": true,
  "port": "COM3",
  "baud": 115200,
  "tx_bytes": 128,
  "rx_bytes": 4096,
  "seq": 87,
  "cts": true,
  "dsr": false
}
```

未连接时 `connected: false`、其余字段 null、`seq: 0`。`ok` 恒 true——"没连接"不是错误。

`cts` / `dsr` 只在**硬件流控**且有查询句柄时有值，否则为 null。非 Windows 平台恒为 null。

`seq` 是该连接收发历史的当前最大序号（tx/rx 共用计数器）。跟踪一段输出前用它当基准。

## send

| 参数 | 类型 | 必填 | 默认 |
|------|------|------|------|
| `port` | string | ✓ | — |
| `text` | string | ✓ | — |
| `ending` | `Cr`\|`Lf`\|`Crlf`\|`None` | | `Crlf` |
| `is_hex` | boolean | | `false` |

```json
{ "ok": true, "sent": true }
```

`is_hex: true` 时 `text` 按 hex 解析（空白随意、大小写不敏感、长度必须偶数）。`text` 为空时仍会发出行尾。

`sent: true` 表示已入写队列并完成回显——**不代表字节已物理发出**。

## send_and_read

| 参数 | 类型 | 必填 | 默认 |
|------|------|------|------|
| `port` | string | ✓ | — |
| `text` | string | ✓ | — |
| `timeout_ms` | integer | ✓ | — |
| `ending` | `Cr`\|`Lf`\|`Crlf`\|`None` | | `Crlf` |
| `is_hex` | boolean | | `false` |

```json
{ "ok": true, "sent": true, "responses": ["AT", "OK"], "timed_out": true, "seq0": 12, "seq1": 14 }
```

**静默间隙超时**：每收到一行重置计时，连续 `timeout_ms` 无新行才返回。持续输出的设备会让实际阻塞远超 `timeout_ms`。`timed_out: true` 是正常结束路径。

- `responses` 只含 Rx 行。
- `seq0` 发送前基准、`seq1` 结束时游标——接着追后续用 `get_history_since(seq=seq1)`。
- `timeout_ms` 小于 50 会被抬到 50。
- 期间该端口被 `disconnect`：历史静默，超时返回空 `responses`，不卡死。

**取消语义**：客户端发取消通知、或（2026-07-28 新版客户端）直接断开连接，都会取消本次调用，此时返回 `ok:false`（`timed_out: false`）并额外带 `cancelled` / `retryable` / `error` 三个字段：

```json
{ "ok": false, "sent": true, "responses": ["AT"], "timed_out": false, "seq0": 12, "seq1": 13, "cancelled": true, "retryable": false, "error": "已发送后被取消:命令可能已被设备接收,不要重发;用 get_history_since(COM3, 13) 续读已到达的数据" }
```

命令**可能已被设备接收**——`retryable:false` 时不要重发，用 `get_history_since(port, seq1)` 续读已到达的数据。发送前就被取消时是 `sent:false`、`retryable:true`。

## get_history_since

| 参数 | 类型 | 必填 | 默认 |
|------|------|------|------|
| `port` | string | ✓ | — |
| `seq` | integer | ✓ | — |
| `max_lines` | integer | | 不限 |
| `is_hex` | boolean | | `false` |

```json
{
  "ok": true,
  "lines": [
    { "dir": "rx", "text": "OK", "ts": "12:34:56.789", "ts_ms": 1755600000000, "index": 13, "seq": 13 }
  ],
  "latest_seq": 13,
  "truncated": false,
  "dropped": false
}
```

`dir` 为 `rx` 或 `tx`。每行带**时间戳**（`ts` 字符串 + `ts_ms` Unix 毫秒）。`index` 是本次连接的行号（tx/rx 共用），`seq` 是全局游标序号——**游标只能用 `seq`**。

### 游标契约

- **`latest_seq` 是本次返回的最后一行的 seq**，不是全量最大序号。被 `max_lines` 截断时只推进到已返回的末行。始终把它当下次 `seq`。
- **`truncated: true`** = 还有更多行被挡住，立刻用新 `latest_seq` 再拉直到 `false`。
- **`dropped: true`** = 游标后有行已被 10,000 行容量挤出，这段历史不完整。

极端 `max_lines: 0`：一行不返回、`latest_seq` 原地不动（= 传入 `seq`），不吞掉历史。

端口未连接返回 `{ ok: false, lines: [], latest_seq: 0, truncated: false, dropped: false }`。

## reset_stats

| 参数 | 类型 | 必填 |
|------|------|------|
| `port` | string | ✓ |

清零 `tx_bytes` / `rx_bytes`。端口未连接返回 `{ ok: false }`（无 `error`）。

## send_file

| 参数 | 类型 | 必填 |
|------|------|------|
| `port` | string | ✓ |
| `path` | string | ✓ |

绝对路径。返回 `{ "ok": true, "sent": 20480, "total": 20480 }`。

1024 字节分块入写队列，`sent` = 实际写进驱动的总字节数。**等写线程把最后一块真正写完才返回**——`sent` 是“驱动已收下”的量，不是塞入队列的量。某块写失败后同一文件余下的块直接丢弃，返回里带“已写出 x/y 字节”。

取消时返回 `ok:false` + `sent`（取消瞬间已写出的字节数下界）+ `total` + `cancelled:true` + `retryable:false` + `error`——设备可能已经收到半个文件，**不要自动重发**。

## start_logging

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `path` | string | | 传则新建/**覆盖**；不传则续写上次路径；无上次路径则 `%LOCALAPPDATA%\neoserial\logs\neoserial_<时间戳>.log` |

```json
{ "ok": true, "path": "C:\\...\\logs\\neoserial_20260820_213500.log" }
```

存盘是**全局**的，所有连接收发进同一文件，与 GUI 的存盘开关共享状态。

## stop_logging

无参数。停止后不清"上次路径"，下一次不传 `path` 的 `start_logging` 会续写同一文件。停止时把 BufWriter 缓冲写完再返回。

## sequence_run

| 参数 | 类型 | 必填 | 默认 |
|------|------|------|------|
| `port` | string | ✓ | — |
| `commands` | array | ✓ | — |
| `run_count` | integer | ✓ | — |
| `loop_interval` | integer | | `0` |

`commands[]`：`{ command, hex=false, enter=true, delay_ms=0 }`。delay_ms 是该行发出后的延时。

**立即返回，序列在后台线程跑**——不等跑完。要确认进度用 `get_sequence_status` 或 `get_history_since`。

同端口不并发跑两份（报"该端口序列已在运行"）。hex 解析失败的行数据体为空——若该行 `enter: true`，仍会发出行尾。**主动断开或拔线都会让序列立即中止**。

## sequence_stop

| 参数 | 类型 | 必填 |
|------|------|------|
| `port` | string | ✓ |

协作式停止：先置标志并**立即唤醒** delay 睡眠，线程在下一条命令边界退出（当前这条仍会发出）。端口未连接报错；未在跑序列返回 `ok`（幂等）。

## get_sequence_status

| 参数 | 类型 | 必填 |
|------|------|------|
| `port` | string | ✓ |

```json
{ "ok": true, "running": false, "completed": true, "current_index": 4, "total": 8 }
```

`current_index` 0-based，中止时停在最后发出的那条。`completed: true` 表示正常跑完；中止时是 `false`。

## get_settings

无参数。返回 `{ "ok": true, "settings": { ... } }`（`settings` 为完整 `Settings` 对象，不含 `command_index.api_key`——那个 Key 在 DPAPI 加密凭据文件里，不下发）。

字段清单见 [配置与文件](Settings-and-Files#settingsjson)。

## save_settings

| 参数 | 类型 | 必填 |
|------|------|------|
| `settings` | object | ✓ |

**整份提交**（不是增量）：先 `get_settings` 拿原值改完回传，否则缺字段被默认值覆盖。其内部走 `merge_backend_owned` 保住 `tray_hint_shown` 等后端私有字段；改 `ui.background_mode` 立即生效（不用重启）；对 `history_limit` 调小立即裁剪历史。保存后广播 `settings-changed`，其它窗口刷新。

部分项改后需重启应用：`mcp.auto_start`、`mcp.port`。

## kb_search

| 参数 | 类型 | 必填 | 默认 |
|------|------|------|------|
| `query` | string | ✓ | — |
| `limit` | integer | | `10`（1–50） |

多关键词空格分隔、全命中。匹配指令名/中文名/摘要。

```json
{
  "ok": true,
  "total": 3,
  "items": [
    { "command": "AT+CSQ", "name": "信号质量查询", "manual": "SIM7600 AT指令集", "page_no": 52, "also_in_count": 1 }
  ]
}
```

`also_in_count` 是本指令在其它手册里也出现的次数（不含主记录这本）。缓存空时 `ok:false`，文案区分"未配置"和"还没刷新过"。

## kb_get

| 参数 | 类型 | 必填 |
|------|------|------|
| `command` | string | ✓ |

```json
{
  "ok": true,
  "command": "AT+CSQ",
  "name": "信号质量查询",
  "syntax": "AT+CSQ\r\n+CSQ: <rssi>,<ber>\r\nOK",
  "parameters": [{ "name": "rssi", "required": true, "description": "信号强度" }],
  "example": "AT+CSQ\r\n+CSQ: 21,99\r\nOK",
  "summary": "查询信号质量",
  "manual": "SIM7600 AT指令集",
  "page_no": 52,
  "also_in": [
    { "manual": "EC800 指令手册", "page_no": 18, "name": "...", "syntax": "...", "parameters": [...], "example": "..." }
  ]
}
```

`also_in` 每项**带自己那本的完整语法/参数/示例**（不是只报名字）。找不到时 `ok:false` 提示改用 `kb_search`。

## kb_manuals

无参数。

```json
{
  "ok": true,
  "fetched_at": "2026-08-20T13:45:00Z",
  "manuals": [
    { "id": 12, "title": "SIM7600 AT指令集", "cached_commands": 380, "server_commands": 380, "cmd_status": "done", "groups": ["SIM76 系列"] }
  ]
}
```

`cached_commands` 是本地缓存条数、`server_commands` 是服务器报告的条数——两者不一致说明上次那本没拉全，提示去单本刷新。

## 相关页面

- [MCP 集成](MCP-Integration) — 接入、发现、共享连接语义、工作流
- [配置与文件](Settings-and-Files)
- [架构 · per-connection 收发历史](Architecture#per-connection-收发历史)
