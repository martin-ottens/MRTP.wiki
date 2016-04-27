## MRTP Wiki - Modes

### How does it works?
Once you have listed a world in the `enabled_world`-path in the config you can do a lot of different settings for each world. You may know this from your spigot.yml.

### Modes
#### Auto-Mode
```
world:
  mode: auto
```
The `auto`-mode uses the build-in worldborder of your Server. You will teleported to a random location inside the border. _Notice_: If the default world-border is not configured, the plugin will use a border length of 30.000.000 - This will cause Lag!

#### Plugin-Mode
```
world:
  mode: plugin
```
The `plugin`-mode uses the configured WorldBorder-plugins Border data. Before you set up this mode you need a configured Border in the world you want to deploy the Random-Tp. Then, you will only be teleported to a random location inside the border.

#### Round-Mode
```
world:
  mode: round
  radius: 1000
```
The `round`-mode will teleport you inside a radius. The center - if not configured differently - the spawnpoint. The radius can be configured like in the example.

#### Rect-Mode (Rectangular-Mode)
```
world:
  mode: rect
  dist-x: 1000
  dist-z: 2000
```
The `rect`-mode will teleport you inside the defined rectangular area. dist-x and dist-z are the distances between x/z-axis and center:
|<---dist-x---- Center ----dist-x--->|

### Additional settings

_You can freely combine all the following features for the per-world-settings!_ 

#### Falldown-Mode
The falldown mode will let the player fall down on a random position from a specific high. 
_Notice_: Indispensable is the usage together with the save-spawn-mode. The disabled-blocks may not work because while falling you can easily change your position.
If the position of the highest block at the position if higer than the falldown-value you will set on top of the highest block.
```
world:
  mode: auto
  falldown: 200
``` 

#### Save-Spawn
You will get a strong resistance-effect after spawning. Usefull for falldown-mode or when player often died. You need to set the time in seconds like:
``` 
world:
  mode: auto
  save-spawn: 10
``` 

#### Minimal distance
You can also set up a minimal distance between center and position to that players will be teleportet. This distance is a radius around the center. Usefull if players should not send to the Spawn.
``` 
world:
  mode: auto
  minimal-dist: 100
``` 

#### Price
If the vault-module is enabled you can set up a price for a teleport in a specific world. Then, players will be charged for a teleport. 
``` 
world:
  mode: auto
  price: 20.0
``` 

#### Override the Center
You can override the center of round and rectacular worlds using `spawn-x` and `spawn-z`. Here is an example:
``` 
world:
  mode: round
  radius: 1000
  spawn-x: 10
  spawn-z: 99
``` 