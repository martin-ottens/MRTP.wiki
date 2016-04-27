## MRTP Wiki - Advanced Usage

### "Falldown PvP"
You can use the falldown-feature to create creative PvP-Modes. Just use the `falldown`-setting together with the `save-spawn`-option to create own Modes.

### Reset a world - Bash scripting
Some owners of servers with root access want to reset their worlds frequently and on-the-go while players are online. This is no problem and with a feature of MRTP you can disable the RandomTP while generating chunks. Here is a extraction of an example for a reset file:
```
#!/bin/bash
// ...
screen -S spigot -X stuff "say The Reset has started. RandomTP is disabled\n"
screen -S spigot -X stuff "mrtp toggle world\n"
//Do render
sleep 3600
screen -S spigot -X stuff "mrtp toggle world\n"
screen -S spigot -X stuff "say The Reset is completed. You can teleport now.\n"
// ...
```