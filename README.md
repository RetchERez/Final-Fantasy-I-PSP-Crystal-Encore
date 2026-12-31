<h1 align="center">Final Fantasy I: Crystal Encore (FF5 Jobs)</h1>

<p align="center">
  <img src="screenshots/01-title.png" alt="Crystal Encore title screen" width="480">
</p>

<p align="center">
  <b>Final Fantasy I for PSP, rebuilt around the job system of Final Fantasy V Advance</b><br>
  By Retch
</p>

<p align="center">
  <a href="https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/releases/download/v1.3/Final_Fantasy_I_Crystal_Encore_v1.3_USA_FW3.03_A3D9CF51.zip"><b>Download v1.3</b></a>
  ·
  <a href="https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/releases/tag/v1.3">Release notes</a>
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
| Patched ISO CRC32 | `7CD53AA9` |

1. Download the [v1.3 ZIP](https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/releases/download/v1.3/Final_Fantasy_I_Crystal_Encore_v1.3_USA_FW3.03_A3D9CF51.zip) and extract it
2. Check that your ISO's CRC32 is `A3D9CF51`
3. Apply `CrystalEncore_v1.3.bps` with a BPS patcher (for example [Floating IPS](https://github.com/Alcaro/Flips) or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)) and save the result as a new ISO
4. Check that the patched ISO's CRC32 is `7CD53AA9`; full hashes are in `CHECKSUMS.txt`
5. Play it in [PPSSPP](https://www.ppsspp.org/)

## Getting started

- Choose **New Game** and confirm English on the Language screen
- Select a character's portrait and use **L/R** to browse all 26 jobs, duplicates allowed
- In the field, open the menu and use **Job** and **Ability** to change jobs and equip learned abilities any time outside battle
- Character EXP and job ABP are earned separately, and learned abilities stay learned when you change job
- Use the in-game **Save** command, and saves from v1.0, v1.1 and v1.2 load in v1.3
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
- **Balanced**: bosses tuned for the expected level without grinding, and Shinryu is the superboss, so plan on about level 99

The complete list is in `README_v1.3.txt` inside the ZIP.

## Screenshots

A few highlights from v1.0. **[See all 48 screenshots in the gallery](GALLERY.md)**: towns, dungeons, menus, shops and 31 real fights across the game.

| [![New Game job selection](screenshots/02-new-game-jobs.png)](screenshots/02-new-game-jobs.png) | [![The party in Cornelia](screenshots/03-town-cornelia.png)](screenshots/03-town-cornelia.png) |
| --- | --- |
| New Game job selection | The party in Cornelia |

| [![The main field menu with Job and Ability](screenshots/07-field-menu.png)](screenshots/07-field-menu.png) | [![A Ranger fires at Zombies in the Marsh Cave](screenshots/19-ranger-bow.png)](screenshots/19-ranger-bow.png) |
| --- | --- |
| The main field menu with Job and Ability | A Ranger fires at Zombies in the Marsh Cave |

| [![Bahamut, Mega Flare](screenshots/38-bahamut.png)](screenshots/38-bahamut.png) | [![Float, Mini and a frog against the Pirates](screenshots/45-statuses-float-mini-frog.png)](screenshots/45-statuses-float-mini-frog.png) |
| --- | --- |
| Bahamut, Mega Flare | Float, Mini and a frog against the Pirates |

| [![Oath calls the Flaremancer](screenshots/36-oath-flaremancer.png)](screenshots/36-oath-flaremancer.png) | [![Excalibur strikes Chaos](screenshots/48-boss-chaos.png)](screenshots/48-boss-chaos.png) |
| --- | --- |
| Oath calls the Flaremancer | Excalibur strikes Chaos |

## Known limitations

- FF1 monsters have no MP stat, so each monster gets a temporary MP pool at the start of every battle (battle level x 10, up to 999) only so Osmose, Mystery Waltz, Lance and other MP drains and MP damage work as in FFV Advance and Libra shows it
- Monster AI never reads or spends this MP, so monster behaviour and spellcasting are unchanged from FF1
- FF1 has no ATB, so turn order is FF1's and Haste and Slow change attacks per turn instead of speed
- In Japanese and Japanese Kana, the names and messages this mod adds are in English
- In Japanese and Japanese Kana, long English names can be cut short in the lists
- In Japanese and Japanese Kana, the Camp command list is tight and the taller letters overlap

## FAQ

**Which version of the game do I need?**
The USA PSP release, `ULUS-10251`, with CRC32 `A3D9CF51`. Other regions and revisions won't work.

**Does it run on a real PSP?**
v1.0 crashed at boot on PS Vita, and very likely on PSPs. v1.1 fixes that fault, leaves more memory to the PSP's system modules, removes four trap instructions the original game never uses, and passes every test in an emulator held to PSP-1000 limits (memory size, aligned memory access, texture sizes, unused memory filled with garbage, UMD-speed file reads). It has not been confirmed on a real device yet, so reports are welcome.

**Can I keep my old save?**
Saves from v1.0, v1.1 and v1.2 load in v1.3. Saves from the original game or from versions before v1.0 were not tested.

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
