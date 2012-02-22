This to-do & known bugs list shows what features and bug-fixes must be implemented before MobArena v0.95 is released.

* High priority items -will- be addressed before release.
* Medium priority items will be looked into, but will only make it to the
  release if they can be implemented quickly and bug-free
* Low priority items will be looked into if time permits.

The to-do list is in no way final, and any reported, reproducible bugs will be added (high priority) as they are found/confirmed.

### High priority:

* **Fix logging (confirmed)**
  - The whole system is disabled right now
  - Use decorators and split methods if needed
  - Use a type of logger that collects information periodically
* **Fix the auto-generate command (confirmed)**
  - It doesn't set up the points right now
* **Fix containers (unconfirmed)**
  - Reports of the items not being restored
* **Clean up the code before pushing to github**
  - Some interfaces need methods eliminated
  - Restructure for possible class-expansion
* **Fix players still burning as spectators if killed by fire**
  - Probably just forgot calling the delayed Douse method
* **Go over and attempt to fix all boss abilities**
  - Look into fireball, lightning and general targetting
* **Fix class name case sensitivity**
  - Using a name like BeastMaster in the config-file won't work. Use Beastmaster
  - Signs are completely insensitive, so a sign with BeastMaster will match beastmaster, BeastMaster, beaSTMaSTer, etc. in the config file.
* **Wait for Bukkit to fix potion effects lasting after an arena match**
  - Possible fix is to manually remove the effects (using a single entry point for adding and removing potion effects).


### Medium priority:

* **[DONE]** Add /ma setclass <classname> command to allow hosts to add classes from
  in-game
  - /ma addclassperm <perm> command to go with the above
  - /ma delclassperm <perm> command to go with the above
* **[DONE]** Add /ma help command to show some proper information and command lists,
  etc.
* **Add /ma savearena <name> command to save arenas to (possibly ASCII) files,
  so they can be imported/loaded in other worlds or other servers.**
  - /ma importarena <name> command to go with the above
* **[DONE]** Implement the "better structured" command-handling


### Low priority:

* **When there are more than one arena, make /ma join show which arenas are
  available**
* **[DONE]** Use Paul's idea of "command matching", so /ma jo, /ma j, /ma jjoinn, etc.
  all link to the same command.
  - If more than one command matches, ask "did you mean one of these: " and
    list the matches