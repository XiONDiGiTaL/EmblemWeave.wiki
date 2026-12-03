<p align="center">
  <img src="https://raw.githubusercontent.com/XiONDiGiTaL/EmblemWeave/main/assets/branding/logo-xion.png" alt="EmblemWeave" width="460">
</p>

<p align="center">
  <strong>A feature-rich recompilation launcher for <em>Fire Emblem: Fortune's Weave</em>.</strong><br>
  Recompiled ahead of time. Played natively. No emulator.
</p>

---

## What EmblemWeave is

EmblemWeave builds *Fire Emblem: Fortune's Weave* from **your own dump** and plays it natively on Windows. It is a
launcher wrapped around the **fefw-recomp** engine: it validates your game data, drives the recompilation pipeline,
compiles the game, starts it, and manages everything around it: saves, profiles, mods, cheats, graphics settings and
diagnostics.

It contains **no game code, no assets, no firmware and no keys**. It only reads the copy you provide.

> **Current release: 0.1.46.** Playable, tested on an AMD Radeon RX 7900 XT at about 60 fps with sound and cutscenes.
> See the [0.1.46 release notes](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/changelog/0.1.46.md),
> the [releases page](https://github.com/XiONDiGiTaL/EmblemWeave/releases) and
> [status](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/STATUS.md).

## Quick start

1. **Download** `EmblemWeave-<version>-windows-x64.zip` from
   [Releases](https://github.com/XiONDiGiTaL/EmblemWeave/releases) and unzip it anywhere.
2. Run **`EmblemWeave.exe`**. The release is portable by default: settings, saves, mods and logs stay in `data`
   beside the executable. A RecompLauncher-managed install uses the launcher's `{data}` folder instead; **About →
   Storage** names the active folder. In 0.1.46 the compiled engine build stays in the engine checkout.
3. On **Game Setup**, choose your dump: a `.nup`, `.nx`, plaintext `.nsp`, plaintext `.xci`, or an extracted folder.
4. Press **Build the game** once on **Overview**, then **Play**.

The build needs the Visual Studio C++ tools, LLVM, CMake and Ninja. The launcher checks each one, offers the exact
install command, and can fetch the redistributable pieces itself.

## Explore the wiki

| Start here | |
| --- | --- |
| **[Installation](Installation)** | Download, portable storage, accepted dump formats, first build. |
| **[System Requirements](System-Requirements)** | CPU, GPU, memory, storage and build tools. |
| **[Using EmblemWeave](Using-EmblemWeave)** | Every page of the launcher, the in-game F1 menu and shortcuts. |
| **[Building the Game](Building-the-Game)** | What the nine-stage pipeline does and what a build needs. |

| Features | |
| --- | --- |
| **[Saves and Profiles](Saves-and-Profiles)** | Profiles, emulator imports, the save editor and backups. |
| **[Mods](Mods)** | RomFS mods, GameBanana, code mods and ExeFS patches. |
| **[Graphics and Performance](Graphics-and-Performance)** | Upscalers, frame generation, ReShade and the Adaptive Performance Controller. |
| **[Troubleshooting](Troubleshooting)** | Logs, common messages, report bundles. |

| Reference | |
| --- | --- |
| **[Building from Source](Building-from-Source)** | Launcher, command-line tools, engine build and tests. |
| **[Architecture](Architecture)** | Launcher, recompiler, runtime and verification layers. |
| **[Linux and Steam Deck](Linux-and-Steam-Deck)** | What works today and the Proton route. |
| **[FAQ](FAQ)** | Short answers to the usual questions. |
| **[Legal and Credits](Legal-and-Credits)** | GPL-3.0, disclaimer, privacy and the people behind it. |

## Mirrors and fallback

The source is mirrored at [GitLab](https://gitlab.com/XiONDiGiTaL/emblemweave),
[GitGud](https://gitgud.io/xiondigital/EmblemWeave), [SourceCraft](https://sourcecraft.dev/xiondigital/emblemweave),
[GitFlic](https://gitflic.ru/project/xiondigital-mirror/emblemweave) and
[Disroot](https://git.disroot.org/XiONDiGiTaL/EmblemWeave). If the repository is unreachable, use the static
[fallback page](https://emblemweave.xiondigital.workers.dev) or the [project site](https://xiondigital.net/EmblemWeave/).

## At a glance

| | |
| --- | --- |
| **Platform** | Windows 10/11, 64-bit (Steam Deck through Proton; no native Linux build) |
| **Graphics** | Vulkan 1.3 GPU; upscalers optional |
| **Processor** | x86-64 with SSE4.2, POPCNT and CMPXCHG16B; FMA3 + AVX get the faster build |
| **Memory** | 8 GB minimum, 16 GB recommended |
| **Storage** | About 30 GB for game data, plus build output (still in the engine tree in 0.1.46) |
| **Game data** | Your own legally obtained copy |
| **Licence** | GPL-3.0-only (launcher and engine); third-party components keep their own |

## Screenshots

![Overview](https://raw.githubusercontent.com/XiONDiGiTaL/EmblemWeave/main/docs/screenshots/overview.png)

More on the [Screenshots](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/SCREENSHOTS.md) page.

## Disclaimer

EmblemWeave is **not affiliated with, endorsed by or supported by Nintendo or Intelligent Systems**. The names identify
the software it interoperates with. You need your own legally obtained copy of the game and are responsible for using
it lawfully where you live. EmblemWeave does not provide decryption keys, circumvention instructions or links to game
content. This wiki is documentation, not legal advice. See [Legal and Credits](Legal-and-Credits).
