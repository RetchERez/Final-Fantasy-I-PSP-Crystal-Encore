<h1 align="center">Final Fantasy I: Crystal Encore (FF5 Jobs)</h1>

<p align="center">
  <img src="screenshots/01-title.png" alt="Crystal Encore title screen" width="480">
</p>

<p align="center">
  <b>Final Fantasy I for PSP, rebuilt around the job system of Final Fantasy V Advance</b><br>
  By Retch
</p>

<p align="center">
  <a href="https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/releases/download/v2.0/Final_Fantasy_I_Crystal_Encore_v2.0_USA_FW3.03_A3D9CF51.zip"><b>Download v2.0</b></a>
  ·
  <a href="https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/releases/tag/v2.0">Release notes</a>
  ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

## About

Crystal Encore keeps Final Fantasy I's world, story, dungeons, towns, monsters and bosses, and replaces everything about how your party fights and grows with Final Fantasy V Advance: its 26 jobs, abilities, magic, items, equipment, statuses and battle math. Every character levels their own jobs, any party can run duplicate jobs, and the whole game is balanced from the first battle to Chaos and through the bonus dungeons.

I hope Crystal Encore inspires you to try some new challenge runs. Mime / Mime / Mime / Mime, anyone?

## Contents

- [Download and install](#download-and-install)
- [Getting started](#getting-started)
- [Features](#features)
- [Screenshots](#screenshots)
- [Known limitations](#known-limitations)
- [FAQ](#faq)
- [Reporting bugs](#reporting-bugs)
- [Credits](#credits)

## Download and install

You need your own copy of the game. Crystal Encore is a patch; no game data is included.

| | |
| --- | --- |
| Game | Final Fantasy (USA) for PSP, FW3.03 disc |
| Serial | `ULUS-10251` |
| Clean ISO CRC32 | `A3D9CF51` ([Redump entry](https://redump.info/disc/2809)) |
| Patched ISO CRC32 | `0336DFC5` |

1. Download the [v2.0 ZIP](https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/releases/download/v2.0/Final_Fantasy_I_Crystal_Encore_v2.0_USA_FW3.03_A3D9CF51.zip) and extract it
2. Check that your ISO's CRC32 is `A3D9CF51`
3. Apply `CrystalEncore_v2.0.bps` with a BPS patcher (for example [Floating IPS](https://github.com/Alcaro/Flips) or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)) and save the result as a new ISO
4. Check that the patched ISO's CRC32 is `0336DFC5`; full hashes are in `CHECKSUMS.txt`
5. Play it in [PPSSPP](https://www.ppsspp.org/)

## Getting started

- Choose **New Game** and confirm English on the Language screen
- Select a character's portrait and use **L/R** to browse all 26 jobs, duplicates allowed
- In the field, open the menu and use **Job** and **Ability** to change jobs and equip learned abilities any time outside battle
- Character EXP and job ABP are earned separately, and learned abilities stay learned when you change job
- Use the in-game **Save** command, and saves from v1.0, v1.1 and v1.2 load in v2.0
- In the menu, open **Formation** and pick the same member twice to move them to the back row or bring them forward

## Features

- **26 jobs** from Freelancer to Necromancer, including the four GBA jobs, each with FFV Advance's stats, commands and abilities
- **FFV Advance battle math**: damage, hit and evade, criticals, elements, Two-Handed, magic and healing, with 4-digit HP up to 9999
- **All FFV Advance magic**: White, Black, Red, Time, Blue and Gaia, learned once for the whole party and sold by story stage, plus every summon
- **Every job command**: Mix, Combine, Mimic, Dualcast, Spellblade, Jump, Throw, Steal, Dances, Sing, Animals, Predict, Condemn, Oath, Dark Arts and the rest
- **The full catalog**: 114 weapons, 89 armor pieces and 61 items with FFV Advance stats, job rules and prices, plus Dual-Wield and weapon specials
- **Back row, wind and water**: FFV Advance's row rule and the two elements FF1 lacks, with weaknesses and resistances on FF1's monsters
- **Statuses the FFV Advance way**: Mini sprites for every job, the frog, Float, Image, tints, outlines and the Doom countdown
- **New art, AI-generated under Retch's direction**: summon backgrounds, command effects, attacks for bows, whips, spears, rods, staves, flails, ninja knives, harps and bells, the thrown Shuriken, knight sword cuts, the Drink burst and the field frog
- **Japanese and Japanese Kana**: every job, ability, spell, item, menu line and battle line the mod adds is in Japanese, in the game's own kana style
- **Balanced**: bosses tuned for the expected level without grinding, and Shinryu is the superboss, so plan on about level 99

The complete list is in `README_v2.0.txt` inside the ZIP.

## Screenshots

<p align="center">
  <img src="screenshots/crystal_encore_v2.0.gif" alt="Crystal Encore v2.0 in motion: the Job menu, battles and the Japanese Kana menus" width="480">
</p>

Highlights from v2.0. **[See all 53 screenshots in the gallery](GALLERY.md)**: towns, dungeons, menus, shops, 30 real fights and the Japanese menus.

| [![New Game job selection](screenshots/02-new-game-jobs.png)](screenshots/02-new-game-jobs.png) | [![The party in Cornelia](screenshots/03-town-cornelia.png)](screenshots/03-town-cornelia.png) |
| --- | --- |
| New Game job selection | The party in Cornelia |

| [![The Job list](screenshots/08-jobs.png)](screenshots/08-jobs.png) | [![Excalibur cuts Gargoyles](screenshots/22-knight-sword.png)](screenshots/22-knight-sword.png) |
| --- | --- |
| The Job list | Excalibur cuts Gargoyles |

| [![Bahamut, Mega Flare](screenshots/38-bahamut.png)](screenshots/38-bahamut.png) | [![Firaga on Vampires in the Mirage Tower](screenshots/32-black-magic-firaga.png)](screenshots/32-black-magic-firaga.png) |
| --- | --- |
| Bahamut, Mega Flare | Firaga on Vampires in the Mirage Tower |

| [![The Items menu in Japanese Kana](screenshots/48-japanese-items.png)](screenshots/48-japanese-items.png) | [![Black Magic in battle with Japanese descriptions](screenshots/51-japanese-battle-magic.png)](screenshots/51-japanese-battle-magic.png) |
| --- | --- |
| The Items menu in Japanese Kana | Black Magic in battle with Japanese descriptions |

## Known limitations

- FF1 has no ATB gauge, so battles still run in rounds, and Haste and Slow change both the number of attacks and when a member acts in the round
- In Japanese and Japanese Kana, the few screens that use the large font leave out the descriptions of the mod's items, spells and equipment, while the menus show them in Japanese
- In Japanese and Japanese Kana, a few of the longest names can be cut short in narrow lists

## FAQ

**Do monsters have MP?**
FF1 monsters have no MP stat, so each monster gets an MP pool at the start of every battle (battle level x 10, up to 999). It is there so Osmose, Mystery Waltz, Lance and other MP drains work as in FFV Advance and Libra can show it. Monster AI never reads or spends it, so monster behaviour and spellcasting are FF1's.

**Which version of the game do I need?**
The USA PSP release, `ULUS-10251`, with CRC32 `A3D9CF51`. Other regions and revisions won't work.

**Does it run on a real PSP?**
v1.0 crashed at boot on PS Vita, and very likely on PSPs. v1.1 fixes that fault, leaves more memory to the PSP's system modules, removes four trap instructions the original game never uses, and passes every test in an emulator held to PSP-1000 limits (memory size, aligned memory access, texture sizes, unused memory filled with garbage, UMD-speed file reads). It has not been confirmed on a real device yet, so reports are welcome.

**Can I keep my old save?**
Saves from v1.0, v1.1 and v1.2 load in v2.0. Saves from the original game or from versions before v1.0 were not tested.

**Is it hard?**
Bosses are balanced for a party at the expected level without grinding. Chaos and the Fiends are real fights; Shinryu is meant for the very end.

## Reporting bugs

Open an [issue](https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/issues) with your emulator version, your patched ISO's CRC32, where it happened, and the jobs, abilities or gear involved. For a save problem, say whether you used an in-game save or a PPSSPP save state.

## Credits

- Crystal Encore by Retch, AI-directed, and all new art is AI-generated under Retch's direction
- Special thanks to **Bakuma1997** for naming the mod

*AI-Directed by Retch*

Final Fantasy is a trademark of Square Enix. This is an unofficial fan patch, not affiliated with or endorsed by Square Enix, and it contains no game data.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
