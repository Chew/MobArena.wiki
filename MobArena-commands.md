### Table of Contents ###
* [[Installing MobArena]]
* [[Setting up the config-file]]
* [[Setting up the announcements-file]]
* [[Setting up an arena]]
* [[Setting up additional arenas]]
* **MobArena commands**
* [[FAQ]]

## Commands ##

Note: All MobArena commands start with `/ma`

### Player commands ###

These commands can be issued by all players. They include joining, leaving, spectating and listing arenas as well as listing players.

* `/ma join` or `/ma j` - Join the arena if only one exists. Otherwise, join the Master Lobby (will be featured later).
* `/ma join <name>` or `/ma j <name>` - Join the arena with the specified name.
* `/ma leave` or `/ma l` - Leave the current arena, or the spectator area.
* `/ma spectate` or `/ma spec` - Spectate the arena if only one exists.
* `/ma spectate <name>` or `/ma spec <name>` - Spectate the arena with the specified name.
* `/ma arenas` - Get a list of all arenas. Green names are enabled, gray names are disabled.
* `/ma list` - Get a list of all arena players.
* `/ma list <name>` - Get a list of arena players in the specified arena.
* `/ma restore` - Restore inventory if possible.

### Admin commands ###

Only admins and the console can issue these commands. They include forcefully starting or ending arenas, enabling/disabling individual arenas or MobArena entirely.

* `/ma enable` - Enable MobArena.
* `/ma disable` - Disable MobArena.
* `/ma enable <name>` - Enable the arena with the specified name.
* `/ma disable <name>` - Disable the arena with the specified name.
* `/ma force end` - Forcefully end all arenas.
* `/ma force end <name>` - Forcefully end the arena with the specified name; forces all players to leave.
* `/ma force start <name>` - Forcefully start the arena with the specified name; forces all players who aren't ready to leave.
* `/ma config reload` - Reload the config-file into memory. This is useful if changes are made in the config-file while the server is running.

### Setup commands ###

Only admins (and the console, if it makes sense) can issue these commands. They include setting warp points, spawnpoints and region points.

* `/ma arena` - Find out which arena is currently selected, and which arenas are available.
* `/ma setarena <name>` - Set the current arena to the arena with the given name.
* `/ma addarena <name>` - Create a new arena-node and set the current arena to it.
* `/ma setregion [p1|p2]` - Set the given region point.
* `/ma setwarp [arena|lobby|spectator]` - Set the given warp point.
* `/ma addspawn <name>` - Add a spawnpoint with the given name.
* `/ma delspawn <name>` - Delete the spawnpoint with the given name.