Overview
-----
Enchantments can be enabled/disabled in "config.json" (enabled by default) and also disabled individually in "enchantments.json" file. Locked Drop adds only one enchantment ("Preservation") now. If any changes maded, actual enchantments config file should be provided for client (it contains data which used on enchantment registration, may be i will add sync for it later).

Enchantments List
-----

### Preservation

Keeps enchanted item in inventory if player dies.

Properties:
 - **rarity:** rare
 - **min lvl:** 15
 - **max lvl:** 25
 - **suitable:** for all items
 - **equipment slots:** any
 - **incompatible with:** Curse of Vanishing

_This base properties can be changed via config._

Enchantments Management
-----
Here the enchantment config parameters:
1. "id" - Unique enchantment id, used by Locked Drop. It must not be changed!
2. "enabled" - Flag determines if enchantment will exist in game. Set to false to disable it.
3. "name" - Enchantment name. Can be changed to whatever and will be displayed "as is". 
4. "rarity" - Enchantment rarity, which determines chances to enchant something and get this enchantment. There are four rarity types: "COMMON", "UNCOMMON", "RARE" and "VERY_RARE". You should exactly use this values.
5. "min_ench_level" - Minimum enchantment level to get this enchantment. Normal range is 0 - 30 (available at enchantment table).
6. "max_ench_level" - Maximum enchantment level to get this enchantment. 
7. "valid_for" - Determines item groups which can be enchanted. Available values: "ALL", "ARMOR", "ARMOR_FEET", "ARMOR_LEGS", "ARMOR_CHEST", "ARMOR_HEAD", "WEAPON", "DIGGER", "FISHING_ROD", "BREAKABLE", "BOW" and "WEARABLE".
8. "valid_equipment_slots" - Defines valid equipment slots. Available values: "MAINHAND", "OFFHAND", "FEET", "LEGS", "CHEST" and "HEAD". You may use "ALL" value to define it for all slots at once.
9. "incompatible_with" - Defines enchantments what are incompatible with this enchantment. Values are registry names of enchantments.
10. "invalid_items" - Defines items which can not be enchanted with this enchantment. Values are registry names of items.
