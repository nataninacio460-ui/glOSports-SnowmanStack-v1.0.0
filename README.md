# ☃️ glOSports-SnowmanStack-v1.0.0

![Device](https://img.shields.io/badge/device-GA36--MB-blue) ![OS](https://img.shields.io/badge/OS-goodluckOS-green) ![Arch](https://img.shields.io/badge/arch-ARMv7%20armhf-orange) ![Game files](https://img.shields.io/badge/game%20files-not%20included-red)

<img src="assets/icon.png" alt="Snowman Stack port icon" width="320">

## 📖 About
An unofficial adaptation that runs **Snowman Stack** on the GA36-MB handheld with goodluckOS.

| Layer | What it is |
|---|---|
| Original game | Snowman Stack, by Alesan99, made with LÖVE |
| Original port | PortMaster package (AArch64), ported by tabreturn |
| This project | ARMv7 runtime, a LÖVE 11.5 compatibility layer, pad input and goodluckOS launcher |

No engine or library was compiled by this project. The AArch64 LÖVE 0.9.2 runtime was **replaced** with prebuilt ARMv7 (armhf) LÖVE 11.5 binaries from Debian.

## ✨ Features
- Native 32-bit ARM runtime
- Menu entry with a custom icon
- D-pad, left stick and button input without gptokeyb
- Fullscreen, scaled 256×256 picture
- First run unpacks and patches your own game files

## 🧩 Compatibility
| Item | Value |
|---|---|
| Device | GA36-MB (Cortex-A7, Mali-400, 512 MB RAM) |
| OS | goodluckOS (modified EmuELEC 4.7 base) |
| ABI | armhf (hard-float), glibc 2.38 or newer |
| Provided by the console | SDL2, FreeType, zlib, libstdc++, glibc, GPU and audio drivers |
| Bundled | LÖVE, LuaJIT, OpenAL Soft, mpg123, libmodplug, libogg, libvorbis, libtheora |
| Graphics | OpenGL ES through SDL2 KMSDRM |

**Status**
- ✅ Tested on GA36-MB: the earlier bundled test build (same runtime and compatibility layer) worked.
- ⏳ Not yet tested on the console: this package's first-run patcher and menu icon.
- 🔍 Expected only: two-player modes with a USB keyboard.
- 🛠️ Compilation: none performed by this project.

## 📦 Installation
1. From this repository's **Releases** page, download `SnowmanStack-glOS-ARMv7-v1.0.0.zip`.
2. Extract it into `/home/player`, keeping the folders.
3. Get the Snowman Stack package from [PortMaster](https://portmaster.games/games/).
4. From its `snowmanstack` folder, copy `main.lua` and `snowman stack.love` into `/home/player/ports/snowmanstack/gamedata/`.
5. Open **Ports → Snowman Stack**. The first run patches the files and needs the `unzip` command.

The patcher expects the PortMaster `main.lua`, not the one inside the `.love` file.

## 🎮 Controls
| Console Button | In-game Action |
|---|---|
| D-pad / Left stick | Move |
| A or X | Switch / confirm |
| B or Y | Fast-forward |
| SELECT | Back to menu |
| SELECT + START | Quit |

## 📸 Screenshots
No GA36-MB captures yet. They will be added to [`screenshots/`](screenshots/).

## ⚠️ Known Issues
- The first-run patcher has not been tested on the console.
- The `ICON=` key in the `.puppy` entry is not confirmed for goodluckOS.
- Two-player modes need a keyboard and are untested.

## 🙏 Credits
| Name | Author | Use | License |
|---|---|---|---|
| [Snowman Stack](https://alesan99.itch.io/snowman-stack) | [Alesan99](https://alesan99.itch.io/) | The game (supplied by the user) | No open license found |
| [PortMaster](https://portmaster.games/) package | tabreturn (porter), PortMaster team | Base port, patched `main.lua`, controls | Not stated in the package |
| [LÖVE 11.5](https://love2d.org/) | LÖVE Development Team | Engine (Debian `love 11.5-2`) | zlib, plus bundled parts listed in `love.txt` |
| [LuaJIT (OpenResty)](https://github.com/openresty/luajit2) | Mike Pall, OpenResty | Lua runtime | MIT |
| [OpenAL Soft](https://github.com/kcat/openal-soft) | Chris Robinson and contributors | Audio | LGPL-2+ |
| [mpg123](http://sf.net/projects/mpg123/files/) | mpg123 project | Audio decoding | LGPL-2.1 |
| [libmodplug](http://modplug-xmms.sourceforge.net) | Olivier Lapicque, Kenton Varda, K. Bialkowski and others | Module audio | Public domain |
| [libogg / libvorbis](https://xiph.org/downloads/) | Xiph.Org Foundation | Ogg audio | BSD-3-Clause |
| [libtheora 1.1.1](https://downloads.xiph.org/releases/theora/libtheora-1.1.1.tar.xz) | Xiph.Org Foundation | Video library required by LÖVE | BSD-style |
| [SDL2](https://libsdl.org/) | Sam Lantinga and contributors | Video and input (from the console) | zlib |
| [FreeType](https://freetype.org/) | FreeType Project | Fonts (from the console) | FTL or GPL-2 |
| [zlib](https://zlib.net/) | Jean-loup Gailly, Mark Adler | Compression (from the console) | zlib |
| [GCC runtime](https://gcc.gnu.org/) / [glibc](https://www.gnu.org/software/libc/) | GNU Project | System libraries (from the console) | GPL with runtime exception / LGPL |
| [Debian](https://snapshot.debian.org/) | Debian maintainers | Source of the armhf binaries | Per package |
| goodluckOS, on [EmuELEC](https://github.com/EmuELEC/EmuELEC) | Their authors | Target system | Per component |
| Friday Night Funkin GA36-MB package | This adapter | Runtime, launcher and pad script reused | Per component |
| [Claude](https://claude.ai/) | Anthropic | AI help with code, docs and the icon | — |
| [Python](https://www.python.org/) / [Pillow](https://python-pillow.org/) | PSF / Pillow team | Drawing the icon | PSF / MIT-CMU |
| DejaVu Sans Bold | DejaVu Fonts team | Lettering in the icon | DejaVu (Bitstream Vera based) |

**ARMv7 adaptation:** `[YOUR NAME OR GITHUB HANDLE]`

The game's own art, sound and fonts stay with its author and are not included.

## 📝 Disclaimer
This is a technical adaptation of an existing port, not a copy of the game and not an official work of Alesan99, tabreturn or PortMaster. All rights to the game and the original port stay with their owners.

## ⚖️ License
See [LICENSE.md](LICENSE.md).

## 💬 Support
Open an Issue with your console model, goodluckOS version, steps to reproduce and `ports/snowmanstack/log.txt`. Suggestions and pull requests are welcome.
