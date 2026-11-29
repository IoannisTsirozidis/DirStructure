# DirStructure

Right-click any folder in Windows and instantly get its folder tree in a clean window, ready to copy and paste.

```
notes/
├── archive/
│   ├── 2024/
│   │   ├── january.md
│   │   └── february.md
│   └── 2025/
│       └── ideas.md
├── images/
│   ├── diagram.png
│   └── logo.svg
└── README.md
```

> **Note:** the images below are illustrative mockups. Replace the files in `screenshots/` with real screenshots from your PC if you want the README to match your system exactly.

## Install

1. Download **`DirStructure.exe`**.
2. Double-click it and press **Yes** on the "Install DirStructure?" prompt.

That's it. No admin rights and no Python needed. Windows SmartScreen may warn about an unsigned app: click **More info → Run anyway**.

## How to use

### 1. Right-click a folder (or the empty space inside an open folder)

On Windows 11, click **Show more options** (or press `Shift+F10`).

![Right-click a folder](screenshots/01-right-click-folder.png)

### 2. Choose "Open with DirStructure"

![Open with DirStructure](screenshots/02-open-with-dirstructure.png)

### 3. Copy the tree

The window shows the full structure of the folder. Adjust it with the toggles, then press **Copy** and paste it wherever you like (chat, docs, README, issue tracker).

![DirStructure window](screenshots/03-dirstructure-gui.png)

| Option | What it does |
|---|---|
| **Open folder…** | Pick a different folder without leaving the app |
| **Include files** | Show only folders, or folders and files |
| **Skip .git / node_modules** | Hide noisy folders such as `.git`, `node_modules`, `__pycache__`, `.venv` |
| **Tree lines** | Switch between `├──` connectors and plain indentation |
| **Max depth** | Limit how many levels deep the tree goes |
| **Copy** | Copy the tree to the clipboard |

## Uninstall

**Settings → Apps → Installed apps → DirStructure → Uninstall.**
This removes the program, the right-click entry and the Start Menu shortcut.

## Build from source

Requires Python 3.9+ on Windows.

```
build.bat
```

This installs `customtkinter` and `pyinstaller` and produces a single file: `dist\DirStructure.exe`. Keep `dirstructure.py`, `icon.ico` and `build.bat` in the same folder.

## Files

| File | Purpose |
|---|---|
| `dirstructure.py` | The app and its built-in installer |
| `icon.ico` | App icon |
| `build.bat` | One-click build script |
| `screenshots/` | Images used in this README |
