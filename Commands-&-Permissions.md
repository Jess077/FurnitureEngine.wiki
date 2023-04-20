### Plugin Commands
The plugin has a single primary command (furnitureengine / fe / feg), with multiple subcommands. The subcommands are listed below.
* `/fe reload` - Reloads the plugin's configuration.
* `/fe give <player> <furniture> <OPTIONAL:amount>` - Gives the specified player the specified furniture.
* `/fe get <furniture> <OPTIONAL:amount>` - Gives you the specified furniture.
* `/fe paint <hex color>` - Paints the item in your hand with the specified color. Keep in mind that this only works on furniture of the TIPPED_ARROW type.

### Plugin Permissions
There is a single straightforward permission node for the plugin:
* `furnitureengine.admin` - Allows the player to use the `/fe` command.

### Plugin Configuration
Here is a list of all the configuration options for the plugin:
* checkForUpdates - Whether or not the plugin should check for updates on startup. `(Default: true)`