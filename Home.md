Welcome to the smtVV-rando wiki, where you can find in depth information about changes the randomizer makes to the game as well as in-depth descriptions of all available settings.

## Setting Descriptions
* [Boss Settings](https://github.com/Sjerver/smtVV-rando/wiki/Bosses)
* [Demon Settings](https://github.com/Sjerver/smtVV-rando/wiki/Demons)
* [Item Settings](https://github.com/Sjerver/smtVV-rando/wiki/Item)
* [Magatsuhi / Unique Skills](https://github.com/Sjerver/smtVV-rando/wiki/Magatsuhi-Skills-&-Unique-Skill-Inheritance)
* [Miracles](https://github.com/Sjerver/smtVV-rando/wiki/Miracles)
* [Patches & Misc](https://github.com/Sjerver/smtVV-rando/wiki/Patches-and-Miscellaneous)

## Base changes
* The Ishtar check in Chiyoda now always has the same amount of press turns.
* All demons who are normally not recruitable as basic enemies have their tone changed, to make them recruitable resulting in the loss of unique level-up lines and similiar text
* Normally two demons which result in a special fusion do not result in a normal fusion. For the sake of simplicity they now are fusable normally. (Example: Barong and Rangda can not be fused normally because they are the requirement for special fusion Shiva. The randomizer adds a normal fusion of Barong + Rangda = Chimera according to normal fusion chart rules.)
* In order to allow for more flexible assignment of random races and level, additional fusion combinations for previously unfusable races have been added to the fusion chart.

## Fusion Chart
### The following fusion combinations are always added to the fusion chart:
* Herald + Drake => Primal
* Herald + Tyrant => Devil
* Beast + Kunitsu => UMA
* Kunitsu + Wilder => UMA
* Lady + Megami => Enigma
* Femme + Megami => Enigma
* Vile + Lady => Qadistu
* Drake + Lady => Qadistu
* Vile + Fury => Fiend
* Foul + Wargod => Fiend
* Haunt + Wargod => Fiend
### The following fusion combinations are added when races are randomized:
* Devil + Tyrant => Primal
* Devil + Herald => Primal
* Drake + Dragon => Primal
* Primal + Fiend => Devil
* Vile + Deity => Devil
* Vile + Herald => Devil
* Genma + Deity => Enigma
* Raptor + Megami => Enigma
* Holy + Lady => Enigma
* Kishin + Devil => Fiend
* Foul + Fury => Fiend
* Kishin + Foul => Fiend
* Wargod + Tyrant => Fiend
* Holy + Tyrant => Fiend
* Haunt + Genma => Fiend
* Haunt + Kishin => Fiend
* Wilder + Avatar => Fiend
* Devil + Wargod => Fiend
* Genma + Foul => Fiend
* Raptor + Kunitsu => UMA
* Beast + Avatar => UMA
* Vile + Snake => Qadistu
* Jaki + Megami => Qadistu
* Wilder + Femme => Qadistu
* Tyrant + Lady => Qadistu
### These combinations are added if guests are swapped with demons
* Genma + Jaki => Human
* Haunt + Holy => Human
* Chaos + Fairy => Human
* Panagia + Qadistu => Human
* Foul + Herald => Human
* Kunitsu + Human => Panagia
* Qadistu + Human => Panagia
* Megami + Human => Panagia
* Holy + Snake => Panagia
* Fiend + Human => Chaos
* Devil + Human => Chaos
* Devil + Fury => Chaos
* Human + Deity => Divine
* Human + Kishin => Divine
* Human + Holy => Divine
* Human + Herald => Divine
* Human + Avatar => Divine
* Human + Jirae => Yoma
* Human + Avian => Yoma
* Human + Enigma => Yoma
* Human + Fallen => Vile
* Human + Snake => Vile
* Human + Brute => Vile
* Human + Wargod => Vile
* Human + Raptor => Vile
* Panagia + Megami => Deity
* Panagia + Lady => Deity
* Panagia + Kunitsu => Deity
* Panagia + Genma => Deity
* Panagia + Human => Deity
* Panagia + Night => Femme
* Panagia + Herald => Femme
* Panagia + Drake => Femme
* Panagia + UMA => Kunitsu
* Panagia + Yoma => Kunitsu
### These are addded when the Demi-fiend is also swapped
* Chaos + Fury => Fiend
* Chaos + Kishin => Fiend
* Chaos + Wargod => Fiend
* Chaos + Devil => Fiend
* Chaos + Lady => Fairy
* Chaos + Night => Fairy
* Chaos + Femme => Fairy
* Chaos + Panagia => Fairy
* Chaos + Herald => Fallen
* Chaos + Divine => Fallen




## Swap Cutscene Models
With this setting, the models used in all dialogue scenes and cutscenes get swapped with the model of who they are replaced by. This mostly affects bosses but also demons who join through events.
This settings is currently marked as experimental. While the game should be playable, there is always a chance that some rare edgecase could softlock or crash the game. In order to progress in these circumstances, please redo the randomization via the Last Seed button without this setting enabled.
Furthermore there are currently several limitations for when models cannot be swapped:
* NPCs that need to be talked to in the story or for a quest are limited by the size of the demon
* Also NPCs who would overlap necessary NPCs with their model are also not swapped
* In certain events demon models use a special type of lightning that not all demons have, and therefore cannot be always swapped
* If a cutscenes contains demons from a boss fight with at least two demon and is replaced by a fight with only one, only one of the demons will change their model in the cutscene (Ex: Odin and Zeus get replaced by Metatron, only Odin's model changes in the cutscene)

