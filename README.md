<h1 align="center">Final Fantasy I: Crystal Encore (FF5 Jobs)</h1>

<p align="center">
  <img src="screenshots/01-title.png" alt="Crystal Encore title screen" width="480">
</p>

<p align="center">
  <b>Final Fantasy I for PSP, rebuilt around the job system of Final Fantasy V Advance</b><br>
  By Retch
</p>

<p align="center">
  <a href="https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/releases/download/v1.0/Final_Fantasy_I_Crystal_Encore_v1.0_USA_FW3.03_A3D9CF51.zip"><b>Download v1.0</b></a>
  ·
  <a href="https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/releases/tag/v1.0">Release notes</a>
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
| Patched ISO CRC32 | `6C6D53B6` |

1. Download the [v1.0 ZIP](https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/releases/download/v1.0/Final_Fantasy_I_Crystal_Encore_v1.0_USA_FW3.03_A3D9CF51.zip) and extract it
2. Check that your ISO's CRC32 is `A3D9CF51`
3. Apply `CrystalEncore_v1.0.bps` with a BPS patcher (for example [Floating IPS](https://github.com/Alcaro/Flips) or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)) and save the result as a new ISO
4. Check that the patched ISO's CRC32 is `6C6D53B6`; full hashes are in `CHECKSUMS.txt`
5. Play it in [PPSSPP](https://www.ppsspp.org/)

## Getting started

- Choose **New Game** and confirm English on the Language screen
- Select a character's portrait and use **L/R** to browse all 26 jobs; duplicates are allowed
- In the field, open the menu and use **Job** and **Ability** to change jobs and equip learned abilities any time outside battle
- Character EXP and job ABP are earned separately, and learned abilities stay learned when you change job
- Use the in-game **Save** command; saves from earlier versions were not tested with v1.0, so start a new game

## Features

- **26 jobs** from Freelancer to Necromancer, including the four GBA jobs, each with FFV Advance's stats, commands and abilities
- **FFV Advance battle math**: damage, hit and evade, criticals, elements, Two-Handed, magic and healing, with 4-digit HP up to 9999
- **All FFV Advance magic**: White, Black, Red, Time, Blue and Gaia, learned once for the whole party and sold by story stage, plus every summon
- **Every job command**: Mix, Combine, Mimic, Dualcast, Spellblade, Jump, Throw, Steal, Dances, Sing, Animals, Predict, Condemn, Oath, Dark Arts and the rest
- **The full catalog**: 114 weapons, 89 armor pieces and 61 items with FFV Advance stats, job rules and prices; Dual-Wield and weapon specials
- **Statuses the FFV Advance way**: Mini sprites for every job, the frog, Float, Image, tints, outlines and the Doom countdown
- **New art by Retch**: summon backgrounds, command effects, bow, whip and spear attacks, the thrown Shuriken, knight sword cuts and the Drink burst
- **Balanced**: bosses tuned for the expected level without grinding; Shinryu is the superboss, so plan on about level 99

The complete list is in `README_v1.0.txt` inside the ZIP.

## Screenshots

All screenshots are from v1.0 in PPSSPP. Select any image to open it full size.

### Exploring

| **The title screen with Crystal Encore under the Final Fantasy logo** | **New Game job selection** |
| --- | --- |
| [![The title screen with Crystal Encore under the Final Fantasy logo](screenshots/01-title.png)](screenshots/01-title.png) | [![New Game job selection](screenshots/02-new-game-jobs.png)](screenshots/02-new-game-jobs.png) |

| **The party in Cornelia** | **The party in Crescent Lake** |
| --- | --- |
| [![The party in Cornelia](screenshots/03-town-cornelia.png)](screenshots/03-town-cornelia.png) | [![The party in Crescent Lake](screenshots/04-town-crescent-lake.png)](screenshots/04-town-crescent-lake.png) |

| **Mount Gulg, beside the lava** | **The Sunken Shrine** |
| --- | --- |
| [![Mount Gulg, beside the lava](screenshots/05-dungeon-mount-gulg.png)](screenshots/05-dungeon-mount-gulg.png) | [![The Sunken Shrine](screenshots/06-dungeon-sunken-shrine.png)](screenshots/06-dungeon-sunken-shrine.png) |

### Menus and shops

| **The main field menu with Job and Ability** | **The Job list** |
| --- | --- |
| [![The main field menu with Job and Ability](screenshots/07-field-menu.png)](screenshots/07-field-menu.png) | [![The Job list](screenshots/08-jobs.png)](screenshots/08-jobs.png) |

| **Equipping learned abilities** | **Status screen of a level 62 Ranger** |
| --- | --- |
| [![Equipping learned abilities](screenshots/09-abilities.png)](screenshots/09-abilities.png) | [![Status screen of a level 62 Ranger](screenshots/10-status-ranger.png)](screenshots/10-status-ranger.png) |

| **Status screen of a level 48 Samurai with the Masamune** | **Equipment with the Silver Bow and the new bow icon** |
| --- | --- |
| [![Status screen of a level 48 Samurai with the Masamune](screenshots/11-status-samurai.png)](screenshots/11-status-samurai.png) | [![Equipment with the Silver Bow and the new bow icon](screenshots/12-equipment.png)](screenshots/12-equipment.png) |

| **The Items menu with FFV Advance items** | **A White Mage field Magic menu** |
| --- | --- |
| [![The Items menu with FFV Advance items](screenshots/13-items.png)](screenshots/13-items.png) | [![A White Mage field Magic menu](screenshots/14-white-magic-menu.png)](screenshots/14-white-magic-menu.png) |

| **A weapon shop with rods, harps, whips and their icons** | **An armor shop with FFV Advance gear** |
| --- | --- |
| [![A weapon shop with rods, harps, whips and their icons](screenshots/15-weapon-shop.png)](screenshots/15-weapon-shop.png) | [![An armor shop with FFV Advance gear](screenshots/16-armor-shop.png)](screenshots/16-armor-shop.png) |

| **A White Magic shop selling FFV Advance spells** |   |
| --- | --- |
| [![A White Magic shop selling FFV Advance spells](screenshots/17-magic-shop.png)](screenshots/17-magic-shop.png) |   |

### Jobs in battle

| **A Samurai picks Zeninage on the plains near Cornelia** | **A Ranger fires at Zombies in the Marsh Cave** |
| --- | --- |
| [![A Samurai picks Zeninage on the plains near Cornelia](screenshots/18-samurai-zeninage.png)](screenshots/18-samurai-zeninage.png) | [![A Ranger fires at Zombies in the Marsh Cave](screenshots/19-ranger-bow.png)](screenshots/19-ranger-bow.png) |

| **A Beastmaster whips a Gray Ooze** | **A Dragoon spears Cobras in the Cavern of Earth** |
| --- | --- |
| [![A Beastmaster whips a Gray Ooze](screenshots/20-beastmaster-whip.png)](screenshots/20-beastmaster-whip.png) | [![A Dragoon spears Cobras in the Cavern of Earth](screenshots/21-dragoon-spear.png)](screenshots/21-dragoon-spear.png) |

| **Excalibur cuts Piscodemons** | **A Ninja throws a Shuriken at Ogres** |
| --- | --- |
| [![Excalibur cuts Piscodemons](screenshots/22-knight-sword.png)](screenshots/22-knight-sword.png) | [![A Ninja throws a Shuriken at Ogres](screenshots/23-ninja-throw.png)](screenshots/23-ninja-throw.png) |

| **Open Fire on Hellhounds in Mount Gulg** | **A Chemist drinks in the Cavern of Ice** |
| --- | --- |
| [![Open Fire on Hellhounds in Mount Gulg](screenshots/24-cannoneer-open-fire.png)](screenshots/24-cannoneer-open-fire.png) | [![A Chemist drinks in the Cavern of Ice](screenshots/25-chemist-drink.png)](screenshots/25-chemist-drink.png) |

| **Gaia in the Waterfall Cavern** | **Condemn counts down on a Minotaur Zombie** |
| --- | --- |
| [![Gaia in the Waterfall Cavern](screenshots/26-geomancer-gaia.png)](screenshots/26-geomancer-gaia.png) | [![Condemn counts down on a Minotaur Zombie](screenshots/27-oracle-condemn.png)](screenshots/27-oracle-condemn.png) |

| **A Bard sings against Sharks** | **Bladeblitz hits every foe** |
| --- | --- |
| [![A Bard sings against Sharks](screenshots/28-bard-sing.png)](screenshots/28-bard-sing.png) | [![Bladeblitz hits every foe](screenshots/29-gladiator-bladeblitz.png)](screenshots/29-gladiator-bladeblitz.png) |

| **Animals: the Unicorn gallops in** | **A Combine shell bursts on Ogre Chiefs** |
| --- | --- |
| [![Animals: the Unicorn gallops in](screenshots/30-beastmaster-unicorn.png)](screenshots/30-beastmaster-unicorn.png) | [![A Combine shell bursts on Ogre Chiefs](screenshots/31-cannoneer-combine.png)](screenshots/31-cannoneer-combine.png) |

### Magic

| **Firaga on Weretigers in the Mirage Tower** | **Time Magic on Earth Medusas** |
| --- | --- |
| [![Firaga on Weretigers in the Mirage Tower](screenshots/32-black-magic-firaga.png)](screenshots/32-black-magic-firaga.png) | [![Time Magic on Earth Medusas](screenshots/33-time-magic.png)](screenshots/33-time-magic.png) |

| **Holy on Stone Golems in the Flying Fortress** | **Dark Flare on Cerberus in the Earthgift Shrine** |
| --- | --- |
| [![Holy on Stone Golems in the Flying Fortress](screenshots/34-white-magic-holy.png)](screenshots/34-white-magic-holy.png) | [![Dark Flare on Cerberus in the Earthgift Shrine](screenshots/35-dark-flare.png)](screenshots/35-dark-flare.png) |

| **Oath calls the Flaremancer** | **Oath calls the Zombie Dragon** |
| --- | --- |
| [![Oath calls the Flaremancer](screenshots/36-oath-flaremancer.png)](screenshots/36-oath-flaremancer.png) | [![Oath calls the Zombie Dragon](screenshots/37-oath-zombie-dragon.png)](screenshots/37-oath-zombie-dragon.png) |

### Summons

| **Bahamut, Mega Flare** | **Leviathan, Tsunami** |
| --- | --- |
| [![Bahamut, Mega Flare](screenshots/38-bahamut.png)](screenshots/38-bahamut.png) | [![Leviathan, Tsunami](screenshots/39-leviathan.png)](screenshots/39-leviathan.png) |

| **Ifrit, Hellfire** | **Phoenix, Flames of Rebirth** |
| --- | --- |
| [![Ifrit, Hellfire](screenshots/40-ifrit.png)](screenshots/40-ifrit.png) | [![Phoenix, Flames of Rebirth](screenshots/41-phoenix.png)](screenshots/41-phoenix.png) |

| **Golem, Earthen Wall** | **Odin, Zantetsuken** |
| --- | --- |
| [![Golem, Earthen Wall](screenshots/42-golem.png)](screenshots/42-golem.png) | [![Odin, Zantetsuken](screenshots/43-odin.png)](screenshots/43-odin.png) |

| **Shiva, Diamond Dust** |   |
| --- | --- |
| [![Shiva, Diamond Dust](screenshots/44-shiva.png)](screenshots/44-shiva.png) |   |

### Statuses and bosses

| **Float, Mini and a frog against the Pirates** | **Berserk, Old, Doom and a toad Astos** |
| --- | --- |
| [![Float, Mini and a frog against the Pirates](screenshots/45-statuses-float-mini-frog.png)](screenshots/45-statuses-float-mini-frog.png) | [![Berserk, Old, Doom and a toad Astos](screenshots/46-statuses-berserk-old-doom.png)](screenshots/46-statuses-berserk-old-doom.png) |

| **Thundaga on Kraken** | **Excalibur strikes Chaos** |
| --- | --- |
| [![Thundaga on Kraken](screenshots/47-boss-kraken.png)](screenshots/47-boss-kraken.png) | [![Excalibur strikes Chaos](screenshots/48-boss-chaos.png)](screenshots/48-boss-chaos.png) |

## Known limitations

- FF1 has no ATB, back row, wind or water element, so those parts of FFV Advance can't apply
- After a job change, the menu portrait updates when the menu is reopened
- Rod, staff, flail, ninja knife, harp and bell attacks use FF1's swings
- The Japanese menu labels for the new commands are placeholders

## FAQ

**Which version of the game do I need?**
The USA PSP release, `ULUS-10251`, with CRC32 `A3D9CF51`. Other regions and revisions won't work.

**Does it run on a real PSP?**
v1.0 was tested in PPSSPP. Real hardware was not tested.

**Can I keep my old save?**
Saves from the original game or earlier Crystal Encore versions were not tested with v1.0. Start a new game.

**Is it hard?**
Bosses are balanced for a party at the expected level without grinding. Chaos and the Fiends are real fights; Shinryu is meant for the very end.

## Reporting bugs

Open an [issue](https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/issues) with your emulator version, your patched ISO's CRC32, where it happened, and the jobs, abilities or gear involved. For a save problem, say whether you used an in-game save or a PPSSPP save state.

## Credits

- Crystal Encore by Retch; all new art by Retch
- Special thanks to **Bakuma1997** for naming the mod

*AI-Directed by Retch*

Final Fantasy is a trademark of Square Enix. This is an unofficial fan patch, not affiliated with or endorsed by Square Enix, and it contains no game data.
