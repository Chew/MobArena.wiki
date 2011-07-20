### Table of Contents ###
* [[Installing MobArena]]
* **Setting up the config-file**
* [[Setting up the announcements-file]]
* [[Setting up an arena]]
* [[Setting up additional arenas]]
* [[MobArena commands]]
* [[Permissions]]
* [[FAQ]]

## The config-file ##

_Note: When editing the config-file, you **MUST use spaces for indentation**! Using tabs instead of spaces will give you errors!_

The config-file, `plugins/MobArena/config.yml`, consists of 3 sections: `global-settings`, `classes`, and `arenas`. The default config-file that is generated when MobArena is first loaded looks something like this:

    [...]
    global-settings:
        update-notification: true
        enabled: true
        allowed-commands: /list
    classes:
        Knight:
            items: diamond_sword, grilled_pork:2
            armor: 306,307,308,309
        Archer:
            items: wood_sword, bow, arrow:128, grilled_pork
            armor: 298,299,300,301
        [...]
    arenas:
        default:
            settings:
                world: Tundra
                enabled: true
                protect: true
                clear-wave-before-next: false
                [...]
            waves:
                [...]
            rewards:
                [...]

Note about notation: `[true|false]` means the setting must be "true or false", either or. `<time>` means the setting must be an amount of time (in seconds or server ticks), always a whole number, and always `0` or greater. `<amount>` is similar to time.

## global-settings ##

The `global-settings` are few, but important. Note that if `enabled: false`, no arenas can be joined, regardless of their individual `enabled` status.

* `enabled: [true|false]` - This determines if MobArena is enabled or not. If set to `false`, players will not be able to join any arenas at all, regardless of what the arenas' individual statuses are.
* `update-notification: [true|false]` - If true, MobArena will send a message to ops when they log on if a new version of MobArena is available.
* `allowed-commands: <com1>, <com2>, ...` - A comma-separated list of the commands that players are allowed to use while in the lobby and/or arena. This is useful if you don't want players to use teleport-commands, flying carpets, kill commands, etc. If you write the command WITH its forward-slash, the entire command and all "sub-commands" will be allowed. For instance, writing `/kill` will allow both `/kill`, `/kill Sausageman22` and `/kill Notch`. Writing the command WITHOUT its forward-slash will allow only that specific command or "sub-command". Writing `kill` will thus ONLY allow `/kill`, but not `/kill Sausageman22`.

I recommended leaving the update notifications on, and disabling commands like `/kill` and `/tp`.

## classes ##

The `classes`-section is slightly more complicated. It is divided into _class-branches_, where each branch denotes the _name of the class_, and each branch has an `items`-node and an `armor`-node. These nodes specify which items and armor pieces each class has, respectively.

The items can be written as either their [data value/type id](http://www.minecraftdatavalues.com/js.php), or as their [Material name/type](http://jd.bukkit.org/apidocs/org/bukkit/Material.html). They are written in the form `<item>:<amount>`. If the colon and amount are left out, the amount will default to 1. In this example, the **Archer** gets a wooden sword, a bow, 128 arrows and a grilled porkchop from his `items`-node (in Material names), and leather armor from his `armor`-node (in data values). Conversely, the **Knight** gets only a diamond sword (note how if there is only _one_ item, that item _must_ be enclosed in apostrophes!), written in data values, as well as iron armor, written in Material names.

    classes:
        Archer:
            items: wood_sword, bow, arrow:128, grilled_pork
            armor: 298,299,300,301
        Knight:
            items: '276'
            armor: iron_helmet, iron_chestplate, iron_leggings, iron_boots
        Wolf Master:
            items: stone_sword, grilled_pork, bone:2
            armor: 298,299,300,301

I recommend using the data values, because it is much less prone to error. It is very easy to miss a letter or type a wrong name when using Material names.

### Pet classes ###

For every bone (Material name: `bone`, data value: `352`) in a class' items-list, one wolf pet will spawn upon arena start. In the example above, every player that picks the **Wolf Master** class will have 2 wolves spawn upon arena start. The wolves are invincible, but deal less damage than normal wolves.

### Subtypes (cocoa beans, bone meal, colored wool) ###

For items like cocoa beans, which are a _subtype_ of `ink_sack` (both items are dyes), an extra piece of data is required. Using the [data values](http://www.minecraftdatavalues.com/)-link, cocoa beans appear to have the data value 351. They also appear to have a _metadata value_ of 3 (subscripted to the right of 351). To grant cocoa beans to a class, use the notation `<item>:<metadata>:<amount>`, i.e. for 10x cocoa beans: `ink_sack:3:10` or `351:3:10` or even `ink_sack:brown:10`. Note that the amount is _required_ when using this notation.

## arenas ##
This section is by far the largest, and it is divided into several smaller branches. In the above example, `default` denotes the _name_ of the default arena. This name can be altered, but it must contain no spaces (use underscores instead). The arena name is significant when a server has multiple arenas and no Master Lobby (will be featured later). Let's go over the different branches:

### settings ###
The settings-branch is quite extensive, and besides the `world`-node, it is basically just a bunch of toggles (on/off, true/false), though a few are number-based.

* `enabled: [true|false]` - If false, players cannot join the arena.
* `world: <name>` - The name of the world the arena resides in.
* `protect: [true|false]` - If false, the arena will not be protected from explosions and players breaking the blocks.
* `logging: [true|false]` - If true, at every arena end, relevant information about the arena session will be appended to a file `plugins/MobArena/logs/<arena>.log`. Note that there is no sort of limit on how big this file can become, so keep an eye on it.
* `clear-wave-before-next: [true|false]` - If true, no monsters will spawn before all monsters of the previous wave have been slain.
* `detonate-creepers: [true|false]` - If true, all Creepers in the arena will be detonated right before the next wave spawns. Will not work with `clear-wave-before-next: true`.
* `detonate-damage: [true|false]` - If false, players will not take damage from the Creeper detonations (but they will still take damage from normal Creeper explosions). Requires `detonate-creepers: true`.
* `lightning: [true|false]` - If true, every spawnpoint will be struck by lightning (no damage) on special waves.
* `auto-equip-armor: [true|false]` - If true, armor pieces will automatically be equipped upon class selection. Note that this does not work if a class has more than 1 of an armor piece type.
* `force-restore: [true|false]` - If true, the arena region is saved on arena start, and rebuilt on arena end. This is useful if the arena is encased in Obsidian, and server hosts want a destructible arena. Note that with a large arena region, the server will "lag" for a few seconds on arena end and arena start. This is because the region is saved to the harddrive.
* `soft-restore: [true|false]` - If true, all destroyed blocks will be saved in a "repair list", which will be used to restore blocks at arena end. This is different from `force-restore` in that no data is saved to the harddrive - it is also much faster (no lag). Note that this setting, if true, ignores both `force-restore` and `protect`.
* `soft-restore-drops: [true|false]` - If true, blocks destroyed by players will drop as items like they normally do (using pickaxes, spades, etc.). Note that this makes it very easy for classes with pickaxes to "mine the arena" and build forts.
* `require-empty-inv-join: [true|false]` - If false, players' inventories will be saved upon joining, and restored upon death/leaving.
* `require-empty-inv-spec: [true|false]` - If false, players can spectate the arena without having to empty their inventories.
* `hellhounds: [true|false]` - If true, all pet wolves in the arena will be in flames! This has no actual function, and is purely for the cool-factor. Also useful for distinguishing enemy wolves and pet wolves.
* `pvp-enabled: [true|false]` - If true, players can damage each other in the arena.
* `monster-infight: [true|false]` - If false, monsters will no longer damage each other.
* `allow-teleporting: [true|false]` - If false, all warping to and from the arena region is blocked. Useful for preventing players from summoning other players into the arena for help.
* `spectate-on-death: [true|false]` - If false, players will not get warped to the spectator area, but instead be "kicked" from the arena (essentially a forced /ma leave).
* `share-items-in-arena: [true|false]` - If false, players will not be able to drop items in the arena.
* `entry-fee: [$<amount>|<item>:<amount>]` - Follows the exact same notation as the class items and rewards. `$20` will subtract 20 of whatever currency you use from the players upon joining. `$5, stick:2` will require the player to have 5 currency units and 2 sticks to join the arena.
* `max-players: <amount>` - Gives an upper limit on how many players may join the arena. The default of `0` means no limit.
* `min-players: <amount>` - Gives a lower limit on how many players are required to start the arena. The default of `0` is the same as `1`, which means 1 or more players may start the arena.
* `max-join-distance: <distance>` - The maximum distance (in blocks) from which players can join or spectate the arena. If 0 (default), there is no limit. Note that the distance is calculated from every corner of the arena region, and that players not in the arena world won't be able to join or spectate.
* `repair-delay: <time>` - The time in _server ticks_ (20 ticks = 1 second) between explosions and block reparation. If set to `0`, explosions are completely cancelled out (meaning there will be no explosion animation, and no blocks will get destroyed at all), which also means player-placed blocks will not be blown up. Furthermore, `soft-restore: true` will be ignored.
* `first-wave-delay: <time>` - The time (in seconds) before the first wave of monsters upon arena start.
* `wave-interval: <time>` - The time (in seconds) between each new wave of monsters. If wave-clear: true, set this low (3-5).
* `special-modulo: <wave>` - Every x waves will be special waves. For instance, if set to 4, every 4th wave will be a special wave.
* `max-idle-time: <time>` - The time (in seconds) the arena players have to kill another monster. If no monster is killed after x seconds of arena start or the last kill, the arena will end. Useful for keeping players from dragging out arena fights.

I recommend the default settings, but most of them can be changed without problems. Note that `force-restore` and `require-empty-inv-join` should be set to false and true respectively, if you don't want to risk file I/O problems (they are rare, but they do happen).

### waves ###

The waves-branch denotes the **distribution/probability** of monsters spawning. Note that this is **not** amounts/counts. With a value of 0, that monster will never spawn. With a value greater than 0, the monster will spawn depending on the values of all the other monsters. In the following example, every wave should (statistically, on average) spawn twice as many zombies as skeletons, and five times as many skeletons as creepers (spiders and wolves will not spawn) on the default waves:

    waves:
        default:
            zombies: 10
            skeletons: 5
            creepers: 1
            spiders: 0
            wolves: 0

Note that Ghasts and Giants are a bit wonky. Ghasts' fireballs are known to break arena walls, and Giants require at least 14 blocks of "air" between the floor and a possible ceiling.

### rewards ###

The rewards-section denotes which rewards the arena players can win in the arena. It uses the exact same item system as the classes-section does, so nothing new there. You can also specify monetary rewards if you use a major economy plugin (iConomy, BOSEconomy, Essentials Eco) in the notation `$<amount>`.

The waves-branch is broken into `every`- and `after`-branches. The `every`-branch denotes rewards that the players can receive _every_ x waves (repeated). The `after`-branch denotes rewards that the player can receive _after_ wave x (only once). Note that **only one reward** is picked at random from the list.

In the following example, players will receive either four arrows or a gold bar every 3 waves (3, 6, 9, 12, etc.), and a diamond every 10 waves (10, 20, 30, etc.), as well as an iron tool on wave 7 (only on wave 7), a diamond sword on wave 19 (only on wave 19), and 200 currency units on wave 20:

    rewards:
        waves:
            every:
                '3': arrow:4, gold_ingot
                '10': diamond
            after:
                '7': iron_spade, iron_hoe, iron_axe, iron_pickaxe
                '19': diamond_sword
                '20': $200

Note that the wave numbers **must be enclosed by apostrophes** (e.g. `'7': ...`), or MobArena will throw YAML-errors. If you aren't sure how to do it, just copy one of the other lines and change the wave number and the items.

### coords ###

The coords-section does not exist when MobArena first generates the config-file. This is because the coordinates need to be set by the user _in-game_. See the in-game section for more details on how to set everything up. The coords-section consists of five key points, and an arbitrary amount of spawnpoints:

* `p1` and `p2` - These two points should span the entire arena region (including spectator areas and the lobby associated with the arena, if possible).
* `l1` and `l2` - [OPTIONAL] If the lobby can't properly reside within the arena region for some reason, these two points should span the lobby region.
* `arena` - This warp is where the players will be teleported upon arena start.
* `lobby` - Where the players will be teleported upon joining the arena.
* `spectator` - Where the players will be teleported upon death or spectating.
* `spawnpoints` - A list of points where monsters can spawn from.

Note that editing these points manually can have some very unhappy consequences. Always edit these points from within Minecraft to ensure that they are generated properly.