# Release notes

Current first public release: **1.4.1 (build 16)**. Installers are not distributed in this repository and source code is not provided. See the [website](https://zimuai.top/#download) and [appcast](https://zimuai.top/download/appcast.xml).

**1.4.1 is the first public commercial baseline.** Earlier 1.0–1.3.x builds were pre-commercial and are not listed individually.

## 1.4.1 (build 16) — first public release

November 30, 2026

- Apple Silicon (arm64) cleanup, app management and process monitoring for macOS.
- **Direct website DMG downloads closed**; public installers are delivered only through **Sparkle** (appcast → `sparkle-releases/`) to installed clients.
- In-app updates are Sparkle-first; JSON manifests report version only (no direct `url`). Licenses via Dodo Payments (up to 2 Macs, 3 trial uses per tool).
- Fixes 1.3.x in-app download/install when temp folders are purged; shipping name unified as Ant Clean.app.
- Developer ID signed and Apple notarized. SHA256: `806f47d365244d153ad3120c194ef3b21e20128f1fd35598e1ad1c8a60f38ccd`

**Note:** If you have an internal beta (1.3.x, etc.), use **Check for Updates** in the app to get 1.4.1. New customers should follow post-purchase email instructions or contact the maintainer for a first-install package.