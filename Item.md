# Item Settings
## Item Pools
### Treasures (Chests)
### Miman Rewards
Only the first item of each reward set is listed. Scaling is set to when the amount of miman can first be collected.
### Mission Rewards (Quests)
Randomizes the rewards of quests, including additional rewards not normally listed in the quest menu. Scaling depends on when quest first becomes available. 
### NPC/Story Gifts
Includes items given by an NPC or during the story but not directly related to a Mission.
### Vending Machines
Randomized per Vending Machine Type so multiple Vending Machines may result in the same items.
### Basic Enemy Drops
Normal enemies are guaranteed to be able to drop their essence and drops required for quests are kept the same or assigned to the replacement.
### Boss Drops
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
A Check is everything that contains an item. Some checks like miman rewards can contain multiple items, while others like drops are treated seperately. Checks have different types and store their area.
Checks also have several flags, the following are the most relevant.
### Repeatable
If you can redo the check. Affected by the "Allow item in Repeatable Check" setting.
True for all basic enemy drops and vending machine items.
Additionally the following checks are counted as such:
Koropokkur Jump (Gift), Iced Out (Mission), Lighting the Way (Mission), Stones of Malice (Mission), The Sleeping Sands (Mission), A Princess in a Pickle (Mission), An Incentive for Incense (Mission), A Need for Nectar (Mission), Agrat (Illusion) (Boss)
### Missable
If you can completely miss the check, either due it being only available temporarily or being exclusive with another check. These checks cannot contain an important item.
The following checks are missable:
Chest 29 (The very first Chest), Prince of Her Dreams (Mission), Supply Run (Mission), In Pursuite of Knowledge (Mission), Infiltrate the Demon Feast (Mission), Unlock Lucifer (Devil Talisman) (Gift), 100% Compendium (Twinned Throne Periapt), Vending Machine Type 50 (Located in the very beginning of Minato),Boss Check: Yakshini, Boss Check: Bishamonten (Punishing Foe), Boss Check: Koumokuten (Punishing Foe), Boss Check: Jikokuten (Punishing Foe), Boss Check: Zouchouten (Punishing Foe), All School Fights, Boss Check: Inanna, Boss Check: Danu, Boss Check: Zhen (3/4/5x), Boss Check: Abdiel (Nahobino), Boss Check: Tsukuyomi, Boss Check: Lucifer (Phase 1), Boss Check: Lucifer (Weak), Boss Check: Samael, Boss Check: True Masakado, Boss Check: Masakado, 

The following checks are exclusive with another and therefore missable:
Boss Check: Michael, Boss Check: Belial,
Boss Check: Tehom, Boss Check: Mastema,
Boss Check: Kudlak, Boss Check: Kresnik,
Boss Check: Onyankopon, Boss Check: Anansi,
Boss Check: Principality, Boss Check: Lilim,
Boss Check: Apsaras, Boss Check: Leanan Sidhe,
Boss Check: Futsunushi, Boss Check: Adramalech,
Boss Check: Dionysus, Boss Check: Black Frost,

The following checks are missable due to being DLC exclusive:
Boss Check: Konohana Sakuya, Sakura Cinders of the East (Mission),
Boss Check: Dagda, Holy Will of Profane Dissent (Mission)

### AllowedCanons 
Which canon the check is only available in. Some check may be only obtainable in one canon, while others look like they are only in canon but have a corresponding check in the other. Checks tied to an area like chests and vending machines also do not count as canon exclusives even though they are by technicality.
For example if a key item is placed into a chest in Creation exclusive area, it is also placed into a chest in the corresponding Vengeance exclusive area.

These checks are Creation exclusive:
Hellfire Highway (Mission), The Search for Oyamatsumi (Mission), One Mokoi's Trash (Mission), The Path to Myojin Forest (Mission), Glitter in Ginza (Mission), He of a Hundred Hands (Mission), The Egyptian's Fate (Mission), The Succession of Ra (Mission), The Falcon#s Head (Mission), Black Frost Strikes Back (Mission), A Sobering Standoff (Mission), Defeat the Demon King's Armies (Mission), The One I (Still) Love (Mission), Trial of the Seven Star (Mission), Netherworld Relay Racing (Mission), Will of the Samurai (Mission), Keeper of the North/South/East/West (Mission), Mitama Drops for Chiyoda, Boss Check: Yakumo (CoC), Boss Check: Okuninushi, Boss Check: Surt, Boss Check: Ishtar, Boss Check: Dionysus, Boss Check: Black Frost, Boss Check: Atavaka, Miyuki Street Abscess, 
Yurakucho Abscess, Nihonbashi Abscess, Kanda Abscess, Sotokanda Abscess, Akihabara Abscess, Otemachi Abscess, Koumokuten (Punishing Foe), Horus (Punishing Foe), Boss Check: Chernobog, Boss Check: Abdiel (Summit), Boss Check: Arioch, Boss Check True Masakado, Boss Check: Masakado, Boss Check: Anzu (Jozoji Temple), Lahmu (Jozoji Temple), Boss Check: Loup-garou, Boss Check: Vasuki, Boss Check: Lahmu (CoC Phase 1), Boss Check: Lahmu (CoC Phase 2), Boss Check: Zeus (CoC), Boss Check: Odin, Zouchouten (Keeper of the South), Koumokuten (Keeper of the West), Jikokuten (Keeper of the East), Bishamonten (Keeper of the North), Khonsu (The Egyptians' Fate)

These checks are Vengeance exclusive:
Investigate the Anomalies in Tokyo (Mission), Investigate the Salt Incidents (Mission), Rescue Miyazu Atsuta (Mission), Investigate Jozoji Temple (Mission), Qadistu Showdown (Mission), Guide to the Lost (Mission), Supply Run (Mission), Heart of Garnet (Mission), A Self of my Own (Mission), Rite of Resurrection (Mission), Special Training: Army of Chaos (Mission), The Hunter in White (Mission), The Vampire in Black (Mission), As God Wills (Mission), A Star is Born (Mission), Alice's Wonderland (Mission), The Serpent King (Mission), The Great Adversary (Mission), The Heartbroken (Mission), Devotion to Order (Mission), Shinjuku Jewel Hunt (Mission), The Disgraced Bird God (Mission), Part-Time Gasser (Mission), Heroes of Heaven and Earth (Mission), Gof of Old; Devourer of Kin (Mission), Government Building (Qadistu Talisman), Government Building (Qadistu Periapt), Story Tsukuyomi Fusion (Tsukuyomi Talisman), Story Gift from Dazai (Bead), Mitama Drops for Shinjuku, Boss Check: Samael, Boss Check: Satan, Boss Check: Tiamat, Boss Check: Tehom, Boss Check: Mastema, Boss Check: Glasya-Labolas, Naamah (1), Boss Check: Abdiel (Shakan), Boss Check: Dominion, Boss Check: Naamah (2), Boss Check: Lahmu (CoV), Boss Check: Eisheth, Boss Check: Yuzuru, Boss Check: Vouivere, Boss Check: Khonsu (Rescue Miyazu Atsuta), Boss Check: Yakumo (CoV), Boss Check: Agrat, Boss Check: Lilith, Boss Check: Zhen (3/4/5x), Boss Check: Kudlak, Boss Check: Kresnik, Boss Check: Yamata-no-Orochi, Boss-Check: Power(1/2/3/4x), Boss Check: Gogmagog (Punishing Foe), Gurulu (Punishing Foe), Mara (Punishing Foe), Boss Check: Isis, Boss Check: Agrat (Illusion), Shinjuku Gyoen Abscess, Sendagaya Abscess, Yoyogi Abscess, Yotsuya Abscess, Shinjuku 3rd Block Abscess, Kabukicho Abscess, West Shinjuku 2nd Block Abscess, Boss Check: Zeus and Odin, Boss Check: Beelzebub, Boss Check: Saturnus, Boss Check: Abdiel and Dazai
