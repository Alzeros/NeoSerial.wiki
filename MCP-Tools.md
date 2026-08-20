# MCP 工具参考

15 个工具，全部经 `http://localhost:34594/mcp`（默认端口）暴露。接入方式见 [MCP 集成](MCP-Integration)。

**通用约定**

- 返回值是一段 JSON 文本，成功 `{ "ok": true, ... }`，失败 `{ "ok": false, "error": "中文错误说明" }`。工具不走 MCP 协议级错误，agent 从结果文本里读可操作的错误信息。
- 除 `list_ports` / `start_logging` / `stop_logging` / `get_settings` / `save_settings` 外，所有工具都需要 `port` 参数（如 `COM3`）。**没有"默认端口"**——多连接场景下必须显式指定。
- 参数解析失败（缺字段、类型不对）也返回 `{ ok: false, error }`，不抛异常。

| 工具 | 一句话 |
|------|--------|
| [`list_ports`](#list_ports) | 列可用串口 |
| [`connect`](#connect) | 连接串口（已连则复用） |
| [`disconnect`](#disconnect) | 断开指定端口 |
| [`get_status`](#get_status) | 查连接状态 + 历史序号 |
| [`send`](#send) | 发数据，不读 |
| [`send_and_read`](#send_and_read) | 发数据并阻塞读响应 |
| [`get_history_since`](#get_history_since) | 拉收发历史（带游标契约） |
| [`reset_stats`](#reset_stats) | 清零收发字节统计 |
| [`send_file`](#send_file) | 发送文件（二进制安全） |
| [`start_logging`](#start_logging) / [`stop_logging`](#stop_logging) | 开始/停止存盘（全局） |
| [`sequence_run`](#sequence_run) / [`sequence_stop`](#sequence_stop) | 跑/停脚本序列 |
| [`get_settings`](#get_settings) / [`save_settings`](#save_settings) | 读/写配置 |

---

## list_ports

无参数。

```json
{ "ok": true, "ports": ["COM3", "COM7"] }
```

列的是系统当前可用串口，不含"是否已被 NeoSerial 连接"的信息——那个查 `get_status`。

## connect

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `port` | string | ✓ | — | 如 `COM3` |
| `baud_rate` | integer | ✓ | — | 如 `115200` |
| `data_bits` | `Five`\|`Six`\|`Seven`\|`Eight` | | `Eight` | |
| `parity` | `None`\|`Odd`\|`Even` | | `None` | |
| `stop_bits` | `1`\|`2` | | `1` | |
| `flow_control` | `None`\|`Software`\|`Hardware` | | `None` | |

```json
{ "ok": true, "mode": "independent" }
```

`mode` 是连接模式：`independent`（读写各持一个句柄，无锁）或 `shared`（`try_clone` 失败后的降级模式）。

**复用语义**：该端口已被 GUI 或前次 MCP 连接且仍存活时，直接返回 `ok`，**不重开串口、不报冲突**——此时传入的 `baud_rate` 等参数不生效，实际参数仍是原连接的。要改参数必须先 `disconnect`。

其它端口正在打开中时返回 `端口 X 正在连接中,请稍后重试`。端口被系统占用时返回 `端口被占用,可能上次连接未完全释放,请稍后重试`。

agent 建的连接归属虚拟 label `mcp-{port}`，会在 GUI 标题栏显示成待接管 chip。

## disconnect

| 参数 | 类型 | 必填 |
|------|------|------|
| `port` | string | ✓ |

```json
{ "ok": true }
```

断开的是整条连接——GUI 窗口同样会显示断开。端口本来就没连时也返回 `ok`（幂等）。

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
  "seq": 87
}
```

未连接时 `connected: false`，其余字段为 `null`，`seq: 0`。注意 `ok` 恒为 `true`——"没连接"不是错误。

`seq` 是该连接收发历史的当前最大序号（tx 与 rx 共用同一计数器）。开始跟踪一段输出前先取它当基准。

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

`is_hex: true` 时 `text` 按十六进制解析：空白随意（`"41 54"` 与 `"4154"` 等价），大小写不敏感，长度必须偶数，非法字符报错。`text` 为空时仍会发出行尾（`ending: "Crlf"` → 发 `\r\n`）。

`sent: true` 表示已入写队列并完成回显，不代表字节已物理发出。

## send_and_read

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `port` | string | ✓ | — | |
| `text` | string | ✓ | — | |
| `timeout_ms` | integer | ✓ | — | 静默间隙超时（ms），最小 50 |
| `ending` | `Cr`\|`Lf`\|`Crlf`\|`None` | | `Crlf` | |
| `is_hex` | boolean | | `false` | |

```json
{
  "ok": true,
  "sent": true,
  "responses": ["AT", "OK"],
  "timed_out": true,
  "seq0": 12,
  "seq1": 14
}
```

**超时是静默间隙，不是总时长**：每收到一行就重置计时，只有连续 `timeout_ms` 没有新行才返回。所以持续输出的设备会让这次调用阻塞远超 `timeout_ms`。`timed_out: true` 是正常结束路径（等到静默了），不是失败信号；判断"设备没回"要看 `responses` 是否为空。

- `responses` 只含 Rx 行；`is_hex: true` 时每行返回 hex dump。
- `seq0` 是发送前的基准序号，`seq1` 是结束时的游标——想接着追后续输出，用 `seq1` 调 `get_history_since`。
- 期间该端口被 `disconnect`：历史不再更新，本次调用静默超时返回空 `responses`，不会卡死。
- `timeout_ms` 小于 50 会被抬到 50。

## get_history_since

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `port` | string | ✓ | — | |
| `seq` | integer | ✓ | — | 返回 `seq >` 此值的行 |
| `max_lines` | integer | | 不限 | 最多返回行数，**保留最旧**的那批 |
| `is_hex` | boolean | | `false` | `true` 返回 hex dump |

```json
{
  "ok": true,
  "lines": [
    { "dir": "tx", "text": "AT",  "index": 13, "seq": 13 },
    { "dir": "rx", "text": "OK",  "index": 14, "seq": 14 }
  ],
  "latest_seq": 14,
  "truncated": false,
  "dropped": false
}
```

`dir` 为 `rx` 或 `tx`。`index` 是本次连接期间的行号（开端口 = 1，tx/rx 共用；连接前的旧数据按返回顺序回填），`seq` 是全局游标空间里的序号——**做游标只能用 `seq` / `latest_seq`，不能用 `index`**。

### 游标契约

三个字段各自解决一个具体的坑，把它们当协议对待：

- **`latest_seq` 是本次实际返回的最后一行的 seq**，不是全量最大序号。被 `max_lines` 截断时它只推进到已返回的末行——若返回全量最大值，被截掉的那批行会被游标跳过而永久丢失。始终把 `latest_seq` 当下次查询的 `seq`。
- **`truncated: true`** = 还有更多新行被 `max_lines` 挡住。立刻用新 `latest_seq` 再拉一次，直到 `false`。
- **`dropped: true`** = 游标之后有行已被 10,000 行容量挤出、取不回来。这段历史有空洞，别当完整流用。

极端情况 `max_lines: 0`：一行都不返回，`latest_seq` 原地不动（等于传入的 `seq`），不会吞掉历史。

端口未连接时返回 `{ ok: false, lines: [], latest_seq: 0, truncated: false, dropped: false }`。

### 读到空文本？

默认 `is_hex: false` 返回的是 ASCII 文本，而 ASCII 化会**丢弃**所有非可打印字节（含 CR/LF 与高位字节）。纯二进制/hex 数据在这个模式下就是一串空字符串——改传 `is_hex: true`。

关闭"记录发送"（`ui.log_send=false`）时不会有任何 `dir: "tx"` 的行。

## reset_stats

| 参数 | 类型 | 必填 |
|------|------|------|
| `port` | string | ✓ |

```json
{ "ok": true }
```

清零该连接的 `tx_bytes` / `rx_bytes`。端口未连接时返回 `{ ok: false }`（无 `error` 字段）。

## send_file

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `port` | string | ✓ | |
| `path` | string | ✓ | 文件**绝对路径** |

```json
{ "ok": true, "sent": 20480 }
```

二进制安全，1024 字节分块塞进写队列，`sent` 是入队字节数。空文件返回 `sent: 0`。适合固件/烧录场景。与 GUI 的文件发送不同，MCP 侧不发进度事件。

## start_logging

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `path` | string | | 传则**新建/覆盖**该文件；不传则续写上次路径；无上次路径则生成默认路径 |

```json
{ "ok": true, "path": "C:\\Users\\me\\AppData\\Roaming\\neoserial\\logs\\20260820_213500.log" }
```

存盘是**全局**的：所有连接的收发进同一文件，与 GUI 的存盘开关共享同一份状态（agent 开了存盘，GUI 上也是开着的）。默认目录 `%APPDATA%\neoserial\logs\`，文件名 `YYYYMMDD_HHMMSS.log`。

该目录不会自动创建——首次用默认路径且目录不存在时会返回 `启动日志失败: ...`，先手动建目录或显式传一个已存在目录下的 `path`。

存盘格式见 [配置与文件 · 存盘格式](Settings-and-Files#存盘格式)。

## stop_logging

无参数。

```json
{ "ok": true }
```

停止后不清空"上次路径"，所以下一次不传 `path` 的 `start_logging` 会续写同一文件。

## sequence_run

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `port` | string | ✓ | — | |
| `commands` | array | ✓ | — | 命令数组，见下 |
| `run_count` | integer | ✓ | — | 循环次数 |
| `loop_interval` | integer | | `0` | 轮间隔 ms |

`commands[]` 每项：

| 字段 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `command` | string | ✓ | — | 命令内容 |
| `hex` | boolean | | `false` | 按 hex 解析 |
| `enter` | boolean | | `true` | 追加 CRLF |
| `delay_ms` | integer | | `0` | 该行发出后的延时 |

```json
{ "ok": true }
```

**立即返回，序列在后台线程跑**——不等跑完。要确认结果就用 `get_history_since` 跟历史，或用 `get_status` 看字节数。

同一端口不能并发跑两份序列（报 `该端口序列已在运行`）；不同端口可以各跑一份。hex 解析失败的行会被当成空数据跳过，不中断整个序列。

## sequence_stop

| 参数 | 类型 | 必填 |
|------|------|------|
| `port` | string | ✓ |

```json
{ "ok": true }
```

停止是协作式的：序列线程在下一条命令边界检查后退出，因此可能还会发出当前这条。端口未在跑序列时也返回 `ok`（幂等）；端口未连接则报错。

## get_settings

无参数。

```json
{ "ok": true, "settings": { "version": 1, "serial_defaults": { ... }, "ui": { ... }, "mcp": { ... } } }
```

返回完整 `Settings` 对象，字段清单见 [配置与文件](Settings-and-Files#settingsjson)。

## save_settings

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `settings` | object | ✓ | **完整** Settings 对象 |

```json
{ "ok": true }
```

不是增量更新：先 `get_settings` 拿原值，改需要的字段再整体回传，否则缺字段会被默认值覆盖。写入 `%APPDATA%\neoserial\settings.json`。

部分项改后需重启应用才生效（`mcp.auto_start`、`mcp.port`）。改动不会自动推送到已打开的 GUI 界面。

## 相关页面

- [MCP 集成](MCP-Integration) — 接入、发现、共享连接语义
- [配置与文件](Settings-and-Files)
- [架构 · per-connection 收发历史](Architecture#per-connection-收发历史)
