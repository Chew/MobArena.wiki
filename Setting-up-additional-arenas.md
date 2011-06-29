### Table of Contents ###
* [[Installing MobArena]]
* [[Setting up the config-file]]
* [[Setting up the announcements-file]]
* [[Setting up an arena]]
* **Setting up additional arenas**
* [[MobArena commands]]
* [[FAQ]]

## Additional Arenas ##

Setting up additional arenas is very simple. The first step is to add a new arena (just one command), and then it's just a matter of setting it up following the same steps as the ones in [[setting up an arena]].

* Go to the _world_ where you new arena is, or will be.
* Type `/ma addarena <name>`
* Set up the region, warps and spawnpoints like in [[setting up an arena]].

## Managing multiple arenas ##

When you make more than one arena, a few things change with the way MobArena works, both in editing arenas and using MobArena as a player. Here's a list of things to note:

* Typing `/ma arenas` will show a list of all available arenas. These arena names will be needed when joining or spectating, as well as editing.
* `/ma join` will now give an error, claiming that it is necessary to provide a name of the arena the player wishes to join. Thus, players need to type `/ma join <name>`. The same applies to `/ma spec`.
* As an op, typing `/ma arena` (singular) will show which arena is **currently selected**. The currently selected arena is the one all the commands (such as `/ma setregion p1`) will work on.