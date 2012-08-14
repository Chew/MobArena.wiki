### General:

* **All Listed Changes/Fixes/Additions are from 0.94.3.24 up until 0.94.4.79**
* Updated for CB 1.2.5-R5.0
* **MobArena now uses Vault!** This means if you are using an economy plugin, you must have the Vault plugin installed as well for economy rewards to work.
* Invalid per-arena settings-nodes in the config-file will be removed, and missing nodes will be re-added. This should ensure that everyone has up-to-date settings-nodes between releases.
* With MC 1.8, food no longer gave instant health regains, and MC 1.0 brought health potions. To emphasize the intent of the "health regeneration items" in MobArena, the default Chef class has been changed to a Chemist class. Furthermore, all default classes now get health potions instead of food. If you wish to use the new default classes, you must remove all your current classes (or copy them elsewhere), and then restart your server to let MobArena auto-generate the default ones.
* Completely rewrote the command handling.

### Fixed:
* **Fixed "Can not set to an empty path" start up error**
* **Fixed all permissions issues.**
* **Fixed experience orbs not getting cleared on arena end.**
* **Fixed an old exploit where stealing class items was possible** by crashing the client while holding items in the craft slots.
* Fixed breaking leaderboard signs crashing MobArena on start up
* Fixed Bows not being indestructible in Arenas
* Fixed "mobarena.admin.teleport" not allowing warping into and out of Arenas
* Fixed itemstacks of >64 not giving the full amount
* Fixed "logging: [true/false]" not being listened to
* Fixed Arena players being invincible in certain circumstances
* Fixed Removing Potion Effects at Arena end workaround
* Fixed restoring Food Levels after Arena in certain circumstances
* Fixed adding/removing class permissions with the in-game command
* Fixed Arenas not being able to be located above Y=127
* Fixed Players getting double economy rewards
* Fixed "/ma listclassperms" command not being usable
* Fixed "/ma setclass classname" breaking on gear with multiple enchants
* Fixed Boss setting "ability-announce: [true/false]" not being listened to
* Fixed minecarts and boats not getting cleared on arena end.
* Fixed additional arenas not staying in the config-file after reloading.
* Fixed gamemodes restoring too early.
* Fixed force end command and final-wave setting causing occasional exceptions.
* Fixed final-wave triggering before all monsters are dead with clear-wave-before-next: false.
* **Fixed enchanted items losing enchantments upon entering the arena.**
* Fixed god mode plugins being "disabled" for players not in the arena.
* Fixed the wave matching algorithm so recurrent waves don't spawn out of order.
* **Fixed wolf and projectile (arrows, splash potions) damage and kills not being registered for pet/archer classes.** This means that any damage/kills a pet wolf or projectile causes counts as damage/kills caused by the owner.
* Fixed monsters spawning outside of the arena region in worlds that disallow monster spawning during arena sessions.
* Fixed infinite stacks not working. `<item>:-1` will give an infinite amount of `<item>`. This is useful for alchemist-type classes. It will not, however, work with arrows. Instead, give archer-type classes the infinite arrows enchant on their bows.
* Fixed logging. Each arena has a `log_session.yml` and a `log_totals.yml` in their respective folder. The logs are updated at the end of every session. Currently this is the only logging format available. JSON, XML and possibly SQL will be available later down the road.

### Added:
* Added MultiWorld (the plugin) support
* Added a debug message (to the server console) for when players get kicked with the message "Leaving so soon?"
* Added the ability to craft Snowmen and Iron Golems in the Arena
* Added a command (/ma removeleaderboard [arenaname]) to remove a leaderboard from the config.yml
    * If you provide no arena name, it removes it from your currently selected arena
* **Configurable Class Limits** per Arena
    * These will automatically generate for each Arena and Class
    * If a value is -1, anyone can use the class
    * If a value is 0, no one can use the class
    * If a value is > 0, a limited amount of players can use the class
* Added support for Minecraft 1.0 and 1.2 creatures; Blaze, Magma Cube, Snowman, Villager, Mushroom Cow, Ender Dragon, Iron Golem, Ocelot.
* Added support for potions. Remember that potions work like wool and ink sacks; you need to use the <item>:<data>:<amount> syntax for them to get properly added.
* **Added support for enchanted class items.** The notation is `<item>((:<data>):<amount>) <eid>:<level>;<eid>:<level>;...`, which means the normal item notation (i.e. if an item doesn't have metadata, you don't need to include it) followed by a _space_, and then a semicolon-separated list of pairs `<eid>:<level>`, where `<eid>` is the enchantment ID. Note that if Bukkit doesn't allow a certain item to be enchanted with a certain enchantment, there is _nothing_ I can do about it. You can find a list of enchantment IDs here: [Link](http://www.minecraftwiki.net/wiki/Talk:Enchanting#Effect_IDs).
* Added region verification and adjustment code, such that an ill-defined region will get automatically expanded to contain all spawnpoints, containers and the arena warp. This should eliminate most of the trouble some people are having with mobs disappearing and players getting kicked for being outside the region, due to the region being ill-defined.
* **Added new wave type: Supply Waves.** These waves spawn one monster per player, and will drop a random item from a customized drop list (same notation as the class items). The monster list notation is identical to that of default and special waves. Example:

        single:
            supply1:
                type: supply
                wave: 8
                monsters:
                    cows: 10
                    pigs: 5
                drops: grilled_pork, cooked_chicken, cooked_beef, cooked_fish:2

* **Added new wave type: Upgrade Waves.** These waves don't spawn any monsters, but will give customizable items to the arena players. The class names are optional (you don't have to give items to all classes), and it is possible to use the `All` identifier to specify items that will be given to all players regardless of class. The `give-all-items` flag determines if all items in the list should be given, or just a random item off the list (like with rewards and supply waves). In the following example, all players get a healing potion, and on top of that, all Archers get 64 arrows, and all Oddjobs get either 2 TNT or a Netherrack:

        single:
            upgrade1:
                type: upgrade
                wave: 10
                upgrades:
                    All: potion:8197:1
                    Archer: arrow:64
                    Oddjob: tnt:2, netherrack
                give-all-items: false

* **Added new per-wave module: `spawnpoints: spawn1, spawn2, ...` (default: unspecified).** If this module is present, only the spawnpoints listed will be used to spawn monsters on. This should make it possible to specify certain spawnpoints for certain bosses or entire waves. Note that the string is a comma-seperated list of spawnpoint names. Example:

        single:
            def3:
                type: swarm
                wave: 11
                monster: zombie_pigman
                spawnpoints: s1, s2, s5, s10

* Added new per-arena setting: `monster-exp: [true|false]` (default: false). If true, monsters will drop experience orbs, and if false, they won't.
* Added new per-arena setting: `keep-exp: [true|false]` (default: false). If true, players retain the experience they earn in the arena. If false, their experience will reset to what they joined with when they die.
* Added new per-arena setting: `clear-boss-before-next: [true|false]` (default: false). If true, whenever boss(es) are alive in the arena, waves will not continue until they die. In this respect, it works just like clear-wave-before-next, but only for bosses. If clear-wave-before-next is true, clear-boss-before-next is moot and thus ignored.
* Added new per-arena setting: `monster-limit: <number>` (default: 100). Sets a cap on how many monsters can possibly exist in the arena at any one time. A wave will only spawn monsters up until the limit, and all other monsters in the wave will be left out. If the limit is reached, waves cannot progress until there is room for new monsters to spawn. With a lower value (20-30), this setting is useful with clear-wave-before-next: false, because the arena will thus not cause a server to lag out, if players are camping/exploiting.
* Added new per-arena setting: `auto-respawn: [true|false]` (default: true). If false, players actually die in the arena, and have to click the "Respawn" button.
* Added new per-arena setting: `food-regen: [true|false]` (default: false). If true, players will regenerate health from having a full hunger bar. Note that with full diamond armor, players are virtually invincible with this set to true, which is why it is off by default.
* Added new per-arena setting: `lock-food-level: [true|false]` (default: true). If false, player food levels will decrease normally. If true, the food bar will be locked at full throughout the arena session.
* Added support for specific armor slot customization for classes. This means you can now set any kind of block, e.g. stone, dirt or cactus, in the helmet slot. This could help make the different classes easier to tell apart, while giving them the same chestplates, leggings and boots. Note that the old armor-node still works, but any explicitly specified armor slot pieces will override the specific item in the armor-node. In the following example, the Archer class will get a glowstone for a helmet, and Oddjob will get a cactus. Both classes will have normal leather armor pieces in the other slots:

        classes:
            Archer:
                items: ...
                armor: 298,299,300,301
                helmet: glowstone
            Oddjob:
                items: ...
                helmet: cactus
                chestplate: '299'
                leggings: '300'
                boots: '301'

* Added new permission: `mobarena.admin.teleport` - with this permission, the player is immune to teleport blocking rules. Useful for warping around the arena, monitoring it while it is running.
* Added new command: `/ma setclass (safe) <classname>` - adds a new class with the given name and all items in the inventory of the player typing the command. The optional argument 'safe' will ensure that a class is only set if it doesn't already exist.
* Added new command: `/ma removeclass <classname>` - removes the class with the given name.
* Added new command: `/ma listclasses` - lists all class names. Useful in conjunction with the other class setup commands.
* Added new command: `/ma addclassperm <classname> <perm>` - adds a per-class permission node to the given class. For revoking permissions, prepend the permission with a dash/hyphen `-` or a caret `^`. In the following example, the Knight has the mobarena.use.leave permission revoked, and the Archer is granted the worldedit.* permission:

        /ma addclasspermission Knight ^mobarena.use.leave
        /ma addclasspermission Archer worldedit.*

* Added new command: `/ma removeclassperm <classname> <perm>` - removes a per-class permission (if it exists). Note that removing a permission is not the same as setting it to false! The following example removes the `^mobarena.use.leave` permission from the Knight class, meaning the Knight is now free to use the `/ma leave` command:

        /ma removeclasspermission Knight ^mobarena.use.leave

* Added new command: `/ma listclassperms <classname>` - list all registered per-class permissions for the given class.
* Added new permission: `mobarena.setup.classes` - to go with the above class setup commands.
* Added new per-arena setting: `player-time-in-arena: <time of day>` (default: world). This can be used to lock the local client-side time for all players in the arena and spectator area. Useful for "night"- or "day"-themed arenas. Possible times of day: dawn, sunrise, morning, midday, noon, day, afternoon, evening, sunset, dusk, night, midnight. If the time of day is none of these, the world time will be used.
* Added new command: `/ma help` (or `/ma ?`) - lists all commands available to the player executing the command.
* Added help command flag for all commands; typing a question-mark `?` or `help` at the end of any command will show the usage message for the command. For instance, typing `/ma join help` (or `/ma join ?`) will show the usage message for the join command.
* **Added support for completely custom abilities!** Upon startup, MobArena will load all the .class files in the folder plugins/MobArena/abilities/ as boss abilities. If the folder plugins/MobArena/abilities/src/ exists, all .java source code files in the folder will be compiled into .class files to the parent directory (note that this feature requires that the JDK, not only the JRE, is installed on the server). Modifying the ability source code files and then restarting the server will make MobArena recompile the changed files. The source code for the default abilities can be found on github. All the default abilities have strongly defined variables that can be changed by anyone. They are the values near the top in capital letters. Any source code files in the src/ folder will be compiled, so it is now possible to make completely custom abilities. WARNING: DO NOT ATTEMPT TO MESS WITH THE SOURCE CODE FILES OUTSIDE OF THE DEFINED VARIABLES UNLESS YOU KNOW WHAT YOU ARE DOING. I CANNOT BE HELD RESPONSIBLE FOR ANY DAMAGE DONE TO YOUR SERVER DUE TO RECKLESS ALTERING OF THE FILES.
* Added new per-arena setting: `auto-ignite-tnt: [true|false]` (default: false). If true, any TNT block placed will be automatically ignited on the spot. This should work well as an anti-camping setting, while still allowing players to use TNT as a weapon.

### Changed:
* Picking the “random” class sign now doesn’t assign you a class until after you hit the ready block
* Potions not affecting players logic
* Soft-Restore/Protection Logic
    * This is not a fix for the shortcomings of this feature
* Joining an Arena, now it’s only allowed if you’re spectating or not currently in an Arena
* New, non-deprecated method for spawning monsters and pets
* **Changed per-arena setting: `final-wave`.** The final-wave is now actually the last wave that will be played in an arena session, i.e. if final-wave: 50, MobArena will spawn exactly 50 waves, and when wave 51 is about to spawn, the arena ends instead. In the previous versions, final-wave was offset by one wave, such that in the above example, the arena would end after wave 49, and wave 50 would never spawn.
* **Changed per-arena settings: `wave-interval` and `clear-wave-before-next`.** The wave-interval works as it always did, but it is no longer ignored if clear-wave-before-next is true. The wave-interval specifies the absolute minimum amount of time between waves, e.g. if set to 10, even with clear-wave-before-next: true, and all monsters killed within 2 seconds, it will still take another 8 seconds for the wave to spawn, and if the 10 seconds pass and monsters are still alive, the next wave will start as soon as all monsters are dead. Note that this behavior is only applicable to clear-wave-before-next being true; if it is false, the waves will spawn at every interval.
* Removed per-arena settings: `force-restore`, `detonate-creepers`, `detonate-damage`, `max-idle-time`, `special-modulo`, `repair-delay`. MobArena will automatically remove these settings for you.
* **Rewrote the spawner algorithm**, so waves should no longer spawn in odd patterns (e.g. 25, 18, 39, etc.) as some users have reported.
* Players who join the lobby but leave before hitting the iron block are now refunded the paid entry fee (if any). Since there is no gain in joining the arena without playing, there should be no need for a special config-setting for this.

### For developers:
* Added custom events ArenaStartEvent, ArenaEndEvent, ArenaPlayerJoinEvent, ArenaPlayerLeaveEvent, ArenaPlayerDeathEvent, and NewWaveEvent. The events are all cancellable (except for ArenaPlayerDeathEvent), and all have getArena() methods to access/mutate the Arena objects if need be. The Player events of course have getPlayer() methods. Let me know if any other types of events would be useful.
* The new Ability interface will allow you to create your own custom boss abilities for use in MobArena. Check out the existing source code files to figure out how it works. Note that the AbilityInfo annotation MUST be used, and that using aliases that are already registered causes undefined behavior.