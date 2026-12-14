# Bitty

Bitty is a small native macOS terminal. It has multiple windows, tabs, split
panes, scrollback search, and themes from Ghostty's theme catalog. Each pane
runs its own shell, and the shell keeps running while its tab is in the
background.

![screenshot](screenshot.png)

- Multiple windows, each with its own tabs in the title bar or a left sidebar.
- Side-by-side and stacked split panes that you can resize from the keyboard or by dragging dividers.
- Search across a pane's screen and scrollback.
- Shell integration for zsh, bash, and fish for tab titles, working directories, and command results.
- Confirmation prompts before closing panes, tabs, or windows with running or stopped jobs.
- Optional alert sounds and macOS notification banners.
- YAML files for settings and keyboard shortcuts, reloaded with one command, plus a `bitty` CLI to inspect and edit them.

This repository hosts Bitty releases only.

## Installation

Bitty requires macOS 15.6 or later. The release build is a universal app for
Apple silicon and Intel Macs.

### Install from GitHub Releases

1. Download `Bitty-macos.zip` from [Bitty releases](https://github.com/0x96f/bitty-releases/releases).
2. Extract the ZIP and move `Bitty.app` into Applications.
3. Open Bitty from Applications.

### Install with Homebrew

Install from the shared Forge tap:

```sh
brew install --cask 0x96f/forge/bitty
```

### First launch

Bitty releases use a self-signed certificate. The Homebrew cask clears
quarantine on the installed app. For a manual ZIP install, macOS may block the
first launch. If you trust your download, open Bitty once, then go to
**System Settings → Privacy & Security** and choose **Open Anyway** for Bitty.
Follow the confirmation prompts. [Apple Support](https://support.apple.com/en-us/102445)

On first launch, Bitty creates `~/.config/bitty/settings.yaml` and
`~/.config/bitty/keybindings.yaml` if they are missing. `settings.yaml` starts
with every setting at its default, and `keybindings.yaml` lists every command
commented out. Bitty never overwrites a file that exists.

Press `⌘T` for a new tab, `⌘D` to split right, `⌘⇧D` to split below, or `⌘F`
to search the scrollback. Press `⌘,` to open `settings.yaml`, or use the gear
menu in the header to open either config file, **Show Shortcuts**, or
**Show Settings Reference**. After editing either file, press `⌘⇧,` to run
**Reload Config**.

### Command-line tool

Bitty appends `bitty` to `PATH` inside every shell it starts, so a `bitty` you
installed yourself wins. To use `bitty` from other terminals or scripts,
symlink the app binary into a folder on your `PATH`:

```sh
ln -s /Applications/Bitty.app/Contents/MacOS/Bitty /usr/local/bin/bitty
```

Run `bitty +help` to see all commands, or use `bitty +theme`, `bitty +settings`,
and `bitty +keys` to inspect and edit your config from the terminal. CLI edits
preserve comments and formatting. Press `⌘⇧,` to run **Reload Config** and
apply them to open windows.

### Update or uninstall

For a ZIP install, quit Bitty and replace `Bitty.app` in Applications with the
new version. Your config stays in `~/.config/bitty`. Older settings files load
without changes, missing settings use their defaults, and Bitty creates
`keybindings.yaml` on the first launch after upgrading.

To uninstall, quit Bitty and move `Bitty.app` to Trash. Delete
`~/.config/bitty` if you also want to remove your settings and keybindings.

If you installed with Homebrew, use the cask commands:

```sh
brew upgrade --cask 0x96f/forge/bitty
brew uninstall --cask 0x96f/forge/bitty
```
