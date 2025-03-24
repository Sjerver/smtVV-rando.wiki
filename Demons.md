# Demon Settings
## Randomize Levels
Shuffles the level of demons around, with the restriction of maintaining a valid set of fusions and special fusions. This also adds several fusion recipes for normally unfusable races to the fusion chart.<br>
As a result all demons can be fused with the exception of the demons from level 1-4 and 6-8 (level 5 is exempt of this due to Neko Shogun not being able to be recruited) who aren’t guaranteed to able to be fused normally since they can be recruited, but will be availabe as a special fusion. It also changes the fusion accident only demons to be available in normal fusion. <br>
If a demon replaces a demon that was originally a special fusion, it will now be a special fusion.
Element demons will always be between level 15 and 25.<br>
Furthermore this setting also replaces the encounters on the overworld with demons of the same level, designating a replacement for each one, which can be seen in the encounterResults debug file. This also causes normally unrecruitable demons to receive a new talking tone so they can be recruited.
## Randomize Skills
Randomizes the skills available on demons, the Nahobino, proto-fiend essences, as well as guests. Every demon is guaranteed to have at least one active skill in their starting skill list. During the randomization process, skills that the randomizer has not assigned to a demon yet, have a slightly higher chance of being chosen.
## Weight Skills by Level 
Only works when skills are randomized. This is a middle-ground setting that makes weaker skills more likely to appear on low level demons and stronger skills more likely on high level demons while still allowing a small chance to get powerful skills early.
## Strictly Scale Skills to Level 
Only works when skills are randomized. This setting reduces the skills that can be assigned to a demon to skills that can be learned around that level in the base game. Depending on the level of the demon the level range varies but is usually 3 level below and 3 level above, with slightly higher ranges for really low and high level demons.
## Randomize Innate Skills
Randomizes the innate skills of demons, the Nahobino, and guests. The innate pool includes several enemy only innates excluding ones without effect on player side. The innates Moirae Cutter, Moirae Spinner and Moirae Measurer, are limited to only be assigned to the demons who had them originally since they otherwise would never display their effect. Furthermore several innates are banned from being the Nahobino’s innate since they would have no effect.<br>
Certain innates also have to meet conditions to be able to be assigned in order to display their effects such as Biondetta not being assigned to demons of certain races and Enhancer and Gestalt innates requiring positive skill potential or a skill of their respective type in the demon’s skill set.
## Weight Skills by Potentials
Modifies the weight of skills by their respective potential, making it less likely for demons to receive skills with negative skill potential and more likely to obtain skills with positive skill potential. The weight is also modified by the demon’s stats making either magic or physical skills more likely.<br>
This also adds conditions that certain skills have to pass to be assigned to a demon such as pleromas requiring the demon to have a skill of that element or positive skill potential, or only allowing charge and concentrate if the demon has a skill of their damage type or leans towards physical or magical.
## Randomize Potentials
Randomizes skill potentials for demons and guests. In the process of generating random potentials the chance for negative potentials gets smaller the more negative potentials the demon already has.<br>
Every demon has non neutral potential in 3 to 9 categories, which are limited to -7/+7 (-4/+4 for recovery and support).
## Scale Potentials to Level
Using a function based on potential distribution of the base game, potentials of demons are scaled to the level of the demon. 
## Unique Skills can show up more than once
Allows unique skills to be assigned to more than one demon.
## Randomize Races
Randomizes the races of demons. In order to have more freedom in the algorithm normally unfusable races obtain several new recipes in the fusion chart.
There will always be 4 Element demons, other races can vary in demon amount, though the distribution attempts to follow base game race distribution.
## Randomize Alignment
Randomizes the alignment of demons. Relevant for alignment based magatsuhi skills from periapts.
## Randomize Demon Joins
This replaces all demon joins with their designated randomized replacement when levels are randomized. Otherwise which demons join through quests would stay the same allowing to potentially obtain high level demons early, which is especially helpful with more challenging settings.
## Randomize Stat Modifiers
Randomizes the stat modifiers used to calculate a demon or guests stats. The average of a demon’s stat modifier is limited to the range of averages from the base game. 
## Reduce Compendium Cost Drastically
Reduces the compendium cost of demons to be 1/10 of what it would usually be, mainly useful to offset the costs of high level skills.
## Improve Special Fusions
Demons obtained from special fusions will have improved stats/potentials/affinities compared to other demons at the same level.
## Restrict Lunation Flux to one demon
Overwrites the setting “Unique Skill can show up more than once” to restrict Lunation Flux to one demon. No effect on other unique skills.
## Include Enemy Only Skills in Skill Pool
Adds the following enemy only skills to the skill pool used to assign random skills: Impaler’s Revenge, Moonlight Frost (Tsukuyomi), Frenzy, Galvanic Slash, Red Capote (Matador Boss), Dreadful Gleam, Purgatorium, Impetus, Inferno of God, Hailstorm of God, Lightning of God, Tornado of God, Cold Dark Matter, Hot Dark Matter, Freikugel (Lucifer), Gaea Rage (Lucifer), Magma Axis, Javelin Rain (Lucifer), Xeros Beat, Deadly Fury (Lucifer), Wild Dance, Contempt of God, Freikugel (Demi-fiend Boss), Sonic Boom, Evil Gleam, Abyssal Beckoning, Seething Mansemat, Untainted Wind, Boundless Sea
## Include Magatsuhi Skills in Skill Pool
Adds magatsuhi skills to the skill pool used to assign random skills. Only magatsuhi skills which do not require more than one demon to be used are added. Magatsuhi skills have a lower chance to be added to a demon's skill set and each demon is limited to only include 1 magatsuhi skill in their skill set. The Nahobino has a lower chance to start with a magatsuhi skill.
Disclaimer: Auto-battle may allow usage of magatsuhi skills without using up the magatsuhi gauge.
## Force and Minimize Appearance of Skills in Learnsets
Forces all skills to be assigned to at least one demon and avoids excessively putting any one skill on several demons.
This setting might not fully work if Vanilla Skill Inheritance is selected.
## Skills are Limited by Max MP of Demon
Demons will only know skills that they can cast at least twice. Helps make MP management easier early game.
## Shuffle Demons' Voices
Causes demons in battle, the overworld, haunts, and some cutscenes to have their voices swapped with each other. Each voice will still be used by one demon.
## Shuffle Voice Lines Individually
Each demon's voice line type (attack, magic, death, etc) will be randomly swapped with another demon's voice line of that type. This will result in a single demon using voice lines from several other demons.
## Randomize Resistances
Randomizes the resistances of normal enemy and player demons, excluding bosses.
## Always at Least One Weakness/Resistance
Only works when resistances are randomized. Ensures all demons have one weakness and one resist or better affinity
## Scale-Elemental Resistances to Level
Only works when resistances are randomized. Lower level demons will have more weaker elemental affinities (more weakness, less null/drain/repel) while higher level demons will have stronger ones.
## Scale Phys Resistance to Level
Only works when resistances are randomized. Lower level demons will not null/drain/repel physical damage, while higher level demons will have a chance to have these stronger phys affinities.
## Weight Resistance by Potential
Only works when resistances are randomized. Demons are more likely to resist/null/drain/repel affinities that match their positive potentials and are more likely to be weak to affinities that match their negative potentials.
## Diversify Resistances
Only works when resistances are randomized. Ensures there's a balanced number of demons that are weak to every affinity, as well as resist/null/drain/repel each affinity.