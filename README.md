# RumbleRecomp

Good news, everyone!

RumbleRecomp turns your own copy of the 2009 WiiWare game *Poke Rumble* into a native Windows program. The
game's code is translated into C and compiled on your own PC, then runs on a trimmed-down Dolphin runtime, so it
plays at full speed with modern extras such as widescreen, save states, and texture packs.

**No game files are included or downloaded.** You need your own copy of the original USA WiiWare release
(title WPSE01) as a `.wad` file. The game is built from it on your PC the first time you play.

## Features

- **Runs natively.** The game's code is recompiled for your PC, so busy four-player fights run at full speed.
- **Any screen shape,** from classic 4:3 to 32:9, plus resolution, anti-aliasing, and image scaling options.
- **In-game menu** (HOME or Esc): save states, achievements, fullscreen, and quit.
- **Offline achievements:** ranks, areas, records, and optional collection challenges. No account or service.
- **Up to four players** on controllers, with full analogue movement. The keyboard is player 1.
- **Weekend Edition 1.5 and PATCH1,** the fan-made expansions, from your own copies of their patches, with an
  optional encounter randomizer.
- **Texture packs,** and a recorder to make your own.

## Getting started

1. Download the latest zip from [Releases](../../releases) and unzip it anywhere (not inside Program Files).
2. Run `RumbleRecomp.exe`. If Windows warns about an unknown publisher, choose More info, then Run anyway.
3. Under **Game files**, choose your `.wad`. For the Weekend Edition, also choose its patch (the launcher links to it).
4. Press **Play**. The first time, the game is built for your PC, which takes 20 to 40 minutes (up to 2 hours on
   a laptop or older PC).

**You need** Windows 10 or 11 (64-bit), a graphics card with Vulkan or OpenGL, 8 GB of RAM (16 GB recommended),
and about 10 GB of free space.

Your saves, settings, and the built game all live in the `data` folder next to `RumbleRecomp.exe`. Back it up to
keep your saves. To update, unzip a new release over your copy.

## Controls

| Action | Keyboard | Controller |
|---|---|---|
| Move | WASD or arrow keys | Left stick or d-pad |
| Attack 1 / Confirm | J | Bottom face button |
| Attack 2 / Cancel | K | Left face button |
| Switch | L | Right face button or right shoulder |
| Pause | Enter | Start |
| Favourite (single player) | Backspace | Back |
| Menu | Esc | HOME, or press both sticks in |
| Fast forward (hold) | Space | |
| Fullscreen | F11 | |

For multiplayer, walk to the table with two gold figures at the bottom of the hub.

## Troubleshooting

- **Windows or your antivirus warns about the program.** It isn't code-signed, and launchers like this are
  sometimes flagged by mistake. The full source is here to check. Excluding the `data` folder from real-time
  scanning also speeds up the build.
- **HOME opens Steam's Big Picture.** Press both sticks in instead, or turn off "Guide button focuses Steam" in
  Steam's controller settings.
- **The window is too big or off screen.** Pause menu, Reset window size, or press F11.
- **The keyboard does nothing.** Click the game window first.

Found a problem? Use **Report a problem** in the launcher, or [open an issue](../../issues/new/choose) and attach
`data\play.log`. This is a beta, and most testing so far has been on NVIDIA cards, so AMD and Intel reports are
very welcome.

## Building from source

See [docs/BUILDING.md](docs/BUILDING.md).

## How this was made

RumbleRecomp was built with a lot of help from an AI coding assistant, Claude by Anthropic. I'm a software engineer, and I started the
project and led it. I set its ground rules (players use their own copy, no game files are shared, and it builds with
clang), made the design decisions, read and reviewed the code, and tested every change by playing the game, including on
real controllers and with fresh installs on two PCs. Claude wrote most of the code, patches, and scripts from that
direction, and many of the fixes started with problems I found while playing.

I'm saying this upfront because it matters to a lot of people in this community. Every change to Dolphin,
ModernGekko, and DolRecomp is documented as a patch, the build guide lets anyone rebuild it from source, and bug
reports are very welcome.

## Credits

RumbleRecomp stands on the work of others:

- [Dolphin](https://dolphin-emu.org), the GameCube and Wii emulator (GPL-2.0-or-later).
- [ModernGekko, RecompCore, and DolRecomp](https://github.com/ExpansionPak) by ExpansionPak, the static
  recompilation framework (GPL-3.0).
- [The Rumble decompilation](https://github.com/KooShnoo/pokemon-rumble) by KooShnoo, used for symbols and
  headers.
- [decomp-toolkit](https://github.com/encounter/decomp-toolkit) by encounter, and
  [xdelta](https://github.com/jmacd/xdelta) by Joshua MacDonald.
- [Weekend Edition](https://projectpokemon.org/home/files/file/4256-pokemon-rumble-weekend-edition/) by
  [WindyPrairie](https://projectpokemon.org/home/profile/101169-windyprairie/), and
  [PATCH1](https://projectpokemon.org/home/files/file/5855-unofficial-weekend-edition-v150patch1/) by
  [eman_not_ava](https://projectpokemon.org/home/profile/88062-eman_not_ava/).
- Lincoln, for the original wild encounter randomizer code.
- [Nunito](https://github.com/googlefonts/nunito) by the Nunito Project Authors (SIL Open Font License 1.1).

## Legal

RumbleRecomp is a fan project. It is not affiliated with or endorsed by Nintendo, Game Freak, Creatures,
Ambrella, or the game's other rights holders. All trademarks belong to their respective owners. RumbleRecomp
contains no game code or assets: you must supply your own copy of the game.

Copyright 2026 ToShredsYouSay. RumbleRecomp is free software under the GNU General Public License, version 3 or
later. See [LICENSE](LICENSE).
