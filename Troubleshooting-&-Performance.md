## Troubleshooting Errors
Before asking for help in Discord, try these:
* Reinstall latest Java 17 
* Repair modpack installation
* Set Java arguments
* Set RAM allocation to 6-8gb
* Ensure modpack is up to date
* Check your FPS Reducer (default key: End) to see if it's redcuing FPS when not needed
* If you're getting bad performance, check [here](https://www.reddit.com/r/feedthebeast/comments/wy2s4b/the_ultimate_updated_guide_on_increasing_fps_and/), [here](https://github.com/wanderingbonzi/minecraft-performance-guide), and [here](https://old.reddit.com/r/Minecraft/wiki/1_20_faq#wiki_downloading_and_running_the_game).

## Troubleshooting Server Lag
* If you're experiencing lag, use Crash Utilities (press F12) and Spark (/spark) in game to find the source. [Here](https://spark.lucko.me/docs/guides/Finding-lag-spikes) is a guide on finding the cause of lag spikes.

## I keep getting "incomplete set of tags received from server" or "failed to synchronize registry data from server, closing connection" when trying to join a server.
* Your server and client are out of date or have mismatched mods. Update/repair both. Ensure you haven't made any Jar file edits on either side.

## Java Arguments & RAM
* Use these Java arguments to get better performance/garbage collector efficiency. You'll find where paste it in the settings of your launcher. Copy/paste this after the already existing Java arguments:

>  -XX:+UseG1GC -Dsun.rmi.dgc.server.gcInterval=2147483646 -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M

We recommend allocating 4-8 GB of RAM. If you've noticing any performance issues, up your ram to 8 and ensure you're using the Java Arguments.

## Tools
* [MCA Selector](https://github.com/Querz/mcaselector) allows you to remove corrupted chunks or import/export portions of worlds.
* [NBTExplorer](https://github.com/jaquadro/NBTExplorer) allows you to remove broken NBT-related items, blocks, or entities that may be disconnecting you or breaking your world.

## Crashing on M1 Mac
* If you're crashing on an M1 Mac, try adding -Dfml.earlyprogresswindow=false to your JVM args.

## Optional Mods

You can also remove the following mods to improve client-side performance (delete the .jar in the mods folder). They will not impact your ability to join CTE2 servers and removing them will have minimal to no impact on gameplay. _Italicized mods may be more impactful on performance_, and removing them can be prioritized if you are facing issues.

* 3dskinlayers
* _AmbientSounds_
* EnhancedVisuals
* _Fallingleaves_
* _farsight_
* footprintparticle
* Hightlighter <-- new items in inventory will be highlighted
* highlight <-- selection highlight around blocks is more smooth
* ItemPhysicLite
* LegendaryTooltips
* lootbeams
* NoFog
* PickUpNotifier
* _Reblured_
* seasonhud
* _soundphysics_

