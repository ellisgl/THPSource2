# THPSource2 for Linux (x86-64)

[![Latest Linux release](https://badgen.net/github/release/ellisgl/THPSource2)](https://github.com/ellisgl/THPSource2/releases/latest)
[![Upstream: afcurtis/THPSource2](https://img.shields.io/badge/upstream-afcurtis%2FTHPSource2-lightgrey)](https://github.com/afcurtis/THPSource2)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Platform: Linux x86-64](https://img.shields.io/badge/platform-Linux%20(x86--64)-blue)

**A full decompilation of Tony Hawk's Pro Skater 2 rebuilt into a native modern game, built as native x86-64 Linux programs** [x32|PC|2000] → [x64|Linux]. Any resolution or aspect ratio, up to 240fps, unlimited draw distance, texture upscaling, new game modes and much more. Bring your own copy of the game.

> **This is the Linux fork of [THPSource2](https://github.com/afcurtis/THPSource2).** The native x86-64 Linux build started here, and upstream
> took it in as of v0.9.3: upstream's own releases have a Linux package too. The `linux-native` branch follows upstream's `main` by merging it
> in, and carries Linux fixes before upstream has them; this fork's `-linux.N` releases are built from it, and the launcher updates itself from
> them. Fixes go upstream as pull requests. For Windows, go to [upstream](https://github.com/afcurtis/THPSource2/releases/latest). What the Linux
> build has, and what it does not have yet, is in [docs/LINUX.md](docs/LINUX.md).

<table>
<tr>
<td width="50%"><img src="docs/images/readme-2.gif" alt="THPSource2 gameplay clip 2"></td>
<td width="50%"><img src="docs/images/readme-3.gif" alt="THPSource2 gameplay clip 3"></td>
</tr>
<tr>
<td><img src="docs/images/readme-1.gif" alt="THPSource2 gameplay clip 1"></td>
<td><img src="docs/images/readme-4.gif" alt="THPSource2 gameplay clip 4"></td>
</tr>
</table>

**[Download the latest Linux release](https://github.com/ellisgl/THPSource2/releases/latest)** · Linux, x86-64 (glibc 2.39 or later: Ubuntu 24.04,
Debian 13, Fedora 40, SteamOS 3.6, Arch and newer; SDL3 and FFmpeg come with it) · or build it from this branch

> **No game files are included.** You need your own copy of the PC game. THPSource2 is a fan project, not affiliated with or endorsed by
> Activision, Neversoft or Tony Hawk. Tony Hawk's Pro Skater is a trademark of Activision.

## The originals, your way

<table>
<tr>
<td width="50%"><img src="docs/images/original-pc.png" alt="The original PC game: 640x480, fog, 4:3"></td>
<td width="50%"><img src="docs/images/original-ps1.jpg" alt="The original PlayStation look: low resolution, dither, a curved CRT screen"></td>
</tr>
<tr>
<td><em>PC preset: 640×480, 30 fps, fog, 4:3.</em></td>
<td><em>PSX preset: 512×240, 30 fps, fog, 4:3 with a curved CRT filter.</em></td>
</tr>
</table>

Both originals are presets in the launcher, so you can still play it exactly the way it was. Every setting can be tweaked, so
you can also keep the look you love and add what you want: a higher frame rate, widescreen, a CRT filter, or anything in between.

## Features

### Graphics and performance

- Up to 240 fps, with physics, timers and the world running at the original speed at any frame rate
- Any resolution and aspect ratio, including widescreen and ultrawide
- Unlimited draw distance: no fog, no pop-in
- Supersampling, anti-aliasing, ambient occlusion and anisotropic filtering
- Full-color textures: drawn from the 24-bit originals instead of the 15-bit versions the game used
- One-button AI texture upscaling, run locally on your PC
- Original PC and Original PSX presets, plus a curved CRT screen filter

### Gameplay

- Arcade Mode: straight into a level from an in-game menu; Career (two-minute goal runs that open the next level), Single Session, Free Skate, Goals Speed Run
  and Competition on any level, everything unlocked,
  a results screen with your rank, splits and initials, and in-game High Scores for every mode and level
- Classic Mode: the original game, career and saves, with every new setting applied
- THPS1's nine career levels, from your own THPS2 files: every one in Arcade Mode and Split Screen
- Split Screen Multiplayer on one PC: Free Skate, Trick Attack, Graffiti, Tag, Horse, plus the new Combo Duel and Gap Hunt
- Time of day: dawn, midday, sunset, night, or Day to Night
- Weather: Clear, Overcast, Rainy or Snowy, with matching sound
- Free camera on the right stick

### Launcher

- Progress tracking: completion per level and skater, records, top tricks, gaps found and career goals
- Leaderboard: scores, combos, speed-run times and competition medals for each level
- Native controller support (Xbox and others) with full button and key rebinding
- Configurable hotkeys

### Music

- Custom soundtrack: drop in `.bik` songs; RETHAWED music packs work as-is
- Now-playing titles with an optional music visualiser

### Fixes to the original game

- Stability: memory overflows that could crash the original in busy scenes are fixed
- Accurate timers across every mode and level
- Correct stereo positioning, matching the PlayStation version
- Cleaner world audio, with level sound glitches fixed

### Portable

- Native 64-bit build for Windows and Linux (no Wine)
- One self-contained folder: settings, saves and mods stay with it

## The launcher

<table>
<tr>
<td width="50%"><img src="docs/images/launcher-main.png" alt="The THPSource2 launcher's main page"></td>
<td width="50%"><img src="docs/images/launcher-progress.png" alt="The launcher's Progress page"></td>
</tr>
<tr>
<td><img src="docs/images/launcher-leaderboard.png" alt="The launcher's Leaderboard page"></td>
<td><img src="docs/images/launcher-graphics-settings.png" alt="The launcher's Graphics settings"></td>
</tr>
</table>

## Get playing

1. Download `thpsource2-linux-x86_64.tar.gz` from the [latest Linux release](https://github.com/ellisgl/THPSource2/releases/latest) and unpack it
   anywhere: `tar -xzf thpsource2-linux-x86_64.tar.gz -C ~/Games` makes `~/Games/thpsource2-linux-x86_64`. Any x86-64 distribution with glibc
   2.39 or later and an OpenGL 3.3 driver; SDL3 and FFmpeg are in the package.
2. Run `THPSource2` in that folder, and drop your game onto the window (or **Choose a file...** / **Choose a folder...**): `THawk2.exe` in an
   installed copy, a disc image (`.iso`, `.bin`, `.cue`), an installer, a `.zip` of any of these, or just the folder you downloaded them to: the
   launcher looks through it and picks the best copy.
3. Press **PLAY**.

**Updates:** the launcher checks this fork's releases and updates itself from them. **Not on Linux yet:** the Debug mode's diagnostics and
profiler (`OT_DIAG`, `OT_PROFILE`). The texture upscaler needs `curl`, `unzip` and a Vulkan driver. On an Intel GPU the game draws through Mesa's
zink, as [docs/LINUX.md](docs/LINUX.md) explains.

**From source**, on any recent x86-64 Linux, with clang, lld, CMake, Ninja, make and `dpkg-deb` (everything else is pinned, and no root is needed after
this):

```bash
sudo apt-get install -y git python3 python3-venv clang lld cmake ninja-build make dpkg
git clone -b linux-native https://github.com/ellisgl/THPSource2.git && cd THPSource2
python3 -m venv .tools/venv && .tools/venv/bin/pip install -e ".[dev]"
./tony.sh setup linux                      # once: the Ubuntu 24.04 sysroot, SDL3 and FFmpeg, about 5 minutes
./tony.sh linux build
./tony.sh release package --arch linux64   # build/release/thpsource2-linux-x86_64.tar.gz
./tony.sh release install --arch linux64 --to ~/Games/THPSource2
```

**Which copy of the game?** The English PC version of Tony Hawk's Pro Skater 2: the Activision Value re-release or the original 2000 release, as an
installed game, a disc, a disc image or a download of either. The German and Korean releases are not supported yet. The player's guide,
[docs/PLAYING.md](docs/PLAYING.md), has the details.

## Coming soon

- **Network Play**: two players on two PCs, over LAN and then the internet
- **Trophies**
- **More levels**, and **custom levels**
- **Later-series mechanics**, such as keeping a combo going through a revert
- **Android build**

## Something wrong? or a good idea?

If the game crashes, the launcher's **Report on GitHub** button zips the logs (with `zip` or `bsdtar`) and opens
[this fork's bug report form](https://github.com/ellisgl/THPSource2/issues/new?template=bug.md): drag the zip in. Nothing is sent for you. The logs
are in `Logs/runs` in the THPSource2 folder; by default the last two runs and the last three crashes are kept. A problem that also happens on
Windows belongs [upstream](https://github.com/afcurtis/THPSource2/issues/new?template=bug.md), with the same zip.

Ideas and suggestions for the game are welcome in upstream's [Discussions](https://github.com/afcurtis/THPSource2/discussions).

## For developers

THPSource2 is the game's code reconstructed function by function from the retail executable, on a portable platform layer (SDL3). The
Linux build is `src/linux/CMakeLists.txt` with the source list both builds share (`cmake/opentony_standalone_sources.cmake`), over the OS
layer in `src/platform` (the Win32 calls of the shared sources, `dlopen`, `mmap`, case-insensitive file names); [docs/LINUX.md](docs/LINUX.md)
says how it differs from the Windows build. Upstream's own build and tests, [docs/BUILDING.md](docs/BUILDING.md),
[docs/DEVELOPING.md](docs/DEVELOPING.md) and [CONTRIBUTING.md](CONTRIBUTING.md), apply here too.

Changes go to `linux-native` through pull requests (the `linux-package`, `ctest` and `pure-python` checks must pass). A fix to shared code also
goes upstream, as a pull request from a branch of upstream's `main`.

## Credits

- **[OpenTony](https://github.com/tritao/OpenTony)** by João Matos (tritao). THPSource2 is based on it and continues its work.
- **PARTYMOD for THPS2** by PARTYMANX: the launcher's settings, and the THPS1 levels' data, come from it.
- **thps2-tools** by JayFoxRox, the **THPS2 Cumulative Patch** and **thps2-demo-decomp**: research and cross-checks.
- **[ellisgl](https://github.com/ellisgl/THPSource2)**: the native Linux port. **[sxdot](https://github.com/sxdot/THPSource2)**: the first Linux host
  and the sound-effect fix both builds use (from sxdot's commit [058e512](https://github.com/sxdot/THPSource2/commit/058e512)).
- **SDL3**, **Dear ImGui**, **FFmpeg**, **zlib** and **llvm-mingw**.

The full credits are in [docs/DEVELOPING.md](docs/DEVELOPING.md#credits-in-full), and the licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

THPSource2's own code is MIT ([LICENSE](LICENSE)). The license covers this repository's code only. It gives no right to the game, its data
or its trademarks.
