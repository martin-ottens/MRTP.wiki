## MRTP Wiki - Config Examples

Here are some config-examples. All comments (lines which starts with #) are removed.

### Simple PvP-Server
```
configured: true
enabled_worlds:
  - pvp
pvp:
  mode: rect
  dist-x: 50
  dist-z: 50
  spawn-x: 192
  spawn-z: 62
  price: 15.0
  save-spawn: 10
messages:
   prefix: '&9[MRTP]&r'
   success: 'You were teleported to a random location.'
   not_enabled: '&cSorry. The teleport is disabled here right now.'
   poor_player: '&cSorry ... the teleport cost too much. -> %cost%'
   took_money: '%cost% Dollars where taken for this teleport.'
   cooldown: '&cSorry. You have to wait %time% seconds to the next teleport.'
   permission: '&cSorry. You are not allowed to do this.'
   anticheat: 'Sorry. You can not use Randomtp when you fall down or if you are in lava.'
   sign: 'Created sign sucessfully.'
cooldown:
    enabled: true
    time: 10
vault: true
anticheat: true
disabled:
  biomes:
  - OCEAN
  - RIVER
  - DEEP_OCEAN
  blocks:
  - CACTUS

version: 1
interrupt: 1000
```

### Simple Survival Server with Freebuild and Farmingworld
```
configured: true
enabled_worlds:
  - freebuild
  - farming
freebuild:
  mode: auto
  minimal-dist: 100
farming:
  mode: round
  radius: 1000
  spawn-x: 99
  spawn-z: 43
  save-spawn: 5
messages:
   prefix: '&9[MRTP]&r'
   success: 'You were teleported to a random location.'
   not_enabled: '&cSorry. The teleport is disabled here right now.'
   poor_player: '&cSorry ... the teleport cost too much. -> %cost%'
   took_money: '%cost% Dollars where taken for this teleport.'
   cooldown: '&cSorry. You have to wait %time% seconds to the next teleport.'
   permission: '&cSorry. You are not allowed to do this.'
   anticheat: 'Sorry. You can not use Randomtp when you fall down or if you are in lava.'
   sign: 'Created sign sucessfully.'
cooldown:
    enabled: true
    time: 10
vault: false
anticheat: true
disabled:
  biomes:
  - OCEAN
  - RIVER
  - DEEP_OCEAN
  blocks:
  - CACTUS

version: 1
interrupt: 1000
```