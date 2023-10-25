## Troubleshooting General Client Issues
* Reinstall latest Java 17 
* Repair modpack installation
* Add the following to your Java Args
> -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=37 -XX:+PerfDisableSharedMem -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=3 -XX:G1HeapWastePercent=20 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99 -XX:+UseLargePages -XX:LargePageSizeInBytes=2m
* Set RAM allocation to 6-8gb
* Ensure modpack is up to date
* Check your FPS Reducer (default key: End) to see if it's redcuing FPS when not needed
* If you're crashing on an M1 Mac, try adding -Dfml.earlyprogresswindow=false to your JVM args.
* If you're getting bad performance, check [here](https://www.reddit.com/r/feedthebeast/comments/wy2s4b/the_ultimate_updated_guide_on_increasing_fps_and/), [here](https://github.com/wanderingbonzi/minecraft-performance-guide), and [here](https://old.reddit.com/r/Minecraft/wiki/1_20_faq#wiki_downloading_and_running_the_game).

## Troubleshooting General Server/Joining Server Issues
* Add the following to your Java Args
> -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=130 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=28 -XX:G1HeapRegionSize=16M -XX:G1ReservePercent=20 -XX:G1MixedGCCountTarget=3 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:SurvivorRatio=32 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:+UseLargePages -XX:LargePageSizeInBytes=2m
* If you're experiencing lag, use Crash Utilities (press F12) and Spark (/spark) in game to find the source. [Here](https://spark.lucko.me/docs/guides/Finding-lag-spikes) is a guide on finding the cause of lag spikes.

### My server is crashing because of "A single server tick took x seconds"
* This means you have extreme lag, to the point that the server shut itself down as a protective measure. In order to recover this, you must first disable the watchdog, and then investigate the source of the lag. The crash report/log does not usually provide the cause of the lag.
To disable the watchdog: Open your server.properties and change max-tick-time to -1

### I keep getting "incomplete set of tags received from server" or "failed to synchronize registry data from server, closing connection" when trying to join a server.
* Your server and client are out of date or have mismatched mods. Update/repair both. Ensure you haven't made any Jar file edits on either side. There may also be major script/config changes between them.

### For no reason, I keep getting "connection refused" when joining a server consistently and I've tried everything else
* This might be due to your JVM trying to use use IPv6 to connect. Try adding **-Djava.net.preferIPv4Stack=true** to your startup args.

## 3rd Party Tools
* [MCA Selector](https://github.com/Querz/mcaselector) allows you to remove corrupted chunks or import/export portions of worlds.
* [NBTExplorer](https://github.com/jaquadro/NBTExplorer) allows you to remove broken NBT-related items, blocks, or entities that may be disconnecting you or breaking your world.

## Optional Mods

You can also remove the following mods to improve client-side performance (delete the .jar in the mods folder). They will not impact your ability to join CTE2 servers and removing them will have minimal to no impact on gameplay. _Italicized mods may be more impactful on performance_, and removing them can be prioritized if you are facing issues.

* 3D Skin Layers
* _AmbientSounds_
* EnhancedVisuals
* _Fallingleaves_
* _Farsight_
* Footprintparticle
* Hightlighter <-- new items in inventory will be highlighted
* Highlight <-- selection highlight around blocks is more smooth
* ItemPhysicLite
* LegendaryTooltips
* Lootbeams
* NoFog
* PickUpNotifier
* _Reblured_
* Seasonhud
* _Soundphysics_

