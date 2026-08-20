# 发布与自动更新

- [检查更新](#检查更新)
- [更新源](#更新源)
- [发布流程](#发布流程)
- [产物](#产物)
- [维护者须知](#维护者须知)

## 检查更新

设置 → 关于 → 更新卡。**手动触发**，不会每次打开设置就去请求。

状态流转：

```
检查更新 → 检查中… → 已是最新版本（绿点，3 秒后淡出）
                   ↘ 发现新版本 v0.2.6 → 立即更新 → 下载中 42% → 安装中,即将重启… → 自动重启
                   ↘ 更新失败,请重试（红点）→ 重试
```

下载的包经 minisign 签名验证，验证通过才安装，安装后自动 relaunch。便携版（裸 exe）不走这条路——它没有安装器可更新，请手动下载新版覆盖。

## 更新源

`tauri.conf.json` 里配了两个 endpoint，按顺序尝试：

1. `https://dl.neo.loc.cc/latest.json` —— 自建镜像，国内可达，作首选。
2. `https://github.com/Alzeros/NeoSerial/releases/latest/download/latest.json` —— GitHub 兜底。

镜像上的 `latest.json` 由 CI 从 GitHub Release 下载后同步过去，两边内容一致。公钥内嵌在 `tauri.conf.json` 的 `plugins.updater.pubkey`。

## 发布流程

打 `v*` tag 推上去，GitHub Actions（`.github/workflows/release.yml`）接手：

```bash
# 三处版本号保持一致：package.json / src-tauri/Cargo.toml / src-tauri/tauri.conf.json
git tag v0.2.6
git push origin v0.2.6
```

workflow 只由 `push` tag `v*` 触发（没有手动触发入口）。两个 job：

**`publish`**（`windows-latest`，单平台，无构建矩阵）

checkout → Node 20（npm cache）→ Rust stable + `x86_64-pc-windows-msvc` → cargo 缓存 → `npm ci` → `tauri-apps/tauri-action@v0`：

- `tagName: v__VERSION__`、`releaseName: NeoSerial v__VERSION__`、`releaseBody: ''`
- `releaseDraft: false`、`prerelease: false`
- `includeUpdaterJson: true` + `updaterJsonPreferNsis: true` → 自动生成 `latest.json`

之后一步 pwsh 脚本把 `src-tauri/target/release/neoserial.exe` 复制成 `NeoSerial_{版本}_x64-portable.exe`（找不到就直接 `throw`），用 `softprops/action-gh-release@v2` 追加上传到同一个 release。

**`mirror`**（`needs: publish`，`ubuntu-latest`，`continue-on-error: true`）

`gh release download` 拉下 `latest.json`，`scp` 到自建服务器。跑在 Linux 而不是 Windows，是因为 Windows 版 OpenSSH 对私钥文件权限检查过严，绕不掉。这一步失败不阻断发布——GitHub endpoint 仍然可用，镜像只是保底。

## 产物

一个 release 里有：

| 文件 | 说明 |
|------|------|
| `NeoSerial_{版本}_x64-setup.exe` | NSIS 安装包 |
| `NeoSerial_{版本}_x64-setup.exe.sig` | minisign 签名（updater 用） |
| `NeoSerial_{版本}_x64-portable.exe` | 便携版裸 exe，与安装版同一个二进制 |
| `latest.json` | updater 清单 |

便携版依赖系统 WebView2（Win11 预装），前端 dist 已嵌进 exe。安装包**未做 Authenticode 代码签名**（`certificateThumbprint: null`），SmartScreen 会提示未知发布者；minisign 签名只用于 updater 校验，与系统签名是两件事。

## 维护者须知

**仓库 secrets**

| 名称 | 用途 |
|------|------|
| `TAURI_SIGNING_PRIVATE_KEY` | minisign 私钥，签 updater 产物 |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | 私钥口令 |
| `SERVER_SSH_KEY_B64` | 镜像同步的 SSH 私钥，base64 单行存储 |

SSH 私钥存 base64 是踩过坑之后的做法：多行文本 secret 在 CI 里写文件容易丢换行，导致 `libcrypto` 报 invalid format。解码后还要补一个尾部 LF——OpenSSH 要求私钥文件以换行结尾。签名私钥本身不在仓库里（`.gitignore` 忽略 `*.key`）。

**发版前检查**

- 三处版本号一致：`package.json`、`src-tauri/Cargo.toml`、`src-tauri/tauri.conf.json`。截至当前 `package.json` 是 `0.2.4`，另两处是 `0.2.5`——`tauri-action` 用的是 `tauri.conf.json` 的版本，但不一致本身值得顺手修掉。
- `cargo test` 与 `npm run check` 通过（CI 里**没有**测试 job，也没有 PR / push-to-branch 的 workflow，只有 tag 触发的发布流水线）。
- 改过 updater 公钥/endpoint 的话，注意旧版本客户端仍用它们内置的旧公钥校验。

## 相关页面

- [快速上手 · 安装](Getting-Started#安装)
- [开发指南](Development)
