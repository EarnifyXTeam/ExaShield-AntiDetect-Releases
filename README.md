<div align="center">

# ExaShield Anti-Detect Browser

**Isolated Multi-Profile Browser Suite • Multi-OS Fingerprint Shield • Live Proxy Geo-IP Sync • Window Synchronizer**

[![Latest Release](https://img.shields.io/github/v/release/EarnifyXTeam/ExaShield-AntiDetect-Releases?label=Latest%20Release&style=for-the-badge&color=6366F1)](https://github.com/EarnifyXTeam/ExaShield-AntiDetect-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0EA5E9?style=for-the-badge)](https://github.com/EarnifyXTeam/ExaShield-AntiDetect-Releases/releases)
[![Telegram](https://img.shields.io/badge/Telegram-Community-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/EarnifyXAutomationIN)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Channel-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://whatsapp.com/channel/0029VbD422MGOj9lYSbcc72c)

</div>

---

## Overview

**ExaShield Anti-Detect Browser** is a Windows desktop multi-profile browser manager designed for isolated account workflows, fingerprint protection, proxy automation, and synchronized multi-window browsing.

This repository hosts **official binary releases, OTA auto-updates, feature documentation, and changelogs** for ExaShield Browser.

---

## Core Features

### 1. 100% Isolated Multi-Profile Management
- **Single & Bulk Profile Creation**: Create individual profiles or generate **1–500 isolated profiles** in the background with custom prefixes, target OS selection, and startup URLs.
- **Complete Data Sandboxing**: Each profile stores its own isolated cookies, cache, `LocalStorage`, extensions, and `fingerprint.json` inside `Profiles/`.
- **Organization & Recovery**: Filter by status (`All`, `Checked`, `Running`), custom tags (`FB`, `TikTok`, `Warmup`, etc.), search by name/URL/note, **Clone** profiles (with full data or fresh fingerprint), export/import **`.zip` backups**, and restore deleted profiles from the built-in **Recycle Bin**.

### 2. Multi-OS Anti-Detect Fingerprint Shield
- **3 OS Identities**: **Windows** (`Win32` / Direct3D11), **macOS** (`MacIntel` / Apple Silicon Metal), and **Android** (`Linux armv8l` / Adreno & Mali + Touch Emulation) or `RandomMix`.
- **Pre-Load CDP Injection**: Applies spoofing via Chrome DevTools Protocol (`Page.addScriptToEvaluateOnNewDocument` + Emulation overrides) before the first page loads, including iframes and workers.
- **Protected Surfaces**:
  - `User-Agent`, `navigator.userAgentData` (Client Hints), `platform`, `maxTouchPoints`, `navigator.webdriver = false`
  - Deterministic **Canvas & OffscreenCanvas** pixel noise
  - **WebGL** Vendor/Renderer spoofing + `readPixels` noise
  - **AudioContext** (`getChannelData`, `copyFromChannel`, `AnalyserNode`) noise
  - **ClientRects** micro-jitter, isolated **MediaDevices** IDs, **Battery**, and **Network Connection** spoofing
  - CDP **Timezone & Locale** overrides + **WebRTC** `disable_non_proxied_udp` leak protection
- **Unique Fingerprint Registry**: Tracks issued seeds and hardware signatures in `used_fingerprints.json` to prevent collisions.

### 3. Global Timezones & Real-Time Clock
- **80+ Global IANA Timezones** sorted by UTC offset with live local time display (`UTC+05:30 • 02:10 PM • Asia/Kolkata`).
- **System Real-Time Snap**: 1-click button to sync with your machine's live timezone.
- **Automatic Proxy Timezone Sync**: Selecting or pasting a proxy automatically updates the profile timezone and locale when Geo-Match is enabled.

### 4. Smart Proxy Manager & Fail-Closed Local Bridge
- **Protocols**: Supports `HTTP`, `HTTPS`, `SOCKS4`, and `SOCKS5` (including authenticated proxies via a built-in fail-closed `LocalProxyRelay` bridge—no browser auth popups).
- **Proxy Groups & Live Checks**: Organize proxies into pools, auto-test latency (`LIVE`, `Fast <800ms`, `DIE`) and Geo-IP on add, remove dead proxies, and bulk-assign fastest live proxies.

### 5. Isolated Portable Browsers (`Browsers/` Folder)
Keep browser engines completely separate from your personal system Chrome/Edge:
- **1-Click Portable Chrome for Testing**: Download official Win64 Chrome for Testing directly into `Browsers\ChromeForTesting\` from **System Settings → Browser Engine** (100% compatible with extensions & Web Store).
- **Multi-Engine Support**: Auto-detects portable builds in `Browsers\Chromium\`, `Browsers\Chrome\`, `Browsers\Edge\`, `Browsers\Brave\`, `Browsers\CentBrowser\`, and `Browsers\ixBrowser\`.

### 6. Extension & Cookie Manager
- **Extensions**: Import from unpacked folders, `.zip` / `.crx` packages, or directly by **Chrome Web Store URL / 32-char ID**—assign globally across all profiles or per-profile.
- **Cookies & Session Shift**: Import/paste/export in **JSON** (Cookie-Editor / EditThisCookie), **Netscape `.txt`**, or raw header format (`name=value;`), with live CDP injection for running browsers and pre-load queuing for closed profiles.

### 7. Window Tiler & Master Window Synchronizer
- **Smart Screen Layouts**: Multi-monitor support with `AutoGrid`, `TwoColumns`, `ThreeColumns`, `FourColumns`, `ColumnsOnly`, `RowsOnly`, and `Cascade` arrangements plus custom gaps and 1-click **Re-Tile**.
- **Real-Time Synchronizer**: Mirror mouse clicks, keyboard typing, scrolling, URL navigation, and reloads across all running browser windows.

### 8. Operations Dashboard, Insights & Localization
- **Analytics & Logs**: Time-filtered Operations Dashboard, Fleet Insights charts, proxy health breakdowns, and a live activity log.
- **Themes & Languages**: Dark & Light modes + UI localization in **English, Hindi (हिन्दी), Urdu (اردو), Vietnamese, Chinese, and Japanese**.

---

## Quick Start & Installation

1. Go to the [**Releases**](https://github.com/EarnifyXTeam/ExaShield-AntiDetect-Releases/releases/latest) page and download **`ExaShieldBrowser.exe`**.
2. Place `ExaShieldBrowser.exe` inside a dedicated folder (for example, `D:\ExaShieldBrowser\`).
3. Run `ExaShieldBrowser.exe` — it will automatically create `Profiles\`, `Browsers\`, `Extensions\`, and `settings.json`.
4. Open **System Settings → Browser Engine** and click **`⬇ Download Portable Chrome for Testing`** for full extension & anti-detect isolation without touching your main browser.

---

## Built-In Auto-Updater

ExaShield Browser checks `EarnifyXTeam/ExaShield-AntiDetect-Releases` on startup (configurable in **System Settings → About & Updates**). When a newer version is published:
1. An **`⬆ Update`** badge appears in the top header.
2. Clicking **Download & Install Now** downloads the latest `ExaShieldBrowser.exe`, replaces the executable cleanly, and relaunches automatically.

---

## Community & Support

- **Telegram Channel**: [t.me/EarnifyXAutomationIN](https://t.me/EarnifyXAutomationIN)
- **WhatsApp Channel**: [Join WhatsApp Channel](https://whatsapp.com/channel/0029VbD422MGOj9lYSbcc72c)
- **Bug Reports & Feature Requests**: [Open an Issue](https://github.com/EarnifyXTeam/ExaShield-AntiDetect-Releases/issues)
