Conditions determine whether an action (Block Place, Block Break, Interact) gets executed or not.
There are a couple of conditions that can be used:
# Condition List
### Permission
The **Action** will only be executed if the player has the specified permission.
Syntax:
```yml
- permission{p=<name>}
```
### Biome
The **Action** will only be executed if the player is in the specified biome.
Syntax:
```yml
- biome{b=<name>}
```
### World
The **Action** will only be executed if the player is in the specified world.
Syntax:
```yml
- world{w=<name>}
```
### Weather
The **Action** will only be executed if it's raining or thundering.
Syntax:
```yml
- weather{w=<raining/thundering>}
```
### Time
The **Action** will only be executed if it's day or night.
Syntax:
```yml
- time{t=<day/night>}
```
> Note: More options such as dawn, dusk, etc. will come at some point.
# Defining Actions
There are 3 types of **Actions**:
* Block Break
* Block Place
* Executing Commands
You can put a condition on an action by putting a suffix at the end of the condition.
Example:
```yml
# The furniture piece will be breakable only if the biome is a Swamp.
- biome{b=SWAMP} -OnBlockBreak
```
Here are the available options:
### On Block Place
Condition will be checked on block place.
Syntax:
```yml
 -OnBlockPlace
```
### On Block Break
Condition will be checked on block break.
Syntax:
```yml
 -OnBlockBreak
```
### On Command
Condition will be checked on specific command.
Syntax:
```yml
 -OnCommand[i]
```
With "i" being the index of the command.