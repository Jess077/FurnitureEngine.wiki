# Functions
Functions are used to define the actions that happen when a certain 'event' is called, for example right clicking the furniture.

The functions are defined as follows:
```yml
functions:
    <event>:
        - type: <type>
          data...: <data> # This is dependent on the type of function you are using.
```

`<event>` - Represents the event that will trigger the function. This can be either `PLACE`, `BREAK`, `RIGHT_CLICK`, `LEFT_CLICK`, `SHIFT_RIGHT_CLICK`, `SHIFT_LEFT_CLICK`.

Represents the type of function. Here is a list of all the native functions:

## COMMAND
Executes a command. Contains the `command` field.

Example:
```yml
functions:
    RIGHT_CLICK:
        - type: COMMAND
          command: '[console] clear %player%'
```

### Command Executor
Commands can be executed:
1. As the player (By default)
2. As the player, with operator permissions (Using the `[op]` prefix)
3. As the console (Using the `[console]` prefix)

### Command Placeholders
Commands support the following placeholders:
- `%player%` - Represents the name of the player.

- `%furniture%` - Represents the ID of the furniture.

- `%location%` - Represents the clicked location, in the format `x y z`. This will also be the origin location in the case of `PLACE` and `BREAK`.
- `%location_x%`- Same as `%location%`, but only the X coordinate.
- `%location_y%`- Same as `%location%`, but only the Y coordinate.
- `%location_z%`- Same as `%location%`, but only the Z coordinate.

- `%origin%` - Represents the origin location of the furniture, in the format `x y z`.
- `%origin_x%`- Same as `%origin%`, but only the X coordinate.
- `%origin_y%`- Same as `%origin%`, but only the Y coordinate.
- `%origin_z%`- Same as `%origin%`, but only the Z coordinate.

## SOUND
Plays a sound. Contains the `sound` field, and optionally `volume` and `pitch`.

Example:
```yml
functions:
    PLACE:
        - type: SOUND
          sound: block.wood.place
```

## CHAIR
Makes the player sit down on the furniture. Contains the `y-offset` field. This requires either GSit or Sittable installed.

Example:
```yml
functions:
    RIGHT_CLICK:
        - type: CHAIR
          y-offset: -0.45
```

## SWING_ARM
Swings either the left (offhand) or right (main hand) arm of the player. Contains the `arm` field which takes `left`/`right` as value.

Example:
```yml
functions:
    RIGHT_CLICK:
        - type: SWING_ARM
          arm: right
```

## REPLACE
Replaces the current furniture with another furniture block. The pivot point is the origin and it will inherit the rotation. Contains the `new` field which takes the id of the enw furniture.

Example:
```yml
functions:
    RIGHT_CLICK:
        - type: REPLACE
          new: 'curtains_open'
```