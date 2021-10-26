### The FurnitureAPI Class.
#### Accessing The Class
The `FurnitureAPI` contains most of the things you would need for plugin development, and you can access it in the simplest way possible:
```java
FurnitureAPI fapi = new FurnitureAPI();
```
#### API Methods
The `FurnitureAPI` contains the following methods:
```java
// Places down furniture at a location (Having the id "id" and a rotation).
void PlaceFurniture(String id, Location blockLocation, Rotation rotation);
```
```java
// Destroys furniture at a location.
void BreakFurniture(Location blockLocation);
```
```java
// Simulates a player right clicking on a (Furniture) block.
void SimulateInteraction(Player player, Location blockLocation);
```
```java
// Gives a player furniture items.
void GiveFurniture(String id,Player player, int amount);
```
```java
// Checks if there is furniture at the given location. Returns it's id or null.
String CheckForFurniture(Location blockLocation);
```
### Plugin Events
The `me.mira.furnitureengine.events` package has a couple of events you can listen to. Those are:

```java
FurniturePlaceEvent(Player interactingPlayer, Location furnitureLocation)
```
```java
FurnitureBreakEvent(Player interactingPlayer, Location furnitureLocation)
```
```java
FurnitureInteractEvent(Player interactingPlayer, Location furnitureLocation)
```
These should be self-explanatory, as such `FurniturePlaceEvent` gets triggered when furniture gets placed, `FurnitureBreakEvent` gets triggered when furniture gets broken, and `FurnitureInteractEvent` gets triggered when a player right-clicks on furniture.

For the place and break events, they will also get triggered if furniture is placed or broken with the FurnitureAPI, but the interactingPlayer will be null.