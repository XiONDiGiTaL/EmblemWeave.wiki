# System Requirements

## To play

| Component | Requirement |
| --- | --- |
| **Operating system** | Windows 10 or 11, 64-bit |
| **Graphics** | A GPU with a **Vulkan 1.3** driver. AMD RADV/Adrenalin, NVIDIA and Intel drivers are supported; upscalers are optional |
| **Processor** | x86-64 with **SSE4.2, POPCNT and CMPXCHG16B** — Intel Nehalem (2008) or AMD Bulldozer (2011) and newer |
| **Faster build target** | **FMA3 + AVX** (Intel Haswell 2013, AMD Piledriver 2012) |
| **Memory** | **8 GB minimum**, 16 GB recommended |
| **Storage** | About **30 GB** for game data, plus build output and caches |
| **Game** | Your own legally obtained copy of *Fire Emblem: Fortune's Weave* |

### The two CPU targets

The recompiler emits the game's lifted code for one of two targets, chosen by probing the CPU:

| Target | Needs | Behaviour |
| --- | --- | --- |
| `fma` | FMA3 + AVX | Uses hardware fused multiply-add for the guest's FMADD/FMLA family |
| `compat` | SSE4.2 + POPCNT | Emulates FMA with correctly rounded library calls; slower |

Sandy Bridge, Ivy Bridge and Xeon E5 v1/v2 fall into `compat`. A CPU **without** SSE4.2, POPCNT or CMPXCHG16B (Core 2,
Phenom II and older) cannot run the game. The launcher refuses to build for it; an existing build moved to such a PC
stops with **exit code 4** and names the missing features in `fefw_fatal.txt` instead of crashing with an illegal
instruction.

**Diagnostics** shows the CPU brand, the detected instruction sets and the target the next build will use.

## To build the game

The launcher checks every tool with the same detection the build uses, before the build starts. **Requirements** names
each missing tool and its install command; **Overview → Install the missing build tools** can run them through `winget`.

| Tool | Version | Needed for |
| --- | --- | --- |
| Visual Studio C++ tools | 2022 (17) or newer, with the C++ workload | Compiling the lifted code and runtime |
| Windows 10/11 SDK | 10.0 | Windows headers and import libraries |
| LLVM (`clang-cl`, `lld-link`) | 23 | The compiler and linker the engine uses |
| CMake | 3.25 or newer | Build configuration |
| Ninja | any recent | Build executor |
| Python + `zbic` | 3.9+ | Decoding the compressed `main` module |
| NASM | 2.14 (optional) | Some third-party assembly |
| Git | any (optional) | Fetching third-party sources |
| PowerShell 7 | 7 (optional in release builds) | Engine scripts |
| .NET 10 SDK | 10 (only if the bundled translator is absent) | Building the shader translator from source |

The release zip **carries the shader translator published with its own runtime**, so the .NET SDK is not needed on a
normal install.

### What the launcher can fetch itself

On first run the launcher downloads only the pieces the PC does not already have: LLVM, CMake, Ninja and an embeddable
Python. That is about **320 MB** when all four are needed. Each archive is checked against a pinned SHA-256 before it is
unpacked, and the executables are linked into `engine/fefw-recomp/tools/bin`, which every probe and build step searches
first.

Visual Studio and the Windows SDK cannot be bundled (Microsoft's redistribution terms); the launcher's one-button
`winget` install remains the route for those.

## Linux and Steam Deck

There is **no native Linux build** of the engine. The launcher links and opens on Linux, but the game build is
Windows-only. On a Steam Deck the supported route is to build on Windows and run the result under Proton; see
[Linux and Steam Deck](Linux-and-Steam-Deck).

## Related

- [Installation](Installation)
- [Building the Game](Building-the-Game)
- [Troubleshooting](Troubleshooting)
- [Upstream requirements](https://github.com/XiONDiGiTaL/EmblemWeave/blob/main/docs/REQUIREMENTS.md)
