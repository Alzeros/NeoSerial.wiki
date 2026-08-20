# 配置与文件

NeoSerial 的全部持久化状态都在 `%APPDATA%\neoserial\` 下（Windows 自用，路径解析读环境变量 `APPDATA`；读不到时回退到进程当前目录）。

| 文件 | 内容 |
|------|------|
| `settings.json` | 串口默认值、UI 偏好、命令组、错误关键词、波特率预设、主题、MCP 设置 |
| `sequence.json` | 脚本序列（模块/页签/命令，防抖自动保存） |
| `mcp-registry.json` | 多实例注册表：pid / MCP 端口 / 连接快照 / 心跳（供 agent 发现） |
| `logs\` | 默认存盘目录 |
| `settings.json.bad` | 配置解析失败时的原文件备份 |

- [settings.json](#settingsjson)
- [配置损坏与迁移](#配置损坏与迁移)
- [sequence.json](#sequencejson)
- [存盘格式](#存盘格式)
- [时间戳](#时间戳)

## settings.json

`version` 当前为 `1`。保存是全量覆盖写（非原子写：`create_dir_all` + `write`）。

### serial_defaults

| 字段 | 默认值 | 取值 |
|------|--------|------|
| `baud_rate` | `115200` | 任意整数 |
| `data_bits` | `Eight` | `Five` / `Six` / `Seven` / `Eight` |
| `parity` | `None` | `None` / `Odd` / `Even` |
| `stop_bits` | `One` | `One` / `Two` |
| `flow_control` | `None` | `None` / `Software` / `Hardware` |

`last_port`（默认 `""`）记住上次连接的端口，下次启动时端口下拉框默认选它。

### ui

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `display_mode` | `Ascii` | `Ascii` / `Hex` |
| `line_ending` | `Crlf` | 发送时追加的行尾：`None` / `Cr` / `Lf` / `Crlf` |
| `auto_scroll` | `true` | 日志自动滚到最新 |
| `ring_buffer_capacity` | `5000` | 日志区保留行数上限 |
| `show_timestamp` | `true` | 显示时间戳（同时影响存盘格式） |
| `show_line_index` | `false` | 显示行号（本次连接期间的 index） |
| `log_send` | `true` | 记录发送。**关掉后 Tx 不回显、不进 MCP 历史、不落盘** |
| `log_font_size` | `14` | 日志区字号 |
| `log_line_height` | `1.6` | 日志区行高 |
| `log_dir_label` | `"short"` | `short` = `[Tx]`/`[Rx]`；`full` = `[发送]`/`[接收]`（存盘同步） |
| `log_font_latin` | `"default"` | 日志区英文字体族，或任意 CSS `font-family` 值 |
| `log_font_cjk` | `"default"` | 中文字体族，`default` = 跟随英文 |
| `text_encoding` | `Ascii` | `Ascii` / `Utf8` / `Gbk`，解码在前端用 `TextDecoder` 做，切换零 IPC |

### command_groups / error_keywords

`command_groups` 是"组 → 命令项"两级结构，默认一个名为 `默认` 的组，含四条示例：

| label | content | mode | 行尾 |
|-------|---------|------|------|
| AT | `AT` | Ascii | Crlf |
| CSQ | `AT+CSQ` | Ascii | Crlf |
| Reset | `AT+CFUN=1,1` | Ascii | Crlf |
| HEX5A | `5A A5 01 02` | Hex | None |

`error_keywords` 默认 `["ERROR", "FAIL", "+CME ERROR", "+CMS ERROR"]`，本意是让命中的 Rx 行在日志区标红（大小写不敏感、仅匹配 Rx 方向）。**当前版本这个高亮不生效**：构造日志行时没有把关键词传进去，所有行都判为非错误，界面上也没有编辑关键词的入口。见 [用户指南 · 已知限制](User-Guide#已知限制)。

### presets

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `baud_rates` | `[9600, 115200, 921600]` | 追加到连接栏波特率下拉的自定义预设 |
| `theme` | `"preset-1"` | 四套主题：`preset-1` … `preset-4` |

### mcp

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `auto_start` | `true` | 启动时自动起 MCP server。**改后需重启应用** |
| `port` | `34594` | 首选端口；被占时向上递增最多 20 个。**改后需重启应用并重新 `claude mcp add`** |

## 配置损坏与迁移

加载 `settings.json` 的顺序：

1. 文件不存在 → 用默认配置（不备份、不落盘）。
2. 按当前格式解析成功 → 用它。
3. 失败则试旧格式（`quick_commands` 时代的结构）并迁移：旧命令逐条转成 `CommandItem`（`enabled: true`）塞进名为 `默认` 的单个组；UI 的新增字段取默认值；`version` 保留旧值不升。
4. 两种格式都解析失败 → 把原文件**重命名**为 `settings.json.bad`，然后用默认配置继续跑。

`.bad` 备份是逐字保留的原文件，配置写错了想找回内容就看它。注意第 4 步不会立刻写回默认配置——下一次保存才会落盘。

`presets` 与 `mcp` 两节标了 `serde(default)`，所以缺这两节的旧配置文件不会解析失败。

## sequence.json

脚本序列的自动保存文件，结构是 `ScriptModule[]`（模块 → 页签 → 命令行）。前端数据变化时防抖自动保存，不需要手动选路径。

保存后会广播 `sequence-changed` 事件（带来源窗口 label），其它窗口收到就 reload——多窗口下 A 窗口改了快捷指令，B 窗口不会拿旧数据把它覆盖回去。

旧格式（裸 `ScriptPage[]`）由前端在加载时检测并包进默认模块，不需要手工转换。另存/手动加载走 `save_sequence_config` / `load_sequence_config`，路径任选。

## 存盘格式

存盘是**全局单份**的：所有连接的收发都进同一个文件（独立线程 + `BufWriter`，每行 flush，崩溃不丢行）。

每行的格式：

```
#{行号} {时间戳} {方向标签} {内容}
```

- 行号只在 `show_line_index` 有值时出现（旧数据 `line_index=0` 不加前缀）。
- 时间戳受 `show_timestamp` 控制，格式 `HH:MM:SS.mmm`。
- 方向标签跟随 `log_dir_label`：`[Tx]`/`[Rx]` 或 `[发送]`/`[接收]`。
- 内容：HEX 模式写 hex dump；否则写可见 ASCII——不可打印字节转 `\xHH`（大写十六进制），但 **CR/LF 不转义**（行尾换行是行结构的一部分）。
- `log_send=false` 时 Tx 行整行不写。

文件行为：

| 调用方式 | 行为 |
|----------|------|
| 指定路径 | 新建/**覆盖**该文件 |
| 不指定路径、有上次路径 | 续写上次文件 |
| 不指定路径、无上次路径 | 新建 `%APPDATA%\neoserial\logs\YYYYMMDD_HHMMSS.log` |

停止存盘不会清掉"上次路径"，所以再次开始（不指定路径）是续写同一个文件。

`logs\` 目录不会自动创建——首次用默认路径且目录不存在时会报 `启动日志失败: ...`。手动建一次即可。

## 时间戳

时间戳固定 **UTC+8**，不读系统时区（本机自用的取舍）。日志行用 `HH:MM:SS.mmm`，默认日志文件名用 `YYYYMMDD_HHMMSS`。跨时区使用需要改 `util/time_fmt.rs` 里的偏移常量并重新构建。

同一个 `read` 批次内的所有行共用一个时间戳，让一批输出（例如一份 `help` 列表）整体一致，不会各行跳动。

## 相关页面

- [用户指南](User-Guide) — 这些设置在界面上的位置
- [MCP 集成](MCP-Integration) — `mcp` 节与注册表
- [开发指南](Development)
