.


### PLEASE NOTE: The information on this page is valid for v0.95.5 and below only! For v0.96 and above, please refer to the [[Announcements]]-page!


.

### Table of Contents ###
* [[Installing MobArena]]
* [[Setting up the config-file]]
* [[Setting up the waves]]
* **Setting up the announcements-file**
* [[Setting up an arena]]
* [[Setting up additional arenas]]
* [[MobArena commands]]
* [[Permissions]]
* [[FAQ]]

## The announcements-file ##

**Language packs:** [French](https://github.com/garbagemule/MobArena/blob/master/language%20files/announcements_fr.properties) |  [Danish](https://github.com/garbagemule/MobArena/blob/master/language%20files/announcements_da.properties) |  [Pirate](https://github.com/garbagemule/MobArena/blob/master/language%20files/announcements_pirate.properties)

_Note: You cannot add or remove announcements. If MobArena detects invalid announcement-keys, it will throw an error in the console. If a key is missing, back up the file, then delete it and let MobArena regenerate a new one._

The announcements-file, `plugins/MobArena/announcements.properties`, is a collection of **keys** and **values** in the format `key=value`. The keys denote in what type of context the values will be printed. For instance, the default value for the key `ARENA_START` is `Let the slaughter begin!`. This means that when an arena starts, it will print "Let the slaughter begin!" to all players in and around the arena.

### The pipe-character ###

Some announcements have a pipe-character `|`. This character separates the _chatbox announcement value_ from the _Spout notification value_. If your server is running Spout, and the clients connected are running the Spoutcraft client, they will receive the announcements as Spout notifications, given the pipe-character and a short version of the chatbox announcement. `ARENA_START=Arena started.|Start arena!`, for instance, will print "Arena started" to non-Spout clients in the chatbox, and "Start arena!" to Spout-clients in a notification/achievement popup.

### Variables ###

Some of the keys have values with a percentage character `%`. This character is a _variable_, which will be replaced by a player name, wave number, list of players/arenas, class name, etc, when printed. It is not possible to add variables to announcements that don't have variables by default.

### What the keys mean ###

Here's a list of all the keys and a short description of when their values are printed. The letters in the brackets denote S for "server", meaning all players on the server, A for "all", meaning all players within the arena region (including spectators), and P for "player", meaning just one player.

    Key                         Event
    -----------------------------------------------------------------------------------------------
    ARENA_START               - Arena is started [A]
    ARENA_END                 - Arena ends [A]
    ARENA_END_GLOBAL          - Arena ends, and global-end-announce: true [S]
    ARENA_DOES_NOT_EXIST      - Joining/spectating/deleting an arena that doesn't exist
    ARENA_LBOARD_NOT_FOUND    - Player tries to remove a non-existent leaderboard [P]
    ARENA_AUTO_START          - Auto-start timer ticks [A]
    JOIN_NOT_ENABLED          - Player tries to join, but MobArena is disabled [P]
    JOIN_IN_OTHER_ARENA       - ..., but they are already in an arena [P]
    JOIN_ARENA_NOT_ENABLED    - ..., but this arena is disabled [P]
    JOIN_ARENA_NOT_SETUP      - ..., but this arena has not been set up [P]
    JOIN_ARENA_EDIT_MODE      - ..., but the arena is in edit-mode [P]
    JOIN_ARENA_PERMISSION     - ..., but does not have permission [P]
    JOIN_FEE_REQUIRED         - ..., but the player can't afford to to join [P]
    JOIN_ARENA_IS_RUNNING     - ..., but this arena has already started [P]
    JOIN_ALREADY_PLAYING      - ..., but they are already in this arena [P]
    JOIN_ARG_NEEDED           - ..., but multiple arenas exist, and no name was provided [P]
    JOIN_NO_PERMISSION        - ..., but has no permission for any arenas [P]
    JOIN_TOO_FAR              - ..., but they are too far away [P]
    JOIN_EMPTY_INV            - ..., but their inventory isn't empty [P]
    JOIN_PLAYER_LIMIT_REACHED - ..., but the player limit has been reached [P]
    JOIN_STORE_INV_FAIL       - ..., but their inventory couldn't be saved to file [P]
    JOIN_FEE_PAID=            - Player joins and pays the entry fee [P]
    JOIN_EXISTING_INV_RESTORED- Player has their existing inventory restored [P]
    JOIN_PLAYER_JOINED        - Player successfully joins an arena [P]
    LEAVE_NOT_PLAYING         - Player tries to leave, but they are not in an arena [P]
    LEAVE_NOT_READY           - Player was auto-kicked for not being ready in time [P]
    LEAVE_PLAYER_LEFT         - Player successfully leaves an arena [P]
    PLAYER_DIED               - Player dies [P]
    GOLEM_DIED                - A friendly golem dies [A]
    SPEC_FROM_ARENA           - Player dies and is warped to the spectator area [P]
    SPEC_NOT_RUNNING          - Player tries to spectate, but the arena hasn't started [P]
    SPEC_EMPTY_INV            - ..., but their inventory isn't empty [P]
    SPEC_ALREADY_PLAYING      - ..., but they are already in an arena [P]
    SPEC_PLAYER_SPECTATE      - Player joins the spectator arena [P]
    NOT_READY_PLAYERS         - List of players who aren't ready [P]
    FORCE_START_STARTED       - Op/console force starts arena [P]
    FORCE_START_RUNNING       - Op/console tries to force start, but arena has already started. [P]
    FORCE_START_NOT_READY     - ..., but no players are ready [P]
    FORCE_END_ENDED           - Op/console force ends arena [P]
    FORCE_END_EMPTY           - Op/console tries to force end, but the arena is empty [P]
    FORCE_END_IDLE            - Arena ends due to max idle time exceeding [P]
    REWARDS_GIVE              - Player receives rewards after arena end [P]
    LOBBY_CLASS_PICKED        - Player punches a class sign [P]
    LOBBY_CLASS_RANDOM        - Player punches the Random sign [P]
    LOBBY_CLASS_PERMISSION    - Player doesn't have permission to use the class [P]
    LOBBY_PLAYER_READY        - Player punches the iron block [P]
    LOBBY_DROP_ITEM           - Player tries to drop an item in the lobby [P]
    LOBBY_PICK_CLASS          - Player punches the iron block, but hasn't picked a class yet 
    LOBBY_NOT_ENOUGH_PLAYERS  - ..., but there are not enough players [P]
    LOBBY_CLASS_FULL          - ..., but the class limit has been reached [P]
    LOBBY_RIGHT_CLICK         - Player tries to right-click in the lobby [P]
    WARP_TO_ARENA             - Player from outside tries to warp into an arena [P]
    WARP_FROM_ARENA           - Player in arena tries to warp out [P]
    WAVE_DEFAULT              - Default wave spawns [A]
    WAVE_SPECIAL              - Special wave spawns [A]
    WAVE_SWARM                - Swarm wave spawns [A]
    WAVE_BOSS=                - Boss wave spawns [A]
    WAVE_BOSS_ABILITY         - Boss uses ability [A]
    WAVE_BOSS_LOW_HEALTH      - Boss is low on health [A]
    WAVE_REWARD               - Player earns a reward during arena play [P]
    WAVE_SUPPLY               - Supply wave spawns [A]
    WAVE_UPGRADE              - Upgrade wave spawns [A]
    MISC_LIST_ARENAS          - List of arenas [P]
    MISC_LIST_PLAYERS         - List of live players [P]
    MISC_COMMAND_NOT_ALLOWED  - Player tries to use a command that isn't allowed [P]
    MISC_NO_ACCESS            - Player doesn't have access to command [P]
    MISC_NOT_FROM_CONSOLE     - Admin tries to use an in-game command from console [P]
    MISC_HELP                 - Help command [P]
    MISC_MULTIPLE_MATCHES     - Command multimatch [P]
    MISC_NO_MATCHES           - Command not found [P]
    MISC_MA_LEAVE_REMINDER    - Reminder to /ma leave when done [P]
    MISC_NONE                 - None/empty tag

Customize these however you want (server restart required)! If you want to translate to a language you are fluent in, feel free to do so, and send me your announcements-file for others to use.