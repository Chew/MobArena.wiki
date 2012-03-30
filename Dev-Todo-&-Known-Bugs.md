This to-do & known bugs list shows what features and bug-fixes must be implemented before MobArena v0.95 is released.

* High priority items -will- be addressed before release.
* Medium priority items will be looked into, but will only make it to the
  release if they can be implemented quickly and bug-free
* Low priority items will be looked into if time permits.

The to-do list is in no way final, and any reported, reproducible bugs will be added (high priority) as they are found/confirmed.

### High priority:

* **[DONE]** Fix logging (confirmed)
* **[DONE]** Fix the auto-generate command (confirmed)
* **Fix containers (unconfirmed)**
  - Reports of the items not being restored
* **Clean up the code before pushing to github**
  - Some interfaces need methods eliminated
  - Restructure for possible class-expansion
* **Fix players still burning as spectators if killed by fire**
  - Probably just forgot calling the delayed Douse method
* **[DONE]** Go over and attempt to fix all boss abilities
  - Fireball is still bugged. It is not possible to (easily) fix it.
* **[DONE]** Fix class name case sensitivity
* **[DONE]** Fix potion effects not getting cleared.
* **[DONE]** Prevent endermen from warping out of the arena.
* **[DONE]** Harmful potions don't obey the pvp-enabled setting.
* **Fix apparent PvP-bug in the lobby.**
  - Might be solely 1.2.3-related.
* **Fix monsters not spawning in certain arenas.**
  - Figure out what causes this strange glitch by relocating arenas.
* **Fix monsters not spawning in Peaceful mode.**
* **[DONE]** Fix monsters not spawning at all when arenas aren't running.


### Medium priority:

* **[DONE]** Add /ma setclass <classname> command to allow hosts to add classes from
  in-game
* **[DONE]** Add /ma help command to show some proper information and command lists,
  etc.
* **Add /ma savearena <name> command to save arenas to (possibly ASCII) files,
  so they can be imported/loaded in other worlds or other servers.**
* **[DONE]** Implement the "better structured" command-handling


### Low priority:

* **[DONE]** When there are more than one arena, make /ma join show which arenas are
  available
* **[DONE]** Use Paul's idea of "command matching", so /ma jo, /ma j, /ma jjoinn, etc.
  all link to the same command.