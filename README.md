<p align="center">
  <img src="public/logo.png" width="80" alt="Diffre logo" />
</p>

# Diffre

> Pronounced like *differ*

A fast, local file and folder diff tool — like Beyond Compare, built for the desktop.

---

## Screenshots

![Diffre screenshot](public/images/screenshot.png)

---

## Features

**File Diff**
- Side-by-side diff with full syntax highlighting (auto-detected language)
- Compare Word documents (`.doc` / `.docx`): text is extracted and shown read-only
  (including legacy variants: HTML-wrapped `.doc` and plain-text-renamed `.doc`)
- Navigate changes chunk by chunk (↑ Prev / ↓ Next)
- Edit both sides directly in the editor
- Copy to Left / Copy to Right — push individual chunks between sides
- Save left or right independently (⌘S / Ctrl+S respects which side is focused)
- Word Wrap and Ignore Whitespace toggles
- Unsaved changes warning when switching files or closing

**Folder Compare**
- Recursive directory diff powered by blake3 hashing — fast even on large trees
- Full tree on open: the complete tree appears immediately, content confirmed in the
  background (`?` until confirmed), with progress and a cancel action
- Tree view grouped by subdirectory, collapsible
- Status filter tabs: Modified / Left-only / Right-only / Same / All
- Filename search with auto-expand of matching parent nodes
- Drag-and-drop to open files or folders
- Refresh without losing the currently open file
- Copy path from right-click context menu
- Copy folder tree as ASCII text
- Swap left and right sides in one click

**Custom File Mapping**
- Pair files with different names across folders (e.g. `ch01.md` ↔ `first chapter.md`)
- Define extracting rules with Regex or JS scripts to match by canonical key
- Manual pairing via Pick Counterpart for one-off cases
- Paired files shown with ↔ icon in the directory tree

**Remote Compare (SFTP / FTP / FTPS)**
- Compare a local folder with a remote server — or two servers against each other
- Connection profiles for SFTP, FTP and FTPS (explicit TLS); passwords stay in the OS Keychain
- SFTP host-key confirmation on first use (TOFU); FTPS validates against built-in roots,
  with `DIFFRE_FTPS_ROOT_CERT` for private CAs / self-signed servers
- Same tree, status filters and content (blake3) compare as local folders — remote files
  are downloaded through a content cache; files over 10 MB are compared by size/date only
  (hover a tree row to see the hint), matching the local size cap
- Saving writes back to the server (atomic for SFTP; staging + rename for FTP/FTPS so a
  half-written file never replaces the original)
- Remote `.gitignore` files are fetched level by level (best-effort) and applied
  with full git precedence (deeper file wins, `!` negations included); custom glob
  patterns apply on both sides. Server-side `.ignore` / `.git/info/exclude` files
  are not fetched yet

**CLI**
- Open diffs directly from the terminal: `diffre file1 file2` or `diffre dir1 dir2`

**Configuration**
- Global settings + per-session overrides
- Font size, word wrap, whitespace ignore, show/hide same files and binary files
- Ignore rules: auto-reads `.gitignore` + custom glob patterns
- Settings changes trigger automatic re-scan

**Sessions**
- Automatically restores the last session on launch
- Recent sessions list on the Welcome screen

---

## Download

Go to the [Releases](../../releases) page and download the installer for your platform:

| Platform | File |
|----------|------|
| macOS (Apple Silicon / Intel) | `.dmg` |
| Windows | `.msi` or `.exe` |
| Linux | `.AppImage` or `.deb` |

---

## Feedback & Bug Reports

Found a bug, have a feature idea, or just want to share how you use Diffre?

**[Open an Issue](../../issues/new/choose)** — all feedback is welcome and helps shape the next release.

---

## System Requirements

- macOS 11+, Windows 10+, or a modern Linux distribution
- No runtime dependencies — fully self-contained

---

## License

Proprietary. Binaries are provided for personal use. Source code is not publicly available yet.
