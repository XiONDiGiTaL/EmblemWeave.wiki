# Installation

EmblemWeave ships as a self-contained Windows x64 zip. Apart from your game data and the Windows build tools, nothing
else has to be installed.

> **You need your own legally obtained copy of the game.** EmblemWeave contains no game data and cannot download it.
> Read [Legal and Credits](Legal-and-Credits) before you start.

## 1. Download and unzip

Get `EmblemWeave-<version>-windows-x64.zip` from the
[releases page](https://github.com/XiONDiGiTaL/EmblemWeave/releases), verify the SHA-256 in the release notes if you
wish, and unzip it anywhere.

- Avoid extremely long paths: CMake warns about object paths past roughly 120 characters.
- Spaces, apostrophes and non-ASCII characters are handled by the launcher; it builds the shader translator from a
  temporary copy when MSBuild would choke on the path.
- A release zip contains `portable.txt`, so the install is **portable by default**.

When RecompLauncher starts EmblemWeave, `RECOMPLAUNCHER_DATA` names the game's `{data}` folder and takes precedence over
portable mode: settings, saves, mods and logs go there, **About → Storage** marks it RecompLauncher-managed, and
`--portable` refuses instead of creating a second storage location. In 0.1.46 the compiled engine build stays in the
engine checkout.

## 2. Run the launcher

Run **`EmblemWeave.exe`**. In portable mode the launcher keeps its data beside itself:

| Folder | Contents |
| --- | --- |
| `data/play/` | The run folder, `fefw.ini`, `mods/`, `upscalers/` and the game log |
| `data/work/` | Decoded modules, unpacked packages and build work |
| `data/save/` | Saves, profiles and backups |
| `data/logs/` | One log per task, with the full output of every tool it ran |
| `data/reports/` | Report bundles you create |

A copy without `portable.txt` uses `%APPDATA%\EmblemWeave` instead. **About → Storage** always shows which folder is
in use, and **Keep everything in this folder** switches a profile install to portable.

## 3. Choose your game data

On **Game Setup**, choose the dump. EmblemWeave accepts:

| Format | Notes |
| --- | --- |
| **`.nup`** | Recommended. The container is verified against its own SHA-256 table; the ExeFS is copied once and the RomFS is read **in place**. |
| **`.nx`** (NXFormat) | Catalog, manifest and block index are verified; blocks are decompressed and checked with CRC-32C as the game reads them. |
| **Plaintext `.nsp`** | Unpacked once into `work/nsp`. Retail, encrypted NCAs are refused by name. |
| **Plaintext `.xci`** | HFS0 and `secure` partition are read; a decrypted card image is required. Retail cartridge images stay encrypted. |
| **Extracted folder** | Point at the folder containing `exefs/` and `romfs/` (and usually `data/control/control.nacp`). |

A retail package that still holds encrypted NCAs cannot be used: EmblemWeave has no keys and never asks for any.

The tested build is **update 131072**, `main` build `db93b0125f48…`. A different build is reported honestly and still
recompiles from your own modules.

### Decode `main`

The game's `main` module is compressed with ZBIC. **Game Setup → Decode main module** decodes it once. This uses the
Python `zbic` package; the launcher tells you the exact `pip install` command if it is missing. The decoded copy is
reused until the source changes.

## 4. Build once

Open **Overview** and press **Build the game**.

The launcher first checks the toolchain and names anything missing. On a machine without them it can fetch the
redistributable pieces (LLVM, CMake, Ninja, Python) into `engine/fefw-recomp/tools/bin`; the Visual Studio C++ tools
and Windows SDK remain a Microsoft install and are offered through `winget`.

The first build is the expensive step: it lifts the game's AArch64 code to C++, compiles the runtime and the six game
modules, translates the shader corpus to SPIR-V, and links `fefw.exe`. Later builds reuse valid work.

A build needs roughly **30 GB** for the game data and additional space for build output. Time depends on the CPU,
memory and the number of compiler jobs the launcher chooses; on a small machine it can be tens of minutes. In 0.1.46 the
built game stays in `engine/fefw-recomp/game-build/`; the RecompLauncher `{data}` folder holds settings, saves, mods and
logs, not the build.

## 5. Play

Press **Play**. The launcher writes the current Graphics and Audio settings into `data/play/fefw.ini`, starts
`fefw.exe`, and watches the first minute of the run. If the game exits early or never presents a frame, the launcher
reports it with the GPU it selected.

While playing:

- **F10** (or **Back + RB** on a gamepad) opens EmblemWeave's in-game menu.
- The engine's own **F1** menu has the full settings, rebinding and diagnostics.

## Updating

Use **Overview → Update now** (or **About → Updates**). The updater replaces the launcher, docs and engine sources and
restarts once. It keeps:

- `data/`: settings, saves, decoded modules, logs;
- the RecompLauncher `{data}` folder, when one is in use: not moved, copied or deleted;
- `engine/fefw-recomp/game-build/`: the built `fefw.exe`;
- fetched tools and third-party sources.

An in-place update records the existing build as carried forward, so a launcher-only update does not force a rebuild.

If you update by hand, unzip the new release into the same folder. To use a fresh folder, copy `data/` and `engine/`
across, or point **Game Setup → Engine folder → Use another engine folder…** at the old engine. A save made before a
switch to RecompLauncher storage stays in its old `data/save` or `%APPDATA%\EmblemWeave\save` folder; 0.1.46 does not
migrate it automatically. Move it into `{data}/save`, or restore it from RecompLauncher's **Saves** tab.

## Uninstalling

Delete the folder. Nothing is installed system-wide. Saves live in `data/save` (portable), `%APPDATA%\EmblemWeave\save`
(profile), or the RecompLauncher `{data}/save` folder; copy them first if you want to keep them.

## Next

- [System Requirements](System-Requirements)
- [Building the Game](Building-the-Game)
- [Troubleshooting](Troubleshooting)
