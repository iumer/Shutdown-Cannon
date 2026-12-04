<div align="center">

# 💥 Shutdown Cannon

**Schedule your Mac's shutdown by firing a cannon.**
Hold to charge, release to launch, and the countdown starts.

![macOS 15.3+](https://img.shields.io/badge/macOS-15.3%2B-black?logo=apple)
![Swift](https://img.shields.io/badge/Swift-SwiftUI-F05138?logo=swift&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

---

## About

I made this for a friend who often leaves big downloads running at the office and wanted the Mac to shut down on its own afterwards. It was also my first try at building a Mac app with AI (Cursor).

## Features

- **Hold-to-charge cannon**: the longer you charge, the longer the shutdown delay
- Runs the real macOS `shutdown` command (asks for your admin password)
- Countdown in the menu bar, and you can cancel at any time

## Getting started

Requirements: macOS 15.3+, Xcode 16+.

```bash
git clone https://github.com/iumer/Shutdown-Cannon.git
open Shutdown-Cannon/ShutdownTimer.xcodeproj
```

1. In Xcode, select the **ShutdownTimer** target → **Signing & Capabilities** and pick your own team.
2. Press **Run** (⌘R).

## Project structure

```
Shutdown-Cannon/
├── ShutdownTimer.xcodeproj
├── ShutdownTimer/            # App source
│   ├── ShutdownTimerApp.swift   # App entry point, menu-bar countdown and shutdown command
│   ├── ContentView.swift        # Cannon UI, charge/launch logic and countdown
│   └── Assets.xcassets
├── ShutdownTimerTests/       # Unit tests
└── ShutdownTimerUITests/     # UI tests
```

## Status

A fun side project, so expect rough edges. Issues and pull requests are welcome.

## License

[MIT](LICENSE) © 2026 iUmer Farooq

---

<div align="center">Built by <a href="https://github.com/iumer">iUmer Farooq</a></div>
