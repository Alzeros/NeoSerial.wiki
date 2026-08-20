# NeoSerial Wiki

面向通信模组嵌入式开发的串口调试工具。Tauri 2 + Svelte 5 + Rust + serialport。

**单 exe 多窗口** + **内嵌 MCP server**（Claude Code 等 AI agent 经由它操作串口）+ **自动更新**。

核心特性是一句话说不完但值得说清：一个 exe 能开多个独立窗口、每个窗口连一个串口；同时内嵌一个 MCP server，让 AI agent 与人**共享同一条串口连接**——agent 发的命令显示在你的窗口里，你手动发的命令 agent 也能从历史里读到。

## 从这里开始

| 我想… | 去这页 |
|-------|--------|
| 装上、连上第一个串口 | [快速上手](Getting-Started) |
| 搞清界面上每个按钮/开关 | [用户指南](User-Guide) |
| 批量发命令、循环、自动化 | [脚本序列](Script-Sequences) |
| 同时调多个模组 | [多窗口与连接归属](Multi-Window) |
| 让 AI agent 操作串口 | [MCP 集成](MCP-Integration) |
| 查某个 MCP 工具的参数 | [MCP 工具参考](MCP-Tools) |
| 改配置文件 / 找日志文件 | [配置与文件](Settings-and-Files) |
| 看它是怎么实现的 | [架构](Architecture) |
| 改代码、加工具 | [开发指南](Development) |
| 发版、更新源 | [发布与自动更新](Release-and-Update) |
| 出问题了 | [常见问题](Troubleshooting) |

## 功能一览

**串口通信** — 端口/波特率/数据位 5-8/校验/停止位/流控；手动发送（HEX/ASCII、行尾 CR/LF/CRLF/None、回车发送、Ctrl-Z）；文件发送（1024 字节分块 + 进度条）；串口热插拔检测（未连接时每 2 秒轮询）；端口冲突与连接错误即时提示。

**数据显示** — ASCII / HEX 切换；时间戳（`HH:MM:SS.mmm`）；行号（本次连接期间）；方向标签（`Tx/Rx` 或 `发送/接收`）；文本编码 ASCII / UTF-8 / GBK 切换（零 IPC，不用重连）；`Ctrl+F` 搜索（区分大小写、全字匹配、上/下条、命中计数）；暂停/继续、清空、字号行高字体可调。

**日志记录** — 全局单份存盘，新建覆盖 / 续写同一文件，可选记录发送内容（开关即时同步后端），不可打印字节转 `\xHH`。

**脚本序列** — 模块 → 页签 → 命令行；每行独立的启用/HEX/回车/延时/注释；单行发送、批量切换、拖拽排序；批量运行（次数、轮间隔、进度条、预估时长）；右键菜单改注释/页签；自动保存 + 多窗口同步，可另存/加载 JSON。

**多窗口 + MCP 共享串口** — 窗口与连接解耦；事件定向到归属窗口，多窗口不串流；agent 连的端口在标题栏显示待接管 chip，一点即接管；关副窗口时 agent 的连接自动还回去、不断开。

**MCP 工具（15 个）**

| 工具 | 能力 |
|------|------|
| `list_ports` | 列可用串口 |
| `connect` / `disconnect` | 连接/断开（连接复用，不报冲突） |
| `get_status` | 查连接状态 + 历史序号 |
| `send` | 发数据（不读） |
| `send_and_read` | 发后阻塞读响应（静默间隙超时） |
| `get_history_since` | 拉收发历史（tx+rx，带方向，游标可续读不丢行） |
| `reset_stats` | 清零收发字节统计 |
| `send_file` | 发送文件（二进制安全，固件/烧录） |
| `start_logging` / `stop_logging` | 开始/停止存盘（全局） |
| `sequence_run` / `sequence_stop` | 脚本序列（批量命令 + 循环 + 延时） |
| `get_settings` / `save_settings` | 读/写配置（持久化） |

**主题与外观** — 4 套预设主题（含暗色），点击即时预览；自定义无边框标题栏；窗口最小尺寸硬约束。

**自动更新** — 手动检查（设置 → 关于）；自建镜像源 + GitHub release 兜底；minisign 签名验证，装完自动重启。

**统计** — Tx/Rx 累计字节实时显示，可清零。

## 平台

Windows x64。配置路径（`%APPDATA%`）、进程存活检测等按 Windows 实现，其它平台没有发布产物。

## 源码

[github.com/Alzeros/NeoSerial](https://github.com/Alzeros/NeoSerial)
