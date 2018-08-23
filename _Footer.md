<img src="http://mc-hosts.com/images/AncientTomHeader760x90.png" alt="Just takin' a Snooze.">

Doors is written to work with spigot/bukkit version 1.11.2. I am now using it on 1.12.2. I have not tested it with 1.13 yet but anticipate that it should work for that version also.

Requires WorldEdit and WorldGuard Regions.

This is my first plugin. It will open all wooden and iron doors within a doorway threshold for the first player that enters the threshold. When the last player leaves the threshold, this plugin will shut all doors that are within the threshold. To install, place Doors.jar in your plugin subdirectory and restart your server. There is no setup required.

After you place your door(s), create a threshold;
1. Stand on the first corner block of the threshold you are creating. 
   It is suggested to set this block one block away from the first door in the doorway.
2. Use //pos1 to mark this corner of the threshold.
3. Move to the block that will be the opposite corner of your threshold.
   Use //pos2 to mark the opposite corner of the threshold.
4. Use the command, "/rg create &ltnameofdoor&gt".

note: Do not use the Wooden Axe to mark a region. This will mark it as a region underneath your feet and any doors.

This will create the threshold and the door(s) should now be working. When creating the threshold, you must use a unique name for each doorway with "door" appended to the door's name. This plugin only responds to region events that have the word "door" in the region's name and will attempt to open any door within that region.

### WARNING!
## I have found an issue with Doors. Please read the issues page.
