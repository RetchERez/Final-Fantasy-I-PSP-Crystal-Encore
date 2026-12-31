# Changelog

## v2.0 (2026-12-31)

Patched ISO CRC32 `0336DFC5`. Saves from v1.0, v1.1 and v1.2 load in v2.0. v1.3 was never released, and its fixes are part of v2.0.

### Japanese
- Japanese and Japanese Kana show every name, description, menu line and battle line this mod adds in Japanese, written in kana in the style of the game's own text: jobs, abilities, commands, spells, items, weapons, armor, the Job and Ability screens and the victory lines. Before, they were in English
- The Japanese fonts gained the kana and marks these names need
- Camp Job and Ability screens use the same row spacing as the Camp menu, so Japanese text no longer overlaps there
- Camp menu: the nine commands use the original game's row spacing again, so they no longer overlap in Japanese and Japanese Kana, and the windows below them moved down to make room

### Battle
- Haste and Slow also change turn order: a hasted member tends to act sooner in the round and a slowed one later, on top of the extra or lost attacks

### Menus
- The Status screen names the row (Front or Back)

### Fixes
- Fixed a crash when leaving Configuration > Controls after changing the confirm button ([issue 3](https://github.com/RetchERez/Final-Fantasy-I-PSP-Crystal-Encore/issues/3))

## v1.2 (2026-12-14)

Patched ISO CRC32 `DF510686`. Saves from v1.0 and v1.1 load in v1.2.

- Teleport can be cast from the menu, as FFV Advance allows: in Magic, a character who can cast Time Lv.3 (a Time Mage who learned Time Lv.3, or any job with Time Lv.3 or higher equipped) finds Teleport in the Lv.3 row; it costs 15 MP and takes the party out of the dungeon, as FF1's Exit did
- It keeps FF1's Exit rules: it works in dungeons and towns, not on the world map, and not on the Soul of Chaos floors, where the original game refuses Exit too
- Teleport in battle is unchanged

## v1.1 (2026-12-14)

Patched ISO CRC32 `CFCB1345`. Saves from v1.0 load in v1.1.

### Real hardware
- Fixed the crash at boot on PS Vita (error C1-2858-3 after the boot screen), which very likely hit real PSPs too: a data table sat at an odd address
- Every automated test now also runs in an emulator held to PSP-1000 limits: 24 MB of memory, no unaligned memory access, PSP texture sizes; a test now fails on any CPU fault, and the main suites run again with unused memory filled with garbage and with file reads slowed to UMD speed, as on a real PSP
- The game leaves more memory to the PSP's own sound and video modules: about 400 KB is free at the tightest moment (the opening movie) where the larger program had left about 50 KB, as measured in the emulator; the original game leaves about 800 KB
- Removed four divide-trap instructions from the random rolls of the code this mod is built on; the original game uses none and the emulator does not implement them, so a real PSP could have stopped there
- The build now refuses any instruction kind the original game's code never uses, apart from three ordinary ones
- The Japanese battle fonts fit the PSP's 512-pixel texture limit

### Back row
- In the menu, open Formation and pick the same member twice to move them to the back row; do it again to bring them forward
- A back-row member deals half physical damage and takes half, as in FFV Advance
- Bows, whips, harps, bells, boomerangs, rods, flails and the other long-range weapons ignore rows; so do Jump and the Healing Staff and Power Staff, whose attack is a spell
- The Long Reach ability lets any weapon hit at full power from the back row
- Back-row members stand further back in battle and to the right in the menu; while Formation is open, a line under the party says how to change row

### Wind and water
- Aero, Aera, Aeroga, Syldra, Hellwind, Gust, Wind Slash, Desert Storm and Hurricane are wind
- Aqua Breath, Leviathan, the Water Scroll, Combine's Water shot, Tsunami, Big Wave, Waterfall and Deluge are water
- The Air Knife, Wind Spear and Wind Slash strike with wind
- Flying monsters are weak to wind; fire monsters, Marilith and Rubicante included, are weak to water
- Sea monsters resist water; the Air Elemental, Tiamat and Barbariccia resist wind; monsters that resisted every element resist the two new ones as well
- FF1's own eight elements are unchanged on every monster

### Fixes
- A New Game started after a Game Over kept the last party's learned Blue, White and Black spells and Dark Arts; they are cleared now
- Zeninage did nothing to a foe whenever the weapon swing behind it missed; it now always lands, as in FFV Advance
- Victory lines can show + and %: "Gained HP +10%!"
- Japanese and Japanese Kana: New Game no longer hangs on a white screen; menu text breaks lines again instead of showing a stray letter; battle and victory numbers are back
- Japanese and Japanese Kana: the new battle commands show their own names instead of placeholder text, and the ABP and ability lines on the victory screen are no longer blank; this mod's own text is in English
- Japanese and Japanese Kana: the Items list no longer freezes once the bag holds one of this mod's items, weapons or armor; the Japanese name tables now cover every item, spell, weapon and armor
- Some English menu help lines showed a stray 0 at a line break

## v1.0 (2026-11-29)

The full release. Patched ISO CRC32 `FC77E211`.

### Battle and balance
- FFV Advance's damage, hit and evade, criticals, elements, Two-Handed, magic and healing formulas
- FFV Advance job stats, with HP up to 9999 and 4-digit HP everywhere, including saves
- FF1 monsters keep their own data, converted at battle time so every fight is paced like FFV Advance
- Bosses balanced for the expected level without grinding; Chaos and both Tiamat fights tuned to stay real fights
- Monster death and status attacks hit at fair odds
- Poison takes 1/16 of max HP; a toad can only Fight or cast Toad; Reflect from spells wears off
- Undead foes are hurt by healing and killed by Raise and Phoenix Down

### Magic
- White, Black and Red Magic are FFV Advance's 36 spells, learned once for the whole party and sold by story stage
- Time Magic, Gaia and all 30 Blue Magic spells, learned from FF1's own monsters
- Every summon, with FFV Advance's power and entrance and its own background for Bahamut, Leviathan, Syldra, Ifrit and Phoenix
- Odin's Zantetsuken can fail into Gungnir; Chocobo, Fat Chocobo and Gungnir hit like FFV Advance's physical summons
- Spells that can hit a group switch between one target and all; any spell can be aimed at the other side
- Raise revives at 1/16 HP, Arise at full HP and Phoenix Down at 1/4 HP

### Jobs and commands
- All 26 jobs with FFV Advance commands and abilities
- Job and Ability on the main field menu; each job's ability list follows FFV Advance
- Mix (78 pairs), Combine (48 results), Drink, Throw, Mimic, Dualcast, Spellblade, Dances, Sing, Animals, Predict, Condemn, Oath and Dark Arts
- Steal says "Stole"; Deep Freeze, Meltdown and Curse can hit one foe or all

### Items and equipment
- The full FFV Advance catalog: 114 weapons, 89 armor pieces and 61 items
- Shops, chests, drops and steals placed along FF1's route; legendary weapons in the bonus dungeons
- Dual-Wield and weapon specials such as the Blood Sword, harps and cast-on-hit weapons
- New equipment icons

### Presentation
- Statuses shown the FFV Advance way: Mini sprites for every job, the frog, Float, Image, tints and outlines
- New art, AI-generated under Retch's direction, for summons, command effects, bow, whip, spear, rod, staff, flail, ninja knife, harp and bell attacks, the thrown Shuriken, knight sword cuts, the Drink burst and the field frog
- "Crystal Encore" on the title screen
- New effects play fitting sounds from FF1's own sound set
- The victory screen shows the ABP earned and every ability gained; learning a Dark Art shows its message
- Toad and Mini stay on after battle and show on the map and in the menu; Mini, Toad and Dispel can be cast from the field menu
- Heal and drain numbers show on allies; monsters get a temporary MP pool at battle start (battle level x 10, up to 999; FF1 monsters have no MP stat) so Osmose and other MP drains work; monster AI never spends it
- A hidden character can only Reveal; the menu portrait updates at once after a job change
- Bahamut's relics are Flametongue, the Ice Shield and Titan's Gloves

### Fixes since the v0.90 Beta
- Battle messages show their numbers again (Earned EXP, Obtained gil)

## v0.90 Beta (2026-11-28)

The first public beta: the 26 jobs selectable from New Game, independent job progression, transferable abilities and FFV Advance equipment rules.
