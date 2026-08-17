## OpenUtau-for-NEUTRINO Installation Guide

### 1. Requirements

#### Windows Version

| File | Where to Get |
| --- | --- |
| `OpenUtau-win-x64.zip` | This release (Main editor / No installer needed) |
| `NEUTRINO_Singer.zip` | [This release](https://github.com/rokujyushi/OpenUtau/releases/tag/999.999.999.999.999) (A set of singer files for OpenUtau. Model files are not included) |
| NEUTRINO – Tau v3.2.2 / Muon v2.7.0 (Windows / Bundle with pitch tuning support tool) & Model files | [NEUTRINO Official Website](https://studio-neutrino.com/downloads/) |

![Download for Windows](https://github.com/user-attachments/assets/fd1f4724-deb9-430e-b399-3ba37c9abc73)

#### Mac Version

| File | Where to Get |
| --- | --- |
| `OpenUtau-osx-arm64.dmg` / `OpenUtau-osx-x64.dmg` | This release (Main editor) |
| `NEUTRINO_Singer.zip` | [This release](https://github.com/rokujyushi/OpenUtau/releases/tag/999.999.999.999.999) (A set of singer files for OpenUtau. Model files are not included) |
| NEUTRINO – Tau v3.2.2 / Muon v2.7.0 & Model files | [NEUTRINO Official Website](https://studio-neutrino.com/downloads/) |

![Download for Mac](https://github.com/user-attachments/assets/28aa37d2-5614-4660-9af4-495429c654dc)

### 2. Extracting the Main Application

Windows — Extract the ZIP file to any location you prefer, and launch `OpenUtau-for-NEUTRINO.exe`. It runs portably, and all settings, singers, and dependencies are saved in the same folder as the exe. The executable name, app ID, and save location are separated from the official version of OpenUtau, so they will not conflict even if installed at the same time.

> Avoid extracting under `C:\Program Files` (settings cannot be saved without write permissions).

Mac — Open the DMG file and copy `OpenUtau-for-NEUTRINO.app` to your Applications folder.

> If a message stating "The app is damaged" appears, run `xattr -rc /Applications/OpenUtau-for-NEUTRINO.app` in Terminal and open it again.

### 3. Placing NEUTRINO

Place the **entire NEUTRINO folder** (keeping `bin` and `settings` intact) inside the `Dependencies` folder.

```
OpenUtau-for-NEUTRINO/
├── OpenUtau-for-NEUTRINO.exe
├── Dependencies/
│   ├── NEUTRINO_v3/          ← v3 series (Rename the folder)
│   │   ├── bin/
│   │   └── settings/dic/     ← Storage location for table files
│   └── NEUTRINO_v27/         ← v2.7 series (Rename the folder)
└── Singers/
    └── <Singer_Name>/        ← Singer files + Model files
```

There are 3 ways to name the folders.

| Folder Name | Behavior |
| --- | --- |
| `NEUTRINO` | **This will always be used, ignoring the singer's version detection.** If you only use one version, this is fine |
| `NEUTRINO_v3` | Used when loading a v3 series singer |
| `NEUTRINO_v27` | Used when loading a v2.7 series singer |

**If you use multiple versions together, do not use the name `NEUTRINO`.** If `Dependencies\NEUTRINO` exists, it will always take priority, and `_v3` / `_v27` will not be referenced.

Even if you install multiple versions, **only one version can run comfortably at the same time.** Please restart the editor when switching versions.

> Muon for v2.7 series can only be used with the final version of v2.7.

### 4. Installing Singers

**There are 3 steps.**

1. Extract `NEUTRINO_Singer.zip`, take out the necessary voicebank folders, and install them into the Singer folder or a folder added by the user. What is included here is a set of files necessary for OpenUtau to recognize them as singers (such as `character.yaml`).
2. **Download the model files from official NEUTRINO and add them to the singer folder.** Copy the contents inside official NEUTRINO's `model\<Singer_Name>\` directly under `Singers\<Singer_Name>\`. OpenUtau passes the singer folder as-is to NEUTRINO as the model directory, so if there are no models, synthesis will not work even if the singer is displayed. When using NSF in the v2.7 series, `vs.bin`, `va.bin`, and `ve.bin` are required directly under the singer folder.
3. **Overwrite the table file (Recommended)** — `NEUTRINO_Singer.zip` contains a table file that supports Romaji input. Overwrite `Dependencies\NEUTRINO*\settings\dic\japanese.utf_8.table` with this file. Reading of lyrics references this table, so Romaji input will not work unless overwritten.

The NEUTRINO version to use is determined by `version` in the singer's `info.toml` (`v2.7…` → `NEUTRINO_v27`, `v3…` (excluding `v3.1`) → `NEUTRINO_v3`).

### 5. Regarding Rendering Speed

It will function, but you may not be satisfied with the speed as-is. **Using the NEUTRINO server is recommended.**

- Windows — If `bin\neutrino_client.exe` exists in the NEUTRINO folder, it automatically operates in server mode (`neutrino_server.exe` will be automatically launched by OpenUtau). No special settings are required.
- macOS / Linux — Rendering will be slower than Windows because the NEUTRINO server is not provided. However, practical rendering speed has been confirmed on an M4 Mac mini.

Technical limitations:

- The NEUTRINO server **does not support launching multiple instances simultaneously on different ports.**
- **If you render multiple singers at the same time, model reloading occurs for each singer, slowing down the speed even in server mode.** In this case, manually control which tracks to render by using settings like "Do not render muted tracks".

### 6. Supplementary Notes

- A log message `Failed to read oudep.yaml in ...\Dependencies\NEUTRINO_v3` may appear, but this simply means there is no dependency package manifest (oudep.yaml) in the manually placed folder, and it does not affect operation. If it bothers you, add the bundled `NEUTRINO_v27\oudep.yaml` and `NEUTRINO_v3\oudep.yaml` files to the folders.
- If you find any bugs during use, feel free to report them.