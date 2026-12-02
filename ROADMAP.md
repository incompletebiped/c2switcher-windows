# 🗺️ Roadmap

| | Feature | Priority | Target | Progress |
|:-:|:--|:-:|:-:|:-:|
| ✅ | [Shipped](#-shipped) | — | v1.0–1.0.2 | 15/15 |

<sub>✅ Done · 🔨 In progress · 📋 Planned · 💭 Idea · 🚫 Not planned · Last updated: 2026-12-02</sub>

---

## ✅ Shipped

<details>
<summary>Show completed work</summary>

**Unreleased** · 2026-12-01
- [x] Cover image in the README

**v1.0.2** · 2026-10-06 · community fixes
- [x] Claude Code identified by install path, not a `claude` substring
- [x] Accounts with usage history can be removed
- [x] A broken state directory no longer breaks every command
- [x] Start with Windows registers the tray app, not a bare `python.exe`
- [x] First test suite: load balancing, process detection, auto-switch
- [x] Vendored c2switcher-mint copy dropped

**v1.0.1** · 2026-08-18
- [x] Tray, API and widget fixes after the first release

**v1.0.0** · 2026-04-16
- [x] Windows system tray app rewritten in PySide6, with light/dark themes and a single `c2switcher.exe` build
- [x] Multi-account management, auto-import of new logins, active account and session indicators
- [x] Usage tracking (5-hour, 7-day, Sonnet) with a 5-minute cache
- [x] Load balancing, session-safe switching and auto-switch at 95%+ usage
- [x] `c2claude` PowerShell wrapper and optional start with Windows
- [x] DPAPI credential encryption, account removal cleanup, secret scanning
- [x] Attribution for the original can1357/c2switcher project

</details>
