# clipjournal privacy policy

Last updated: 2026-12-14

clipjournal is a clipboard history manager for Windows. It works entirely on your machine: there is no network code, no account, no telemetry and no update check. This page says what it records, where that data lives and how to remove it.

## What is collected and stored

While clipjournal is running and recording is not paused, each time the clipboard changes it saves one of:

- **Text** (including links) as plain UTF-8 text. Formatting (HTML, RTF) is not saved.
- **Images** as PNG.
- **Copied files** as a list of file paths. The contents of the files are not read or copied.

Each entry is one file in `%LOCALAPPDATA%\clipjournal\items\` (or in an `items` folder next to the exe in portable mode). The file name contains the time of the copy and a hash of the content. Nothing else is recorded: not the source application, not window titles, not keystrokes.

The history persists across restarts and reboots until it expires or you delete it.

The only other data clipjournal writes is its settings file, `config.ini`, in the same folder, and, if you turn on **Start with Windows**, one value named `clipjournal` under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

## Transmission and sharing

clipjournal has no network code. It never sends your clipboard history, settings or anything else anywhere, and the author receives nothing from your machine.

The history files are ordinary files. If you place the data folder inside a synced or backed-up location (OneDrive, Dropbox, a backup tool), that software will copy them under its own terms. clipjournal does not do this itself.

## Storage is unencrypted

History is stored **unencrypted**. Any program running under your Windows account, and any administrator of the machine, can read the files. Protection relies on your Windows account and on disk encryption such as BitLocker, if you use it. Do not use clipjournal on a shared account if that is a concern.

## Retention and deletion

Unpinned entries are deleted automatically according to `config.ini`:

| Setting | Default | Meaning |
|---|---|---|
| `keep` | `30d` | Maximum age of an entry |
| `keep_images` | `7d` | Maximum age of an image entry |
| `max_items` | `1000` | Maximum number of entries; the oldest are removed first |

Expiry runs at startup, once a minute, and whenever an entry is added or the config is reloaded. Pinned entries never expire. Setting `keep` or `max_items` to `0` turns that limit off.

You can delete data yourself at any time:

- **One entry:** select it in the history and press Shift+Del.
- **All unpinned entries:** tray menu → **Clear history**.
- **Everything:** tray menu → **Open data folder**, exit clipjournal, delete the folder.

To remove clipjournal completely: turn off **Start with Windows** in the tray menu, exit, then delete the exe and the data folder. There is no installer and nothing else is left behind.

Deletion is a normal file deletion, not a secure wipe.

## Keyboard hook

clipjournal first registers its hotkey with the standard Windows hotkey API, which does not observe other keys. If the combination is already taken, which is the case for the default Win+V, it installs a low-level keyboard hook (`WH_KEYBOARD_LL`) instead.

Windows delivers every key event to such a hook. clipjournal compares the key code and the current modifier keys to its own hotkey, and passes every other event on unchanged. It does not record, store or transmit keystrokes. Choosing a free hotkey in `config.ini` means no hook is installed at all.

To paste, clipjournal puts the chosen entry on the clipboard and simulates Ctrl+V in the window you came from.

## Secrets and exclusions

clipjournal does not record a copy when:

- the clipboard content carries one of the markers password managers use for secrets: `ExcludeClipboardContentFromMonitorProcessing`, `CanIncludeInClipboardHistory` set to 0, or `Clipboard Viewer Ignore`;
- it comes from an application listed in `ignore_apps` (by default KeePass, KeePassXC, 1Password and Bitwarden);
- **Pause recording** is on in the tray menu;
- you chose **Ignore next copy** in the tray menu just before copying.

A secret copied from an application that does not mark it and is not on the ignore list (for example a password copied from a web page or a terminal) is recorded like any other text. Use **Ignore next copy** or **Pause recording** for those, or delete the entry afterwards.

## Changes and contact

Changes to this policy show up in the [history of this file](https://github.com/groovg/clipjournal/commits/main/PRIVACY.md). For questions, open a [GitHub issue](https://github.com/groovg/clipjournal/issues). Report privacy problems (say, a password manager's copies getting recorded) privately via **Security → Report a vulnerability** on GitHub.

You can check all of this against the source: it is [one file](clipjournal.cpp).
