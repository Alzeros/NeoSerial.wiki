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
npm run tauri dev      # Vite(5173) + Cargo，debug 构建自动开 devtools
npm run tauri build    # 发布构建：NSIS 安装包 + updater 产物
npm run check          # svelte-check 类型检查
cargo test             # 在 src-tauri 下跑 Rust 单测
```

## 技术栈

| 层 | 选型 |
|----|------|
| 前端 | Svelte 5（`$state` 响应式）+ TypeScript + Tailwind CSS 3 + Vite 6 + lucide-svelte |
| 后端 | Rust 2021 + Tauri 2 + serialport 4.9 + crossbeam-channel + chrono |
| MCP | rmcp 3.1（streamable HTTP server）+ axum 0.8 + tokio |
| 插件 | tauri-plugin-dialog / fs / shell / updater / process |
| 通信 | Tauri IPC（`invoke` + 定向 `emit_to`）+ MCP HTTP |

## 目录结构

```
src-tauri/src/
├── lib.rs              # Builder、MCP 启动、窗口生命周期、command 注册
├── state.rs            # AppState
├── connection/         # 连接、读/写线程、拼行、端口包装
├── buffer/             # LogLine、环形缓冲、per-conn 收发历史
├── commands/           # Tauri command：connection / send / config / logging / sequence
├── mcp/                # server(schema) / tools(实现) / state / registry
├── config/             # settings.json、命令组
├── logging/            # 存盘线程
└── util/               # codec / hex_fmt / log_format / time_fmt

src/
├── App.svelte          # 布局 + 事件订阅 + 设置回填
├── components/         # TitleBar / ConnectionBar / LogView / BottomPanel /
│                       # ScriptSequencer / SettingsDialog / StatusBar / UpdaterCard
└── lib/                # stores.svelte.ts / tauri.ts / types.ts
```

模块职责的详细说明见 [架构](Architecture)。

几点现状值得知道：

- `src/components/ui/`（Select / Button / Checkbox / Progress / Input）目前**没有被 import**，界面直接用原生元素 + `app.css` 里的 `.btn` / `.switch` 等样式类。
- `Cargo.toml` 声明了 `winres` 作为 Windows build-dependency，但 `build.rs` 只有 `tauri_build::build()`，并未使用它；图标与版本信息全部由 `tauri.conf.json` 的 `bundle.icon` 驱动。
- `[profile.release] debug = true` —— release 构建保留调试符号，便于线上崩溃定位（也是 portable exe 体积偏大的原因）。
- `greet`、`is_logging`、`save_commands` 这几个 command 已注册但前端未调用。

## 前端构建配置

| 文件 | 关键点 |
|------|--------|
| `vite.config.ts` | 别名 `$lib` / `$components` / `$assets`；dev server 5173 + `strictPort`；忽略 `src-tauri/**` 的文件监听；`envPrefix: ['VITE_','TAURI_']`；`TAURI_DEBUG` 时关 minify、开 sourcemap；build target `es2022/chrome100/safari13` |
| `svelte.config.js` | 只有 `vitePreprocess()`——**不是 SvelteKit 项目**，入口是 `index.html` → `src/main.ts` |
| `tsconfig.json` | `strict: true`、`checkJs: true`、`moduleResolution: bundler`；paths 与 vite 别名对齐（额外一条 `$lib/stores` → `stores.svelte.ts`） |
| `tailwind.config.ts` | `darkMode: ['class']`；颜色全部走 CSS 变量 `hsl(var(--x-hsl) / <alpha>)`，含串口专用的 `rx` / `tx` / `system` 三色；mono 字体栈；`tailwindcss-animate` |
| `postcss.config.js` | tailwindcss + autoprefixer |

主题色板定义在 `src/app.css`（四套 preset 各一段 CSS 变量），切主题就是给 `<html>` 换 `data-theme`。

## 测试

Rust 侧共 **122 个 `#[test]`**，全部是同文件内的 `#[cfg(test)] mod tests`（没有 `src-tauri/tests/` 集成测试目录）：

| 文件 | 数量 | 文件 | 数量 |
|------|------|------|------|
| `mcp/tools.rs` | 13 | `commands/connection.rs` | 8 |
| `util/time_fmt.rs` | 12 | `buffer/rx_history.rs` | 8 |
| `util/log_format.rs` | 12 | `commands/sequence.rs` | 6 |
| `mcp/registry.rs` | 11 | `util/hex_fmt.rs` | 5 |
| `config/settings.rs` | 11 | `buffer/ring_buffer.rs` | 5 |
| `util/codec.rs` | 10 | `buffer/log_line.rs` | 5 |
| `connection/line_assembler.rs` | 9 | `connection/mod.rs` | 3 |
| | | `logging/file_logger.rs` | 2 |
| | | `config/command_group.rs` | 2 |

前端没有测试框架，靠 `npm run check` 做类型检查。

测试里的两个约定：

- 碰文件系统的测试用 `std::env::temp_dir()` + 进程 id 组成唯一路径，结束时 `remove_dir_all` 清理，避免并发互踩。
- `Settings::load_from` / `save_to` 是 `pub(crate)`，专门给测试注入路径用，不依赖 `APPDATA`。
- 用到全局 `static`（如 `SEQUENCE_RUNNING`）的测试用一把测试专用 `Mutex` 串行化，并在开头清空集合。

写测试时优先锁**契约**而不是实现细节。仓库里最典型的例子是 `get_history_since` 的游标语义：截断时 `latest_seq` 必须停在已返回的末行，否则 agent 会永久丢数据——这条有专门的回归测试。

## 代码约定

- **注释写"为什么"**。仓库现有注释密度不低，且几乎都在解释取舍（为什么不 `flush()`、为什么占位守 TOCTOU、为什么截断时游标不能返回全量最大值）。跟着这个风格写，不要补"设置变量 x"这类噪声。
- **锁序固定** `connections` → `connecting`，阻塞操作（`serialport::open`、等线程退出）绝不持全局锁做。
- **不跨 `await` 持 `std::sync::Mutex`**。MCP 侧要长时间等待时，先取出 `Arc` 再放锁。
- **事件一律 `emit_to(window_label, ...)`**，除了确实全局的状态（`mcp-connections-changed` / `sequence-changed`）。
- MCP 工具的错误走返回值 `{ ok: false, error }`（中文、可操作），不走协议级 error。
- 前端状态集中在 `stores.svelte.ts` 的 `$state`，组件不各自持久化；落盘统一走 `saveSettings`。

## 加一个 MCP 工具

1. `mcp/tools.rs`：定义 `XxxReq` / `XxxResp`（serde）与实现函数。需要连接的先从 `shared.connections` 取 handle 拿 `write_tx` / `rx_history` / `window_label`。
2. `mcp/server.rs`：加工具名常量、在 `list_tools` 里加 `Tool::new(名字, 中文描述, schema(json!({...})))`、在 `call_tool` 的 `match` 里接上分派。
3. 描述文本就是 agent 唯一的使用说明——把超时语义、游标契约、易错点（例如"纯 hex 数据要传 `is_hex: true`"）直接写进去。
4. 阻塞操作（打开串口、大文件 IO）用 `tokio::task::spawn_blocking`，别占死 tokio worker。
5. 有游标 / 截断 / 容量语义的，补一个直接测语义的单测。

## 加一个 Tauri command

1. 在 `commands/` 下相应模块写 `#[tauri::command]` 函数，多连接场景用 `resolve_port` 解析目标端口（`None` + 单连接 = 取唯一，多连接则报"请指定端口"）。
2. 在 `lib.rs` 的 `invoke_handler![...]` 里注册。
3. 在 `src/lib/tauri.ts` 加封装函数（前端不直接写 `invoke` 字符串）。
4. 若涉及新事件，同样在 `tauri.ts` 加 `on*` 监听封装，并确认 `capabilities/default.json` 的权限够用。
5. 创建窗口类的 command **必须是 `async fn`**——Windows 下同步创建窗口会死锁。

## 相关页面

- [架构](Architecture)
- [发布与自动更新](Release-and-Update)
- [配置与文件](Settings-and-Files)
