# Part 1: The Furniture Model
> Coming soon!
# Part 2: The Resource Pack
> Note: This guide won't go too much into detail on resource pack making. For that please look at a tutorial.

Once you have a model, the model must be added onto the Resource Pack.
For a start, create a new file: `assets/minecraft/models/item/oak_planks.json` (Or open if you have an existing file).

The file must contain the following text, as to not mess with the default Oak Planks model.
```json
{
    "parent": "minecraft:block/oak_planks",
```
FurnitureEngine uses CustomModelData, and as such, it has to be added after the `parent`. For example:
```json
"overrides": [
        {
            "predicate": {
                "custom_model_data": 1
            },
            "model": "tutorial/gray_concrete_table"
        }
]
```

The model will be your model and it's folder. you can also do: `"model": "anotherfolder:tutorial/gray_concrete_table"` if you want to have the furniture in another folder other than `minecraft`.
> Note 2: Please, once more, watch a tutorial explaining Custom Model Data if you have any questions.

The "custom_model_data" value is a number that is used for defining the furniture in the config file.
# Part 3: The Config File
The next part in adding your own furniture is adding it to the config file:
```yml
<id>:
    display: '<name>'
    lore:
       - "line1"
       - "line2"​
    width: 1 # Do not edit
    length: 1 # Do not edit
    height: 1 # Do not edit
    custommodeldata: <value>
    chair:
      enabled: <true/false>
      yoffset: <value>
    full-rotate: <true/false>
    commands:
      right-click:
         - "example1"
      block-place:
         - "example2"
      block-break: {}
    conditions: {}
```
Here are all parts of it explained:
## id:
NameSpaced Identifiers of the furniture. It is used in the `/fe give` command and in the plugin. Please do not leave spaces.
## display:
The Display Name of the furniture. Is only used at the items.
## Lore (Optional)
Lore (Description) of the Furniture. It supports Hex Color Codes.
## width, length, and height:
The Width, Length and Height are used for multi-block hitboxes.
### Width:
The size of furniture in the front and back.
### Length:
The size of furniture on the sides.
### Height:
The vertical size of furniture.
#### Custom Functions:
* Props:
    * You can set the Height to 0 to create props, which is basically decorative furniture with no hitboxes. Cannot be broken but picked up with `shift + right click`.
* Reverse Position: `(Coming soon!)`
    * You can set the Height to negative to put item frames on the bottom (instead of on the top) of it's support block. (Not implemented in the latest release).
> Note: Sizes have not been implemented. besides the custom height functions, nothing else works.
## custommodeldata:
Value of `custom_model_data` from the Resource Pack.
## chair:
Whether the furniture piece is a chair (players can sit on it).
* ### enabled:
    * set to true if the furniture is a chair, and to false if it's not. **Make sure to disable if you are not using GSit!!!**
* ### yoffset: (Optional)
    * the Vertical Offset of the chair.
## full-rotate
if true, the furniture will rotate in 8 directions. If false, the furniture will rotate in only 4 directions.
## Commands: (Optional)
Commands are an important feature. It allows you to execute commands when an action happens.
#### Command Types:
You can execute commands on:
* Right Click, using `right-click:`
* Furniture Place, using `block-place:`
* Furniture Break, using `block-break:`
#### Command Variables
Command Variables, also known as Command Placeholders are placeholders you can use in your command.
## Conditions: (Optional)
Conditions that must be met to complete an action. Read [Conditions](https://github.com/Mira047/FurnitureEngine/wiki/Conditions) page for more info!

The placeholders we have are:
* `<player>` - Gets the name of the player that executed the interaction.
#### Executing as OP or Console
One important aspect of commands is executing as OP or The Console.
* To execute as OP, put `[op]` in the front of your command.
* To execute as Console, put `[c]` in front of your command. 

> Note: Since it is a list, if you want to not execute any commands you can keep it empty by putting `{}`

Example:
```yml
    commands:
      right-click: {}
```
   
