### Table of Contents ###
* [[Installing MobArena]]
* [[Setting up the config-file]]
* [[Setting up the waves]]
* [[Setting up the announcements-file]]
* [[Setting up an arena]]
* [[Setting up additional arenas]]
* [[MobArena commands]]
* **Permissions**
* [[FAQ]]

## Permissions ##

A permissions plugin **is NOT required** for MobArena to work, but if you want that extra bit of control, here's a rundown of the different types of permission nodes you can use with MobArena.

**Note: By default, MobArena allows all players to use all arenas and all classes, and ops can use all admin and setup commands. If you just want to get it up and running, there's no need to mess with any permissions at all.**

**Note 2: MobArena does not support the legacy Permissions 2.x and 3.x plugins, as they are inactive and outdated.**

### Arenas ###

The first nodes you'll want to give to users/groups is `mobarena.arenas.<arena>` for all the arenas you want to allow them to use. The arena name is the same as the one that appears in the config-file. This example allows the user/group to join the arenas Default and Pirate Ship.

    mobarena.arenas.default
    mobarena.arenas.pirate_ship

I recommend letting everyone enjoy all your arenas, but this could be used in combination with "leveling" plugins to allow players to use "better" classes at higher levels.

### Classes ###

With the `mobarena.classes.<class>` nodes you can keep certain classes for certain users. Simply insert the class name and you're good to go. Here's an example of nodes that allow the user/group to use the Archer and Oddjob classes only.

    mobarena.classes.Archer
    mobarena.classes.Oddjob

As with arenas, I recommend letting everyone enjoy all the classes, unless you have a special reason not to.

### Commands ###

The the following Permissions-nodes relate solely to MobArena commands. The nodes should be self-explanatory, but do note that four of the first nodes each cover two commands. Most notably `mobarena.admin.enable`, which covers both enabling and disabling arenas and MobArena in its entirety.

    mobarena.use.join                   /ma join, /ma j
    mobarena.use.leave                  /ma leave, /ma l
    mobarena.use.spectate               /ma spectate, /ma spec
    
    mobarena.admin.enable               /ma enable, /ma disable
    mobarena.admin.protect
    mobarena.admin.restore
    mobarena.admin.force.end
    mobarena.admin.force.start
    mobarena.admin.config.reload
    
    mobarena.setup.arena
    mobarena.setup.setarena
    mobarena.setup.addarena
    mobarena.setup.delarena
    mobarena.setup.editarena
    mobarena.setup.setregion
    mobarena.setup.expandregion
    mobarena.setup.showregion
    mobarena.setup.setlobbyregion
    mobarena.setup.expandlobbyregion
    mobarena.setup.setwarp
    mobarena.setup.spawnpoints
    mobarena.setup.addspawn
    mobarena.setup.delspawn
    mobarena.setup.leaderboards
    mobarena.setup.autogenerate
    mobarena.setup.autodegenerate