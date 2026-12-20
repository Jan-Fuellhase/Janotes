# Janotes

**A calm, fast, local-first desktop notepad** built with **Tauri v2** and vanilla web technologies.

![Janotes desktop app](assets/screenshot.png)

## Downloads

Get the latest Windows and Linux installers from the **[Releases page](https://github.com/Jan-Fuellhase/Janotes/releases/latest)**:

| Platform | File | How to Install |
| :--- | :--- | :--- |
| **Windows (10/11)** | `.msi` or `.exe` | Run the installer. |
| **Ubuntu / Kubuntu / Debian** | `.deb` | `sudo apt install ./Janotes_*.deb` *(recommended)* |
| **Fedora / RHEL / openSUSE** | `.rpm` | `sudo dnf install ./Janotes_*.rpm` |
| **Linux (Universal)** | `.AppImage` | `chmod +x Janotes_*.AppImage && ./Janotes_*.AppImage` *(on Ubuntu/Kubuntu 24.04+, install `libfuse2t64` first)* |

> If you change nothing else, the `.deb` package is the smoothest option on Ubuntu/Kubuntu and integrates directly into your app menu.

---

## Features

- **Distraction-free 3-pane layout** with collapsible sidebars and an expand/focus view
- **Rich formatting toolbar** — headings, bold, italic, underline, strikethrough, checklists, bulleted & numbered lists, blockquotes, code, and dividers
- **Fast typing shortcuts** — type `[]` for checklists, `-` for bullets, `1.` for numbered lists, or `#` for headings
- **Interactive checklists & callouts** — clickable tasks with automatic strikethrough
- **Folder organization** — create and rename folders inline, or drag and drop notes directly onto folders
- **Pinning, instant search & Recently Deleted** recovery
- **Auto-save** with live word and character count
- **Light & dark theme toggle**
- **100% local-first** — no account, no cloud sync, no tracking

---

## Tech Stack & Build Setup

- **Frontend:** HTML, CSS, JavaScript (bundled and minified with **Vite**)
- **Desktop Shell:** **Tauri v2** (Rust backend using native OS webviews — WebView2 on Windows, WebKitGTK on Linux)
- **CI/CD:** Automated multi-platform builds via **GitHub Actions** (`ubuntu-22.04` glibc baseline for broad Linux compatibility + `windows-latest`)

---

## Why Is There No Source Code Here?

This repository only hosts releases and documentation. The source code is kept in a private repository, and all binaries are compiled automatically via GitHub Actions.

**For recruiters / hiring managers:** If you're reviewing this project for a role and would like a walkthrough of the code, architecture, or CI/CD setup, feel free to reach out via my [GitHub profile](https://github.com/Jan-Fuellhase).

---

## License

Copyright © 2026 Jan Füllhase. All rights reserved.  
Compiled binaries are provided free of charge for personal and evaluation use.
