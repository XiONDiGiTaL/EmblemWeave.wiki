# Frequently Asked Questions

### Is EmblemWeave an emulator?

No. It is an **ahead-of-time recompiler**. It translates the game's AArch64 code to C++, compiles it with a native
runtime, and runs the result directly on your PC. No emulated CPU and no emulated GPU are involved at play time.

### Do I need my own copy of the game?

Yes. EmblemWeave contains no game code, assets, firmware or keys and cannot download them. You supply a dump of a copy
you legally own.

### Is that legal?

You are responsible for using your own copy lawfully where you live. EmblemWeave does not provide decryption keys,
circumvention instructions or links to game content, and it is not affiliated with Nintendo or Intelligent Systems. This
wiki is not legal advice; read [Legal and Credits](Legal-and-Credits) and the project's
[Legal](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/LEGAL.md) page.

### Which dump format should I use?

A **`.nup`** is recommended: it is verified against its own hashes, the ExeFS is copied once, and the RomFS is read in
place. A plaintext `.nsp`, a decrypted `.xci`, `.nx` and an extracted folder also work. Encrypted retail packages are
refused because EmblemWeave has no keys.

### Why do I have to build the game?

Because it is recompiled ahead of time. The build translates the game's code, compiles the runtime and links `fefw.exe`.
After that, Play is just starting a native executable. The dump is never modified.

### How long does a build take?

It depends on the CPU, memory, disk and the number of compiler jobs the launcher chooses. On a small machine it can be
tens of minutes; the first build also translates the shader corpus. Later builds reuse valid work. The launcher writes
the chosen job count and the reason to the build log.

### Does it work on AMD, NVIDIA and Intel?

It needs a **Vulkan 1.3** driver, so current AMD, NVIDIA and Intel drivers work. Upscalers are optional and vendor-specific
(FSR for AMD, DLSS for NVIDIA, XeSS for Intel or any DP4a GPU).

### Can I play on Linux?

There is no native Linux build of the engine. The launcher compiles, links and opens a window on Linux, but the game
build is Windows-only. On Linux, build on Windows and run the result under Proton. See
[Linux and Steam Deck](Linux-and-Steam-Deck).

### Can I play on a Steam Deck?

The documented route is: build on a Windows PC, copy the folder and dump to the Deck, add `EmblemWeave.exe` as a
non-Steam game, force Proton, and fix the paths in `fefw.ini`. It has **not been tested by the maintainer on Deck
hardware**; treat it as a route, not a guarantee.

### Can I use my emulator saves?

Yes. The Saves page imports from the yuzu NAND layout used by yuzu, suyu, sudachi, Citron, Eden, LICHII, Fritchii and
torzu. Ryujinx uses a different index and is not scanned; export the save and use **Import from folder**. Import never
changes the emulator's copy.

### Are mods supported?

Yes: RomFS mods from `.zip`/`.7z`/`.rar`, folders, GameBanana links and the in-launcher GameBanana list; code mods with
the engine's DLL interface; and ExeFS `.ips`/`.ips32`/`.pchtxt` patches. Code mods with hook sites and patches require a
rebuild. See [Mods](Mods).

### Does it support online play?

EmblemWeave documents and supports **local play**. Online services are not part of the supported feature set.

### Does EmblemWeave send data anywhere?

The launcher checks for updates. Report bundles are created locally and are **not uploaded**; you attach them to an
issue yourself. Game dumps, saves and logs stay on your PC. See
[Privacy](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/PRIVACY.md).

### Where are my saves and logs?

Portable install: `data/save/` and `data/logs/`. Profile install: `%APPDATA%\EmblemWeave\save\` and
`%APPDATA%\EmblemWeave\logs\`. RecompLauncher-managed install: `{data}/save/` and `{data}/logs/`. **About → Storage**
shows the active folder. In 0.1.46 the engine build stays in the engine checkout, and an existing save is not migrated
into a new RecompLauncher folder automatically.

### The game opens but the picture is black.

Usually an incomplete shader cache. Press **Build the game**; it checks the corpus against the translation report and
translates what is missing. Details in [Troubleshooting](Troubleshooting).

### Can I build EmblemWeave myself?

Yes. The launcher and engine are GPL-3.0; see [Building from Source](Building-from-Source). The engine is
`engine/fefw-recomp`, with its own licence and notices.

### Why is the first launch slow?

The build translates shaders and prepares caches. The first time a compressed RomFS file is read it is decompressed;
the package is never rewritten, and there is no cache folder to clear.

### How do I report a bug?

Read [Troubleshooting](Troubleshooting), then open an
[issue](https://github.com/XiONDiGiTaL/EmblemWeave/issues) with the failing task log or the report bundle, your Windows
version, CPU, GPU, driver and what you did.
