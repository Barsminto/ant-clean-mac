# 发行说明

安装包从[官网](https://zimuai.top/download/Ant-Clean-Mac-latest-arm64.dmg)下载（当前正式版 **1.4.1**，文件多为 `Ant-Clean-Mac-latest-arm64.dmg` 或 `Ant-Clean-Mac-1.4.1-arm64.dmg`）。这里只记录版本变化，不附带安装包，也不提供源码。

**1.4.1 为首个公开商业发行基线。** 更早的 1.0–1.3.x 为内部/预商业构建，不再单独列版本条目。

## 1.4.1（build 16）— 首个公开发行版

2026-11-30

- Apple Silicon（arm64）macOS 清理、应用管理与进程监控。
- 应用内更新（Sparkle + JSON 双路径）；许可证通过 Dodo Payments 购买与激活（最多 2 台 Mac，每工具 3 次试用）。
- 修复 1.3.x 应用内「下载并安装」因临时目录被清理导致失败；统一发行包为 Ant Clean.app。
- 安装包使用 Developer ID 签名并完成 Apple 公证，放在官网。SHA256：`806f47d365244d153ad3120c194ef3b21e20128f1fd35598e1ad1c8a60f38ccd`

**说明**：若仍使用 1.3.x 或更早版本，请从官网下载 DMG **手动覆盖安装一次**（无法应用内直接升级）。