## Item Pool Settings
### Item Pools
* Treasures (Chests)
* Miman Rewards
Only the first item of each reward set is listed. Scaling is set to when the amount of miman can first be collected.
* Mission Rewards (Quests)
Randomizes the rewards of quests, including additional rewards not normally listed in the quest menu. Scaling depends on when quest first becomes available. 
* NPC/Story Gifts
Includes items given by an NPC or during the story but not directly related to a Mission.
* Vending Machines
Randomized per Vending Machine Type so multiple Vending Machines may result in the same items.
* Basic Enemy Drops
Normal enemies are guaranteed to be able to drop their essence and drops required for quests are kept the same or assigned to the replacement.
* Boss Drops
Quest drops of bosses are dropped by their replacements and Bosses that drop nothing will continue to drop nothing.
###
Pools can either be kept vanilla, be randomized independently from each other, or be mixed together with the other pools.

## Item Scaling Modes
### Scale Macca per Area
Scales macca to the area where the item is obtained in, based on what can be obtained in that area in the base game.
### Scale Items per Area
Scales items to the area where the item is obtained in, based on what can be obtained in that area in the base game. Influences which consumables or relics can be obtained and what level essences can be.

## Item Random Modes
### Shuffle all existing item rewards
Shuffles all rewards in their respective independent or mixed pool. The algorithm may force items if no check is available.
### Shuffle important items, genereate the rest randomly.
First the algorithm shuffles all important items (key items and reusable items) to an available check. Then for all other checks the algorithm generates a legal item for that check and then shuffles all legal items.

## Shop Randomizer
### Randomize Shop Items
Randomizes the items buyable in the shop. Elemental Dampeners and New Testament Tablets (as a replacement for Spyglass) will always be available in the shop from the start. Items available in the shop are restricted by "".
### Randomize Shop Essences
Randomizes the essences in the shop. If "Randomize Demon Levels" and "" are chosen, the essences available use the replacement of the normally available essence and their price is adjusted to match the price of the original essence.

## Include Specific Items/Checks
### Tsukuyomi Talisman as Gift
Includes the Tsukuyomi Talisman in the item gift pool. Allows the Tsukuyomi Talisman to be obtained in Canon of Creation. The check for the Tsukuyomi Talisman is flagged as CoV exclusive and therefore will no longer contain an important item, only consumables.
### Empyrean Keys as Gifts
Includes the keys to the empyrean in the item gift pool.
Beating the bosses where you normally obtain the keys will give a hint to the keys new location, as well as in the corresponding mission information.
### Include Mitama Drops as Basic Enemy Drops
Randomizes the drop of Mitamas by including them in the basic enemy drop pool.
### Basic Enemies always drop Lifestone or Chakra Drop
This makes basic enemies always drop either a lifestone or chakra drop.
### Vending Machines have a higher chance for relics
This settings makes Vending Machine checks more likely to obtain relics in the randomization algorithm.

## Allow item in Repeatable Check
Which items are allowed in repeatable checks. Repeatable checks are drops of basic enemies, vending machines as well as certain mission rewards and gifts.
* Gospel
* Grimoire
* Whittled Goat
* Essences (Does not affect enemies dropping their own essence)
* Incenses / Balms / Sutras

## Miman Required per Reward
Allows you to change how many items need to be collected before a new miman reward is granted.
The standard value is 5 for a total of 200. However you also choose the following:
1 (40), 2 (80), 3 (120) , 4(160), 5(200)


# Item Placement Logic
For people interested in the logic for item placement here are some notes.
## Checks
Checks is everything that contains an item. Some checks like miman rewards can contain multiple items, while others like drops are treated seperately.
Furthermore checks may obtain one of the following flags
