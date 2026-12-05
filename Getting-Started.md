# 快速上手

- [安装](#安装)
- [第一次连接](#第一次连接)
- [接上 AI agent](#接上-ai-agent)
- [从源码构建](#从源码构建)

## 安装

到 [Releases](https://github.com/Alzeros/NeoSerial/releases) 下载，两种形态任选：

| 形态 | 文件名 | 说明 |
|------|--------|------|
| 安装包 | `NeoSerial_{版本}_x64-setup.exe` | NSIS 安装包，支持内置自动更新 |
| 便携版 | `NeoSerial_{版本}_x64-portable.exe` | 裸 exe，与安装包同一个二进制 |

平台：**Windows x64**。依赖系统 WebView2（Win11 预装；Win10 缺了装一次 WebView2 Runtime）。安装包未做代码签名，SmartScreen 可能提示"未知发布者"。

**便携模式**：exe 同目录放一个空文件 `neoserial.portable`（或设环境变量 `NEOSERIAL_DATA_DIR`），配置与缓存全落到 `<exe目录>\data\`，不往系统盘写。详见 [配置与文件 · 便携模式](Settings-and-Files#便携模式与数据目录)。

macOS / Linux 没有发布产物：代码里的 overlapped I/O、`%APPDATA%` 路径、进程存活检测、DPAPI 凭据都按 Windows 实现。

## 第一次连接

1. 插上设备，打开 NeoSerial。**端口下拉**每 2 秒自动刷新（未连接时）。
2. 选端口和波特率（默认 115200、8 数据位、无校验、1 停止位、无流控），点**连接**。下拉只显示 COM 号，hover 才显示设备名（如 `USB-SERIAL CH340 (COM3)`）。如需掉线后静默重连，可点连接按钮右侧 `▾` 菜单勾选**自动重连**。
3. 底部输入框敲命令，`Enter` 发送（默认追加 `CRLF`）。用中文输入法时注意：**组合状态下按 Enter 也会立即发送**（不是先上屏再发）。
4. 收到的数据进中间日志区。看原始字节勾 **HEX显示**；模组吐中文改设置 → 日志 → 编码与跟随 → 文本编码。
5. 要留证据：展开底部"▾ 文件发送 / 日志保存"，选路径 → 开始记录。

常用下一步：

- 反复要发的命令排进右侧 [快捷指令](Script-Sequences)，支持批量循环、行间延时、单行回车发送、INI 导入。
- 按协议构造二进制帧 → 右侧"数据处理" → [帧构造器](Script-Sequences#数据处理帧构造器)。
- 调试短信 → 右侧"数据处理" → [短信工具](SMS-Tool)。
- 同时调多个模组 → 标题栏 `+` 开第二个窗口，见 [多窗口](Multi-Window)。
- 想要后台常驻（关窗口不断连接）→ 设置 → 通用 → 后台与退出 → 打开“托盘常驻”。

## 接上 AI agent

MCP server 默认随应用启动，监听 `127.0.0.1:34594/mcp`。给 Claude Code 加一次：

```bash
claude mcp add --scope user --transport http neoserial http://127.0.0.1:34594/mcp
```

agent 发的命令显示在你的窗口里，你手动发的命令它也能读到。设置 → 扩展 → **MCP 服务** 可以：

- 看实际监听端口（被占会自动 +1 最多 +20）与运行状态，并执行**本机服务自检**
- 按客户端类型（通用 / Claude Code / Codex / Cursor / VS Code Copilot）与生效范围一键复制配置或接入命令
- 控制启用开关（改后重启生效）

顺手开侧栏的"**MCP 日志**"tab（默认关），可以实时看 agent 调过哪些工具——排查它有没有按预期干活。

agent 查 AT 指令语法的方法：不是凭记忆，而是 `kb_search` / `kb_get` 走本地缓存的指令库（设置 → 扩展 → 指令联想 里配好知识库后"刷新指令库"，agent 就查得到）。详见 [MCP 集成 · 知识库指令查询](MCP-Integration#知识库指令查询)。

## 从源码构建

需要 Node.js 24+ 与 Rust stable（Windows 目标 `x86_64-pc-windows-msvc`）。

```bash
npm install          # 前端依赖
npm run tauri dev    # 开发模式（Vite 5173 + Cargo）
npm run tauri build  # 发布构建（生成 NSIS 安装包）
```

`5173` 是 `strictPort`，被占会直接失败而不是换端口。Rust 侧 debug 构建会自动打开 devtools。

可选：**编译期注入默认知识库**（CI 已在用，本地内网也可用）：

```bash
$env:NEOSERIAL_KB_BASE_URL="http://kb.intranet:8200"
$env:NEOSERIAL_KB_API_KEY="kb_xxxxxxxx"
npm run tauri build
```

详见 [发布与自动更新 · 编译期注入知识库](Release-and-Update#维护者须知)。

检查与测试：

```bash
cargo test                # Rust 单元测试（394 个：344 #[test] + 50 #[tokio::test]，含 5 个 #[ignore]）
npm run test:unit         # 前端纯函数单测（29 个 *.test.ts）
npm run check             # Svelte / TypeScript 类型检查
```

更多见 [开发指南](Development)。
