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

- [x] Hotbar fixing.
  - [x] Make hotbar spacing consistent.
  - [x] Show cooldowns visually in each box.
  - [x] Check every item's cooldown and add ones if necessary.
- [x] Revamp UI for when generating or receiving an amulet.
- [x] Digital Bee drives UI.
- [x] Improve mobile.
- [ ] Add stuff to Bee Bear's Catalog.
- [ ] Fix a bug where Beesmas quests disappear the moment all their requirements are complete.

## Dialogue Revamp

- [ ] Overhaul dialogue.
  - [ ] Black Bear (in progress)
  - [ ] Mother Bear
  - [ ] Brown and Polar Bear
  - [ ] Panda Bear
  - [ ] Science Bear
  - [ ] Dat
    - [x] Replace "Fake Onnet" on the Beesmas Tree to "Dat".
  - [ ] Gifted Bucko Bee
  - [ ] Gifted Riley Bee
  - [ ] Spirit Bear (i'm cooked for this)
  - [ ] B.B.M.
    - [ ] Replace every instance of Bubble HBee Man with "Bubble Bee Man".
      - [ ] Abbreviate his name with "B.B.M." instead, too.
    - [ ] Find a way to replace his model with something more accurate.
  - [ ] Gummy Bear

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
    - [ ] B.B.M.'s Naughty List
    - [ ] Gummy Beacon
    - [x] Wall Art
    - [x] Galentine Shrine
- [x] Sprout sounds.
- [x] Bubble pop sound.
- [x] Coconut impact sound.
- [ ] Mondo Chick noises.
- [ ] All items if they have one.
- [ ] Bee level up sound.
- [ ] Bee hatched sound for each rarity.

## Multiplayer?

> **Prototype implemented (from AI).** A working peer-to-peer multiplayer is now available (PeerJS cloud signaling, max 4 players). The Play button offers Singleplayer / Host Multiplayer / Join Multiplayer, a join code, usernames (with duplicate handling), remote player rendering with name labels, a Multiplayer Settings menu (Hide Other Bees, Stop Hosting, kick players), and P2P connection handling. The remaining checklist items (shared world objects, per-player hives, mobs/tokens/rewards, sounds, message logs, etc.) are **not** implemented yet — each client runs its own copy of the world, so flowers, mobs, tokens, quests, and items are not shared between players. The host's browser must stay open.

- [x] Using a Peer-to-Peer (P2P) connection, so one player will host the game, and others will connect.
- [x] Upon pressing play, a small UI will immediately show up asking if they want to play "Singleplayer", "Host Multiplayer", or "Join Multiplayer".
  - [x] Clicking Singleplayer will start the game in singleplayer like it already does right now.
  - [x] Clicking Host will put up a UI with the join code and ask the user to choose how many players (max 4). It will also ask for the user to enter a username.
  - [x] Clicking Join will ask the player to enter a code and username and then load the player into that hosted multiplayer game.
- [ ] The number of players that can join will correspond to the number of hives in the map.
  - [ ] Find out how to add more hive areas and also put player's username up top above the player's hive (directly above the hive slots).
  - [ ] The hives will fill with bees upon the respective player connecting.
- [x] In the settings, a new button will appear named "Multiplayer Settings".
  - [x] This button is all the way at the top, above "Save Game" button.
  - [x] The button opens a menu that can obviously be closed out of with a red "X" button identical to the one in other in-game UIs.
  - [x] The following options are available in the menu...
    - [x] Host Section (appears above the general section, but is only present if that player is the host)
      - [x] A "Stop Hosting" button that closes the hosted game and kicks all players (including the host) back to the save list menu in the main screen.
      - [x] A list of all players with an option to kick any of them.
    - [x] General Section
      - [x] A "Hide Other Bees" button that hides all bees but that player's.
- [ ] Player-specific tokens (player's bee's ability tokens, player's planter tokens, tokens spawned from machines, etc.) will be hidden for all other players.
- [ ] In-game timers for playtime badge, cooldowns, blender, etc. are separate for all players.
- [ ] Handle damaging rewards for Mondo Chicks, Rogue Vicious Bees, and Wild Windy Bees.
  - [ ] Only players who deal at least 1 damage to one of these global mobs will see tokens and/or get rewards, otherwise they won't.
  - [ ] Same is done for puffshrooms and sprouts.
  - [ ] Any other mob is considered a local mob (yes; even King Beetles, Coconut Crabs, and Stump Snail) and tokens/rewards will never drop for other players.
- [ ] Growth of planters from other players can be increased by a player.
- [ ] Other player's mobs can be damaged, but a different player's mob won't attack them nor damage them. The player also won't see rewards from other player's mobs.
- [x] Players dont have collision with each other, but still should with the map individually.
- [ ] Players can view other player's hive by standing on the gray pad and pressing 'e', just like they would on their own hive.
- [ ] Every stat, item, badge, etc. for EVERY player is COMPLETELY SEPARATE.
  - [ ] This also includes purchases at shops, quests, etc.
- [x] Other players will have small, white, black border stroke text above them stating their username.
  - [x] Joining a game with a username that is identical to another's will append a 1, or increment if there already is a number at the end. This is to prevent confusion.
    - [x] The increment will be to a lower if the other player has a name that skips a number (ex: "CoolPlayer1" if there is a player already called "CoolPlayer123").
- [ ] For sounds, split them into global and local.
  - [ ] Local sounds include machines activated like dispensers, blender, music (non-sfx), all tokens that player collects (when other players collect tokens, sound won't play for other players), and other player-specific things.
    - [ ] Also includes quest receive, complete, and turn in sounds.
  - [ ] Global sounds include sounds that all players can interact with, like sprouts growing; vicious bee spawn, attack, etc.; and a mythic meteor shower starting.
    - [ ] This also includes every player's vicious bee's "Impale" spikes and a Rogue Vicious Bee's spikes.
  - [ ] The already existing proximity requirement for sound effects to play still applies for all sounds.
- [ ] For message logs, ones that indicate a player summoned something are shown to all players (ex: "{player} has summoned a Honey Storm" and "{player} has earned {badge}" (note that the associated yellow badge message log that rewards the player tickets is not shown for all players, but the announcement is)).
  - [ ] I obviously haven't copied the message logs exactly, but you understand the general idea.
  - [ ] This also applies to player's finding a Vicious Bee or Windy Bee, summoning Honey or Snow Storm or Mythic Meteor Storm, and Mondo Chick spawning.
- [ ] Surprise Balloons and Festive Gifts are for all players.
  - [ ] Message log will show (in the default blue): "Surprise Balloons from {player}!" and "Festive Gifts from {player}!"