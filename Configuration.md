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

Now we will come to the complex part. This is detailed explaines here.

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

