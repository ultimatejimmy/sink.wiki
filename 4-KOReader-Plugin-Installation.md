# 4. KOReader Plugin Installation

The `sink.koplugin` user plugin runs on KOReader across all supported e-readers, tablets, and desktop systems. It requires no external dependencies and hooks seamlessly into KOReader's menu and event systems.

---

## Supported Platforms & Target Directories

To install the plugin, copy the entire `sink.koplugin` folder into your device's KOReader plugins directory:

| Platform / Device | Target Plugin Path |
|---|---|
| **Kindle** (Jailbroken) | `/mnt/us/koreader/plugins/sink.koplugin/` |
| **Kobo** (NickelMenu / KFMon) | `.kobo/koreader/plugins/sink.koplugin/` *(Note: `.kobo` is a hidden directory)* |
| **Android** (Phone / Onyx Boox / Meebook) | `/sdcard/koreader/plugins/sink.koplugin/` <br>*(or `Android/data/org.koreader.launcher/files/plugins/sink.koplugin/`)* |
| **PocketBook** | `system/koreader/plugins/sink.koplugin/` |
| **Tolino** | `/sdcard/koreader/plugins/sink.koplugin/` |
| **Linux Desktop** | `~/.config/koreader/plugins/sink.koplugin/` |
| **macOS Desktop** | `~/Library/Application Support/koreader/plugins/sink.koplugin/` |
| **Windows Desktop** | `%APPDATA%\koreader\plugins\sink.koplugin\` |

---

## Installation Methods

### Method 1: Via Storefront (Recommended)

If you have the [Storefront](https://github.com/ultimatejimmy/storefront.koplugin) plugin installed on your KOReader device:

1. Open KOReader and tap the top menu.
2. Navigate to **Tools** &rarr; **Storefront** (or your Storefront menu entry).
3. Search or browse for **Sink**.
4. Tap **Install**.
5. Restart KOReader when prompted.

---

### Method 2: Manual Installation

#### Step 1: Obtain the Plugin Folder
You can obtain the `sink.koplugin` directory by:
- Downloading the latest release `.zip` from the [Releases](https://github.com/ultimatejimmy/sink/releases) page and extracting `sink.koplugin`.
- Or cloning the repository and copying the `sink.koplugin` directory directly.

Verify the folder contains the following core files:
```text
sink.koplugin/
├── _meta.lua               # Plugin metadata & manifest
├── main.lua                # Primary sync logic, hooks, & UI integration
├── sink_pairing.lua        # Zero-password pairing dialog & poller
├── sink_updater.lua        # Self-updater module via GitHub releases
├── localization_sink.lua   # Multi-language string loader
└── languages/              # Translations (.po files for 20 languages)
```

#### Step 2: Transfer to Your Device
1. Connect your e-reader to your computer via USB (or transfer via SFTP/FTP/Calibre content server).
2. Open the file browser on your computer and locate the `koreader/plugins/` directory on your e-reader's storage (see directory table above).
3. Paste the entire `sink.koplugin` folder into `plugins/`.
4. Safely eject the device from your computer.

#### Step 3: Restart KOReader
1. On your device, exit and restart KOReader (or restart the e-reader).
2. Once KOReader starts, tap the top menu bar.
3. Navigate to **Tools** (the wrench/gear icon).
4. You should see a new entry: **Sink**.

---

## Plugin Settings & Configuration

The plugin automatically persists user preferences and authentication tokens in:
- `sink_settings.lua` located in your KOReader settings directory (or within `G_reader_settings`).

### Available Menu Options

Under **Tools &rarr; Sink**:
- **Pair Device (Phone/PC)**: Initiates the 6-character zero-password pairing process.
- **Sync Now**: Manually triggers an immediate pull/push of the active book's reading progress.
- **Account Settings**: Allows viewing or manually updating Server URL, Username, and Auth Userkey.
- **Auto-Sync Options**:
  - *Sync on book open*: Pulls the latest reading position when a book is loaded.
  - *Sync on book close*: Saves your current position when exiting a book.
  - *Sync on suspend*: Pushes progress when putting the e-reader to sleep.
  - *Sync on Wi-Fi reconnect*: Syncs any queued progress immediately once a Wi-Fi connection is re-established.
- **Book Identification Method**:
  - *Filename (Default)*: Fast, hashes the file name. Ideal for shared libraries where identical file names are kept across devices.
  - *Content MD5*: Reads and hashes document content. Ideal for books with different filenames across devices.
- **Check for Updates**: Checks GitHub releases for newer versions of `sink.koplugin` and allows 1-tap in-place updates.

---

[&larr; 3. Backend Deployment](3-Backend-Deployment) | [Next: 5. Device Pairing &rarr;](5-Device-Pairing)
