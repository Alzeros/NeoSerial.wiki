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

Node.js 24+（CI 固定 24；仓库未写 `engines`，本地版本不受约束）、Rust stable（`x86_64-pc-windows-msvc`，仓库无 `rust-toolchain` 锁定文件）。

```bash
npm install
npm run tauri dev        # Vite(5173) + Cargo，debug 自动开 devtools
npm run tauri build      # NSIS 安装包 + updater 产物（先跑 scripts/build-frontend.mjs 剥离 .map）
npm run test:unit        # node --test tests/*.test.ts（29 个纯函数单测）
npm run check            # svelte-check 类型检查
cargo test --manifest-path src-tauri/Cargo.toml --lib --locked   # 与 CI 一致的 Rust 单测命令
```

另有 38 个无头浏览器回归测试（`tests/browser/*.mjs`），对应脚本见 `package.json`（`test:connection` / `test:settings` / `test:logs` / `test:frontend-diagnostics` / `test:notifications` / `test:activity` / `test:persistence` / `test:panels` / `test:ui`）。

## 技术栈

| 层 | 选型 |
|----|------|
| 前端 | Svelte 5（`$state` 响应式）+ TypeScript + Tailwind CSS 3 + Vite 6 + lucide-svelte + `@rrweb/record`（前端操作回放） |
| 后端 | Rust 2021 + Tauri 2.11（`Cargo.lock` 2.11.5）+ `windows-sys`（overlapped I/O / DPAPI）+ `webview2-com` + `serialport` 4.9（非 Windows 回退）+ `encoding_rs` + `crossbeam-channel` + `chrono` |
| MCP | `rmcp` 3.1（`Cargo.lock` 锁定 3.4.0，streamable HTTP）+ `axum` + `tokio` + `tokio-util` |
| 网络 | `reqwest` 0.13（`rustls-no-provider` + `rustls` ring provider；知识库 HTTP 拉取与 MCP 自检） |
| 校验 | `crc` 3.x（目录常量）+ 手写 Sum8/Xor8 |
| 插件 | `tauri-plugin-single-instance` / `notification` / `dialog` / `updater` / `process` **（无 fs、无 shell——文件读写走 Rust 侧 `std::fs`，打开 URL 走 `open_url` 命令）** |
| 通信 | Tauri IPC（`invoke` + 定向 `emit_to`）+ MCP HTTP |

## 目录结构

```
src-tauri/src/
├── lib.rs                    # Builder、单实例、MCP 启动、CloseRequested、cleanup_and_exit
├── state.rs                  # AppState（含 auto_connect_bindings 等）
├── tray.rs                   # background_mode、close_plan、托盘菜单/tooltip、keepalive webview
├── main.rs                   # 入口（WebView2 user data folder）
├── window_sizing.rs          # Win32 子类化 WM_GETMINMAXINFO
├── settings_open.rs          # 设置窗口隐藏复用、准备锁与超时应答
├── settings_diagnostics.rs   # 设置窗口打开诊断打点
├── connection/               # win_port（overlapped）+ port_wrapper + reader/writer/file_send + line_assembler
├── buffer/                   # LogLine / RingBuffer / RxHistory
├── commands/                 # connection / auto_connect / send / config / logging(+_tests) / sequence / command_index / data_processing / mcp_log
├── mcp/                      # server(schema) / tools / call_log(环形 200) / activity / diagnostics / registry / state / protocol_tests
├── config/                   # mod(目录解析) / settings / secret(DPAPI) / migrate / command_index / send_history / command_group
├── dataproc/                 # checksum(CRC16/CRC32/SUM8/XOR8) / frame(build_frame 纯函数)
├── logging/                  # file_logger / frontend / replay / runtime / cdp / webview / webview_hooks / window
└── util/                     # codec / hex_fmt / log_format / time_fmt / port_names(SetupAPI)

src/
├── App.svelte                # 按 getCurrentWebview().label 分发：主/副窗口、theme-editor、settings
├── components/               # TitleBar / ConnectionBar / LogView / LogToolbar / BottomPanel / StatusBar
│                             # ScriptSequencer(视图分发器) / QuickCommands / SequencePersistence / DataProcessingPanel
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

tests/                        # 29 个 node:test 纯函数单测（*.test.ts）+ browser/ 下 38 个 .mjs 回归脚本
```

## 前端构建配置

| 文件 | 关键点 |
|------|--------|
| `scripts/build-frontend.mjs` | `npm run build` 入口：先跑 Vite 构建，再把 `dist/*.map` 移到 `frontend-symbols/<buildId>/` 并生成 `manifest.json`，避免源码映射随安装包内嵌 |
| `scripts/public-ui-labels.mjs` | 构建期从 `src/` 提取公开 UI 文案清单注入 `__NEOSERIAL_PUBLIC_LABELS__`，供回放脱敏区分界面标签与用户数据 |
| `vite.config.ts` | 别名 `$lib` / `$components` / `$assets`；5173 strictPort；忽略 `src-tauri/**`；`envPrefix: ['VITE_','TAURI_']`；`sourcemap: 'hidden'` 恒开；`TAURI_DEBUG` 时关 minify；target `es2022/chrome100/safari13` |
| `svelte.config.js` | 只有 `vitePreprocess()`——**不是 SvelteKit** |
| `tsconfig.json` | `strict: true`、`checkJs: true`、`moduleResolution: bundler` |
| `tailwind.config.ts` | `darkMode: ['class']`；颜色全走 CSS 变量 `hsl(var(--x-hsl) / <alpha>)`，含 `rx` / `tx` / `system` 三色 |
| `postcss.config.js` | tailwindcss + autoprefixer |

主题色板定义在 `src/app.css`，四套 preset 各一段 CSS 变量，自定义主题存 `settings.presets.custom_theme`。

## 测试

Rust 侧 **394 个测试**（344 个 `#[test]` + 50 个 `#[tokio::test]`，含 5 个 `#[ignore]` 真机/诊断测试）。主要文件分布：

| 文件 | 数 | 文件 | 数 |
|------|----|------|----|
| `mcp/protocol_tests.rs` | 46 | `util/time_fmt.rs` | 12 |
| `config/settings.rs` | 43 | `tray.rs` | 12 |
| `mcp/tools.rs` | 27 | `buffer/rx_history.rs` | 12 |
| `dataproc/frame.rs` | 23 | `mcp/registry.rs` | 11 |
| `util/codec.rs` | 16 | `connection/line_assembler.rs` | 10 |
| `commands/sequence.rs` | 15 | `connection/file_send.rs` | 10 |
| `commands/connection.rs` | 14 | `commands/logging_tests.rs` | 10 |
| `config/command_index.rs` | 14 | `util/log_format.rs` | 9 |
| 其余模块合计 | 110 | — | — |

零测试文件：`reader.rs`（依赖串口驱动）、`lib.rs`、`state.rs` 等（`writer.rs` 已补 5 个测试）。

前端 `tests/*.test.ts` 共 **29 个**文件（node:test 纯函数单测），另在 `tests/browser/` 下有 **38 个** `.mjs` 无头浏览器回归脚本。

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
- MCP 工具的**业务错误**走返回值 `{ ok: false, error }`（中文、可操作），不走协议级 error；只有参数解析失败（缺字段、类型不对、工具名不认识）才回 JSON-RPC `-32602`。
- 前端状态集中在 `stores.svelte.ts` 的 `$state`；落盘统一走 `patch_settings`（深合并，不乱写没变的字段）。
- **设置窗口、主题编辑器窗口、应用退出都走独立命令**：`open_settings_window`（label 固定 `settings`）、`open_theme_editor`（label 固定 `theme-editor`）、`cleanup_and_exit`。
- **发送回显统一走 `emit_tx_line`**（定义在 `commands/send.rs`）：乐观回显 + push RxHistory(Tx) + 文件日志，GUI 手动发送、脚本序列、MCP 三条路径都调它。MCP 侧另有 `do_send` 包装（`mcp/tools.rs`）负责取连接句柄与校验，内部同样调 `emit_tx_line`。GUI 的“中文标点转半角”在 `commands/send.rs` 与 `commands/sequence.rs` 两条 command 里做，MCP 不经过转换。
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
