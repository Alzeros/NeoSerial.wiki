# 发布与自动更新

- [检查更新](#检查更新)
- [更新源](#更新源)
- [发布流程](#发布流程)
- [产物](#产物)
- [维护者须知](#维护者须知)

## 检查更新

标题栏右上/左侧更新提醒与设置 → 关于 → 更新卡共用 `updater` 状态。**默认开启自动检查**（`updater.auto_check = true`，按约 24 小时周期检查，可忽略或延后某版本提醒）；同时支持在设置 → 关于 → 更新卡里**手动检查更新**以及开关自动检查。

状态流转（`src/components/UpdaterCard.svelte`）：

```
idle → checking → available   → downloading(N%) → installing → 自动重启
              ↘ latest（已是最新，绿点 3s 淡出）
              ↘ error（红点 → 重试）
```

下载的包经 minisign 签名验证，验证通过才安装，安装后 `relaunch()` 自动重启。便携版（裸 exe）不走这条路——它没有安装器可更新，请手动下载新版覆盖。

## 更新源

`tauri.conf.json` 的 `plugins.updater.endpoints` 按顺序尝试：

1. `https://dl.neo.loc.cc/latest.json` —— 自建镜像，国内可达，作首选。
2. `https://github.com/Alzeros/NeoSerial/releases/latest/download/latest.json` —— GitHub 兜底。

镜像上的 `latest.json` **由 CI 的 mirror job 维护**（见下），与 GitHub release 内容一致，只是把所有 `.platforms[].url` 前缀改写为 `https://dl.neo.loc.cc`。

公钥内嵌在 `tauri.conf.json` 的 `plugins.updater.pubkey`。

## 发布流程

打 `v*` tag 推上去，GitHub Actions（`.github/workflows/release.yml`）接手：

```bash
# 三处版本号保持一致：package.json / src-tauri/Cargo.toml / src-tauri/tauri.conf.json
git tag v0.3.12
git push origin v0.3.12
```

workflow 只由 `push` tag `v*` 触发（没有手动触发入口），两个 job：

**`publish`**（`windows-latest`，单平台，无构建矩阵）

checkout → Node 24（npm cache）→ Rust stable + `x86_64-pc-windows-msvc` target → cargo 缓存 → `npm ci` → 三道构建前校验（`npm run check`、`npm run test:unit`、`cargo test --manifest-path src-tauri/Cargo.toml --lib --locked`）→ `tauri-apps/tauri-action@v0`：

- `tagName: v__VERSION__`、`releaseName: NeoSerial v__VERSION__`、release body 由 workflow 里硬编码的功能列表段填（当前包含日志体验 / 帧构造器 / 下载说明，每次发布前手工更新）
- `releaseDraft: false`、`prerelease: false`
- `includeUpdaterJson: true` + `updaterJsonPreferNsis: true` → 自动生成 `latest.json`，下载链接指向 NSIS 安装包

之后两步分别打包并上传 `frontend-symbols/` 为 `NeoSerial-frontend-symbols.zip`（同时保存一份 90 天的 workflow artifact），再由 pwsh 脚本把 `src-tauri/target/release/neoserial.exe` 复制为 `NeoSerial_{版本}_x64-portable.exe`（找不到就 `throw`），用 `softprops/action-gh-release@v2` 追加上传到同一个 release。

**`mirror`**（`needs: publish`，`ubuntu-latest`，`continue-on-error: true`）

`gh release download` 拉下 `latest.json` 与 NSIS 安装包 → scp 到自建服务器 → 用 `jq` 把所有 `.platforms[].url` 前缀改写为 `https://dl.neo.loc.cc` → 再 scp 改写后的 `latest.json`。这一步失败不阻断发布——GitHub endpoint 仍然可用，镜像只是保底。

## 产物

一个 release 里有：

| 文件 | 说明 |
|------|------|
| `NeoSerial_{版本}_x64-setup.exe` | NSIS 安装包，也是 updater 的下载目标 |
| `NeoSerial_{版本}_x64-setup.exe.sig` | minisign 签名 |
| `NeoSerial_{版本}_x64-portable.exe` | 便携版裸 exe，**与安装版是同一个二进制** |
| `NeoSerial-frontend-symbols.zip` | 前端诊断 `.map` 与 `manifest.json` 符号包（由 `scripts/build-frontend.mjs` 生成，用于还原线上报错栈） |
| `latest.json` | updater 清单 |

便携版依赖系统 WebView2（Win11 预装，Win10 缺了装一次），前端 dist 已嵌进 exe。安装包**未做 Authenticode 代码签名**（`certificateThumbprint: null`），SmartScreen 会提示未知发布者；minisign 签名只用于 updater 校验，与系统签名是两件事。

## 维护者须知

**仓库 secrets**

| 名称 | 用途 |
|------|------|
| `TAURI_SIGNING_PRIVATE_KEY` | minisign 私钥，签 updater 产物 |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | 私钥口令 |
| `SERVER_SSH_KEY_B64` | 镜像同步的 SSH 私钥，base64 单行存储 |
| `MIRROR_HOST` / `MIRROR_USER` / `MIRROR_PATH` | 镜像机地址/用户/目标路径 |
| `NEOSERIAL_KB_BASE_URL` / `NEOSERIAL_KB_API_KEY` | **编译期注入**的默认知识库地址与凭据（见下） |

SSH 私钥存 base64 是踩过坑之后的做法：多行文本 secret 在 CI 里写文件容易丢换行，导致 `libcrypto` 报 invalid format。解码后还要补一个尾部 LF。

**编译期注入知识库**

`build.rs` 声明了 `rerun-if-env-changed` 的两个环境变量，`settings.rs` 用 `option_env!` 读：

- `NEOSERIAL_KB_BASE_URL` — 指令联想默认连的知识库地址
- `NEOSERIAL_KB_API_KEY` — 对应 Key

CI 从同名 GitHub Secret 取值，**没配这两个 secret 时也能构建**（默认值是空字符串，行为=未配置）。本地开发往 `src-tauri/.cargo/config.toml` 的 `[env]` 段写（已 gitignore），改完要重新编译才生效。

注意几个坑：

- TOML 的 `[env]` 段要写引号、GitHub secret 输入框和 shell export 都不要引号——写法不一样。万一真把引号粘进去了，`clean_injected` 会剥掉外层引号，但填的时候别带。
- **注入的 Key 随二进制分发、`strings` 可见**——secrets 保护的是"Key 不进 git 历史"，不是"编出来的包里没有 Key"。只适合内网只读接口这类场景，要根治得让客户端不持长期 Key。
- 注入值只作运行时兜底：用户在设置页填了则以用户值为准；注入值不写进 `settings.json`、不下发给界面（设置页只显示"已内置(留空即用)"），`get_settings` 和 devtools 里也拿不到。

**版本号三处一致**

`package.json` / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json` 当前都为 `0.3.12`。`tauri-action` 用 `tauri.conf.json` 的 version，但三处同步是发版前的基本卫生。

**Windows DPI manifest**

默认 feature `system-dpi`（`Cargo.toml`）+ `build.rs` 把 `src-tauri/windows-system-dpi.manifest` 嵌入 exe。内容声明 `dpiAware=true` + `dpiAwareness=system`——应用感知系统 DPI，跨不同缩放比例的多显示器拖窗口时不会出现尺寸累积错误的 bug。`tests/windowsDpiManifest.test.ts` 守住这个 manifest 的存在与内容。

**发版前检查**

- 三处版本号一致
- `cargo test` / `npm run test:unit` / `npm run check` 通过（CI 在 tag 触发的发布流水线**内**跑三道校验：`npm run check`、`npm run test:unit`、`cargo test --manifest-path src-tauri/Cargo.toml --lib --locked`；仍没有独立的 test job，也没有 PR / push-to-branch 的 workflow）
- 改过 updater 公钥/endpoint 的话，注意旧版本客户端仍用它们内置的旧公钥校验

## 相关页面

- [快速上手 · 安装](Getting-Started#安装)
- [开发指南](Development)
