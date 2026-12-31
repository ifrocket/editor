<div align="center">

<img src="img/icon.png" width="96" alt="ifrocket.editor">

# ifrocket.editor

**A tiny, very fast text and code editor for Windows. Soft pink, light on its feet, and ready before you blink.**

[![Download](https://img.shields.io/github/v/release/ifrocket/editor?include_prereleases&label=download&color=ee207b&style=flat-square)](https://github.com/ifrocket/editor/releases/latest)
![Windows 10 / 11](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0e0a5a?style=flat-square)
![Portable](https://img.shields.io/badge/portable-one%20EXE-7c3aed?style=flat-square)
![Freeware](https://img.shields.io/badge/license-freeware-146c43?style=flat-square)

⬇️ [**Download**](https://github.com/ifrocket/editor/releases/latest) · 📝 [Release notes](https://github.com/ifrocket/editor/releases) · 🌐 [ifrocket.com](https://ifrocket.com)

<img src="img/light-main.png" alt="ifrocket.editor with a folder open, PHP on the left and JSON with its tree preview on the right">

</div>

---

## ✨ Why another editor?

Because opening a file should feel instant. ifrocket.editor draws its first frame in about **75 ms**, weighs around **5 MB** as a single self-contained EXE (31 languages, bundled coding fonts and 22 bespoke file icons packed inside, zero external DLLs), and needs no installer, no runtime and no browser engine. It started life as the code editor inside [ifrocket.launchpad](https://github.com/ifrocket/launchpad), people loved how it looked, so it grew into an editor of its own.

- 🚀 **Opens when you click.** Native code, Scintilla inside, no Electron, no .NET, no WebView.
- 🎀 **Looks sweet.** A soft white and pink theme, a matching dark theme, rounded menus and dialogs, its own title bar.
- 🧳 **Portable.** One EXE. Settings live in a `data` folder beside it. Nothing is written to the registry unless you ask.
- 💸 **Free.** Freeware, no ads, no account.

---

## 🚀 Quick start

1. Download `ifrocket.editor.exe` (or the portable `.zip`) from [Releases](https://github.com/ifrocket/editor/releases/latest).
2. Put it in its own folder, for example `C:\Tools\ifrocket.editor\`, and run it.
3. On first start a small welcome card offers a **Start menu entry**, a **desktop shortcut** and **"Open with ifrocket.editor"** in the Explorer right-click menu. Pick what you like, you can change it later in **Settings → Windows**. To pin the editor to Start, right-click it in **All apps** and choose **Pin to Start**. To open a file type with it by default, turn on **Show in "Open with"** there and press **Default app → Choose**: Windows asks you to pick the types yourself.

> 🛡️ Windows SmartScreen may warn you the first time because the app is not code-signed yet: choose **More info → Run anyway**.

**Requirements:** Windows 10 or 11, 64-bit. Nothing else.

---

## 🍬 Features

### 📑 Tabs, panes and sessions

- Tabs with pinning, renaming in place and **Ctrl+Shift+T** to bring back closed ones.
- **Split view:** drag a tab to the side of the editor for up to three panes, resize them by dragging the line between.
- **Your session comes back**, unsaved text included. Closing never nags you.
- Single window: files opened from Explorer join the editor that is already running.

### 🔍 Compare

<img src="img/light-compare.png" alt="Two versions of a JSON file compared side by side">

- Compare two tabs, or a tab with the clipboard, side by side with synced scrolling.
- Changed words are highlighted, missing lines are padded so both sides stay aligned.
- Both sides stay editable. Click the little arrow next to a change to copy it across. **F7 / Shift+F7** jump between changes.
- **Local history:** every save keeps a version (**Alt+Shift+H**), compare with it or restore it.

### 🗂️ Folders and search

- Open a folder (**Ctrl+Shift+O**) for a file tree on the left, **Ctrl+B** tucks it away.
- Search file names (**Ctrl+Shift+N**) or inside files (**Ctrl+Shift+F**) in the background, respecting `.gitignore`.
- **Command palette** (**Ctrl+Shift+P**, or tap **Shift** twice) and **Go to file** (**Ctrl+E**).
- A **Terminal** button opens Windows Terminal (or PowerShell) right in that folder.

### ⌨️ Editing that feels right

- **Context-aware code completion (`Ctrl+Space`):** auto-suggestions across PHP, HTML, CSS, JavaScript/TypeScript, SQL, Python and more—combining language dictionaries with identifiers from your open file, open tabs and open folder, plus auto-closing HTML/XML tags.
- **Built-in error checking:** flags invalid JSON, mismatched or unclosed brackets, and mismatched/unclosed HTML and XML tags as you edit—with highlighted error spans, hover detail cards and a clickable counter in the status bar.
- Find and replace with regular expressions, match case and whole word.
- **Column selection** with the middle mouse button (like PhpStorm), Alt+drag or Alt+Shift+arrows.
- Multiple cursors (**Alt+J**, **Ctrl+Shift+L**), duplicate line (**Ctrl+D**), move lines, sort, remove duplicates, trim spaces.
- Toggle comments (**Ctrl+/**), bookmarks (**Ctrl+F2**, **F8**), smart brackets and quotes, auto indent.
- **Transform:** Base64, URL and HTML entities, camelCase / snake_case / kebab-case, MD5, SHA-256, UUID, date and time.
- Format JSON and XML with **Shift+Alt+F**.
- Syntax highlighting for **31 languages**—including PHP (inside HTML), HTML, CSS, JS/TS, JSON, SQL, Python, C/C++, C#, Java, Go, Kotlin, Swift, Rust, XML/SVG, Markdown, YAML, TOML, PowerShell and Bash—plus bespoke file icons for registered file types.

### 🎨 Easy on the eyes

<img src="img/dark-main.png" alt="Dark theme with CSS color swatches">

- Light and dark themes, or follow Windows. Eight soft editor backgrounds for each.
- Colors in your code (`#ee207b`, `rgb()`, `hsl()`) show a little swatch of themselves.
- **Ctrl+mouse wheel** zooms, **Ctrl+0** resets. Font, size, style and line height are yours to pick, with four coding fonts built in.
- Minimap, change bars beside the line numbers, foldable blocks.

### 🖼️ Previews and pictures

- **JSON, SVG and Markdown preview** on the right, updated as you type (**Ctrl+Shift+V**). Broken JSON points you to the exact spot. The Markdown page shows headings, lists, tasks, tables, quotes and code, and its links work.
- Images (PNG, JPG, GIF, WebP, ICO, BMP, TIFF) open in their own tab: zoom around the cursor, drag to pan, fit or 1:1.

### 🧰 And the little things

- Detects UTF-8, UTF-8 BOM, UTF-16 and Windows-1254, CRLF or LF, and converts between them.
- Notices files changed on disk and reloads them quietly when you have no unsaved edits.
- Prints with colors, line numbers and page headers (**Ctrl+P**).
- Interface in **6 languages:** **English**, **Türkçe**, **Français**, **Deutsch**, **Русский** and **Español**.

<div align="center">
<img src="img/light-settings.png" alt="The settings window">
</div>

---

## 🔄 Updating

ifrocket.editor looks for a new release each time it starts and installs it quietly in the background. A pink **"ready · Restart"** pill appears in the status bar: click it, or just open the editor next time. The download is checked against its SHA-256 before it replaces anything. Prefer to do it yourself? Turn off **Settings → Privacy → Update automatically**: the pill then offers the new version, and one click installs it and restarts. **About** does the same: one click checks, installs and restarts.

To update by hand, close the editor, replace the old `ifrocket.editor.exe` with the new one and start it again. Your settings, session and history stay in the `data` folder beside the EXE.

## 🧹 Removing

**Settings → Windows → Uninstall** removes the right-click menu entries, settings, session and local history, then the EXE itself. Your own files are never touched.

## 🔒 Privacy

If you allow it (you are asked on first start, and it can be turned off any time in **Settings → Privacy**), the editor sends **one** anonymous note after its first start: app version, a random install ID, Windows version, architecture and interface language. No file names, no contents, no personal data. Details are in [LICENSE](LICENSE), section 8.

---

## 💌 Links and license

- **Releases and changelog:** [github.com/ifrocket/editor/releases](https://github.com/ifrocket/editor/releases)
- **Sibling app:** [ifrocket.launchpad](https://github.com/ifrocket/launchpad), a portable local web server for Windows
- **License:** Freeware, free to use and share, not for sale. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

<div align="center">

Made with 💖 by **ifrocket** · [ifrocket.com](https://ifrocket.com)

</div>
