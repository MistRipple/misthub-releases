# MistHub

**简体中文** | [English](#english)

**MistHub** 是一款 100% 纯 Rust + AppKit 原生构建的轻量级 macOS 应用商店（零 Electron、零 WebView、零后台常驻），专门收录纯 Rust 打造的原生 macOS 工具，并提供安全校验安装、一键热更新、启动隔离诊断与开放的开发者上架生态。

## 核心特点

- **纯原生 macOS 体验**：基于 `objc2` + AppKit 打造，支持亮/暗色自适应、窗口自由缩放（最小 `840×580`）、`⌘F` 即时搜索，关窗即完全退出。
- **全流程安全校验**：支持 `.zip` / `.dmg` 自动下载安装与 APFS 原子替换热更新，强制校验 **Ed25519 签名 + SHA-256 + Bundle ID + 代码签名**。
- **启动诊断**　查看应用的签名状态和隔离标记，辅助排查首次启动问题。
- **零内置黑盒 + 审核脚本机制**：任何应用专属维护动作均托管在公开注册表 [MistRipple/misthub-registry](https://github.com/MistRipple/misthub-registry) 中，经人工审核并锁定 SHA-256，运行前强制展示风险提示与完整源码。
- **开发者中心**：普通用户下载、更新、卸载无需登录；Rust 开发者可通过只读 GitHub 登录一键导入仓库、点选本机 `.app` 自动读取精准 `Bundle ID` 并申请上架。

## 安装与升级

**macOS 13 及以上 · Apple Silicon 和 Intel**

[下载 MistHub 0.2.13 通用安装包](https://github.com/MistRipple/misthub-releases/releases/download/v0.2.13/MistHub-v0.2.13-universal.dmg) · [版本说明与校验和](https://github.com/MistRipple/misthub-releases/releases/tag/v0.2.13) · [查看最新版](https://github.com/MistRipple/misthub-releases/releases/latest)

两种芯片共用一个 Universal 2 安装包，macOS 会自动选择原生版本。打开 DMG，将 `MistHub.app` 拖入「应用程序」。从旧版 arm64 安装包首次升级时，请先退出应用，再使用新版 DMG 或 Homebrew。此版本已使用 Developer ID 签名并通过 Apple 公证。

**使用 Homebrew 安装**

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/misthub
brew install --cask mistripple/tap/misthub
```

升级用 `brew upgrade --cask mistripple/tap/misthub`，卸载用 `brew uninstall --cask mistripple/tap/misthub`。

## 问题反馈与新应用上架

- **软件 Bug / 功能建议**：请在本仓库 [Issues](https://github.com/MistRipple/misthub-releases/issues/new/choose) 提交反馈。
- **纯 Rust macOS 应用上架申请**：可在 MistHub 内「开发者中心」直接生成清单，或前往公开注册表 [MistRipple/misthub-registry](https://github.com/MistRipple/misthub-registry) 提交 PR / Issue。

---

<a id="english"></a>

## English

**MistHub** is an lightweight, zero-residency native macOS App Store built in 100% pure Rust + AppKit (zero Electron, zero WebView), exclusively curating pure-Rust native macOS utilities.

### Installation

[Download MistHub 0.2.13 for macOS](https://github.com/MistRipple/misthub-releases/releases/download/v0.2.13/MistHub-v0.2.13-universal.dmg) · [Release notes and checksums](https://github.com/MistRipple/misthub-releases/releases/tag/v0.2.13) · [Latest release](https://github.com/MistRipple/misthub-releases/releases/latest)

The Universal 2 DMG runs natively on Apple Silicon and Intel Macs with macOS 13 or later. Open the disk image and drag `MistHub.app` to Applications. To upgrade from the arm64-only version, quit the app and use the new DMG or Homebrew. This release is signed with Developer ID and notarized by Apple.

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/misthub
brew install --cask mistripple/tap/misthub
```

To upgrade, run `brew upgrade --cask mistripple/tap/misthub`. To uninstall, run `brew uninstall --cask mistripple/tap/misthub`.

### Links

- Public App Registry & Submissions: [MistRipple/misthub-registry](https://github.com/MistRipple/misthub-registry)
- Homepage: [qulangya.com](https://qulangya.com)
