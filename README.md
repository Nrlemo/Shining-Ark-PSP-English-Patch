# Shining Ark (PSP): English Patch

![Platform: PSP](https://img.shields.io/badge/platform-PSP-555555)
![Translation: Japanese to English](https://img.shields.io/badge/translation-Japanese%20%E2%86%92%20English-blue)
![Status: release candidate](https://img.shields.io/badge/status-release%20candidate%20(testers%20wanted)-orange)
[![Release: v1.01-rc1](https://img.shields.io/badge/release-v1.01--rc1-yellow)](https://github.com/Nrlemo/Shining-Ark-PSP-English-Patch/releases)
[![Total downloads](https://img.shields.io/github/downloads/Nrlemo/Shining-Ark-PSP-English-Patch/total?label=total%20downloads&cacheSeconds=300)](https://github.com/Nrlemo/Shining-Ark-PSP-English-Patch/releases)
[![Open issues](https://img.shields.io/github/issues/Nrlemo/Shining-Ark-PSP-English-Patch?label=issues)](https://github.com/Nrlemo/Shining-Ark-PSP-English-Patch/issues)

An English fan patch for **Shining Ark** (シャイニング・アーク, NPJH-50717), released by SEGA only in Japan on PSP in 2013. It is distributed as an xdelta patch for your own Japanese dump.

<p align="center">
  <img src="screenshots/cover.png" width="480" alt="Shining Ark">
  <br><sub>Game artwork © SEGA, shown only to identify the game.</sub>
</p>

**Download:** [Releases](https://github.com/Nrlemo/Shining-Ark-PSP-English-Patch/releases)

> 🧪 **v1.01-rc1 is a release candidate: testers wanted!** It still needs more testing before 1.0. If you play it, please [report what you find](https://github.com/Nrlemo/Shining-Ark-PSP-English-Patch/issues). Reports from real hardware (PSP with custom firmware, Vita with Adrenaline) are especially welcome, since development has been done on PPSSPP.

## What is translated

- **Story, EX chapter and side events**, plus town and battle messages: about 17,800 lines, translated from the Japanese script.
- **Menus and data:** items, weapons, accessories, bread, ingredients, materials, Force Songs, personalities, quests, character profiles, tutorials and system messages.
- **Textures:** 394 images with Japanese text redrawn in English, including chapter and quest cards, victory and defeat conditions, menu labels, location names, song titles, the prologue, shop signs and tutorial pictures.
- **Startup:** a dedication screen replaces the legal notice.
- **Video:** English subtitles on the final video. Japanese voices are unchanged.
- **Layout:** tighter Latin letter spacing, and labels and names adjusted to fit their boxes.

Character names follow the game's own romanization, and Japanese honorifics (-san, -chan, -sensei, senpai) are kept.

## Screenshots

Captured on PPSSPP. More in the [full gallery](screenshots/README.md).

| | |
|---|---|
| <img src="screenshots/gallery/01-title-menu.png" alt="Title menu"><br><sub>Title menu</sub> | <img src="screenshots/gallery/07-dialogue-fried.png" alt="Story dialogue"><br><sub>Story dialogue</sub> |
| <img src="screenshots/gallery/09-profile-fried.png" alt="Character introduction"><br><sub>Character introduction</sub> | <img src="screenshots/gallery/06-chapter-card.png" alt="Chapter title"><br><sub>Chapter title</sub> |
| <img src="screenshots/gallery/10-world-map.png" alt="World map"><br><sub>World map</sub> | <img src="screenshots/gallery/17-multi-attack.png" alt="Multi-Attack"><br><sub>Multi-Attack</sub> |
| <img src="screenshots/gallery/21-status-equip.png" alt="Status: equipment"><br><sub>Status: equipment</sub> | <img src="screenshots/gallery/23-status-force.png" alt="Status: Force"><br><sub>Status: Force</sub> |
| <img src="screenshots/gallery/25-bread.png" alt="Bread"><br><sub>Bread</sub> | <img src="screenshots/gallery/29-quests.png" alt="Quests"><br><sub>Quests</sub> |

## Installation

You need **your own copy** of the Japanese game. No game image or game data is distributed here, only a patch.

**1. Check your base ISO**

| File | MD5 | Size |
|---|---|---|
| Japanese ISO (NPJH-50717), required base, matches redump | `976f8e7916d6488bfb93ca545ffe1e91` | 1,627,127,808 B |
| `ShiningArk_PSP_EN_v1.01-rc1.xdelta` | `dfd0cea80a107ea493028b1e97556f61` | 59,016,573 B |
| Patched ISO (result), v1.01-rc1 | `82e280c0c461d2920100a6e4ec5727b5` | 1,678,886,912 B |

**2. Download** the `.xdelta` file from the [Releases page](https://github.com/Nrlemo/Shining-Ark-PSP-English-Patch/releases).

**3. Apply it**

- **Windows / macOS / Linux (GUI):** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
- **Command line:**

```sh
xdelta3 -d -s "Shining Ark (Japan).iso" ShiningArk_PSP_EN_v1.01-rc1.xdelta "Shining Ark (English).iso"
```

Your original ISO is never modified. You can check any file with `scripts/verify_md5.sh <file> <md5>`.

**4. Play** on PPSSPP, or on hardware that loads ISOs.

> ⚠️ **If you installed game data to the Memory Stick with the Japanese game, delete it** (`PSP/SAVEDATA/NPJH50717DATA`). Otherwise the game keeps reading the old Japanese data.
>
> 💾 Use in-game saves. Emulator save states from the Japanese game or earlier builds will not work correctly.

## How it was translated

The translation was made with AI assistance (Anthropic's Claude, through Claude Code), from the Japanese text. The earlier machine-translated patch was not used as a source.

| Step | Model | Reasoning effort |
|---|---|---|
| Speech profile for each character | Claude Opus 5.6 | high |
| Glossary: term extraction, translation and recommendations | Claude Opus 5.6 | high |
| Translation, in batches, with glossary and profiles | Claude Sonnet 5.6 | medium |

Name and style decisions (romanization, honorifics, key terms) were made by the maintainer.

**Reviews, comparing English against Japanese:**

| Pass | Scope | Model | Effort |
|---|---|---|---|
| 1 | Sample check of chapters 1–2 | Claude Opus 5.6 | high |
| 2 | Key story chapters | Claude Opus 5.6 | medium |
| 3 | All story, EX and side events (265 corrections) | Claude Opus 5.6 | medium |
| 4 | All menus, messages and data tables (102 corrections) | Claude Opus 5.6 | medium |

So the text has had one full review, and parts of the story had extra passes. Automated checks also verify text width against the game's boxes.

## Known issues

- The game logo and the ending credits are still in Japanese.
- Some long names are shortened to fit.
- If you find cut-off or overlapping text, Japanese left on screen or an odd line, please report it.

## Reporting problems

Please [open an issue](https://github.com/Nrlemo/Shining-Ark-PSP-English-Patch/issues) with a screenshot, where it happened, the patch version and how you ran it (PPSSPP version, or console model and firmware). Please do not attach game files.

## Acknowledgements

- [gil-unx/SHINNING_ARK_GUGULE](https://github.com/gil-unx/SHINNING_ARK_GUGULE) (MIT): earlier patch whose research on file formats and layout was the technical starting point.
- **Edward22** on GameFAQs: the 100% save used for testing.
- [redump.org](http://redump.org/): dump verification.
- [PPSSPP](https://www.ppsspp.org/): emulator and debugger.
- [Ghidra](https://ghidra-sre.org/) with [ghidra-allegrex](https://github.com/kotcrab/ghidra-allegrex): executable analysis.
- [pspdecrypt](https://github.com/John-K/pspdecrypt) and libkirk: decryption of the executable and game data.
- [xdelta3](https://github.com/jmacd/xdelta): patch format.
- [FFmpeg](https://ffmpeg.org/), [Python](https://www.python.org/) and [Pillow](https://python-pillow.org/): video, tooling and textures.
- [Noto Sans and Noto Serif](https://fonts.google.com/noto) (SIL OFL): textures and subtitles.
- [Claude Code](https://claude.com/claude-code): reverse engineering, tools and translation.

## Support

| Report issues | Support development |
|:---:|:---:|
| <img src="screenshots/qr_github.png" width="180" alt="QR code for the GitHub issues page"> | <img src="screenshots/qr_bmc.png" width="180" alt="QR code for Buy Me a Coffee"> |
| [GitHub Issues](https://github.com/Nrlemo/Shining-Ark-PSP-English-Patch/issues) | [buymeacoffee.com/Srwa_en](https://buymeacoffee.com/Srwa_en) |

<a href="https://www.buymeacoffee.com/Srwa_en" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;"></a>

## Dedication

The startup screen of the patch is dedicated to **Tony Taka**, the character designer of the game.

This project is also dedicated to [retrogametalk.com](https://retrogametalk.com), its maintainers and users.

## Credits and rights

*Shining Ark* © SEGA. This is an unofficial, non-commercial fan translation, not affiliated with or endorsed by SEGA. No disc image, BIOS or firmware is provided. All trademarks and copyrighted material belong to their owners; the GPL-3.0 [license](LICENSE) of this repository does not cover the game or its assets. Please support the official releases.
