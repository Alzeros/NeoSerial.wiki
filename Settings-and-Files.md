# 配置与文件

数据分两处：**配置目录**（默认 `%APPDATA%\neoserial`）放配置与用户内容，**缓存目录**（默认 `%LOCALAPPDATA%\neoserial`）放可重建或体积大的东西——后者不跟着漫游用户配置文件同步。设置 → 通用 → 数据目录里显示当前两个目录，可一键打开。

| 文件 | 位置 | 内容 |
|------|------|------|
| `settings.json` | 配置目录 | 串口默认值、UI 偏好、错误关键词、波特率预设、主题、MCP 设置、指令联想（知识库地址、参与手册、弹出门槛、发送历史留存上限）、窗口位置 |
| `sequence.json` | 配置目录 | 脚本序列（模块/页签/命令）+ 数据处理（帧构造器配置与模板），防抖自动保存 |
| `send-history.json` | 配置目录 | 发送历史，留存上限可配（默认 200） |
| `kb-credential.dat` | 配置目录 | 用户填的知识库 API Key，DPAPI（当前 Windows 用户）加密。**不进 settings.json** |
| `command-index.json` | 缓存目录 | 知识库指令缓存，可重建 |
| `logs\` | 缓存目录 | 日志默认存盘目录 |
| `mcp-registry.json` | **固定** `%APPDATA%\neoserial\` | 多实例注册表：pid / MCP 端口 / 连接快照 / 心跳（便携模式下仍写这个固定位置，详见下文） |
| `settings.json.bad` | 配置目录 | 配置解析失败时的原文件备份 |
| `settings.json.bak.pre-secret` | 配置目录 | 旧版明文 api_key 迁移前的备份 |

- [便携模式与数据目录](#便携模式与数据目录)
- [settings.json](#settingsjson)
- [kb-credential.dat 与编译期注入](#kb-credentialdat-与编译期注入)
- [配置损坏与迁移](#配置损坏与迁移)
- [sequence.json](#sequencejson)
- [存盘格式](#存盘格式)
- [时间戳](#时间戳)

## 便携模式与数据目录

`config/mod.rs` 按这个优先级决定数据落哪：

1. **环境变量 `NEOSERIAL_DATA_DIR`** — 设了就以它为根（空串按没设处理）
2. **便携标记** — exe 同目录有空文件 `neoserial.portable`，根 = `<exe目录>\data\`
3. **系统标准位置** — 配置 `%APPDATA%\neoserial`，缓存 `%LOCALAPPDATA%\neoserial`

非标准位置（前两种）下，结构是**单根**：配置直接放根目录、缓存放 `根\cache\`、WebView2 数据放 `根\webview2\`。标准位置则分散在两个 LOCALAPPDATA 系目录。

注意三个例外：

- **mcp-registry.json 不跟便携走**——它是 agent 找 MCP 端口的汇合点，必须在众所周知的固定位置 `%APPDATA%\neoserial\`。便携模式除它之外不碰系统盘。
- **默认日志目录**跟随缓存目录（`local_dir()\logs`），所以便携模式下是 `data\cache\logs\`，不是 `data\logs\`。
- 便携版与安装版是同一二进制；便携模式纯粹由标记文件触发，不需要单独构建。

## settings.json

`version` 当前为 `1`。保存是**先写 `settings.json.tmp` 再 rename** 的原子写（断电不留半个 JSON）。顶层段：

### updater

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `auto_check` | `true` | 启动后是否定期自动检查更新 |
| `last_check_at` | `0` | 上次检查的 Unix 秒时间戳 |
| `checked_version` | `""` | 执行该次检查时的当前应用版本 |
| `available_version` | `""` | 最近发现的新版本号 |
| `release_notes` | `""` | 新版本发布说明 |
| `ignored_version` | `""` | 已选择忽略的版本号 |
| `snoozed_version` / `snooze_until` | `""` / `0` | 延后提醒的版本与截止时间戳 |

### window

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `width` / `height` | `1100` / `720` | 窗口尺寸（注：与 tauri.conf.json 的初始值 1216/800 是两套——这个是用户拖动后保存下来的） |
| `x` / `y` | `100` / `80` | 位置 |

### serial_defaults

| 字段 | 默认值 | 取值 |
|------|--------|------|
| `baud_rate` | `115200` | 任意整数 |
| `data_bits` | `Eight` | `Five` / `Six` / `Seven` / `Eight` |
| `parity` | `None` | `None` / `Odd` / `Even` |
| `stop_bits` | `One` | `One` / `Two` |
| `flow_control` | `None` | `None` / `Software` / `Hardware` |

`last_port`（默认 `""`）记住上次连接的端口。

### ui

这是最长的一段，分组列：

**显示**

| 字段 | 默认 | 说明 |
|------|------|------|
| `display_mode` | `Ascii` | `Ascii` / `Hex` |
| `line_ending` | `Crlf` | 发送行尾：`None` / `Cr` / `Lf` / `Crlf` |
| `show_timestamp` | `true` | 时间戳（同步影响存盘） |
| `show_line_index` | `false` | 行号 |
| `log_send` | `true` | 记录发送。**关掉后 Tx 不回显、不进 MCP 历史、不落盘** |
| `log_dir_label` | `"short"` | `Tx`/`Rx` vs `发送`/`接收` |
| `log_font_size` | `14` | 日志区字号 px |
| `log_line_height` | `1.6` | 行高倍数 |
| `log_font_latin` / `log_font_cjk` | `"default"` | 日志区英/中字体 |
| `text_encoding` | `Ascii` | `Ascii` / `Utf8` / `Gbk` |
| `auto_scroll` | `true` | 启动时初始自动跟随状态（运行时可通过搜索/上滚或工具栏开关暂停与恢复） |
| `pause_follow_on_scroll` | `false` | 上滚日志区时自动暂停跟随 |
| `ring_buffer_capacity` | `5000` | 日志区保留行数上限（1000–10000） |
| `log_buffer_max_bytes` | `4194304` | 日志区原始数据缓存上限（4 MiB，范围 1–16 MiB） |

**快捷指令编辑区**

| 字段 | 默认 | 说明 |
|------|------|------|
| `qc_font_size` | `13` | 字号 |
| `qc_input_height` | `28` | 输入框高度 px |
| `qc_row_gap` | `4` | 行距 px |
| `qc_font_family` | `"default"` | 字体 |

**发送**

| 字段 | 默认 | 说明 |
|------|------|------|
| `send_halfwidth_punct` | `true` | 发送前把中文标点换成半角（`，。！？；：（）` → `,.!?;:()`） |
| `background_mode` | `false` | 托盘常驻（后台运行）。**改后立即生效**，不用重启 |

**主界面功能区与侧栏 tab**

| 字段 | 默认 | 说明 |
|------|------|------|
| `show_log_tools` | `false` | 是否显示日志筛选工具条 |
| `show_file_log_panel` | `true` | 是否显示底部文件发送 / 日志保存折叠区 |
| `show_suggest_tab` | `true` | 显示"指令查询"侧栏 |
| `show_mcp_tab` | **`false`** | 显示"MCP 日志"侧栏（默认关） |
| `show_data_tab` | `true` | 显示"数据处理"侧栏 |
| `hidden_data_tools` | `[]` | 数据处理模块里**单独**隐藏哪些子工具（`frame_builder` / `codec` / `sms`） |

**编解码**

| 字段 | 默认 | 说明 |
|------|------|------|
| `codec_default_encoding` | `utf8` | 编解码工具默认文本编码（`utf8` / `gbk` / `utf16le` / `utf16be`） |
| `hidden_codec_operations` | `[]` | 在编解码处理方式下拉里隐藏哪些操作（`text_to_hex` / `hex_to_text` 固定保留） |

**短信**

| 字段 | 默认 | 说明 |
|------|------|------|
| `sms_default_smsc` | `""` | 默认短信中心 |
| `sms_default_encoding` | `auto` | `auto` / `gsm7` / `ucs2` |
| `sms_default_validity_period` | `null` | TP-VP 字节；`null` = 不携带 |

**帧构造器**

| 字段 | 默认 | 说明 |
|------|------|------|
| `hidden_data_fill_patterns` | `[]` | 在帧构造器的数据填充下拉里隐藏哪些模式 |
| `hidden_checksum_algorithms` | `[]` | 在校验算法下拉里隐藏哪些算法 |

**后端私有**

| 字段 | 说明 |
|------|------|
| `tray_hint_shown` | 后端持有：首次收后台是否已发过通知。`patch_settings` 不允许前端改它 |

### error_keywords

`["ERROR", "FAIL", "+CME ERROR", "+CMS ERROR"]`，仅判 Rx 行、大小写不敏感。设置 → 日志 → 错误关键词里可编辑；改后 reader 每秒重取，不用重连。命中即整行高亮。

### command_groups

`命令组 → 命令项`两级，默认一个 `默认` 组含 4 条示例（`AT` / `AT+CSQ` / `AT+CFUN=1,1` / hex `5A A5 01 02`）。

### presets

| 字段 | 默认 | 说明 |
|------|------|------|
| `baud_rates` | `[9600, 115200, 921600]` | 连接栏波特率下拉里追加的预设 |
| `theme` | `"preset-1"` | `preset-1` ~ `preset-4` 或 `custom` |
| `custom_theme` | `{}` | 自定义主题编辑器输出（BTreeMap<key,color>） |

### mcp

| 字段 | 默认 | 说明 |
|------|------|------|
| `auto_start` | `true` | **改后需重启应用** |
| `port` | `34594` | 首选端口，被占时向上最多 +20。**改后需重启并重新 `claude mcp add`** |

### command_index

| 字段 | 默认 | 说明 |
|------|------|------|
| `base_url` | `""` | 知识库地址。**空串 = 用编译期注入值或"未配置"**；`skip_serializing_if` 空串——settings.json 里根本不出现这个字段 |
| `disabled_doc_ids` | `[]` | 不参与联想的手册 id 列表 |
| `auto_refresh` | `true` | 启动时自动刷新 |
| `suggest_enabled` | `true` | 联想总开关 |
| `suggest_min_chars` | `2` | 弹候选的最少输入（按 `suggest_ignore_at_prefix` 决定是否忽略 `AT+` 前缀） |
| `suggest_ignore_at_prefix` | `true` | 算长度时忽略 `AT+` 前缀 |
| `suggest_max_manual` | `20` | 手册候选上限 |
| `suggest_max_history` | `10` | 历史候选上限（0 = 不出历史） |
| `history_limit` | `200` | send-history.json 留存上限（50–1000） |

**没有 `api_key` 字段**——Key 存 `kb-credential.dat`（DPAPI 加密）。旧版 settings.json 里的明文 `api_key` 会在启动时被自动迁移出去（见下文"配置损坏与迁移"）。

## kb-credential.dat 与编译期注入

用户填的 Key 走 `config/secret.rs`：DPAPI（`CryptProtectData`，绑当前 Windows 用户并附带固定熵 `b"neoserial.kb.credential.v1"`）加密后写 `kb-credential.dat`，原子 tmp+rename。三大原则：

- **不进 settings.json**——那份会下发前端、会被 agent 的 `get_settings` 读到、还整份落盘
- **前端只拿到"是否已配置"**，永远拿不到 Key 本身
- MCP `get_settings` 返回的 command_index 里也不回显 Key

**编译期注入**：构建时设 `NEOSERIAL_KB_BASE_URL` / `NEOSERIAL_KB_API_KEY`，`build.rs` 声明 `rerun-if-env-changed`，`settings.rs` 用 `option_env!` 读作**运行时兜底**。注入值不写进 settings.json、不下发给界面，设置页只显示"已内置(留空即用)"。用户填了就以用户值为准，清空输入框 = 回到内置值。详见 [发布与自动更新 · 编译期注入知识库](Release-and-Update#维护者须知)。

## 配置损坏与迁移

加载 `settings.json` 失败的分级回退（`config/settings.rs`）：

1. 文件不存在 → 用默认配置，不报错不备份。
2. 按当前格式解析 → 用它。
3. 失败则试旧格式（`quick_commands` 时代的结构）迁移成 `CommandItem` 数组塞进 `默认` 组。
4. 都失败 → 原文件重命名为 `settings.json.bad`，用默认配置跑。

`patch_settings` 的深合并：

- 以后端内存态为底（不是前端快照）递归按键合并。
- 对象深合并，**数组与标量整体替换**——波特率列表、手册排除名单都是"整份提交"。
- 合并结果反序列化失败（类型错、端口越界如 70000）→ 拒绝，内存与磁盘都不动。
- `tray_hint_shown` 与 `version` 后端私有，patch 改不了。

**启动时的自动迁移**（`config/migrate.rs` 的 `run_once()`，跑在 `Settings::load` 之前）：

1. **缓存搬家**——旧版把 `command-index.json`（及 `command-index.json.bad`）放在配置目录，新版本搬到缓存目录（跨盘时回复制+删除再删源）。
2. **明文 api_key 加密**——旧版 settings.json 里的 `command_index.api_key` → 写 `kb-credential.dat`（DPAPI 加密）→ 重写 settings.json 抹掉明文。重写前备份为 `settings.json.bak.pre-secret`。若明文恰好等于编译期注入的 Key，就只抹键不重建凭据。
3. **旧 WebView2 备份清扫**——扫两个可能的 WebView2 profile 目录，删掉超过 7 天的 `EBWebView.bak.{unix秒}` 备份。

## sequence.json

`ScriptModule[]`（模块 → 页签/工具 → 配置/命令行）。自动保存防抖 800ms，保存后广播 `sequence-changed` 事件（带来源 label）让其它窗口 reload。

结构预览：

```json
[
  { "id": "quick_commands", "name": "快捷指令", "type": "quick_commands",
    "pages": [{ "name": "Page0", "commands": [{ "command": "...", "hex": false, "enter": true, "delay_ms": 0, "comment": "...", "enabled": true }] }] },
  { "id": "data_processing", "name": "数据处理", "type": "data_processing",
    "tools": [
      { "type": "frame_builder", "config": { ... }, "templates": [ ... ] },
      { "type": "codec", "config": { "operation": "text_to_hex", "format": "text", "input": "" } },
      { "type": "sms", "config": { ... } }
    ] }
]
```

旧格式（裸 `ScriptPage[]`）由前端在加载时检测并包进默认模块。另存/手动加载走 `save_sequence_config` / `load_sequence_config`，路径任选。

## 存盘格式

存盘是**全局单份**：所有连接的收发进同一个文件（独立线程 + 8KB `BufWriter`，50ms 空闲 flush，停止时最多等 2s 把缓冲写完）。

每行格式（`util/log_format.rs`）：

```
#N [Tx|发送] HH:MM:SS.mmm | 内容
```

- `#N` = 本次连接的行号（实时收发均从 1 起递增写入，**不受界面 `show_line_index` 开关控制**；仅旧数据或 `line_index=0` 时不加前缀）。
- 方向标签在时间戳**前面**，跟随 `log_dir_label`（`Tx`/`Rx` 或 `发送`/`接收`）。
- 时间戳跟随 `show_timestamp`。
- 元数据与正文之间用 ` | ` 分隔；内容为空时不留孤立的 ` | `。
- ASCII 内容：0x20–0x7E 原样、**行尾 CR/LF 先裁掉**（行内 CR/LF 原样保留）、其余控制字节 `\xHH`（大写 hex）。实际存盘固定按此 ASCII 可见形式写出，不受界面「HEX显示」切换影响。
- `log_send=false` 时 Tx 行整行不写。

文件行为：

| 调用方式 | 行为 |
|----------|------|
| 指定路径 | 新建/**覆盖**（GUI 选路径或 agent 的 `start_logging { path }`） |
| 不指定路径 | 续写上次文件；没上次路径则新建 `logs\neoserial_YYYYMMDD_HHMMSS.log` |
| 停止 | 不清"上次路径"，下次开始是续写；同时把 `BufWriter` 缓冲写完再返回 |

## 时间戳

时间戳固定 **UTC+8**，不读系统时区（本机自用的取舍，`util/time_fmt.rs:5` 的 `TZ_OFFSET_HOURS = 8`）。日志行 `HH:MM:SS.mmm`、默认文件名 `neoserial_YYYYMMDD_HHMMSS.log`。跨时区使用需要改这个常量并重新构建。

reader 对**每一行独立取时间戳**（约 0.5μs/行）——一份多行输出（如 `help` 列表）各行时间戳会不同，这样才看得出各行到达的精确时序。

## 相关页面

- [用户指南](User-Guide) — 这些设置在界面上的位置
- [MCP 集成](MCP-Integration) — MCP 节与注册表
- [发布与自动更新](Release-and-Update) — 编译期注入与 secrets
- [开发指南](Development)
