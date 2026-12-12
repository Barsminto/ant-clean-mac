# Ant Clean Mac

[简体中文](README.md) · **English**

Understand what takes up space before deciding what to remove. Ant Clean Mac brings cleanup, app management and process monitoring to Apple Silicon Macs.

[Website](https://zimuai.top/) · [Download](https://zimuai.top/#download) · [Pricing](https://zimuai.top/#pricing) · [What's new](https://zimuai.top/releases.html) · [Release notes](CHANGELOG.en.md) · [Report an issue](https://github.com/Barsminto/ant-clean-mac/issues)

## When it helps

- Find caches, development leftovers and large folders as disk space fills up.
- Sort an expanding app collection by size or usage information and inspect related files.
- Manage startup items or investigate resource-heavy processes and port connections.
- Review results locally and choose a cleanup scope rather than deleting blindly.

## Conversational cleanup (development preview)

The [website preview](https://zimuai.top/#preview) shows a three-column workspace: ask in chat, then review storage charts, candidate folders and the cleanup plan on the right. Local scans are the default; connecting your own model is optional. Scanning never moves files. Select and confirm before moving folders. Restore Items applies only to folders the assistant moved to Trash and that are still there.

The preview does not imply these features are available in the public installer. Check the [official release notes](https://zimuai.top/releases.html) for available versions. [Privacy policy](https://zimuai.top/privacy/) · [Terms of use](https://zimuai.top/terms/)

## Features

### System overview
See available space, storage use, CPU, memory, battery and uptime, and open tools from the home screen. These are observations of current activity, not a promise of a fixed performance improvement after cleaning.

### Processes and ports
Inspect per-process CPU and memory usage, historical graphs, parent/child processes and network or port connections. You can terminate selected processes; termination or force termination may interrupt tasks and connections or discard unsaved work.

### System junk
Scan areas including system caches, app logs, Xcode and language-development leftovers. Review and select results before cleaning. Caches can be rebuilt, and development tools may later need to download or compile files again.

### Disk analysis and large files
Use folder lists and a treemap to see where space goes and drill down; filter large files from 50 MB and up. Review sizes and remove selected items without clearing every result. Confirm what a file is for first.

### App uninstallation
Sort by size, recent installation or name, and inspect related configuration and leftover files. Installation dates depend on available file timestamps. Related-file detection is not guaranteed to be exhaustive or exclusive to one app.

### Startup management
Inspect LaunchAgents and LaunchDaemons and batch-enable, disable or remove items. Batch operations requiring elevated access combine administrator authorization requests. Changes can affect services; an unfamiliar item is not necessarily junk.

### Privacy cleanup
Review selected local browser traces, message attachments and related data. Confirm what you need to keep and quit relevant apps before cleaning. macOS access restrictions may prevent some files from being inspected or changed.

## Actual app screenshots

These match the current website captures (2026-11-29) of the **English** interface. Metrics reflect capture time.

![System overview showing available space, CPU and memory, and tool shortcuts](https://zimuai.top/assets/app-dashboard-en-20261129.webp)

![Process monitor with CPU and memory usage, graphs and port connections](https://zimuai.top/assets/app-processes-en-20261129.webp)

<details>
<summary>More tool screens</summary>

![System cleanup scan example](https://zimuai.top/assets/app-system-junk-en-20261129.webp)

![Disk analysis with folder list and treemap](https://zimuai.top/assets/app-disk-treemap-en-20261129.webp)

![App uninstall sorted by size with related files](https://zimuai.top/assets/app-apps-en-20261129.webp)

</details>

## Requirements

- Apple Silicon (M series), **arm64 only; Intel Macs are not supported**.
- macOS 15 or later.
- The app supports Simplified Chinese and English. Check the [official download page](https://zimuai.top/#download) or the app for the current public version.

## Release notes

[CHANGELOG.en.md](CHANGELOG.en.md) records public releases starting at **1.4.1** (earlier 1.0–1.3.x were pre-commercial). **1.4.1** includes:

- Sparkle + JSON in-app updates; Dodo Payments licensing (up to 2 Macs, 3 trial uses per tool).
- Full cleanup, app management, startup and process tooling.
- Fixes legacy in-app install failures; unified shipping name Ant Clean.app.

This repository does not contain source code or installers. See the [website download section](https://zimuai.top/#download) for the current public release.

## Download and install

Current public release: **v1.4.1 (build 16)** — **first public commercial release**. The [website](https://zimuai.top/#download) offers the **current public** installer ([latest-arm64.dmg](https://zimuai.top/download/Ant-Clean-Mac-latest-arm64.dmg)); **older builds** (1.0–1.4.0, etc.) are no longer available. Installed clients can use in-app **Check for Updates** (Sparkle, [appcast.xml](https://zimuai.top/download/appcast.xml)) for incremental updates.

- **New customers**: download from the website, or follow Dodo checkout email instructions after purchase.
- **Internal beta (1.3.x, etc.)**: use **Check for Updates** in Ant Clean, or install the current website build over your existing copy.
- **Checksum**: see the 1.4.1 line in [SHA256SUMS](https://zimuai.top/download/SHA256SUMS) (`Ant-Clean-Mac-1.4.1-arm64.dmg`).

Builds are **Developer ID Application signed**, use Hardened Runtime and a secure timestamp, and are **Apple notarized**. Signing and notarization do not guarantee that software has no defects.

After you obtain a DMG: open it, drag **Ant Clean.app** to **Applications**, and launch from Applications. Start by reviewing status, choosing a scan scope and checking results.

SHA256 (1.4.1): `806f47d365244d153ad3120c194ef3b21e20128f1fd35598e1ad1c8a60f38ccd`

## First use and permissions

- Choose Chinese or English and adjust the monitoring interval in Settings.
- Selected scans and cleanup run locally. Each tool includes **3 free trial uses** before purchase; activate a license in the app after checkout. Licenses are sold via [Dodo Payments](https://zimuai.top/#pricing) as a one-time purchase (**$18.88 USD**), valid on up to **2 Macs**, with free feature updates included. Website download and checkout open or close together.
- macOS restricts access to some locations. Grant only permissions whose purpose you understand. Incomplete access can produce incomplete results; it does not prove files are absent.
- System-level startup changes may show a macOS administrator prompt. Review the action first and never include administrator passwords in feedback.

## Before cleaning

**Back up important data and review selected items.** Deletion behavior differs by feature: some file operations try the Trash first but may delete directly if that fails. App uninstallation, some junk-cleaning operations and system-level startup-item removal may also delete directly. Do not assume everything can be recovered from the Trash.

Related files can be shared by other apps. Browser data, attachments and development files may still be valuable. Ending processes can lose unsaved work, and startup changes can affect services. Use the tools only on devices and data you are authorized to manage.

## FAQ

**How do I buy it? Is there a subscription?**  
Purchase a one-time license on the [pricing page](https://zimuai.top/#pricing) through **Dodo Payments** (**$18.88 USD**). There is **no auto-renewal**. Activate in the app after payment; one license covers up to **2 Macs** and includes free feature updates. Each tool offers **3 trial uses** before purchase. If the site shows checkout as temporarily closed, follow the on-page notice.

**Does it need an internet connection?**  
Local scanning, cleanup, monitoring and built-in legal reading do not require a constant connection. Checkout, license activation, update checks, website/GitHub links and feedback need network access. macOS may also perform its own security checks.

**Why can some files or startup items not be handled?**  
System protection, access permissions, files in use or administrator authorization may limit actions. Review their purpose and permissions; do not lower system security just to clean files.

**Does uninstalling remove every leftover?**  
It finds recognizable related files, but cannot guarantee every location is covered. Be careful with shared data.

**Where are the privacy policy and terms?**  
Read the [privacy policy](https://zimuai.top/privacy/) and [terms of use](https://zimuai.top/terms/). Settings also includes full offline Chinese and English documents. The website has access logs and a language preference, and historical services have separate data-handling boundaries; see the policy for details.

## Feedback

Use [GitHub Issues](https://github.com/Barsminto/ant-clean-mac/issues) and include the app version, macOS version, chip model, reproduction steps, expected and actual behavior, and only necessary **redacted** screenshots.

Do not post personal files, usernames/private paths, tokens, license keys, full logs or passwords publicly. For privacy requests, first send only a non-sensitive contact request to arrange an appropriate channel.

## Buy a license

- **Price**: **$18.88 USD**, one-time purchase ([pricing](https://zimuai.top/#pricing))
- **Coverage**: up to 2 Macs; free feature updates included
- **Trial**: 3 uses per tool before purchase
- **Checkout**: Dodo Payments; activate in the app after payment
- **Status**: current public build is on the website; checkout is on the [pricing page](https://zimuai.top/#pricing)

See [website release notes](https://zimuai.top/releases.html) and this repo’s [CHANGELOG.en.md](CHANGELOG.en.md) for version history. Stars, shares and [GitHub Issues](https://github.com/Barsminto/ant-clean-mac/issues) are always welcome.

## About this repository

This repository is for **feedback and product information**, **not client source code**. Downloads and checkout live on the [website](https://zimuai.top/). The app is closed-source; a paid license does not mean open source and does not grant redistribution or commercial rights that have not been expressly licensed.

© 2026 Ant Clean Mac. All rights reserved.