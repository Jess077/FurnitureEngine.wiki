### The FurnitureManager class
The `FurnitureManager` class contains the following methods:
```java
Furniture getFurniture(String id);
```
```java
List<Furniture> getFurniture();
```
```java
List<String> getIds();
```
```java
Furniture isFurniture(Location location);
```

### The Furniture class
The `Furniture` class contains many methods, but the most important ones are:
```java
boolean place(@NotNull Player player, EquipmentSlot hand, @NotNull Location location);
```
```java
boolean breakFurniture(@NotNull Player player, @NotNull Location location)
```java
boolean callFunction(FunctionType type, Location clickedLocation, Player interactingPlayer)
```

### Plugin Events
The plugin has the following events you can listen to:
```java
FurniturePlaceEvent(Furniture furniture, Player interactingPlayer, Location furnitureLocation)
```
```java
FurnitureBreakEvent(Furniture furniture, Player interactingPlayer, Location furnitureLocation)
```
```java
FurnitureInteractEvent(Player interactingPlayer, Action action, Location furnitureLocation, BlockFace blockFace)
```

### Creating custom functions
You can create custom functions by implementing the `Function` interface. The interface contains the following method:
```java
String getType();

void execute(HashMap<String, Object> args) throws IllegalArgumentException;
```

After you write your custom function, you can register it by using the `FurnitureManager#register(Function function)` method.