# Slash Diablo Default Maphack Config User Guide

## Introduction

## Maphack features in a nutshell
With the Slash Diablo Maphack and its default configuration you will be able to benefit the following features:

**Item Pings:** A notification via in-game chat will announce when an item was dropped. Furthermore, a box with color matching the notification tier will appear on the minimap.

E.g.: Shako - A notification pops up in the in-game chat area that shows the item name. A red box appears on the minimap to mark the item’s location when the player is in proximity. In this case, red is the color of tier 3 items, and you can see the red box color is matching the `T3` label on Shako.

![shako](https://i.imgur.com/m3KaAEP.png)

**In-game maphack options:** Once in a game, you have access to the BH options menu. This allows you to modify things such as showing monsters on the map, showing their enchantments and resistances, showing missiles, chests, using max light radius, removing weather, etc. 

Once you modify these settings in-game, they will be saved as part of your configuration and will remain this way until you decide to change them again.

To open the in-game settings, Ctrl+Left Click on the "BH X.X.X" box visible in game. Right click on the box title bar to close (where cursor is shown below).

![settings](https://i.imgur.com/nSHZaSM.png) ![close](https://i.imgur.com/9oDQS0h.png)

**Item Tiers System:** The default maphack configuration features a tier system. Items are classified into tiers roughly based on how likely it is a player would like to pick up the particular item. The system combined with the new BH "ping level" feature allows the player to choose which item tiers generate notifications and map boxes (see feature #1) from the in-game menu.

For example, early in the ladder reset you can set the ping level to the highest value, enabling pings on all tiers. This will allow you to receive notifications for items like a cheap Insight base or a spirit sword base. Later in the ladder, you may want to start ignoring lower tier items (jewels and such) in this case the player could set the ping level to 3, meaning ping tier 3 (red box) items and better.

![Ping level](https://i.imgur.com/qBR6OYT.png)

Read more about tiers in the Item Tiers System section of this guide!

## Item Tiers System
The default configuration classifies items in various Tiers from 1 (very good/expensive loot) to Tier 6 (ladder reset loot). Find more information below regarding each of these tiers and examples of items that belong in them.

### Tier 1 - Orange
The items in this category are top tier, the cream of the crop and often the most sought after loot in the game.

Example of Tier 1 items: Griffon’s Eye, Death’s Web, Unidentified* Crown of Ages, Ethreal Tomb Reaver, Jah rune, Ber rune, Sur rune, etc.

### Tier 2 - Purple
The items in this category are also of a very high quality. Although they aren’t Tier 1, these items have nothing to be ashamed of and can warrant a GG in chat whenever found.
Example of Tier 2 items: Arachnid Mesh, The Stone of Jordan, Ethreal Reaper’s Toll, Zod rune, Cham rune, Lo rune, Ohm rune, Vex rune.

### Tier 3 - Red
Only the most serious experience chasers with a hint of bad boy attitude would ever filter-out Tier 3 items. Items in this category probably won’t make you rich but they surely are useful and sometimes even the best item possible in the character’s slot. Additionally, extremely rare items that may not see much use will also be in this category.
Example of Tier 3 items: Harlequin Crest (Shako), Tal Rasha’s Guardianship (Armor), Ethreal Titan’s Revenge, Andariel’s Visage, Rainbow Facet Jewel, Gul rune, Ist rune, Mal rune, Mang Song’s Lesson (Archon Staff), 45 all resist Sacred Targe.

### Tier 4 - Gold
Items found in this tier are usually common but nonetheless often very useful. On the other hand, items that are rare but have not much of a use will also appear in this category.
Example of Tier 4 items: Magefist, The Oculus, Vipermagi, Ondal’s Wisdom, Ravenfrost, Reaper’s Toll, Immortal King Soul Cage (Armor), Unidentified* Griswold’s Redemption, Um rune, Pul rune, Lem rune.

### Tier 5 - Green
Items in this tier are usually very common and may sometimes provide temporary use and on much rarer occasions longer term use.
Example of Tier 5 items: Laying of Hands, Ribcracker, Vampire Gaze, Bloodfist, Hotspur, Stealskull, IK Belt/Helm, Chance Guards.

### Tier 6 - Gray
This category of items is closely related to the ladder reset and the first few days leading to a week. They will help you during these fresh starts by pinging items that could be useful on your way to conquest Baal in hell.
Example of Tier 6 items: Leaf runeword bases with good staff mods such as +3 fireball, White runeword bases with good staff mods such as +3 Corpse Explosion, various items that can be bought at NPC’s such as belts with life, faster run/walk boots, faster hit recovery or life armors.

### Items with special treatment
Magic and rare items obviously cannot be judged until identified. This also applies to uniques that can roll as several different items, such as rings and amulets. These items are still incorporated into the tier system, but they receive some special treatment.

First, the map box color of these items will match the quality type. So an unidentified magic item map box is blue and a rare item is yellow.

Second, the tier placement is designed to to align with the natural progression of the game. Items that are often picked up, such as charms and jewels ping with tier 4, for example, while less sought after items, such as rare gloves and boots ping with tier 5.

Third, the tier designation of some of these items will change after identified. The default config does not attempt to judge the value of rare and magic items. It will attempt to classify identified unique items. For example, if a set amulet drops, it will ping in tier 4. If it identified as Tal Rasha's amulet, it will jump up to tier 3. If it's anything else, it will lose it's tier designation entirely.