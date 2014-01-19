.


### PLEASE NOTE: The information on this page is valid for v0.95.5 and below only! For v0.96 and above, please refer to the [[Arena Setup]]-page!

.


### Table of Contents ###
* [[Installing MobArena]]
* [[Setting up the config-file]]
* [[Setting up the waves]]
* [[Setting up the announcements-file]]
* **Setting up an arena**
* [[Setting up additional arenas]]
* [[MobArena commands]]
* [[Permissions]]
* [[FAQ]]

## Arena Setup ##

_Note: This guide will not teach you how to build an arena block by block. I assume that you have an arena already built and ready to be set up. Check out [this thread](http://forums.bukkit.org/threads/mob-arena-post-your-arena-schematics.26312/) (thanks godgodgodgo) for arena schematics._

For MobArena to work, you need not only the arena itself, but also a **lobby**. The lobby serves as the place where your players pick their arena class before the arena actually starts.

## Make a lobby ##

A well-formed lobby has an **iron block**, which the players will punch when they are ready, and a **sign for every class** in the config-file (by default: Knight, Archer, Tank, Chef, Oddjob). The class names must be written on the first line of the signs (caps-sensitive), and it cannot have any colors or other effects associated with it.

## Setting up the arena ##

With an arena and an associated lobby built and ready, we can now set the whole thing up.

**NOTE**: Before starting, be aware that every point you set is based on where you are standing when you type the command.

### Arena region ###

Firstly, let's set up the **arena region**: `p1` and `p2`. These two points should span the entire arena region, lobby and spectator area. The reason for this is that all protection, cleanup and announcements work inside of this region. To set the region, use the command `/ma setregion [p1|p2]`.

* Go to the first corner of the region and type `/ma setregion p1`.
* Go to the diagonally opposite corner of the region and type `/ma setregion p2`.
* The 3-dimensional box or "cuboid" that these two points now span is the arena region.
* To see the arena region, type `/ma showregion` to get a glass frame around the arena region for a couple of seconds. See the [[MobArena Commands]]-page for details.
* If the arena is not entirely covered, you can use `/ma expandregion <amount> [up|down|out]` to expand the region an amount of blocks, either up, down or out (North, South, East and West, but not up and down). Check periodically with `/ma showregion` to confirm that the region covers everything that you want it to cover.

**Note:** Once the arena region, the warp points and the spawnpoints are defined, the region will be protected against block breaking and block placing. To edit the arena blocks, you must type `/ma editarena <arena> [true|false]` to turn edit mode on/off.

### Warp points ###

The **warp points** are the points to which the players will teleport on certain events. To set these warp points, use the command `/ma setwarp [arena|lobby|spectator]`.

* Go to the arena floor, where you want your players to be warped upon arena start, and type `/ma setwarp arena`.
* Go to the lobby, where your iron block and signs are, and type `/ma setwarp lobby`
* Go to the spectator area, where you want your players to be warped upon death/spectating, and type `/ma setwarp spectator`.

### Spawnpoints ###

Lastly, we need the spawnpoints for the monsters. There can be 1 or more spawnpoints (no upper bound). It is recommended to have a spawnpoint for every 16x16 square, such that the monsters will always be able to aggro the players. To add a spawnpoint, use the command `/ma addspawn <name>`. Note that the spawn algorithm will only spawn monsters on spawnpoints with players in a 16-block radius.

* Go to the arena floor, where you want your first spawnpoint to be, and type `/ma addspawn s1`, for example. The name can be anything, as long as it starts with a letter.
* Repeat the first step with different names until you have all the spawnpoints you want.
* If you want to remove a spawnpoint, type `/ma delspawn <name>`.

**Congratulations! You have now set up an arena! Type `/ma join` to test it out.**

### Lobby region (optional) ###

If (for some reason) it isn't plausible to make the arena region cover the lobby, it is possible to define a _lobby region_ for the arena. This is done in the same way as with the arena region, however the commands are now `/ma setlobbyregion [l1|l2]` (note the lower case L instead of p), and `/ma expandlobbyregion <amount> [up|down|out]`.

The lobby region is then treated as if it was part of the arena region for all events.

Note: If you wish to get rid of a lobby region, simply delete the two coordinates `l1` and `l2` for the arena in the config-file and type `/ma config reload`.

### Refillable containers (optional) ###

MobArena can save the contents of registered containers (chests, furnaces, dispensers) at arena start, and refill them on arena end. This is useful if you want traps (dispensers) or bonuses (chests) for your arena players, but don't want to walk in and refill the containers all the time.

To register a container for refilling, simply walk up to the container, point at it with the crosshair, and type `/ma addcontainer <name>` (the name doesn't matter). The container contents will now be stored every time the arena starts, and restored when it ends. This means you don't have to re-register the container if you change its contents.

### Leaderboards (optional) ###

Please refer to this thread: [Leaderboards](http://forums.bukkit.org/threads/19144/page-130#post-718186)

Video for setting up Leaderboards:  http://www.youtube.com/watch?v=fqw2VqjhWYQ

Current stats to track:

* **Class:** class
* **Kills:** kills
* **Damage Done:** dmgDone
* **Damage Taken:** dmgTaken
* **Swings:** swings
* **Hits:** hits
* **Last Wave:** lastWave