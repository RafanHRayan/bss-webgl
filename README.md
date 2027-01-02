<div align="center">

# Bee Swarm Simulator WebGL Edition

[![Original](https://img.shields.io/badge/Original-Play-30d158?style=for-the-badge)](https://dddatt.github.io/bss)

[![Play](https://img.shields.io/badge/Game-Play-30d158?style=for-the-badge)](https://rafanhrayan.github.io/bss-webgl/)<br>[![Wiki](https://img.shields.io/badge/Wiki-Open-ff4245?style=for-the-badge)](https://github.com/RafanHRayan/bss-webgl/wiki)

An HTML remake of Bee Swarm Simulator, made with WebGL2 and JavaScript.

<img src="icon-image.png" alt="Basic bee winking." width="15%" />

</div>

This is a version of [dddatt's](https://github.com/Dddatt) Bee Swarm Simulator WebGL remake, intended to fix bugs and make improvements. You can see the changes made on the GitHub releases page for this fork.

> [!WARNING]
> AI was used to assist with coding. All ideas used from the original Bee Swarm Simulator are all owned by Onett.
> 
> Most edits are things that improve user experience rather than bring new content.

# Roadmap

## General

### Additions

- [ ] Add the Hydroponic and Heat-Treated Planters to both HQs.
  - [ ] Also add a quest requirement for both.
- [ ] Add more stuff to Bee Bear's Catalog.
- [ ] Add beequips.
- [x] Give a 10% chance that players load in and it's night.
  - [x] If so, Vicious Bee and Moon Sprout chances are 0% to prevent stuff like vic-hopping.
- [x] Make it possible to search through items.
- [ ] Add Honey Hammer (inaccessible without commands) and Coconut Belt (Coconut Cave Shop).
- [x] Puffshroom Blessing for popping any puffshroom rare or higher.
- [x] Make it possible to see bee energy in View Hive UI.
- [x] Raising bees to a level has a missing space in every quest requirement (ex: "Raise 2 Bees to Level2").
- [x] Make Basic Bee's gifted Hive Bonus just x1.2 Pollen instead of all three types being listed to be more concise. Same with other bees too.
- [ ] Make everything time-based (effect durations, playtime badge, chances for events (puffshrooms, sprouts, etc.), etc.) not ever happen and completely freeze when the game is tabbed out except for cooldowns (item cooldowns, machine cooldowns, mob respawn times, etc.)
- [ ] Add headings to every menu.
- [ ] Add the Wealth Clock.
  - [ ] Gold Stopwatch item?
- [ ] Add toggle in settings for switching between percentage addition or decimal multiplication for modifiers (ex: +12% or x1.2).
- [ ] Hive View UI can show individual attack.

### Overhauls and Revamping

- [ ] "Jelly until" confirmations and overhaul.
- [x] Overhaul Bees menu.
  - [x] See amount of each bee type in hive.
  - [x] See which gifted types have been discovered.
- [ ] Overhaul shop menus.
- [ ] Texture revamping.
  - [ ] Token Link and Moon Charm especially, but use images to improve all item and ability textures.
  - [x] Make icons bigger in tokens.
- [ ] Replace all of Wall Art with The Lid.

### Fixes

- [ ] Fix quest container borders (give images).
- [ ] Do 20 Bee Gate machines have an extended interaction box?
- [ ] Fix festive gifts spawning two tokens in one spot.
- [ ] Message log logic.
  - [x] Group message logs by source.
  - [ ] How many can be visible at once.
  - [ ] How long before they vanish.
- [ ] Fix night bell transition to night.
- [ ] Show ticket reward in badges menu.
- [ ] Make the tab bar y-position dependent on the three rows (for effects, gear, and passives) only when there are four rows.
- [ ] Fix a bug where dragging items onto bee hive slots doesn't always hover over the correct bee.
- [ ] Specific order of gear and add tools to the list too.
- [ ] Fix sprout growth.
  - [ ] Pollen remaining occluded by actual sprout model.
  - [ ] Sprout doesn't grow incrementally.
- [ ] Make mobs actually pounce instead of how they right now.
- [ ] Lower Playtime badge requirements.
- [ ] Change effect of bees attacking to bee a red line from bee to mob.
- [ ] Some sounds can be heard from anywhere on the map (ex: sprouts spawning).

## Dialogue Revamp

- [ ] Overhaul dialogue.
  - [ ] Black Bear (in progress)
    - [ ] Give Black Bear repeatable quests.
  - [ ] Mother Bear
  - [ ] Brown Bear
  - [ ] Panda Bear
  - [ ] Science Bear
  - [x] Polar Bear
  - [ ] Datsocool
    - [x] Replace "Fake Onnet" on the Beesmas Tree to "Datsocool".
  - [ ] Gifted Bucko Bee
  - [ ] Gifted Riley Bee
  - [ ] Spirit Bear (i'm cooked for this)
  - [ ] B.B.M.
    - [ ] Replace every instance of Bubble HBee Man with "Bubble Bee Man".
      - [ ] Abbreviate his name with "B.B.M." instead, too.
    - [ ] Find a way to replace his model with something more accurate.
  - [ ] Gummy Bear
  - [ ] Bee Bear

## Audios

- [ ] All the beesmas stuff.
    - [x] Honey Wreath
    - [x] Gingerbread House (no sounds)
    - [x] Beesmas Feast
    - [x] Beesmas Lights
    - [x] Stockings
    - [x] Snow Bear (no sounds)
    - [x] Samovar
    - [x] Snow Machine (no sounds)
    - [x] Honeyday Candles
    - [x] B.B.M.'s Naughty List
    - [ ] Gummy Beacon
    - [x] Wall Art
    - [ ] Galentine Shrine (no sound; remove the sound)
- [x] Sprout sounds.
- [x] Bubble pop sound.
- [x] Coconut impact sound.
- [ ] Mondo Chick noises.
- [ ] All items if they have one.
- [x] Bee level up sound.
- [x] Bee hatched sound for each rarity.