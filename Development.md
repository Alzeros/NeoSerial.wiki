# 开发指南

- [环境与命令](#环境与命令)
- [技术栈](#技术栈)
- [目录结构](#目录结构)
- [前端构建配置](#前端构建配置)
- [测试](#测试)
- [代码约定](#代码约定)
- [加一个 MCP 工具](#加一个-mcp-工具)
- [加一个 Tauri command](#加一个-tauri-command)

## 环境与命令

Node.js 20+、Rust stable（`x86_64-pc-windows-msvc`）。

```bash
npm install
npm run tauri dev        # Vite(5173) + Cargo，debug 自动开 devtools
npm run tauri build      # NSIS 安装包 + updater 产物
npm run test:unit        # node --test tests/*.test.ts
npm run check            # svelte-check 类型检查
cargo test               # 在 src-tauri 下跑 Rust 单测
```

## 技术栈

| 层 | 选型 |
|----|------|
| 前端 | Svelte 5（`$state` 响应式）+ TypeScript + Tailwind CSS 3 + Vite 6 + lucide-svelte |
| 后端 | Rust 2021 + Tauri 2.11 + windows-sys（overlapped I/O）+ serialport 4.9（非 Windows 回退）+ crossbeam-channel + chrono |
| MCP | rmcp 3.4（streamable HTTP） + axum + tokio |
| 网络 | reqwest 0.13（rustls-no-provider；知识库 HTTP 拉取） |
| 校验 | crc 3.x（目录常量）+ 手写 Sum8/Xor8 |
| 插件 | tauri-plugin-single-instance / notification / dialog / updater / process **（无 fs、无 shell——文件读写走 Rust 侧 std::fs，打开 URL 走 open_url 命令）** |
| 通信 | Tauri IPC（`invoke` + 定向 `emit_to`）+ MCP HTTP |

## 目录结构

```
src-tauri/src/
├── lib.rs               # Builder、单实例、MCP 启动、CloseRequested、cleanup_and_exit
├── state.rs             # AppState
├── tray.rs              # background_mode、close_plan、托盘菜单/tooltip、keepalive webview
├── main.rs              # 入口（WebView2 user data folder）
├── window_sizing.rs     # Win32 子类化 WM_GETMINMAXINFO
├── connection/          # win_port（overlapped）+ port_wrapper + reader/writer/file_send + line_assembler
├── buffer/              # LogLine / RingBuffer / RxHistory
├── commands/            # connection / send / config / logging / sequence / command_index / data_processing / mcp_log
├── mcp/                 # server(schema) / tools(实现) / call_log(环形 200) / registry / state
├── config/              # mod(目录解析) / settings / secret(DPAPI) / migrate / command_index / send_history / command_group
├── dataproc/            # checksum(CRC16/CRC32/SUM8/XOR8) / frame(build_frame 纯函数)
├── logging/             # file_logger
└── util/                # codec / hex_fmt / log_format / time_fmt / port_names(SetupAPI)

src/
├── App.svelte           # 按 getCurrentWebview().label 分发：主/副窗口、theme-editor、settings
├── components/          # TitleBar / ConnectionBar / LogView / BottomPanel / StatusBar
│                        # ScriptSequencer(视图分发器) / QuickCommands / DataProcessingPanel
│                        # FrameBuilder / CodecTool / SmsTool / SendSuggest / CommandDetail
│                        # SettingsDialog / ThemeEditor / UpdaterCard / McpCallLog
├── components/ui/       # CustomSelect / Select / Button / Checkbox / Collapsible / Progress / Input
└── lib/                 # stores.svelte.ts / types.ts / tauri.ts / suggest.ts
                         # commandIndex.svelte.ts / dataProcessing.ts / codec.ts / sms.ts
                         # customTheme.ts / logSelection.ts / connectionPorts.ts / startup.ts

tests/                   # node:test 风格前端纯函数单测
├── suggest.test.ts      sms.test.ts        codec.test.ts        codecModule.test.ts
├── dataProcessing.test.ts   dataProcessingExtension.test.ts
├── framePreview.test.ts   frameSections.test.ts   frameBuilderSelection.test.ts
├── quickCommandsLayout.test.ts  settingsWindow.test.ts  windowsDpiManifest.test.ts
└── connectionPorts.test.ts
```

## 前端构建配置

| 文件 | 关键点 |
|------|--------|
| `vite.config.ts` | 别名 `$lib` / `$components` / `$assets`；5173 strictPort；忽略 `src-tauri/**`；`envPrefix: ['VITE_','TAURI_']`；`TAURI_DEBUG` 时关 minify 开 sourcemap；target `es2022/chrome100/safari13` |
| `svelte.config.js` | 只有 `vitePreprocess()`——**不是 SvelteKit** |
| `tsconfig.json` | `strict: true`、`checkJs: true`、`moduleResolution: bundler` |
| `tailwind.config.ts` | `darkMode: ['class']`；颜色全走 CSS 变量 `hsl(var(--x-hsl) / <alpha>)`，含 `rx` / `tx` / `system` 三色 |
| `postcss.config.js` | tailwindcss + autoprefixer |

主题色板定义在 `src/app.css`，四套 preset 各一段 CSS 变量，自定义主题存 `settings.presets.custom_theme`。

## 测试

Rust 侧 **275 个 `#[test]`**（含 3 个 `#[ignore]` 真机/诊断测试）。分布按文件：

| 文件 | 数 | 文件 | 数 |
|------|----|------|----|
| `config/settings.rs` | 35 | `mcp/registry.rs` | 11 |
| `dataproc/frame.rs` | 23 | `connection/line_assembler.rs` | 10 |
| `mcp/tools.rs` | 20 | `buffer/rx_history.rs` | 10 |
| `commands/sequence.rs` | 15 | `tray.rs` | 12 |
| `commands/connection.rs` | 14 | `util/log_format.rs` | 12 |
| `config/command_index.rs` | 14 | `util/time_fmt.rs` | 12 |
| `util/codec.rs` | 14 | 其余小头 | … |

零测试文件：`reader.rs`、`writer.rs`（依赖 Windows 驱动）、`mcp/server.rs`、`lib.rs` 等。

前端 `tests/*.test.ts` 14 个文件（详见上表），node:test 风格、纯函数的单测。

测试约定：

- 碰文件系统的测试用 `std::env::temp_dir()` + 进程 id 组成唯一路径，结束时 `remove_dir_all` 清理。
- `Settings::load_from` / `save_to` 是 `pub(crate)`，供测试注入路径。
- 用到全局 `static`（`SEQUENCE_RUNNING`、`REFRESHING`）的测试用一把测试专用 `Mutex` 串行化。

锁**契约**而不是实现细节——典型例子是 `get_history_since` 的游标语义（截断时 `latest_seq` 停在已返回末行）、`patch_settings` 的深合并语义、`sms.test.ts` 的 PDU 编解码全链路。

## 代码约定

- **注释写"为什么"**——为什么不 `FlushFileBuffers`、为什么占位守 TOCTOU、为什么截断时游标不能返回全量最大值、为什么 `CancelIo` 后必须 `GetOverlappedResult(bWait=TRUE)`。不写"设置变量 x"这类噪声。
- **锁序固定** `connections` → `connecting`，阻塞操作（打开串口、等线程退出）绝不持全局锁。
- **不跨 `await` 持 `std::sync::Mutex`**；MCP 长时间等待先取出 `Arc` 再放锁。
- **事件一律 `emit_to(window_label, ...)`**，除非确实全局（`mcp-connections-changed` / `sequence-changed` / `settings-changed` / `mcp-call` 等）。
- MCP 工具的错误走返回值 `{ ok: false, error }`（中文、可操作），不走协议级 error。
- 前端状态集中在 `stores.svelte.ts` 的 `$state`；落盘统一走 `patch_settings`（深合并，不乱写没变的字段）。
- **设置窗口、主题编辑器窗口、应用退出都走独立命令**：`open_settings_window`（label 固定 `settings`）、`open_theme_editor`（label 固定 `theme-editor`）、`cleanup_and_exit`。
- **发送路径统一走 `do_send`**：乐观回显 + push RxHistory(Tx) + 文件日志，**调用方不再各自 emit_tx_line**。GUI 的"中文标点转半角"在 `commands/send.rs` 与 `commands/sequence.rs` 两条 command 里做，MCP 走 `mcp/tools.rs` 直调 `do_send` 不经过转换。
- **win_port 全文件 `#![cfg(target_os="windows")]`**；非 Windows 回退到 serialport。

## 加一个 MCP 工具

1. `mcp/tools.rs`：定义 `XxxReq` / `XxxResp`（serde）与实现函数。需要连接的先取 `shared.connections.get(port)` 拿 `write_tx` / `rx_history` / `window_label`。
2. `mcp/server.rs`：加工具名常量 + 在 schema 注册 `Tool::new(...)` + 在 `call_tool` 的 `match` 里分派。
3. **描述文本就是 agent 唯一的使用说明**——把超时语义、游标契约、易错点（如"纯 hex 数据要传 `is_hex: true`"）写清楚。
4. 阻塞操作用 `tokio::task::spawn_blocking`。
5. 有游标 / 截断 / 容量语义的补一个测语义的 `#[test]`。
6. **记到调用记录**：`call_tool` 的分发处已有统一的 `CallRecorder` Drop 守卫，新工具自动覆盖。

## 加一个 Tauri command

1. 在 `commands/` 下相应模块写 `#[tauri::command]`，多连接场景用 `resolve_port` 解析目标端口（`None` + 单连接 = 取唯一，多连接报"请指定端口"）。
2. 在 `lib.rs` 的 `invoke_handler![...]` 里注册。
3. 在 `src/lib/tauri.ts` 加封装函数（前端不直接 `invoke` 字符串）。
4. 新事件的话在 `tauri.ts` 加 `on*` 监听封装，确认 `capabilities/default.json` 的窗口通配授权够。
5. **创建窗口类的 command 必须是 `async fn`**——Windows 下同步创建窗口会死锁。

## 相关页面

- [架构](Architecture)
- [发布与自动更新](Release-and-Update)
- [配置与文件](Settings-and-Files)
