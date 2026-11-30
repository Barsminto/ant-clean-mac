# Release notes

Current first public release: **1.4.1 (build 16)**. Installers are not distributed in this repository and source code is not provided. See the [website](https://zimuai.top/#download) and [appcast](https://zimuai.top/download/appcast.xml).

**1.4.1 is the first public commercial baseline.** Earlier 1.0–1.3.x builds were pre-commercial and are not listed individually.

## 1.4.1 (build 16) — first public release

November 30, 2026

- Apple Silicon (arm64) cleanup, app management and process monitoring for macOS.
- The website offers the **current public** installer (`latest-arm64.dmg`); **older builds** are no longer available.
- Installed clients update via **Sparkle** (appcast → `sparkle-releases/`); JSON manifests include version and the website latest URL. Licenses via Dodo Payments (up to 2 Macs, 3 trial uses per tool).
- Fixes 1.3.x in-app download/install when temp folders are purged; shipping name unified as Ant Clean.app.
- Developer ID signed and Apple notarized. SHA256: `806f47d365244d153ad3120c194ef3b21e20128f1fd35598e1ad1c8a60f38ccd`

**Note:** New customers can [download from the website](https://zimuai.top/download/Ant-Clean-Mac-latest-arm64.dmg). Internal beta users (1.3.x, etc.) can use **Check for Updates** or install the current website build.