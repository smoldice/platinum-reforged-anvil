> [!NOTE]
> **A heads-up: this was made with AI.** Most of the code, the tools, the reverse engineering and the documentation was
> written with the help of an LLM. The map retextures were made by hand, with a map editor created for this project with
> the help of an LLM. I'm a Software Engineer and a huge Platinum fan. I've always wanted to work on a ROM Hack for it
> and thanks to AI making the development process so much less time consuming, I finally decided to start working on it.
> If AI assisted projects aren't your thing, that's totally fair: feel free to pass on this one.

> [!IMPORTANT]
> **Platinum Reforged is on Hackdex: [get it there](https://www.hackdex.app/hack/pokemon-platinum-reforged).**
> New releases come out on Hackdex as patches. Each one is still posted under [Releases](../../releases) here, with
> a link to its Hackdex page, but without Anvil's files: Anvil doesn't build the new versions.

<div align="center">

<img src="assets/wordmark.png" alt="Platinum Reforged" width="560">

**Pokémon Platinum with BW2's battle engine.**<br>

[![Get it on
Hackdex](https://img.shields.io/badge/Get_it_on-Hackdex-B00F16?style=for-the-badge)](https://www.hackdex.app/hack/pokemon-platinum-reforged)
[![Read the
wiki](https://img.shields.io/badge/Read_the-Wiki-3B6FB6?style=for-the-badge)](https://smoldice.github.io/platinum-reforged-anvil/)

[How to play](#how-to-play) · [Wiki](https://smoldice.github.io/platinum-reforged-anvil/) · [Options](#in-game-options) · [Troubleshooting](#troubleshooting) · [Report a problem](../../issues)

</div>

---

## What it is

Platinum Reforged is a ROM hack of Pokémon Platinum that brings in Black 2 and White 2's battle engine, and
more of Gen V along with it. The goal is a Platinum experience with Gen V's mechanics and more modern
graphics: the same Sinnoh adventure, with a new look and feel.

Everything in it, from the options to where to find each Pokémon, is on the
**[wiki](https://smoldice.github.io/platinum-reforged-anvil/)**.

## New in 0.7.4

A small patch that fixes the Pokédex: every Pokémon a trainer or your partner sends out now counts as seen, so the
National Pokédex can be reached, and older saves get the Pokémon of the trainers they've beaten marked as seen the first
time they continue ([every release on the wiki](https://smoldice.github.io/platinum-reforged-anvil/start/changelog/)).

## New in 0.7.3

A small patch with map and speech bubble fixes: Wayward Cave's missing stairs and Route 213's Rock Climb wall are back,
four items you couldn't reach can be picked up again, and the GEN V message box's tail points at whoever is speaking
([every release on the wiki](https://smoldice.github.io/platinum-reforged-anvil/start/changelog/)).

## New in 0.7.2

A patch with map fixes and one event fix: Marley shows up again on Route 224 after Professor Oak gives you Oak's Letter,
the hedge in Canalave City is solid, Acuity Cavern's exit is visible, and forest gates and shores look cleaner
([every release on the wiki](https://smoldice.github.io/platinum-reforged-anvil/start/changelog/)).

## New in 0.7.1

A patch with two fixes: battles in the Hidden Grottoes have all their sounds again, and Mr. Medal is back inside the
Pokémon League's Pokémon Center
([every release on the wiki](https://smoldice.github.io/platinum-reforged-anvil/start/changelog/)).

## New in 0.7.0

Your own look, battle rooms for every Gym and the Pokémon League, and link battles in the Gen V engine.

<p align="center">
  <img src="assets/examples/your_look.png" alt="Professor Rowan asks what you look like: Lucas with dark skin and blond hair, Dawn with brown hair" width="640"><br>
  <em>Pick your look at the start of the game.</em>
</p>

**Your look.** You can customize your look at the start of the game, skin tone and hair color, and it shows everywhere
you do, in battle and to the players you link with too. Old saves pick it the first time you continue.

**Custom battle rooms.** Custom battle backgrounds for indoor battles: every Gym, the Elite Four's and Cynthia's rooms,
the Battle Tower, the Battleground, Galactic HQ, the Lost Tower and more. Can be turned off with BATTLE ROOMS in the
options.

<p align="center">
  <img src="assets/examples/battle_rooms.webp" alt="Battles in the Trainers' School, the Lost Tower, the Old Chateau, Sunyshore Gym, Cyrus's room in Galactic HQ and Cynthia's room" width="640"><br>
  <em>The Trainers' School, the Lost Tower, the Old Chateau, Sunyshore Gym, Galactic HQ and Cynthia's room.</em>
</p>

**Link battles in the Gen V engine.** Single, double and multi battles in the Union Room and the Colosseum, and the
Battle Frontier with a friend, recorded as battle videos with BW2's recorder. Reforged links only with Reforged games of
a compatible version.

**BW2's title screen** with Giratina, and a save select in BW2's own look.

**HGSS's buildings.** Pokémon Centers, Poké Marts and Gyms have them, each Gym in its type's colors, and Wayward Cave is
dark as HGSS's caves are.

**And some smaller stuff:** new trainer sprites, a Repel that asks "Use another?", both fossils in the Underground
whatever your trainer ID, Oak's Letter in Eterna City once you've caught Articuno, Zapdos and Moltres, and a more
detailed Distortion World.

Every release and what it changed is on the wiki's
[Changelog](https://smoldice.github.io/platinum-reforged-anvil/start/changelog/) page, and under
[Releases](../../releases).

Still in beta, so expect things to break!

## What's in it

<p align="center">
  <img src="assets/examples/battle.webp" alt="Dawn walks into Youngster Tristan's sight on Route 202, then the battle in BW2's engine" width="512"><br>
  <em>A trainer battle on Route 202: BW2's battle engine.</em>
</p>

**Gen V battles everywhere.** Wild Pokémon, trainers, double and tag battles, legendaries, the catching tutorial, the
Safari Zone, Pal Park, the Battle Frontier and link battles. They look, sound and animate like BW2's, but follow
Platinum's rules (for the most part): moves, abilities, items, catching, Exp. and money work as in Platinum.

<p align="center">
  <img src="assets/examples/link_battle.webp" alt="A multi battle in the Colosseum: You are challenged by Leo and Mia!" width="384"><br>
  <em>A multi battle in the Colosseum. Every player has their own look.</em>
</p>

**Sinnoh in BW2's look.** The maps are retextured with BW2's ground, grass, paths, water, cliffs, caves and trees.
Pokémon Centers, Marts and Gyms have HGSS's buildings.

<p align="center">
  <img src="assets/examples/sinnoh_route_204.webp" alt="Dawn walks through Route 204's tall grass among wild Pokémon, and battles a Starly" width="512"><br>
  <em>Route 204 in BW2's look, with a wild Pokémon in the overworld.</em>
</p>

**BW2's battle backgrounds.** Routes use BW2's open-field look and dynamic backgrounds
depending on where you are standing: lawn, dirt path, tall grass, mountain, caves, snowfields etc. The Distortion World
has a look of its own.

**Custom battle rooms.** Indoor battles have custom battle backgrounds of the place you're in: every Gym, the Elite
Four's and Cynthia's rooms, the Battle Tower, the Battleground, the Union Room and the Colosseum, Galactic HQ, the Lost
Tower, the Old Chateau, the Trainers' School and more. The wiki has
[all of them](https://smoldice.github.io/platinum-reforged-anvil/battles/backgrounds/#battle-rooms).

**Your look.** Your skin tone and hair color, picked at the start of the game, on the map, in battle, your trainer card,
the Hall of Fame and to other players.

**Trainers.**
- The Sinnoh Gym Leaders and Cynthia battle with the animated sprites BW2 gave them for the Pokémon World Tournament.
- **Custom sprites.** This is my attempt at keeping Platinum's aesthetic while still getting the animated battle
  sprites. I think it turned out decent if not good. For Ace Trainer, Fisherman, Worker, Lass, Waitress, Waiter, Black
  Belt, Hiker, Psychic, Rich Boy, Gentleman, Youngster, Twins, Swimmer, Lady, Socialite, Cyclist and School Kid I
  recolored and/or retextured BW2's sprites and animations to look like their Platinum counterparts. The Parasol Lady
  and the male Pokéfan have BW2's sprites as they are, on the overworld in BW2's colors too. For Roughneck, Clown, Aroma
  Lady, Picnicker, Camper, Bug Catcher, Scientist, the Galactic Grunts and Commanders Mars and Jupiter I animated their
  already existing battle sprites. I'll try to add more as I go. *Togglable in the options menu.*
- Every other trainer keeps their Platinum sprite, in battle and on the overworld.

<div align="center">

*Retextured: BW2's sprites and animations, in Platinum's look.*

| | Platinum | BW2 | Retextured | Overworld |
| --- | :---: | :---: | :---: | :---: |
| **Lass** | ![Platinum's Lass](assets/examples/lass_platinum.png) | ![BW2's Lass](assets/examples/lass_bw2.gif) | ![The retextured Lass](assets/examples/lass_retextured.gif) | ![The Lass on the overworld](assets/examples/lass_overworld.gif) |
| **Fisherman** | ![Platinum's Fisherman](assets/examples/fisherman_platinum.png) | ![BW2's Fisherman](assets/examples/fisherman_bw2.gif) | ![The retextured Fisherman](assets/examples/fisherman_retextured.gif) | ![The Fisherman on the overworld](assets/examples/fisherman_overworld.gif) |

*Animated: Platinum's own sprites.*

| | Platinum | Animated | Overworld |
| --- | :---: | :---: | :---: |
| **Picnicker** | ![Platinum's Picnicker](assets/examples/picnicker_platinum.png) | ![The animated Picnicker](assets/examples/picnicker_animated.gif) | ![The Picnicker on the overworld](assets/examples/picnicker_overworld.gif) |
| **Aroma Lady** | ![Platinum's Aroma Lady](assets/examples/aroma_lady_platinum.png) | ![The animated Aroma Lady](assets/examples/aroma_lady_animated.gif) | ![The Aroma Lady on the overworld](assets/examples/aroma_lady_overworld.gif) |

</div>

**Platinum's battle menus, recreated.** Since the game now uses BW2's battle engine, it came bundled with its battle
UI on the bottom screen as well. I retextured it to look as close as possible to Platinum's battle UI, so if you
notice some differences, that is why. Since 0.5.0 BW2's own menus are back too: pick either one with BATTLE MENUS
in the options.

**Hidden Grottoes.** 21 grottoes across Sinnoh, between the trees as in BW2, each with its own Pokémon (with their
Hidden Abilities) and items. The wiki has
[what's in each](https://smoldice.github.io/platinum-reforged-anvil/exploring/hidden-grottoes/).

<p align="center">
  <img src="assets/examples/hidden_grotto.webp" alt="Dawn follows a narrow path in Eterna Forest into a Hidden Grotto, where an Eevee is waiting" width="512"><br>
  <em>A Hidden Grotto in Eterna Forest.</em>
</p>

**The Medal Rally.** Mr. Medal gives you BW2's Medal Box in Jubilife City: 255 medals, with Sinnoh's own in place of
Unova's. The Medal Rally Office is in Veilstone City.

**Following Pokémon.** Your lead follows you around, with the whole HGSS system ported over: talk to it, mood
emotes, and if it likes you it'll gift you stuff (fashion accessories, Shiny Leaves, etc). Don't want it? Turn it
off with FOLLOWER in the options.

**BW2's Phenomena.** Rustling grass, dust clouds, shadows and rippling water, with rarer Pokémon and items in them.
Pokémon that normally only come to honey trees can now also be found in the rustling grass around the tree, so no
more slathering honey and waiting a whole day for that Munchlax! Some special Pokémon have their own spots too: you
might find Leafeon near the Moss Rock, Glaceon near the Ice Rock, Rotom around the Old Chateau, Spiritomb on Route
209, and Drifloon at Valley Windworks on any day of the week, not just Fridays. Even some Diamond and Pearl
exclusives like Murkrow and Stunky are out there! The wiki has
[where to find each Pokémon](https://smoldice.github.io/platinum-reforged-anvil/encounters/pokemon/).

<p align="center">
  <img src="assets/examples/phenomena.png" alt="Rustling grass, a dust cloud, rippling water and a flying Pokémon's shadow, each beside the player" width="530">
</p>

**Wild Pokémon in the overworld.** With WILD POKéMON at VISIBLE, wild Pokémon come out of the grass and caves and
wander around near you, and you battle one by running into it. Shinies sparkle, and stay for up to 3 minutes. RANDOM
keeps Platinum's random encounters, and BOTH has both.

**BW2's Pokédex + habitat stamps.** After your first badge you get the Habitat List: every area in Sinnoh and
what lives there. See everything in an area for a stamp, catch everything for another, finish it completely for a
little fanfare. Go fill that map! There are also four NPCs around Sinnoh who'll reward you for completing their
area. Not telling you who or where ;)

<p align="center">
  <img src="assets/examples/habitat_stamps.png" alt="The Habitat List on Eterna Forest, both screens, with a stamp landing" width="360">
</p>

**BW2's menus and speech bubbles.** The bag, the party menu, the summary, the PC box, the shops and the Y button's
shortcuts are BW2's, and the GEN V message box frame gives you BW2's speech bubbles, pointing at whoever is talking. The
X menu, on the touch screen, and its save screen are Black and White's, and their banner names each place as you enter
it.

**The Exp. Share is a key item.** On, the whole team gets Exp. (100% to those that fought, 50% to the rest); off, it's
Platinum's normal Exp. Old saves find it in their Key Items.

**The Linking Cord**, sold at Veilstone Department Store, evolves the Pokémon that evolve by trading, no trade needed.
Dawn's or Lucas's father gives you one too.

**More of Gen V.** BW2's transitions into battle, its evolution and egg-hatching scenes, its cut-in when a Pokémon uses
a field move, and its Critical Health! Low HP Theme. Plus BW2's title screen with Giratina, BW2's registration screen
when you catch something new, BW2's save select, which shows your party, HGSS's darkness in dark caves, names like
Bidoof instead of BIDOOF, and its own icon on the DS menu.

## In-game options

The OPTIONS menu has these new settings, so you can play with as much or as little of Gen V and modern Pokémon as
you like. You can change any of them at any time. The wiki has
[a page for each](https://smoldice.github.io/platinum-reforged-anvil/options/menu/).

| Option | What it changes | Starts at |
| --- | --- | --- |
| CUSTOM SPRITES | The custom sprites and animations for Gen IV trainers | ON |
| BATTLE ROOMS | The custom battle rooms for indoor battles (ON), or BW2's backgrounds (OFF) | ON |
| BATTLE MENUS | How the battle menus on the Touch Screen look: BW2's own (GEN V), or recreated in Platinum's look (PLATINUM) | GEN V |
| TRANSITIONS | How battles start from the overworld: Platinum's or BW2's | GEN V |
| LOW HP | BW2's pinch music, or Platinum's beep, when your Pokémon's HP is low | GEN V |
| CATCH EXP. | Catching a Pokémon gives Exp., as defeating it does | OFF |
| LEVEL CAPS | Your Pokémon stop gaining Exp. at the level of the next Gym Leader's strongest Pokémon, then Cynthia's for the League. No caps once you're Champion | OFF |
| FAST FORWARD | Twice the speed outside battles: while R is held (HOLD) or always (ON) | OFF |
| RUNNING | ALWAYS: run without holding B (hold B to walk). Needs the Running Shoes | HOLD |
| WILD POKéMON | In grass and caves: Platinum's random encounters (RANDOM), wild Pokémon in the overworld to run into instead (VISIBLE), or both (BOTH) | RANDOM |
| FOLLOWER | Your lead Pokémon walks behind you (ON), or stays in its Poké Ball (OFF) | ON |
| CAMERA | Platinum's own camera, BW2's with more depth (GEN V), or halfway between (MIXED). The last two are experimental | PLATINUM |
| TEXT SPEED | Has a new speed, INSTANT, after FAST. A new game starts at FAST | FAST |
| MESSAGE BOX FRAME | Has a new frame, GEN V, after TYPE 20: BW2's message boxes and speech bubbles. A new game starts at GEN V | GEN V |

> **Changed since 0.1.** The TRAINERS, EVOLUTION and EGG HATCHING options are gone: trainers keep
> their Platinum sprites (plus the custom ones), and evolution and egg hatching always use BW2's scenes. BATTLE MENUS
> was gone too, and is back since 0.5.0. EXPERIENCE is CATCH EXP. since 0.6.0: the rest of it is the Exp. Share's.

## Planned features

- **A difficulty setting.**
- More custom trainer sprites.
- New areas.
- More to come!

## How to play

1. Get the patch from [Platinum Reforged's Hackdex page](https://www.hackdex.app/hack/pokemon-platinum-reforged).
2. Apply it to your own clean dump of **Pokémon Platinum (USA)**. The Hackdex page says which dump it takes.
3. Play the patched ROM on an emulator or a flashcart.

The wiki's [How to play](https://smoldice.github.io/platinum-reforged-anvil/start/how-to-play/) page has the
details.

## Troubleshooting

Found a bug, or something went wrong? [Open an issue](../../issues). Say which version you're playing, what you
were doing, and what happened.

## FAQ

**Can I keep playing my Platinum save?**<br>
Yes. Platinum Reforged works with your original Platinum save, and with saves from earlier versions. If future
features need changes an original save can't hold, you'll be able to opt out of them.

**Can I pick my look on an old save?**<br>
Yes. You're asked the first time you continue it.

**Can I link with a friend?**<br>
Yes, if you both play Reforged in compatible versions: link battles, trades and the rest over local wireless. Battles over
Wi-Fi aren't in yet.

**I updated and already beat the first Gym. Do I get the Habitat List?**<br>
Yes. A save past that point already has it in the Pokédex.

**Do I need HeartGold or SoulSilver for following Pokémon?**<br>
Not anymore. The Hackdex patches have them built in.

More answers on the wiki's [FAQ](https://smoldice.github.io/platinum-reforged-anvil/start/faq/).

## Credits

Platinum Reforged is built on the work of the Pokémon decompilation community:

- [pret/pokeplatinum](https://github.com/pret/pokeplatinum), the Pokémon Platinum decompilation.
- [pokeheartgold](https://github.com/ctrl-cheeb-del/pokeheartgold), the Pokémon HeartGold and SoulSilver decompilation,
  built on [pret/pokeheartgold](https://github.com/pret/pokeheartgold).
- [pokebw2](https://github.com/fuddlesworth/pokebw2), the Pokémon Black 2 and White 2 decompilation.

The Pokédex's maps of Sinnoh are based on a map from [Bulbapedia](https://bulbapedia.bulbagarden.net/). The Linking
Cord's item sprite is from Pokémon Rouge.

## Disclaimer

Platinum Reforged is a free, unofficial fan project. It is not affiliated with, endorsed by or sponsored by Nintendo,
Game Freak, Creatures Inc. or The Pokémon Company. Pokémon and all related names are trademarks of their respective
owners. This repository contains no ROMs or game files; the pictures of the game in this README are only examples.
Use only games you own.

Platinum Reforged was made with the help of an LLM, which wrote much of the code and tools under my direction. The maps'
retexture was made by hand, with a map editor. The ideas, design choices and playtesting are mine.
