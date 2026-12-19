# King's Field Additional I (PSP) English translation v1.0.4

An unofficial fan translation patch for **King's Field Additional I** (キングスフィールド アディショナルI).
It contains only the changes to the game's disc image, not the game. You need your own disc image
of **King's Field Additional I (Japan, Asia)**, the Redump dump (ULJS-00070, also listed as UCAS-40100).

Additional I is a first-person dungeon crawler in the King's Field series, created by FromSoftware.
It has a town, gambling games, and twelve floors to explore.

Ten years after the Verdite Turmoil, a young mercenary wakes from a year-long sleep to find his
company destroyed in the Labyrinth beneath the Holy Land of Rikistria. In the town of Trauzit, above
the Labyrinth where the exiled "Plunder King" is said to hide, he goes back down alone to learn what
became of his comrades.

**[Download the patch (v1.0.4)](https://github.com/suddenlythis/kings-field-additional-i-psp-english/releases/tag/v1.0.4)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" width="720" alt="The title screen">
</p>

## Progress

Version 1.0.4: all the text, the pictures with text and the movie captions are translated.

| Area | Status | Details |
|---|---|---|
| Story and characters | Done | All dialogue, signs, notes, and the townsfolk, the tavern and the people of the Labyrinth on all twelve floors |
| Items and magic | Done | Every item, weapon, armor and spell name, and their descriptions |
| Menus and system text | Done | The camp menu, the status screen, the shop, the inn, the smithy, the pause menu and its controls screen, the settings screen, pickup and battle messages |
| Tavern games | Done | The rules and messages of High & Low, poker, roulette and blackjack |
| Pictures with text | Done | The town map, the status panels, the shop panels, the HUD labels, the roulette help screen and the puzzle buttons, redrawn in English |
| Movies | Done | The captions burned into the opening and the two ending movies, replaced with English |
| Saving | Done | The save, load and Memory Stick messages, and the location name written into each save file |
| Tested on | PPSSPP | |

Details are in [What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

| | |
|---|---|
| Released | 20 July 2006, Japan |
| Developer and publisher | FromSoftware |
| Director | Nozomu Iwai |
| Producer | Atsushi Taniguchi |
| Platform | PlayStation Portable |
| Product code | ULJS-00070 (also UCAS-40100) |

It was never released in English. FromSoftware's King's Field series is the forerunner of Demon's
Souls and Dark Souls, and Additional I and its sequel, Additional II, are the last new King's Field
games so far.

**Not like the other King's Field games.** Additional I is not a port of an earlier game. It runs on
FromSoftware's "Adventure Player" engine: instead of the free-roaming 3D of the earlier games, you
move step by step and turn on the spot through pre-drawn corridors, and monsters are fought in
separate encounters. The battles are still in real time, so timing matters as it does in the earlier
games.

**The story.** Ten years after the Verdite Turmoil, strife has still not ended. In Rikistria, in the
south of the continent, lies a labyrinth called the Holy Land, where a king once called the Plunder
King is said to hide. Those who fear his return have sent mercenary company after mercenary company
down to prove him dead. The hero's company was caught in a trap and broke apart, and he woke a year
later. Now there is talk in town of someone still wandering the Labyrinth, whether a survivor or a
ghost of the company.

**How it plays.** Trauzit is your base: the shop, the inn, the smithy, the Highway and the tavern
with its casino. Below it, the Labyrinth goes down floor by floor, with traps, hidden doors and
people who need something from you. Battles are in real time and in first person. Monsters wind up
before they strike: raise your shield to guard, and swing your weapon when the POWER gauge is full for
the most damage. Spells have their own MAGIC gauge, and you learn them by using magic stones, one for
each element. You gain levels, your weapons wear down and need the smithy, everything you carry has
weight, and you can only carry twelve kinds of item, so you go back to town often.

**The sequel.** After the ending, Additional I offers to save clear data. Keep it. King's Field
Additional II can read it with DATA CONVERT on its title screen and carry your game in Additional I
over into its story. This works with the English patches for both games. The English patch for
Additional II is at
[kings-field-additional-ii-psp-english](https://github.com/suddenlythis/kings-field-additional-ii-psp-english).

## Screenshots

| | |
|---|---|
| ![The title screen](screenshots/01_title.png) | ![The town of Trauzit](screenshots/02_town.png) |
| ![The Labyrinth Gate](screenshots/03_labyrinth_gate.png) | ![A Green Slime attacks](screenshots/04_battle_slime.png) |
| ![A hit on the Green Slime](screenshots/05_battle_hit.png) | ![A warrior in the tavern](screenshots/06_tavern_warrior.png) |
| ![The smithy](screenshots/07_smithy.png) | ![The landlady's daughter in the tavern](screenshots/08_daughter.png) |
| ![The bard offers a song](screenshots/09_bard_song.png) | ![Equipment and the item info box](screenshots/10_equipment.png) |
| ![A Mad Dog in the Labyrinth](screenshots/11_battle_maddog.png) | ![The casino dealer's games](screenshots/12_casino_dealer.png) |
| ![Blackjack](screenshots/13_blackjack.png) | ![Buying at the shop](screenshots/14_shop.png) |
| ![The Moss-Grown Ruins](screenshots/15_labyrinth.png) | ![A floor map](screenshots/16_map.png) |

## How to Patch

In short, patch your `King's Field - Additional I (Japan, Asia).iso` with the `.xdelta` file and
save the result as a new `.iso`. The image is large, so xdelta3 needs the `-B` option.

Full instructions, with the checksums to verify your image and the result, are in
[INSTALL.md](INSTALL.md).

Updating from an earlier version of the patch? Apply the new patch to the original Japanese
`.iso` again, not to an image you have already patched.

## About this translation

**Names.** Names follow the earlier English King's Field games where the series shares them
(Verdite, the Moonlight Sword, Guyra). Money is shown as a number followed by G.
The two main place names, リキストリア and トラウジト, have no official English spelling, and
other spellings such as "Liquistoria", "Toragito" and "Traujito" can be found online. This
translation uses **Rikistria** and **Trauzit**: a reading that follows the sounds of the Japanese
name, written the way a Western fantasy place name would be, in the manner of the series' own
Verdite.

**Room.** Some names are shorter than a literal translation would be, because the game leaves little
room for them. Location and character name plates hold 16 letters ("Labyrinth Gate", "Foreign
Blade") and item lists 17 ("Fire Dragonstone", "Lt.'s Pendant"). In the item info boxes the damage
types are two-letter codes (SL ST PR FR EA WN WA LT DK for Slash, Strike, Pierce, Fire, Earth, Wind,
Water, Light and Dark), where the Japanese has one kanji each.

## What was changed in the game

Nothing about the rules or the content was changed.

- The game's font has English letters, placed so that they draw cleanly at upscaled resolutions.
- Text that grew was repacked inside the game's own data files.
- The pictures with text were redrawn in English in the style of the originals.
- The movie captions were blurred out line by line, replaced with English and re-encoded. Sound and
  timing are untouched.
- The title screen has a line for the English version.
- The disc image stays the same size.

## Not translated

- The save and load screens themselves (the list of saves, "Save completed." and so on), which are
  drawn by the PSP system, not by the game. They appear in the language your PSP or emulator is set
  to.

## Known issues

- Saves made with the original Japanese game keep their Japanese location name in the save list
  until you save again.
- In battle the damage messages have wide gaps ("Took   3   damage"). The game draws the pieces of
  the message at fixed places.

If you find a problem, please open an issue and say where in the game it happened, with a screenshot
if you can.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0.4 | 2026-12-19 | Sound effects were fixed |
| v1.0.3 | 2026-12-13 | Movies fixed for real PSP hardware, where the game could crash when a movie played (for example after choosing New Game). The movies look and sound the same |
| v1.0.2 | 2026-12-12 | Clearer wording for two captions in the opening movie |
| v1.0.1 | 2026-12-12 | Item info boxes use PR, FR, WN and LT for Pierce, Fire, Wind and Light, because a capital I looked like a 1 in the game font ("FI00" read as "F100") |
| v1.0 | 2026-12-12 | First release. All text, pictures with text, movie captions |

---

This is an unofficial, non-commercial fan work. King's Field Additional I is (c) 1994-2006
FromSoftware, Inc. This work is not affiliated with or endorsed by FromSoftware. Please support the
official releases. The patch contains no game data that can be used without an original disc image.
