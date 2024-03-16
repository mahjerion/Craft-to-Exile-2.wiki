# PLEASE READ THIS
In Craft to Exile 2 version 0.5.2b, the server pack uploaded to CurseForge currently does not work. It is missing files that are crucial to the server's operation. Please use [**THIS SERVER PACK**](https://drive.proton.me/urls/HEVRNV0VK4#s5yQaVNtP0fY) instead of the one on CurseForge for the time being.

## Akliz
We recommend using our [Akliz Affiliate Link](https://www.akliz.net/crafttoexile) for 20% off on your first month, and you'll support Mahjerion at the same time!

![Akliz Button](https://raw.githubusercontent.com/mahjerion/Craft-to-Exile-Dissonance-Server/master/images/akliz/akliz%20button.png)

## Server Configuration
* We recommend at least 4-8 GB of RAM allocated.
* The server should auto restart every 6 hours, if left on. Otherwise, performance degradation may occur.
* If you're experiencing lag, use Crash Utilities (press F12) and Spark (/spark) in game to find the source. [Here](https://spark.lucko.me/docs/guides/Finding-lag-spikes) is a guide on finding the cause of lag spikes.

## Hosting a Server On Your PC
1. First, make sure you have Java 17 64 bit installed.
1. Download the server files.
1. Extract the contents of the server files into a folder.
1. If you're on Windows, run the 'start server.bat'. If you're on Linux or Mac, you can either create an .sh or .command file to run similar commands as the .bat (recommended), or you can run the forge.jar (not recommended). For more instructions on how to create an .sh or .command file, see [here](https://docs.spongepowered.org/5.1.0/en/server/getting-started/launch-script.html). I recommend using the arguments included in the .bat file.
1. You need Java 17 64 bit JDK installed. If you have multiple Java installations either uninstall all the ones that aren't Java 17 OR:
right click on the .bat, click edit, and on the line beginning with "java", you will replace the word "java" with the directory of the Java version you want. For example, "C:\Program Files\Java\jdk-17\bin\java.exe".
1. You'll need to portforward which guides for can be found in the [Modded Minecraft Discord](discord.gg/moddedmc) by typing ??portforwarding in the #bots channel.
1. Use [this website](https://canyouseeme.org/) to check if you've done it correctly.

## Hosting a Server Through Akliz/Other Server Hosting

1. If you're hosting with Akliz, there's actually a short [video](https://www.youtube.com/watch?v=JAEH3_-QoJk&feature=emb_title) that shows you how to get started. It should be quite similar on other hosting sites that have automatic modpack setup features.
1. If you're looking to setup manually, or would like to configure some of your settings on the server, you will need [FileZilla](https://filezilla-project.org/) or [WinSCP](https://winscp.net/eng/index.php) to FTP into the server and manage files.
1. Once you have FileZilla or WinSCP, find the FTP login information in your server panel. 
1. Connect to your server through your FTP client. Instructions to do this should be where you found your server's FTP information. The FTP client will allow you to modify, add, or remove files from your server.

## Hosting a Free Server Through Oracle Cloud
1. [This guide shows off](https://blogs.oracle.com/developers/post/how-to-set-up-and-run-a-really-powerful-free-minecraft-server-in-the-cloud) a well known option for hosting a server, if you're willing to jump through some hoops.
1. In the "Install Java" section, do not install the latest version of Java. Instead install Java 17.
1. Instead of running the command listed in "Starting The Server", you should use the start script from the previous bullet.
1. Do not follow the "Install Minecraft Server" section—the instructions are for a vanilla server. For a Forge server, you'll need to do the following.
1. Download the Forge installer for your preferred Minecraft version [here](https://files.minecraftforge.net/net/minecraftforge/forge/).
1. Open the installer, select the server installation, set the location to an empty folder and let it install.
1. Close out of the installer and visit the server folder.
1. Edit the file user_jvm_args.txt to customize your Java arguments. Set RAM to 6-8gb.
1. Start the server for the first time with the run.bat file, wait for the console to say done, then type stop.
1. Open the generated eula.txt file and change eula=false to eula=true.
1. Add mods, config files and do other customizations.
1. Start the server again, this time the world will generate and the server be ready to play in. Taken from Modded Minecraft Discord, made by @hmmm, credit to @tuca#5699 and @HerrBrandstetter#5583
1. If your server doesn't start, try adding **-Djava.awt.headless=true** to your launch args

## Hosting a Server Through Essential
1. You can easily host a server with the [Essential](https://www.curseforge.com/minecraft/mc-mods/essential-mod/files/all?version=1.20.1) mod.
1. Simply download and install the most recent release of the 1.20.1 version of the mod and have each of your friends do the same. Then, in-game, click on the 'Social' button and add each other as friends.
1. Once you've added all of your friends you can click 'Host World' and host any world that you have created and invite your friends.

## Updating Your Server
1. If you're updating through Akliz, you can usually just update through their automated process without worries.
1. Before you update your server, it's recommended that you backup your world, server.properties, and any custom configurations first.
1. Delete the config, defaultconfig, mods, and scripts folders in your server. In the case that Forge is also updated, you will also need to delete the libraries folder, and the run .bat and .sh. Do NOT delete your world save and server.properties!
1. Copy the same folders and files you deleted from the step above from the new [server files](https://www.curseforge.com/minecraft/modpacks/craft-to-exile-2/files) into your server. We delete and copy because sometimes I remove files, and simply copying the new files over will not remove files that were meant to be deleted.
1. Alternatively, if you're hosting on your own PC, you can just [follow the steps](https://github.com/mahjerion/Craft-to-Exile-2/wiki/Server-Setup#hosting-a-server-on-your-pc) to set up a new server, then move over your world save and server.properties.

## Resetting Player Data (Quests & Level)
1. Get the player UUID from https://mcuuid.net/.
1. Navigate to /playerdata/ in your world folder.
1. Locate and delete the .cosarmor, .dat. and .dat_old that contains the player's UUID.
1. Navigate to /ftbquests/ in your world folder.
1. Locate and delete the .snbt that contains the player's UUID.

## Resetting Dimensions
1. Shut off server/exit world.
1. Delete each dimension folder in the world folder one at a time.
1. If you delete The End, you will need to edit the level.dat with an NBT editor and remove the entry under DimensionData that contains the DragonFight.  
![image](https://github.com/mahjerion/Craft-to-Exile-2/assets/80659327/8b52fa65-e6e0-43c6-890e-88041f3453df)
