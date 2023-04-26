> Note: this page only contains information about the configuration file, and not how to model or how to add custom furniture to the resource pack.

## Furniture (The Basics)
The most generic format of furniture is as follows:
```yaml
<id>:
    item: <item>
    model_data: <model data>
    display: <display name>
    lore: 
        - <lore line 1>
        - <lore line 2>
        - <lore line 3>
    rotation: <4/8>
```

`<id>` - Represents the unique identifier of the furniture asset.

`item` - Represents the type of item that the furniture will be. This can be any item that is supported by Minecraft. They can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

`model_data` - Represents the custom model data of the item. This is used in concordance with the resource pack to determine what model to use for the item. This can be any positive non-zero integer.

`display (optional)` - Represents the display name of the item. This can be any string. This supports vanilla color codes using the `&` tag, but also supports hex colors using the `&#` tag. If this is not specified, the display name will be that of the default item name.

`lore (optional)` - Represents the lore of the item. This can be any string. This supports vanilla color codes using the `&` tag, but also supports hex colors using the `&#` tag. If this is not specified, the lore will be that of the default item lore.

`rotation (optional)` - Represents the possible rotations of the furniture. This can be either 4 sides or 8 sides. If this is not specified, this will default to 4 sides.

## Furniture (Advanced)
The most advanced format of furniture is as follows:
```yaml
<id>:
    item: <item>
    model_data: <model data>
    display: <display name>
    lore: 
        - <lore line 1>
        - <lore line 2>
        - <lore line 3>
    rotation: <4/8>

    # The following are what we call "submodels". These are used to create multi-block furniture.
    submodels:
        - offset:
            x: <offset x>
            y: <offset y>
            z: <offset z>
        model_data: <submodel model data>
        - offset:
            x: <offset x>
            y: <offset y>
            z: <offset z>
        model_data: <submodel model data>

    # The following are what we call "overrides". These are used in the case you want to override the item that is placed when the furniture is placed, but also the item that is dropped when the furniture is broken.
    overrides:
        block-item:
            item: <item>
            model_data: <model data>
            display: <display name>
            lore: 
                - <lore line 1>
                - <lore line 2>
                - <lore line 3>
        
        drop-item:
            item: <item>
            model_data: <model data>
            display: <display name>
            lore: 
                - <lore line 1>
                - <lore line 2>
                - <lore line 3>


    # The following are what we call "functions". You can define different actions that will be executed when the furniture is placed, broken, or interacted with.
    functions:
        RIGHT_CLICK:
            - type: <type>
              data...: <data> # This is dependent on the type of function you are using.
```

### Submodels 
- Represents the submodels of the furniture. This is used to create multi-block furniture. This can be any number of submodels. The submodels are defined as follows:
```yaml
- offset:
    x: <offset x>
    y: <offset y>
    z: <offset z>
  model_data: <submodel model data>
```

`offset` - Represents the offset of the submodel. This is used to determine where the submodel will be placed relative to the main model. This can be any number.

`model_data` - Represents the custom model data of the submodel. This is used in concordance with the resource pack to determine what model to use for the submodel. This can be any positive non-zero integer, and must be unique from the main model.

### Overrides
- Represents the overrides of the furniture. This is used to override the item that is placed when the furniture is placed, but also the item that is dropped when the furniture is broken. This can be any number of overrides. The overrides are defined as follows:
```yaml
block-item:
    item: <item>
    model_data: <model data>
    display: <display name>
    lore: 
        - <lore line 1>
        - <lore line 2>
        - <lore line 3>
```

or

```yaml
drop-item:
    item: <item>
    model_data: <model data>
    display: <display name>
    lore: 
        - <lore line 1>
        - <lore line 2>
        - <lore line 3>
```

They use the same format as the furniture, but they are defined as either `block-item` or `drop-item`.

### Functions
- Represents the functions of the furniture. This is used to define different actions that will be executed when the furniture is placed, broken, or interacted with. This can be any number of functions. The functions are defined as follows:
```yaml
functions:
    <action>:
        - type: <type>
          data...: <data> # This is dependent on the type of function you are using.
```

`<action>` - Represents the action that will trigger the function. This can be either `PLACE`, `BREAK`, `RIGHT_CLICK`, `LEFT_CLICK`, `SHIFT_RIGHT_CLICK`, `SHIFT_LEFT_CLICK`.

`type` - Represents the type of function. Here is a list of all the native functions and their data:
* COMMAND - Executes a command. The data is as follows:
```yaml
data:
    command: <command>
```
* SOUND - Plays a sound. The data is as follows:
```yaml
data:
    sound: <sound>
    volume: <volume> (optional)
    pitch: <pitch> (optional)
```
* CHAIR - Makes the furniture a chair. Uses either GSit or Sittable. The data is as follows:
```yaml
data:
    y-offset: <y offset> (optional)
```

* SWING_ARM - Swings either the hand or the offhand of the player. Keep in mind that actions like sitting may or may not do this already automatically.
```yaml
data:
    arm: left/right
```

It is important to note that developers can create their own functions.

## Colorable Furniture
Looking for colorable furniture? Well, you can do that too! Simply set the type of the furniture to `TIPPED_ARROW`, and it will support custom hex colors. It's that simple!

In addition, you can use the `/fe paint` command to paint the furniture. This command will only work if the furniture is colorable.