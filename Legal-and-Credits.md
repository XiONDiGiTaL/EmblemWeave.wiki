# Legal and Credits

## Licence

EmblemWeave is free software under the **GNU General Public License, version 3.0 only** (GPL-3.0-only).

- The launcher (`apps/emblemweave`) and the project's own crates are GPL-3.0.
- The engine (`engine/fefw-recomp`) keeps its own GPL-3.0 licence and notices.
- Third-party components keep their own licences; the list is in
  [THIRD_PARTY.md](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/THIRD_PARTY.md).

If you distribute a modified build, you must comply with the GPL: provide the source and keep the notices.

## No game content

EmblemWeave contains **no game code, no game assets, no firmware and no keys**, and downloads none of them. It does not
provide decryption keys, circumvention instructions or links to game content.

You need your own legally obtained copy of *Fire Emblem: Fortune's Weave*, and you are responsible for using it lawfully
where you live.

## Not affiliated

EmblemWeave is **not affiliated with, endorsed by or supported by Nintendo or Intelligent Systems**. The names identify
the software it interoperates with. All trademarks belong to their owners.

## Privacy

- Game data, saves, settings and logs stay on your PC.
- The launcher checks for updates; **About → Updates** can turn that off.
- **Report bundles** are created locally under `reports/` and are never uploaded. You choose whether to attach one to an
  issue.
- The full policy is in
  [PRIVACY.md](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/PRIVACY.md).

## Takedown and copyright

Copyright notices and the project's takedown policy are in
[DMCA.md](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/DMCA.md). Rights holders can use the repository's
contact route; the project responds to valid notices.

## Credits

- **[XiØN](https://github.com/XiONDiGiTaL)** — creator, project lead, architecture and design.
- **[Goldoire](https://github.com/Goldoire/fefw-recomp)** — fefw-recomp, the baseline engine, and its contributors. The
  original repository is offline; EmblemWeave continues from the snapshot in `engine/`.
- **[Obersteinn](https://github.com/Obersteinn)** — preserved the final fefw-recomp 0.2.0 release, its build tools and
  the tested-dump manifest.
- **[ranbinrang-rgb](https://github.com/ranbinrang-rgb)** — code mods, the DLL interface (`nxrt/mod_api.h`), the mod
  hook-site format and the loader.
- **[Mi-Kel](https://github.com/Mi-Kel)** — Code Mods API V4 and the F1 menu's Mods tab.
- **[moistman7](https://github.com/moistman7)** — the GT tone-curve HDR patch, fefw-recomp 0.2.3/0.2.4 integration and
  replay/HDR/sampler improvements.
- **[metrist38](https://github.com/metrist38/fefw-recomp)** — maintains the fefw-recomp fork that supplies updates
  beyond 0.2.0.
- **[xinthefreefallxai](https://github.com/xinthefreefallxai/ObeliskChamber)** — another fork extending fefw-recomp's
  life.

### Third-party projects

| Project | Licence | Use |
| --- | --- | --- |
| [Ryujinx](https://git.ryujinx.app/ryubing/ryujinx) | MIT | Shader translator |
| [dav1d](https://code.videolan.org/videolan/dav1d) | BSD-2-Clause | AV1 decoder |
| [libvpx](https://chromium.googlesource.com/webm/libvpx) | BSD-3-Clause | VP8/VP9 decoder |
| [FFmpeg](https://ffmpeg.org/) | GPL shared build | Optional AV1 movie decoder, shipped as `upscalers\ffmpeg` with its licence, hashes and source links |
| [roxmltree](https://github.com/RazrFalcon/roxmltree) | MIT / Apache-2.0 | Cheat Engine tables |
| [windows-sys](https://github.com/microsoft/windows-rs) | MIT / Apache-2.0 | Game memory and controller |
| [egui](https://github.com/emilk/egui) | MIT / Apache-2.0 | Launcher interface |
| [libm](https://github.com/rust-lang/libm) | MIT | musl math in Rust |
| [lz4_flex](https://github.com/PSeitz/lz4_flex), [ruzstd](https://github.com/KillingSpark/zstd-rs) | MIT | Decompression |
| [Unicorn](https://www.unicorn-engine.org) | GPL-2.0 | Independent CPU model for development verification |
| [zbic](https://github.com/kinnay/zbic) | MIT | ZBIC decoder |

**GameBanana** hosts the mods the Mods page lists; each mod belongs to its author. EmblemWeave does not review or host
them.

Copyright © 2026 XiØN.

## Related

- [Terms](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/TERMS.md)
- [DMCA](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/DMCA.md)
- [Privacy](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/PRIVACY.md)
- [Third-party notices](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/THIRD_PARTY.md)
