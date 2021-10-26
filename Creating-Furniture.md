### Part 1: The Furniture Model
> Coming soon!
### Part 2: The Resource Pack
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
### Part 3: The Config File
The next part in adding your own furniture is adding it to the config file:
```yml
<id>:
    display: '<name>'
    width: 1 # Do not edit
    length: 1 # Do not edit
    height: 1 # Do not edit
    custommodeldata: <value>
    chair:
      enabled: <true/false>
      yoffset: <value>
    full-rotate: <true/false>
    commands: 
      - `<example1>`
      - `<example2>`
```
Here are all parts of it explained:
#### id:
NameSpaced ID of the furniture. It is used in the `/fe give` command and in code. Please do not leave spaces.
#### display:
The furniture's **Display Name** when in the player's hand.
#### width, length, and height:
Will come in a future update. Used for multi-block furniture.
#### custommodeldata:
Value of `custom_model_data` from the resource pack. Make sure it is equal to it, as otherwise it might break and look like other furniture.
#### chair:
Whether the furniture piece is a chair (players can sit on it).
* #### enabled:
    * set to true if the furniture is a chair, and to false if it's not. **Make sure to disable if you are not using GSit!!!**
* #### yoffset:
    * the Vertical Offset of the chair.
#### full-rotate
if true, the furniture will rotate in 8 directions. If false, the furniture will rotate in only 4 directions.
#### commands:
Contains the list of commands to be executed on right click.
* ##### Command Variables:
    * Commands have a few variables that can be used: (with more soon to come!)

`<player>` - Gets the name of the player executing the command.

* ##### Executing commands as OP and Console:
    * By putting [op] in front of a command it will get executed as OP, and by putting [c] in front of a command it will get executed by the Console.
   
