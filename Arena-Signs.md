# Arena Signs

Since v0.101, MobArena has native join, leave, and info signs. The signs use the templates stored in the `signs.yml` file in the MobArena plugin folder to display live information about specific arenas, and they recognize some of the different states that an arena can be in.

## Setup

To set up an arena sign, simply put down a sign and use the following format:

    [MA]          <-- Needed by MobArena
    <arena>       <-- Name of arena to show information about
    <type>        <-- Sign type (join, leave, or info)
    <template>    <-- Optional template name, defaults to <type>

For instance, let's assume that we have an arena called `castle` that we want to create a join sign for, and we want the sign to use the default join template. We would need to create a sign with the following three lines:

    [MA]
    castle
    join

Note that there is no fourth line, because we are simply using the default join template.

Now let's say we want to have an info sign for an arena called `jungle`, but we want it to use a template called `waves`:

    [MA]
    jungle
    info
    waves

Here we use the template line to specify that we don't want to use the default info template, but rather a custom template we've defined in `signs.yml`.

## Templates

MobArena comes with some predefined default templates. You can edit these however you see fit, but it is highly recommended to just leave them as they are and instead define your own. To add a new template, simply add it to the bottom of `signs.yml` after the predefined templates. For instance, we could define a template called `waves` like so:

    waves:
    - '<arena-name>'
    - 'Wave: <current-wave>/<final-wave>'

This will show the current and final wave for an arena.

### States

The templates support three different states for each template:

- `idle` is when the arena is not running and no players are in the lobby
- `joining` is when the arena is not running, but there is at least one player in the lobby
- `running` is when an arena session is currently in progress

To make a sign show different information depending on the state of the arena, simply define a new template with the same name, but append a dash and the state name to it. For example, if we have a template called `waves`, we can define a new template called `waves-idle` to be used when the arena isn't running.

States can be useful when wanting to show very specific details about an arena while it's running, but maybe nothing or an inviting message to join while not running.

### Variables

The templates support the following variables. Note that some variables only work or make sense in one or two states, and that they will resolve to "nonsense" values for states they don't support. It should be obvious which states each variable is valid for, but if not, just try them out and see how they work.

- `<arena-name>` - name of the arena
- `<min-players>` - min number of players
- `<max-players>` - max number of players
- `<initial-players>` - number of players when the session started
- `<live-players>` - number of currently live players
- `<dead-players>` - number of players who died
- `<current-wave>` - current wave number
- `<final-wave>` - final wave number
- `<lobby-players>` - number of players in the lobby
- `<ready-players>` - number of players marked as ready in the lobby