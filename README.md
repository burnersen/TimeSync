# TimeSync

Keeps your Windows clock accurate, and tells you in plain words what is wrong
when it isn't.

TimeSync asks several time servers at once, takes the median, ignores
outliers and only sets the clock when the servers agree. A small background
service keeps it that way: after Windows starts, every hour, after waking
from sleep and after a network change. The window shows your PC's time next
to the actual time and explains the usual suspects: dual boot with Linux, a
wrong time zone, automatic daylight saving time switched off, a weak CMOS
battery, a company network that blocks the time port.

[![Windows x64 / ARM64](https://img.shields.io/badge/Windows-10%2F11%20x64%20%7C%20ARM64-0078D6?logo=windows)](#whats-in-the-box)
[![Built with Wails](https://img.shields.io/badge/Built%20with-Wails%20v2-DF0000)](MANUAL.md#building)
[![Written in Go](https://img.shields.io/badge/Made%20with-Go-00ADD8?logo=go)](MANUAL.md#building)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue)](#license)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/burnersen)

**[⬇️ Download the latest release](https://github.com/burnersen/TimeSync/releases/latest)** · **[🌐 Website](https://tech.burnersen.de/en/tools/timesync-en/)** · **[🔏 Code signing policy](CODE_SIGNING.md)** · **[☕ Buy me a coffee](https://ko-fi.com/burnersen)**

<sub>🇩🇪 Auf Deutsch: [tech.burnersen.de/tools/timesync](https://tech.burnersen.de/tools/timesync/)</sub>

> 💜 **Using TimeSync and happy with it?** A ⭐ on GitHub is the easiest way to let me know,
> and it does more than you'd think: stars are how small projects like this one qualify for
> free code signing, which makes the Windows warning go away for everyone. Or
> [tell me what you use it for](https://github.com/burnersen/TimeSync/issues/new), I read every message.
> Thanks for being here!

<p>
  <img src="docs/screenshot-overview.png" width="32%" alt="Overview: PC time next to the actual time, the offset and the background service status">
  <img src="docs/screenshot-dualboot.png" width="32%" alt="A note explaining a one hour difference caused by dual boot with Linux">
  <img src="docs/screenshot-settings.png" width="32%" alt="Settings: time servers, interval and when to synchronize">
</p>

The window speaks German and English and follows the Windows light or dark
theme. What changed in version 2.0: [CHANGELOG.md](CHANGELOG.md).

> ⚠️ **Before you start:** TimeSync is free hobby software without any warranty, and you use it at your own risk. It changes the Windows clock and the Windows Time service. Details in the disclaimer at the end.

## What's in the box

| File | What it is |
| ---- | ---------- |
| `TimeSync.exe` | The window. Runs as a normal user; asks for administrator rights (UAC) only when needed. |
| `ntp-sync.exe` | Command line tool and Windows service. Every command line of version 1.x still works. |

Requirements: Windows 10 or 11, x64 or ARM64. The window uses the Microsoft
Edge WebView2 runtime, which is part of current Windows.

## Install

* **Installer (recommended):** download `TimeSync-<version>-setup-x64.exe`
  (or `-arm64`) from the [latest release](https://github.com/burnersen/TimeSync/releases/latest)
  and run it. Leave "keep the clock in sync in the background" ticked.
* **Portable:** download the `.zip`, unpack it anywhere and start
  `TimeSync.exe`. Setting up the background service copies `ntp-sync.exe`
  to `C:\Program Files\TimeSync`, where only administrators can change it.
  To keep the window's preferences next to the program, create an empty
  file `portable.txt` beside `TimeSync.exe`.
* **winget / Scoop:** coming soon (manifests are in [`packaging/`](packaging/)).

> **Windows SmartScreen** may warn because the files are not yet digitally
> signed. Choose "More info" → "Run anyway". The source code is all here,
> and every release is built by GitHub Actions from this repository.
> Free code signing through the SignPath Foundation is planned as soon as
> TimeSync is known well enough to qualify; see the [code signing policy](CODE_SIGNING.md).

## 📖 More

**[Full guide](MANUAL.md):** how TimeSync decides which time is right, the background service and Windows Time, company computers, dual boot with Linux, command line and exit codes, all settings, privacy, uninstalling and building from source.

## ☕ Support

TimeSync is free and made in my spare time. If it helped you, a ⭐ or a [coffee on Ko-fi](https://ko-fi.com/burnersen) is very welcome, but completely optional.

## ⚠️ Disclaimer

TimeSync is free hobby software, provided "as is", without any warranty, at your own risk. It changes the Windows clock and the Windows Time service; on a company or domain PC, ask your administrator first. As far as the law allows, the author is not liable for any damages or data loss. See the [license](LICENSE).

## License

[MIT](LICENSE). Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
Code signing policy: [CODE_SIGNING.md](CODE_SIGNING.md).
