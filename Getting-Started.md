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
| 便携版 | `NeoSerial_{版本}_x64-portable.exe` | 裸 exe，免安装。与安装版是同一个二进制 |

平台：**Windows x64**。依赖系统的 WebView2（Win11 预装；Win10 若缺失需装一次 WebView2 Runtime）。安装包未做代码签名，SmartScreen 可能提示"未知发布者"。

macOS / Linux 没有发布产物：代码里的配置路径、进程存活检测等按 Windows 写死（`%APPDATA%`、`OpenProcess`），在其它平台上会退化到当前目录等兜底行为。

## 第一次连接

1. 插上设备，打开 NeoSerial。**端口下拉框**每 2 秒自动刷新（未连接时），拔插能即时看到变化。
2. 选端口和波特率（默认 115200，数据位 8 / 无校验 / 1 停止位 / 无流控），点**连接**。
3. 在底部输入框敲命令，`Enter` 发送。默认追加 `CRLF`（"回车换行"开关控制）。
4. 收到的数据出现在中间的日志区。想看原始字节就勾**HEX显示**；模组吐中文就到设置 → 通用把文本编码改成 `UTF-8` 或 `GBK`。
5. 要留证据：展开底部"▾ 文件发送 / 日志保存"，选路径 → 开始记录。

常用的下一步：

- 把反复要发的命令排进右侧 [脚本序列](Script-Sequences)，支持批量循环、行间延时、单行发送。
- 同时调两个模组？点标题栏 `+` 开第二个窗口，各连一个端口，见 [多窗口](Multi-Window)。
- 界面上每个开关的确切含义见 [用户指南](User-Guide)。

## 接上 AI agent

MCP server 默认随应用启动，监听 `127.0.0.1:34594/mcp`。给 Claude Code 加一次：

```bash
claude mcp add --transport http neoserial http://localhost:34594/mcp
```

然后就可以让 agent 直接操作串口——它发的命令会显示在你的窗口里，你手动发的命令它也能读到。设置 → MCP 页可以看到本实例的实际端口（被占用时会自动递增）并一键复制上面的命令。

完整说明见 [MCP 集成](MCP-Integration)，工具清单见 [MCP 工具参考](MCP-Tools)。

## 从源码构建

需要 Node.js 20+ 与 Rust stable（Windows 目标 `x86_64-pc-windows-msvc`）。

```bash
npm install          # 前端依赖
npm run tauri dev    # 开发模式（Vite + Cargo 一起起）
npm run tauri build  # 发布构建（生成 NSIS 安装包）
```

`npm run tauri dev` 会在 5173 端口起 Vite（`strictPort`，端口被占直接失败而不是换端口），Rust 侧 debug 构建会自动打开 devtools。

检查与测试：

```bash
cargo test           # Rust 单元测试（src-tauri 下运行）
npm run check        # Svelte / TypeScript 类型检查
```

更多目录结构与开发约定见 [开发指南](Development)。
