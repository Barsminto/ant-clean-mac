# 发行说明

当前首个公开正式版：**1.4.1（build 16）**。安装包不随本仓库分发，也不提供源码；版本信息见[官网](https://zimuai.top/#download)与 [appcast](https://zimuai.top/download/appcast.xml)。

**1.4.1 为首个公开商业发行基线。** 更早的 1.0–1.3.x 为内部/预商业构建，不再单独列版本条目。

## 1.4.1（build 16）— 首个公开发行版

2026-11-30

- Apple Silicon（arm64）macOS 清理、应用管理与进程监控。
- 官网提供**当前正式版**下载（`latest-arm64.dmg`）；**历史旧版**安装包不再提供。
- 已安装用户经 **Sparkle**（appcast → `sparkle-releases/`）增量更新；JSON 清单含版本与官网 latest 地址。许可证通过 Dodo Payments 购买与激活（最多 2 台 Mac，每工具 3 次试用）。
- 修复 1.3.x 应用内「下载并安装」因临时目录被清理导致失败；统一发行包为 Ant Clean.app。
- 安装包使用 Developer ID 签名并完成 Apple 公证。SHA256：`806f47d365244d153ad3120c194ef3b21e20128f1fd35598e1ad1c8a60f38ccd`

**说明**：全新用户从[官网下载](https://zimuai.top/download/Ant-Clean-Mac-latest-arm64.dmg)安装；内部测试版（1.3.x 等）可在应用内 **检查更新** 或安装官网 current 版。