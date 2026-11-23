# Troubleshooting

Most failures are explained by one log line. This page tells you where the evidence is, then covers the messages that
come up most often.

## Where the evidence is

| What | Where |
| --- | --- |
| Launcher task logs | `data/logs/` (portable) or `%APPDATA%\EmblemWeave\logs\`: one file per task, with the full output of every tool it ran |
| Game log | `data/play/fefw.log` (portable) or `%APPDATA%\EmblemWeave\play\fefw.log` |
| Diagnostics | **Diagnostics → Activity log → Log files** names and opens the folder |
| Report bundle | **Troubleshooter → Create report bundle** writes a timestamped `.zip` under `data/reports/` (or the profile folder) |
| Fatal report | `fefw_fatal.txt` next to the game executable for a refused or aborted run |

The report bundle contains settings, logs, the game log and any freeze/crash report. **Nothing is uploaded**; attach the
zip to an issue yourself.

## Messages and fixes

### "The game build needs tools this PC does not have"

The launcher names each missing tool and its install command. Press **Overview → Install the missing build tools**, or
install them from [System Requirements](System-Requirements), restart the launcher and build again.

The usual missing pieces are Visual Studio 2022 Build Tools with **Desktop development with C++**, the Windows 11 SDK,
LLVM 23, CMake 3.25+ and Ninja.

### "The game is not built yet"

The launcher checks for both `fefw.exe` and `fefw.ini`. Build the game. If you have just updated, see **Updating without
rebuilding** below.

### The build stops with a CMake or PowerShell error

The `engine` log holds the whole output. The launcher shows the line that explains the failure, not the summary at the
end. Common causes:

- **CMake older than 3.25**: `winget upgrade Kitware.CMake`, restart the launcher.
- **Visual Studio 2019 or older**: its C++ library has no `<bit>` header. Install 2022 Build Tools.
- **No Windows SDK**: add **Windows 11 SDK** in the Visual Studio Installer.
- **A stale CMake cache**: the launcher clears an unusable cache once by itself.
- **A path with `&`, spaces, parentheses or a long name**: this was fixed in 0.1.39+. The launcher builds through a temporary
  short junction. If a junction cannot be made, it names the character and the remedy.

### The picture is black while the sound plays

The shader cache is incomplete, so draws are skipped and the present pass copies an untouched black texture. Since
0.1.16 the log says `nvnProgramSetShaders: no translated shader for block …` instead of leaving it to guesswork.

Press **Build the game**: it checks the corpus against `spirv/results.tsv`, translates only what is missing, and stops
with counts and hashes if it still cannot. A cache with a few files and no `results.tsv` is an interrupted translation.

### The window closes at once

Usually the Vulkan driver. The launcher watches the first minute: an early exit, or 90 seconds of sound without a
presented frame, is reported with the GPU it selected.

- Update the graphics driver.
- Try Windowed or Borderless.
- Check that the GPU has a Vulkan 1.3 driver.
- Read `play/fefw.log` for the adapter and the pipelines it built.

### `GPU DEVICE LOST` on Intel graphics

Two Intel driver paths can reset the device: immediate present mode, and a shader using 64-bit floats on a GPU without
`shaderFloat64` (issue #72). The engine guards the present mode (mailbox, else FIFO) and lowers cached 64-bit shaders to
32-bit when the device lacks the feature. Install the newest Intel driver and rebuild the game.

### An emulator save is not offered

The Saves page scans the yuzu NAND layout (yuzu, suyu, sudachi, Citron, Eden, LICHII, Fritchii, torzu). It does **not**
read Ryujinx's numbered folders; export the save from Ryujinx and use **Import from folder**. An empty folder is not a
save. Check other save ids and profiles. See [Saves and Profiles](Saves-and-Profiles).

### Cinematics drop frames and voices cut out

Usually an incomplete merged RomFS: the scene's movie or voice files are missing. Rebuild from a `.nup` if you have one.
A complete merged folder has **252,686 files**, **82 `Movie/Product/*.webm`** files and a populated `Sound/stream`.

Compare without building:

```powershell
EmblemWeave.exe --compare-data <game.nup> <folder> report.json
```

Exit 0 means every ExeFS and RomFS path, size and SHA-256 matches; exit 2 lists the differences.

### Updating without rebuilding

An in-place update keeps `data/`, the built engine and fetched tools. The updater records the existing build as carried
forward, so a launcher-only update opens ready to play. If a build really is from an older engine, the launcher says
**press Rebuild** once.

### A second build is already running

Two builds would write to the same folders. Wait for the other one, or delete
`engine/fefw-recomp/work/build/.build.lock` if no build is open (the message names the process id).

### `PYTHONPATH` / `PYTHONHOME` problems

The launcher and the engine build remove inherited `PYTHONPATH` and `PYTHONHOME` and set `PYTHONNOUSERSITE=1` before
starting Python. If you run the engine scripts yourself, do the same.

### A build is killed or Windows becomes unresponsive

Too many compiler processes for the memory actually free. The launcher budgets 1.5 GiB per compiler and leaves 2 GiB for
Windows; lower it further with `$env:NX_JOBS = 4`, close memory-heavy programs and rebuild.

## Before opening an issue

Include:

1. what you did, in order, and what happened;
2. the exact message;
3. the failing task log from `logs/`, or the **report bundle**;
4. your Windows version, CPU, GPU and driver version;
5. for the Deck or Proton: the Proton version, the prefix, and `play/fefw.log`.

Do **not** attach game files, keys, or anything you do not have the right to share.

[Open an issue](https://github.com/XiONDiGiTaL/EmblemWeave/issues) ·
[Full troubleshooting reference](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/TROUBLESHOOTING.md)
