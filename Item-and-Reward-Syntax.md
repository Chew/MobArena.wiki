**On this page:**
* [Overview](./Item-and-Reward-Syntax#an-overview)
* [Single Items](./Item-and-Reward-Syntax#1-single-items)
* [Multiple Items](./Item-and-Reward-Syntax#2-multiple-items)
* [Item Sub-Types (potions, wool, dyes, etc.)](./Item-and-Reward-Syntax#3-item-sub-types-potions-wool-dyes-etc)
* [Enchantments](./Item-and-Reward-Syntax#enchantments)
* [Economy Money](./Item-and-Reward-Syntax#economy-money)
* [Command Rewards](./Item-and-Reward-Syntax#command-rewards)

### An Overview

Items in MobArena follow a very specific syntax that you **must** follow, or you will experience missing items or errors. MobArena allows these three different ways of defining items:
    
    Single:    <id>
    Multiple:  <id>:<amount>
    Sub-types: <id>:<data>:<amount>

Confusing? Let's break them down one by one.

### 1. Single Items

    <id>

If all you want is one of an item, you can simply refer to its ID. MobArena only officially supports string IDs, which can be found in the [Material enum of the Bukkit API](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). The item names are case-insensitive, but the underscores are important.

Note that the Material enum changes when there are new items or sometimes if items are reworked. As an example, the `SPLASH_POTION` enum value is not available in versions prior to Minecraft 1.9. Before then, splash potions were simply `POTION`s with a higher data value. In MobArena, however, `SPLASH_POTION` is the way to get splash potions in all supported server versions.

Examples: `diamond_sword`, `stone`, `leather_chestplate`

### 2. Multiple Items

    <id>:<amount>

This way, you append an `<amount>` to the item, specifying how many of the given item you want. This is useful for giving out stuff like arrows or potions that you generally want to give more than one of.

Note that if you use this syntax, it is indeed the _amount_ you specify, not the item sub-type. We go over sub-types in the [next section](./Item-Syntax#3-item-sub-types-potions-wool-dyes-etc).

Examples: `arrow:64`, `grilled_pork:4`

### 3. Item Sub-Types (potions, wool, dyes etc.)

    <id>:<data>:<amount>

This way, you append **BOTH** a `<data>` value (the sub-type) and an `<amount>`, regardless of how many of the given item you want. This syntax is used for potions, dyes, and wool.

For potions, the sub-types are potion types as defined in the [PotionType enum of the Bukkit API](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionType.html). MobArena does not support upgraded and extended potions at this time.

For wool and dyes (ink sacks), the sub-types are colors as defined in the [DyeColor enum of the Bukkit API](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html).

Examples: `wool:blue:1` (one blue wool), `ink_sack:brown:10` (ten cocoa beans), `potion:strength:1` (one strength potion), `splash_potion:instant_heal:2` (two splash potions of health)

### Enchantments

Enchantments can be added to items by appending a space, followed by a _semi-colon separated list_ of pairs `<ench>:<level>`, where `<ench>` is the name of an enchantment ([list of enchantment names](https://minecraft.gamepedia.com/Enchanting#Summary_of_enchantments)), and `<level>` is the enchantment level:

    <item> <ench>:<level>;<ench>:<level>;...

The enchantment name must be all lowercase and with underscores instead of spaces, e.g. `bane_of_arthropods` for Bane of Arthropods and `fire_protection` for Fire Protection. For Minecraft versions prior to 1.13, you need to use the Enchantment wrapper names in the [Bukkit API](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html), e.g. `protection_fire` instead of `fire_protection`.

The `<item>` is any item following the normal item syntax as described above. Here is an example:

    diamond_sword bane_of_arthropods:2;knockback:5

This line gives a diamond sword with Bane of Arthropods level 2, and Knockback level 5.

### Economy Money

    $<amount>

MobArena supports entry fees and rewards in the form of money from economy plugins. This feature _requires Vault_. The format quite simply means that you type in a dollar sign followed by a valid monetary value.

Examples: `$1`, `$5`, `$3.14`, `$0.99`

### Command Rewards

Since v0.99, MobArena supports commands as rewards. This means that you can have the server run a command that targets the recipient player. This is useful for granting persistent permissions via your permissions plugin, or integrating with rewards from other plugins, like rewarding tokens or special items with lore. The basic syntax is this:

    cmd:/give <player> dirt

If the player is "garbagemule", this setting will run the command "/give garbagemule dirt" when the arena session ends. Note that this syntax will display as `[MobArena] You just earned a reward: /give <player> dirt`, which isn't very pretty. If you want the reward to have a title, simply expand the `cmd` with the name in a parenthesis:

    cmd(a very nice thing):/give <player> dirt

This will display as `[MobArena] You just earned a reward: a very nice thing`