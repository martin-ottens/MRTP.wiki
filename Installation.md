## MRTP Wiki - Installation

##### Step-by-Step Installation
1. Download the latest Version of the Plugin on spigotmc.org (or build by yourself with the sources)
2. Put the Jarfile `MRTP.jar` in your servers plugin-directory
3. Restart your Server
4. If you want to charge players:
  * Download and install the latest Version of Vault
  * Download and install your favored Economysystem
5. **Recomended!** If you want the integration of the plugin WorldBorder
  * Download and install WorldBorder
  * Set-Up the Borders of the worlds you want to use MRTP
  * Generate all missing chunks with the `/wb fill` command
5. Set up MRTP's config. More Information [here](https://github.com/steuerungc/mrtp/wiki/configuration).
6. Type `/randomtp reload` to reload the config
7. Now the plugin is ready to use!

##### Your Server is Lagging?
Often players feel long lagspikes (= It feels like the server stucks for some seconds) after performing a RandomTP. This is because players can be teleported in areas of the map where no players were before. So there aren't any chunks. While the algorithm to find a save location works or a player is teleported in one of these areas, the server needs to generate these chunks and this needs a lots of performance and can produce lagspikes. The plugin does a lot to enhance the performence of the server like unloading chunks in the algorithm that aren't usefull any more. But the plugin can't prevent these lagspikes. To solve the problem there are two possibilities:
* Decrease the radius or the size in that players will teleported. In a smaller area chunks are generated faster.
* Use the Plugin WorldBorder to set a Border and generate all chunks (`/wb set` to set the border and `/wb fill` to generate the chunks). The plugin is easy to use, more information you can get on the [Page of this Plugin](http://dev.bukkit.org/bukkit-plugins/worldborder/). If you choose this option you can also benefit from the `plugin`-mode of MRTP.

##### Minimum Requirements
* Spigot 1.8
* Java 7 installed on your Host