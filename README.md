# vbMD

Fast, standalone Windows Markdown viewer and live split-editor.

vbMD (`vbmd.exe`) is a lightweight, zero-dependency native Windows desktop application for reading local `.md` / `.markdown` files, editing Markdown side-by-side with live HTML preview, and loading Markdown directly from URLs (with automatic GitHub, GitLab, and Gist raw URL conversion).

![vbMD Screenshot](screenshots/vbmd-main.png)

## Download

Get the latest portable release (`VbMD.zip`):
- **[Download Latest Release](https://github.com/Lewis-Miller/vbMD/releases/latest)**

## Features

- **Zero-dependency portable executable:** Runs cleanly from a single extracted folder (`vbmd.exe`, `vbmd.exe.manifest`, `help.txt`) with no runtimes or installers required.
- **Multi-tabbed workspace:** Open multiple documents in tabs (`Ctrl+W` or middle-click or `X` button to close, double-click tab to toggle Split mode).
- **Three view modes:**
  - **Preview Only:** Collapsible Table of Contents sidebar + rendered HTML preview.
  - **Split Edit + Preview:** Live side-by-side Markdown editor and synchronized preview.
  - **Editor Only:** Full-window distraction-free Markdown editor.
- **Online Markdown support:** Paste any `http://` or `https://` URL (`Ctrl+O`). Standard GitHub `/blob/`, GitLab `/-/blob/`, and Gist URLs are automatically rewritten to fetch raw Markdown.
- **Custom Theme Editor:** Includes 4 built-in presets (`Dark`, `Light`, `Midnight Blue`, `Sepia Paper`) plus live customization of 15 color roles, fonts, width, and custom CSS.
- **Per-user `.md` / `.markdown` file association:** Register cleanly under your user account from **Options** or **Tools**, with single-instance tab forwarding when opening files from Explorer and multi-file drag-and-drop.
- **Non-intrusive disk watcher & Auto-Save:** Watches open local files for external changes and shows a Geany-style top banner (**Reload** / **Ignore**) without interrupting your reading, plus save-time conflict resolution and configurable Auto-Save intervals.
- **Export & Print:** Export standalone styled HTML (`Ctrl+E`), Find (`Ctrl+F` / `F3`), Zoom, and Print / Print Preview (`Ctrl+P`).

## Quick Install & File Association

1. Download `VbMD.zip` from **[Releases](https://github.com/Lewis-Miller/vbMD/releases/latest)**.
2. Extract `vbmd.exe`, `vbmd.exe.manifest`, and `help.txt` together into a permanent, user-writable folder (for example `C:\Tools\vbMD\`).
   - Keep `vbmd.exe.manifest` next to `vbmd.exe` for modern Windows visual styles.
   - Because `vbmd.exe` is unsigned, Windows SmartScreen may show **More info -> Run anyway** on first launch.
3. To make `.md` files open in vbMD when double-clicked:
   - Open **View -> Options...** (or **Tools -> Associate .md Files**) and click **Associate .md Files**.
   - On Windows 10 / 11, if another app currently owns `.md`, click **Yes** when prompted to pick **vbMD** in Windows Default Apps.

See [help.txt](help.txt) for full usage instructions and keyboard shortcuts.

## Checksums (v1.0.2)

Verify downloads with PowerShell (`Get-FileHash <file> -Algorithm SHA256`):

| File | SHA-256 |
| --- | --- |
| `VbMD.zip` | `3A7FE85CE1ED99F01BF5F78272B83E7BEFDECAAD374783C174FFAB0BB6491C76` |
| `vbmd.exe` | `86D655638DAACB7DF934F300AF37A0F93626C2011E1F2F4D8C4E7AEAC16FFCBF` |

## Support & License

- Questions, feedback, or bug reports: [dethbomb@hotmail.com](mailto:dethbomb@hotmail.com) or [GitHub Issues](https://github.com/Lewis-Miller/vbMD/issues)
- Licensed as freeware under [LICENSE.txt](LICENSE.txt) (free to use; may not be sold, rebranded, or repackaged).
