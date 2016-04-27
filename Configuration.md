## MRTP Wiki - Configuration

##### Avoid trouble with YAML-Files
* Use editors that supports the syntax highlighting of YAML like NotePad++.
* Do not use any Tabs in the config file.
* If there are errors in your config, the plugin will show these in the log on startup or reload
* To start again with a new config just delete the old one an restart the server
* All lines that begins with a '#' are comments and can be ignored or deleted 

##### Configuration

Set `configured` to true if you finished with the config.
```
configured: true
```

Now you can choose the worlds in wich you enable RandomTP. Just list the names of the worlds under the `enabled_worlds`. These world should only be normal or flat maps, the RandomTP will not work well in nether or end worlds. Here is an example for three worlds:
```
enabled_worlds:
  - world
  - survival
  - pvp
```

After setting up this list we will come to the complex part in which you can set up a lots of things for each world. This is detailed explaines [here](https://github.com/steuerungc/mrtp/wiki/modes/).

The next part is the Message section. Here you can define the most important messages. In this part you can use formating codes like &4 for a red or &l for a bold text. Please remind that all messages needs to be sourrounded with ' (sigleqoutes).
* `prefix` - Text shown before every message
* `sucess` - Message shown after a successfull teleport
* `not_enabled` - Message shown if a player tries to teleport in a complete or just temporalily deactivated world
* `poor_player` - Message shown if a player can't pay the charge for the teleport
* `took_money` - Message shown if a player was successfully charged for a teleport. %cost% will be replaced with the costs automatically by the plugin
* `cooldown` - This message will be shown if a player tries to teleport before his cooldown expires. %time% will be replace with the remaining time by the plugin
* `permission` - Shown if a player has not the right permissions to perform a teleport or command
* `anticheat` - This message will pe shown if the anticheat-unit will prevent a player from teleporting
* `sign` - Message shown if a sign was created successfully

The cooldown-settings are very important and strongly recomended. Players will only able to repeat a teleport if they wait the specific time. To activate just set `enabled` to true and `time` to a matching time in seconds. 
```
cooldown:
    enabled: true
    time: 10
```

Next section is for anticheat. If set to to true players who burn, swim in lava or water or players who fall down cant use the command to escape from death. Just set `anticheat` to true.
```
anticheat: true
```

If you want to charge players for a teleport you can activate the vault section. If you want to enable you need to install Vault with a matching economysystem. Set `enabled` to true. Example:
```
vault:
  enabled: true
```

The next setting is also quite important. You can disable the teleporting of players in a specific biome or on a specific block. Remind that you need to fill in values that are understandable to the plugin. All possible values you can find here:
* [Biomes](https://hub.spigotmc.org/stash/projects/SPIGOT/repos/bukkit/browse/src/main/java/org/bukkit/block/Biome.java)
* [Blocks](https://hub.spigotmc.org/stash/projects/SPIGOT/repos/bukkit/browse/src/main/java/org/bukkit/Material.java) 

LAVA is automatically disabled by the Plugin. Here is an Example:
```
disabled:
  biomes:
  - OCEAN
  - RIVER
  - DEEP_OCEAN
  blocks:
  - CACTUS
```
##### Problems with your config?
After setting up you can use `/mrtp reload`. If there is an error in the config `/mrtp` will send a red error message back. Then you can refer to log for futher information!


##### ADVANCED - What are these 'Do not touch'-Values
* `version` - The current config version is saved in here. Future updates may can migrate configs.
* `interrupt` - This value sets how often the algorithm to find a save location will be reapeted. Chaning this value can crash the server or cause problems while a teleport.
