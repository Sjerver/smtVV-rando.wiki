# Demon Settings
## Demon Randomizer
### Randomize Levels & Encounters
Shuffles the level of demons around, with the restriction of maintaining a valid set of fusions and special fusions. This also adds several fusion recipes for normally unfusable races to the fusion chart.<br>
As a result all demons can be fused with the exception of the demons from level 1-4 and 6-8 (level 5 is exempt of this due to Neko Shogun not being able to be recruited) who aren’t guaranteed to able to be fused normally since they can be recruited, but will be availabe as a special fusion. It also changes the fusion accident only demons to be available in normal fusion. <br>
If a demon replaces a demon that was originally a special fusion, it will now be a special fusion.
Element demons will always be between level 15 and 25.<br>
Furthermore this setting also replaces the encounters on the overworld with demons of the same level, designating a replacement for each one, which can be seen in the encounterResults debug file. This also causes normally unrecruitable demons to receive a new talking tone so they can be recruited.
### Randomize Potentials
Randomizes skill potentials for demons and guests. In the process of generating random potentials the chance for negative potentials gets smaller the more negative potentials the demon already has.<br>
Every demon has non neutral potential in 3 to 9 categories, which are limited to -7/+7 (-4/+4 for recovery and support).
### Scale Potentials to Level
Using a function based on potential distribution of the base game, potentials of demons are scaled to the level of the demon. 
### Randomize Races
Randomizes the races of demons. In order to have more freedom in the algorithm normally unfusable races obtain several new recipes in the fusion chart.
There will always be 4 Element demons, other races can vary in demon amount, though the distribution attempts to follow base game race distribution.
### Randomize Alignment
Randomizes the alignment of demons. Relevant for alignment based magatsuhi skills from periapts.
### Randomize Quest Demon Joins
This replaces all demon joins with their designated randomized replacement when levels are randomized. Otherwise which demons join through quests would stay the same allowing to potentially obtain high level demons early, which is especially helpful with more challenging settings.
### Randomize Stat Modifiers
Randomizes the stat modifiers used to calculate a demon or guests stats. The average of a demon’s stat modifier is limited to the range of averages from the base game. 
### Reduce Compendium Cost Drastically
Reduces the compendium cost of demons to be 1/10 of what it would usually be, mainly useful to offset the costs of high level skills.
### Improved Special Fusions
Demons obtained from special fusions will have improved stats/potentials/affinities compared to other demons at the same level.
### Swap Guests/Panagia with Demons
Swaps human guests (Yoko,Tao,Dazai,Yuzuru) and the two Panagia forms (Yoko,Tao) with a random demon.
This way we can keep all instances of Guests the same demon and do not have to have multiple versions of guests in the demon pool.
Currently guests cannot swap with other guests.
### Include Demi-Fiend as Guest Swap
Also swaps the guest Demi-fiend with a demon. The demi-fiend's essence will remain unavailable as a standard item reward unless resistances are randomized.
## Demon Voice Randomizer
### Shuffle Demons' Voices
Causes demons in battle, the overworld, haunts, and some cutscenes to have their voices swapped with each other. Each voice will still be used by one demon.
### Shuffle Voice Lines Individually
Each demon's voice line type (attack, magic, death, etc) will be randomly swapped with another demon's voice line of that type. This will result in a single demon using voice lines from several other demons.
## Demon Resistances
### Randomize Resistances
Randomizes the resistances of normal enemy and player demons, excluding bosses.
### Always at Least One Weakness/Resistance
Only works when resistances are randomized. Ensures all demons have one weakness and one resist or better affinity
### Scale-Elemental Resistances to Level
Only works when resistances are randomized. Lower level demons will have more weaker elemental affinities (more weakness, less null/drain/repel) while higher level demons will have stronger ones.
### Scale Phys Resistance to Level
Only works when resistances are randomized. Lower level demons will not null/drain/repel physical damage, while higher level demons will have a chance to have these stronger phys affinities.
### Weight Resistance by Potential
Only works when resistances are randomized. Demons are more likely to resist/null/drain/repel affinities that match their positive potentials and are more likely to be weak to affinities that match their negative potentials.
### Diversify Resistances
Only works when resistances are randomized. Ensures there's a balanced number of demons that are weak to every affinity, as well as resist/null/drain/repel each affinity.