<p align="center">
  <img src="assets/sastrapad-icon.svg" alt="SastraPad Logo" width="96" height="96" />
</p>

<h1 align="center">SastraPad</h1>

<p align="center">
  <strong>A light, offline Windows editor for code, notes, tasks, snippets, and encrypted credentials.</strong><br />
  <em>Named after the Cambodian palm-leaf manuscripts (សាស្ត្រា) · Made by <strong>LyherIndustries</strong></em>
</p>

<p align="center">
  <img src="screenshots/sastrapad-v0.1.1.png" alt="SastraPad v0.1.1 Screenshot" width="90%" />
</p>

---

## Download (Windows 10 / 11 — x64)

Go to the **[Latest Release](https://github.com/LyherIndustries/SastraPad-releases/releases/latest)** and pick one:

| File | Type | Best For |
| :--- | :--- | :--- |
| **`SastraPad_0.2.0_x64-setup.exe`** *(recommended)* | Windows Installer | Easy install with Start Menu / Desktop shortcut & uninstaller |
| **`SastraPad_0.2.0_x64_en-US.msi`** | MSI Installer | IT / enterprise Windows Installer setup |
| **`SastraPad.exe`** | Portable Standalone | Run directly with no installation |

> **Note:** On first launch, Windows SmartScreen may show *"Windows protected your PC"* because the app is indie/unsigned. Click **More info → Run anyway**.

---

## Why SastraPad?

- **Fast & Lightweight:** Tiny installer (~2.6 MB), low RAM usage, shared editor view across all tabs.
- **100% Local & Offline:** No account required, no cloud sync, no tracking.
- **All-in-One Workspace:** Code editor, plain `.txt` / `.md` notes, Kanban task board, reusable snippets, PDF viewer, and an encrypted password vault in one window.
- **Cambodian-Friendly:** Built-in **Khmer (`ខ្មែរ`) & English** UI and reliable Khmer text search.
- **Calm Angkor Design:** **Angkor Glass (Light)**, **Angkor Night (Dark)**, **Follow Windows**, and **Lite mode** (turns off glass effects for older PCs).

---

## Key Features

### Editor & Files
- **GitHub Light & GitHub Dark** syntax highlighting (JS/TS, JSX/TSX, JSON, HTML/Svelte/XML, CSS, Markdown, Rust, Python, SQL)
- Multi-cursor editing (`Ctrl+D`), Find & Replace with regex (`Ctrl+F`), font zoom (`Ctrl + Mouse Wheel`, `Ctrl+` / `Ctrl-` / `Ctrl+0`)
- Drag & drop files directly from Windows Explorer into SastraPad
- Drag & drop files/folders inside the File Tree (just like VS Code)
- Right-click & `...` menu (**Open**, **Rename**, **Delete…**) with safe delete confirmation modal
- **Search all files (`Ctrl+Shift+F`)** with live Khmer & English results
- **Compare Changes on Disk** when an open file changes outside SastraPad
- Auto-recovery of unsaved drafts across restarts + **Close all tabs** confirmation queue

### Notes, Markdown & PDF
- Quick notes default to **`.txt`** (or type any extension like `.md`, `.py`, `.sql` for instant syntax highlighting)
- Press **`Ctrl+S`** to choose where to save using Windows **Save As**
- **Markdown Viewer:** `Edit` | `Split` | `View` (`Ctrl+Shift+V`) with live tables, checklists, code blocks, and Khmer text
- **PDF Viewer:** Opens `.pdf` files fast inside a tab with zoom, search, page navigation, and print

### Tasks, Snippets & Vault (Top Bar)
- **Tasks:** Drag-and-drop Kanban board (**Todo**, **Doing**, **Done**) with archive & undo
- **Snippets:** Save short code/commands to **Copy** or **Insert** later, with search, tags, and pinning
- **Credential Vault:** Encrypted per-project storage (**Argon2id** + **ChaCha20-Poly1305**) for API keys, database passwords, and tokens, with auto-lock and clipboard auto-clear
  - *Important: If you forget your master password, vault data cannot be recovered.*

### Built-in Updates & Bug Reports
- **Update Notifier:** Automatically checks this repository for new releases and shows a download pill when a newer version is available (also in **Settings → Updates → Check**).
- **Direct Bug Report:** Send bugs straight from **Settings → Report bug to Dev** or **`Ctrl+Shift+P`** without opening a browser.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+P` | Quick open file or note |
| `Ctrl+Shift+P` | Command palette |
| `Ctrl+Shift+F` | Search inside all files (Khmer & English) |
| `Ctrl+F` | Find / Replace in current file |
| `Ctrl+O` | Open file |
| `Ctrl+Shift+O` | Select folder |
| `Ctrl+N` / `Ctrl+Shift+N` | New tab / New note |
| `Ctrl+S` | Save / Save As |
| `Ctrl+W` | Close tab |
| `Ctrl+Shift+V` | Toggle Markdown preview (`Edit` / `Split` / `View`) |
| `Ctrl+D` | Select next occurrence (multi-cursor) |
| `Ctrl + Wheel` / `Ctrl+` / `Ctrl-` / `Ctrl+0` | Zoom font in / out / reset |
| `Ctrl+B` | Toggle left sidebar |

---

## Where Your Data Is Stored

| Data | Location |
| :--- | :--- |
| Code, notes & PDFs | Your chosen folders on your PC |
| Tasks, snippets, settings, recent folders & unsaved drafts | Local SQLite database (`sastrapad.db`) in app data |
| Encrypted credentials | Local encrypted file (`vault.enc`) in app data |

---

## System Requirements
- **Windows 10 (1803+) or Windows 11** (64-bit)
- **WebView2 Runtime** (already included on Windows 11 and updated Windows 10)

---

## Support & Credits
- **Made by:** **LyherIndustries** © 2026
- **Report a bug or send feedback:** Use **Settings → Report bug to Dev** inside the app, or message on Telegram: **https://t.me/honglyher**
