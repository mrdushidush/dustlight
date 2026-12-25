# Dustlight

**Fallout 1 and 2 with HD art and new lighting. The same games, sharper, lit by their own fires, lamps and neon.**

![Four night scenes from Fallout 2, each changing from the original to Dustlight: a campfire in Arroyo, a sign in New Reno, a burning barrel in the Den and a New Reno club](docs/media/hero.webp)

**[Download the engine](https://github.com/mrdushidush/dustlight/releases)** · **[Fallout 2 art packs](https://www.nexusmods.com/fallout2/mods/193)** · **[Fallout 1 art packs](https://www.nexusmods.com/fallout/mods/38)** · [Install](#install-for-fallout-2) · [Questions](#questions) · [Report a bug](https://github.com/mrdushidush/dustlight/issues/new?template=bug_report.yml)

⭐ **Like what you see? Star this repository** (the button at the top right). It's free, and it helps other Fallout players find Dustlight.

## See the difference

The original is on the left, Dustlight on the right. Click a picture to see it larger.

| ![Arroyo at night](docs/media/compare-arroyo-night.jpg) **Arroyo, night** | ![New Reno at night](docs/media/compare-newreno-night.jpg) **New Reno, night** |
|---|---|
| ![A New Reno club at night](docs/media/compare-newreno-club-night.jpg) **New Reno club, night** | ![The Den at night](docs/media/compare-den-night.jpg) **The Den, night** |
| ![Vault City by day](docs/media/compare-vaultcity-day.jpg) **Vault City, day** | ![Redding by day](docs/media/compare-redding-day.jpg) **Redding, day** |
| ![NCR by day](docs/media/compare-ncr-day.jpg) **NCR, day** | ![Junktown's gate at night in Fallout 1](docs/media/compare-fo1-junktown-night.jpg) **Fallout 1: Junktown, night** |

In the game, **Ctrl+F8** switches between the HD and the original art, and **Ctrl+F7** between the new and the original light.

## What it is

Dustlight is a free mod for Fallout 2, and for Fallout 1 through Fallout Et Tu.

- **HD art:** floors, walls, scenery, items, every critter and animation, talking heads, the
  interface and the fonts are drawn at 2, 3 or 4 times their original size.
- **New light:** lamps, fires and monitors light the world in color, with soft shadows and
  darker nights.
- **The same game:** the rules, story and saves don't change.
- **How the art was made:** characters and creatures are the original pixels, enlarged; the
  rest is upscaled by an AI model (see [AI and credits](#ai-and-credits)).

It is a **modified version** of Fallout 2 Community Edition (see [NOTICE.md](NOTICE.md)) and
runs on Windows with Direct3D 11. This repository holds no game data and no HD art; to play,
you need your own copy of Fallout 2 (and of Fallout 1 too, for Fallout 1).

## Install for Fallout 2

You need:

- **Your own copy of Fallout 2** (GOG, Steam or Epic). Dustlight contains no game files.
- **Windows 10 or 11, 64-bit**, and **DirectX 11 graphics** with at least 1 GB of video
  memory. Onboard graphics are good enough.
- **One art pack, for your screen's height:**

| Your screen's height | For example | Art pack | Size |
|---|---|---|---|
| 960 to 1439 pixels | 1920×1080, 2560×1080 | **2x** | about 1.5 GB |
| 1440 to 1919 pixels | 2560×1440, 3440×1440 | **3x** | about 3.2 GB, in parts |
| 1920 pixels or more | 3840×2160 | **4x** | about 3.3 GB, in parts |

A pack for a taller screen than yours shows only the original art, so go by the table. A
smaller pack works on a taller screen and shows more of the map. Screens under 960 pixels
tall can't show the HD art.

1. Download the newest engine zip (`Dustlight-<version>-engine.zip`) from
   [Releases](https://github.com/mrdushidush/dustlight/releases) and extract it into your
   Fallout 2 folder (the one with `master.dat`), e.g. `C:\GOG Games\Fallout 2`.
2. Download your art pack from [Nexus Mods](https://www.nexusmods.com/fallout2/mods/193)
   (every part of it) and extract it into the same folder. The art goes into a new `hd`
   folder.
3. Start **`dustlight.exe`** from that folder.

On its first start, Dustlight switches to borderless fullscreen at your desktop resolution,
with the zoom that matches your art pack. **Ctrl+F8** switches between the HD and the
original art, **Ctrl+F7** between the new and the original light, at any time. Settings are
in `fallout2.cfg`; the README inside the download lists them (its template, with blanks like
`{exe}` filled at release time, is [docs/player/README.md](docs/player/README.md#settings)).

**Updating:** extract the new engine zip into the same folder and let it replace the files.
Your art pack, settings and saves stay; the release notes say when a new art pack is needed.

## Install for Fallout 1 (through Fallout Et Tu)

[Fallout Et Tu](https://github.com/rotators/Fo1in2/releases), the Rotators team's mod,
brings Fallout 1 into the Fallout 2 engine, and Dustlight plays it with its own Fallout 1 art.
You need your own copies of **both** Fallout 1 and Fallout 2.

1. Install Fallout Et Tu as its README says. It makes a `Fallout1in2` folder inside your
   Fallout 2 folder.
2. Extract the engine zip (0.9.4 or newer) into that `Fallout1in2` folder and let it replace
   `ce.dat`.
3. Extract a Fallout 2 art pack for your screen into the same folder, and the
   [Fallout 1 art pack](https://www.nexusmods.com/fallout/mods/38) **of the same size**
   (2x about 1.2 GB, 3x about 2.5 GB, 4x about 2.6 GB) there too. Et Tu uses much of
   Fallout 2's art, so it needs both.
4. Start **`dustlight.exe`** from the `Fallout1in2` folder.

Rules, story and saves are Et Tu's. Tested with Et Tu 2.0.3911.

## Questions

**Is it free?** Yes, and it stays free. It is non-commercial, under the same license as
Fallout 2 CE.

**Does it change the game?** No. The maps, rules, story and dialogue are the same; nothing was
painted over by hand and no content was added. Your existing saves load, and Dustlight
changes nothing in what is saved.

**Which versions of Fallout 2 work?** GOG, Steam and Epic. It has been tested with the Epic
version so far (English, French and German); where another version's art differs, that art
is shown at the original resolution.

**Do I need Fallout 2 CE first?** No. Dustlight is Fallout 2 CE with an HD renderer added, and
the engine zip brings everything. If you already use CE, your settings in `fallout2.cfg` are
kept, except the screen settings on the first start.

**Does it work with other mods?** Mods that change scripts, maps or text work as they do with
CE. Art from a mod is shown as it is, at the original resolution, next to the HD art. The
Restoration Project and Fallout Et Tu are tested; Fallout: Sonora and Fallout of Nevada
aren't yet.

**Mac, Linux, Steam Deck, phones?** Dustlight runs on Windows only (Direct3D 11). One player
runs it on Linux through Wine (see [Known issues](#bugs-and-known-issues)); the Steam Deck
hasn't been tried. Fallout 2 CE itself runs on Mac, Linux, Android and iOS, but without
Dustlight's art and lighting.

**Will my PC run it?** With DirectX 11 graphics and 1 GB of video memory, onboard graphics
included. If it feels slow, set `quality=medium` (or `low`) under `[hd_light]` in
`fallout2.cfg`.

**What did AI make?** Characters and creatures use no AI: they are the original pixels,
enlarged. The world, items, talking heads, interface and fonts are upscaled by an AI model,
and the world is mixed back with the original pixels. More under
[AI and credits](#ai-and-credits).

**Windows warns about the exe.** It isn't signed, so Windows may say it is from an unknown
publisher. Each release lists the SHA-256 checksums of its files in `SHA256SUMS.txt`.

**How do I remove it?** Delete `dustlight.exe` and the `hd` folder (and `ce.dat`, unless you
use Fallout 2 CE). Your saves stay.

**Where is the HD art in this repository?** It isn't here: the art packs are downloads on
Nexus Mods. This repository holds the engine's code and the pipeline that made the art.

## Bugs and known issues

- **Bugs:** please [report them here](https://github.com/mrdushidush/dustlight/issues/new?template=bug_report.yml),
  not to Fallout 2 CE or the Et Tu team, and attach the `debug.log` from your game folder.
- **Tested with:** Fallout 2, the Restoration Project, and Fallout 1 through Fallout Et Tu
  2.0.3911 (the Epic versions, on one PC so far).
- **Known issues:** the full list is in [docs/player/known_issues.md](docs/player/known_issues.md).
  On Linux through Wine, engine 0.9.4 and older can show every letter of the HD text in its
  own color; 0.9.5 should fix it (not yet confirmed there), and `ui_text=0` under `[hd]` in
  `fallout2.cfg` avoids it.

## For developers

- **What's new here:** `src/hd/` (the renderer, HD art store, lighting and HD interface),
  `tools/pipeline/` (the Python pipeline that makes the art), `docs/decisions/` (why it's
  built this way). Changes to CE's own files are kept to thin hooks.
- **Build:** `cmake --preset windows-x64`, then
  `cmake --build out/build/windows-x64 --config RelWithDebInfo`.
- **License:** the Sustainable Use License v1.0, as for CE ([LICENSE.md](LICENSE.md)): free and
  non-commercial.

## AI and credits

- **AI**, the same in both games: characters and creatures use no AI: they are the original
  pixels, enlarged with Scale2x. The world, items, talking heads, interface and fonts are upscaled by an AI model,
  [4x-UltraSharpV2](https://github.com/Kim2091/Kim2091-Models) by Kim2091, used with
  [Kim2091's permission](https://github.com/Kim2091/Kim2091-Models/issues/6)
  ([support Kim2091's work](https://ko-fi.com/J3J3BCC3L)), and the world is mixed back with the
  original pixels. Much of the code was written with Claude under the author's direction.
  Decisions and reviews of the results are the author's.
- **Fallout 2 Community Edition** by Alexander Batalov and the fallout2-ce contributors, and
  **Fallout Et Tu** by the Rotators team.

Dustlight is an unofficial fan project, not affiliated with or endorsed by Bethesda
Softworks, ZeniMax Media or Interplay. Fallout is a trademark of ZeniMax Media Inc.

## Support Dustlight

It's free and stays free. If you enjoy it, a ⭐ on this repository and an endorsement on
[Nexus Mods](https://www.nexusmods.com/fallout2/mods/193) help other players find it. Bug reports
help too.

## Built on Fallout 2 Community Edition

Dustlight is [Fallout 2 Community Edition](https://github.com/fallout2-ce/fallout2-ce) (CE),
the open-source rebuild of the Fallout 2 engine, with an HD renderer added. So it has CE's
improvements over the original game too, such as the 2-column inventory and loot screens,
the 4-row barter screen, companions who loot and barter for you and can be equipped
directly, Ctrl-click to move items, doors that open by themselves, the in-game HELP menu,
dozens of bug fixes, and broad compatibility with sfall mods. Dustlight takes in CE's
changes before each engine release.

CE's own README, with CE's downloads and its instructions for Mac, Linux, Android and iOS
(CE without Dustlight's art), is on [CE's page](https://github.com/fallout2-ce/fallout2-ce#readme).
For working on the engine, see [CONTRIBUTING.md](CONTRIBUTING.md) and
[SFALL_COMPATIBILITY.md](SFALL_COMPATIBILITY.md).
