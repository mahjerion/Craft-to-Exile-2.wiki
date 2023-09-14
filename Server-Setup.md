# Akliz
We recommend using our [Akliz Affiliate LInk](https://www.akliz.net/crafttoexile) for 20% off on your first month, and you'll support Mahjerion at the same time!

![Akliz Button](https://raw.githubusercontent.com/mahjerion/Craft-to-Exile-Dissonance-Server/master/images/akliz/akliz%20button.png)

# Server Configuration
* We recommend at least 4 gb of RAM allocated.
* The server should auto restart every 4 hours, if left on. Otherwise, performance degradation may occur.
* If you're experiencing lag, use Crash Utilities (press F12) and Spark (/spark) in game to find the source. [Here](https://spark.lucko.me/docs/guides/Finding-lag-spikes) is a guide on finding the cause of lag spikes.

# Hosting A Server On Your PC
1. First, make sure you have Java 17 64 bit installed.
1. Download the server files.
1. Extract the contents of the server files into a folder.
1. If you're on Windows, run the 'start server.bat'. If you're on Linux or Mac, you can either create an .sh or .command file to run similar commands as the .bat (recommended), or you can run the 'forge-1.15.2-31.2.47.jar' (not recommended). For more instructions on how to create an .sh or .command file, see [here](https://docs.spongepowered.org/5.1.0/en/server/getting-started/launch-script.html). I recommend using the arguments included in the .bat file.
1. You need Java 17 64 bit installed, if you have multiple java installations either uninstall all the ones that arent java 8 OR:
right click on the .bat, click edit, and in the beginning where it says "java", you will replace that with the directory of the Java version you want. For example, "C:\Program Files\Java\jre1.8.0_60\bin\java.exe"

# Hosting A Server Through Akliz/Other Server Hosting

1. If you're hosting with Akliz, there's actually a short [video](https://www.youtube.com/watch?v=JAEH3_-QoJk&feature=emb_title)that shows you how to get started. It should be quite similar on other hosting sites that have automatic modpack setup features.
1. If you're looking to setup manually, or would like to configure some of your settings on the server, you will need [FileZilla](https://filezilla-project.org/) or [WinSCP](https://winscp.net/eng/index.php) to FTP into the server and manage files.
1. Once you have FileZilla or WinSCP, find the FTP login information in your server panel. 
1. Connect to your server through your FTP client. Instructions to do this should be where you found your server's FTP information/and you will see the contents of your server.

# Hosting Through LAN/Hamachi
We don't recommend hosting through LAN Hamchi due to potential LAN specific bugs and performance degradation.