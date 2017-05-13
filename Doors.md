Doors is written to work with spigot/bukkit version 1.11.2.

This is my first plugin. It will open all wooden and iron doors within a doorway threshold for the first player that enters the threshold. When the last player leaves the threshold, this plugin will shut all doors that are within the threshold. To install, place Doors.jar in your plugin subdirectory and restart your server. There is no setup required.

After you place your door(s), create a threshold; 
  * Stand on the first corner block of the threshold you are creating. 
    It is suggested to set this block one block away from the first door in tour doorway.
  * Use //pos1 to mark this corner of the threshold.
  * Move to the block that will be the opposite corner of your threshold.
    This would be a block away on the other side of the last door.
  * Use //pos2 to mark the opposite corner of the threshold.
  * Use the command, "/rg create <nameofdoorway>door".

This will create the threshold and the door(s) should now be working.
When creating the threshold, you must use a unique name for each doorway with "door" appended to the door's name.
This plugin only responds to region events that have the word "door" in their name. 
Remember that this plugin will open any doors within any region that contains "door" within it's name.
