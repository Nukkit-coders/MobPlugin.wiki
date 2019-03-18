# Nukkit Mob Plugin
Development: **[kniffo80](https://github.com/kniffo80)**
             **[matt404](https://github.com/matt404)**
             **[augesrob](https://github.com/augesrob)**
             **[PetteriM1](https://github.com/PetteriM1)**
             **[PikyCZ](https://github.com/PikyCZ)**
             **[zzz1999](https://github.com/zzz1999)**
             **[Sergey Dertan](https://github.com/SergeyDertan)**

MobPlugin is a plugin that implements mobs and animals for NukkitX servers including movement, aggression, spawners etc.

## Notice
This plugin is in development. Therefore, It is possible to function abnormally. Please report bugs on issues page.

[![NukkitX.com](https://img.shields.io/badge/MobPlugin-Download-brightgreen.svg)](https://nukkitx.com/resources/mobplugin.3/)
[![CircleCI builds](https://img.shields.io/circleci/project/github/Nukkit-coders/MobPlugin.svg)](https://circleci.com/gh/Nukkit-coders/MobPlugin)

# Plugin Example configuration
Place this plugin jar file to your Nukkit's plugins directory "${NUKKIT_HOME}/plugins".

#### Example:
  /usr/share/nukkit/plugins/MobPlugin.jar
  
  /usr/share/nukkit/plugins/MobPlugin/config.yml
  
## config.yml example

Make Sure to include all mobs. Previous builds had few missing.

The following configuration sets mobs AI enabled and the auto spawn task will be triggered every 300 ticks (15 seconds, 20 ticks = 1 second).
It's configured to spawn only cows:

#### Recommended Settings: 
This is an example and may be outdated.

0 = Disabled
1 = Allow them to spawn
2 = Spawn much this type entities
More than 2 = Spawn too much this type entities

Values are same type entities per chunk.
```yaml
entities:
  mob-ai: true
  auto-spawn-tick: 300
  worlds-spawn-disabled: "exampleworld1,exampleworld2,exampleworld3"

max-spawns:
  bat: 0
  blaze: 0
  cave-spider: 0
  chicken: 0
  cow: 1
  creeper: 0
  donkey: 0
  enderman: 0
  ghast: 0
  horse: 0
  iron-golem: 0
  mooshroom: 0
  mule: 0
  ocelot: 0
  pig: 0
  pig-zombie: 0
  rabbit: 0
  silverfish: 0
  sheep: 0
  skeleton: 0
  skeleton-horse: 0
  snow-golem: 0
  spider: 0
  squid: 0
  witch: 0
  wolf: 0
  zombie: 0
  zombie-horse: 0
  zombie-villager: 0
```
