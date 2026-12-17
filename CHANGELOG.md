# Changelog

All notable releases and updates for **ExaShield Anti-Detect Browser** are documented in this file.

---

## [1.4.0] - 2026-12-17

### Added
- **80+ Global IANA Timezones & Live Clock**: Expanded timezone presets with UTC offsets, real-time current local time display, a live ticking clock in Profile modals, and a 1-click **System Real-Time** button.
- **Automatic Proxy Geo-IP & Latency Detection**: Automatically tests latency and detects Country, Exit IP, and Timezone when adding proxies in Proxy Manager or selecting/pasting proxies in New/Edit Profile dialogs.
- **Isolated Portable Browsers (`Browsers/`)**: Added dedicated portable engine folders (`ChromeForTesting`, `Chromium`, `Chrome`, `Edge`, `Brave`, `CentBrowser`, `ixBrowser`) plus a **1-Click Chrome for Testing Downloader** inside System Settings and Extensions.
- **Extension Launch Compatibility Guard**: Warns before launching profiles with extensions on system Chrome/Edge Stable (v137+) and offers 1-click switching or portable Chrome installation.

### Fixed
- **Chrome Web Store Import**: Updated CRX endpoint parameters (`prodversion=146.0.0.0`, `prod=chromecrx`, HTTP status & size validation) to prevent empty 204 responses.
- **Unpacked Extension Loading**: Automatically strips `_metadata` from extracted `.crx` packages and enables `extensions.ui.developer_mode` in profile `Preferences` so Web Store and unpacked extensions load cleanly.

### Changed
- Updated OTA auto-update repository target to `EarnifyXTeam/ExaShield-AntiDetect-Releases`.
