# Configuration  

[Home](https://github.com/Lemonszz/SleepRework/wiki/) | [Mechanics](https://github.com/Lemonszz/SleepRework/wiki/Mechanics) | [**-Configuration-**](https://github.com/Lemonszz/SleepRework/wiki/Configuration)  

## Overview  
The Sleep Rework config file can be found at `[MC Installation]/config/sleeprework.json` after running the game with Sleep Rework installed.  
a `.json` file can be edited with any text editing software (Notepad++, Notepad, Visual Studio Code, etc).  

Deleting the file will regenerate the default config on next run. 
Any missing keys will be regenerated on the next run.  

The default config file looks like this:
```json
{
  "potion": {
    "liveliness_tiredness_modifier": 0.5,
    "drowsiness_tiredness_modifier": 2.0,
    "liveliness_brewing_item": "minecraft:honeycomb"
  },
  "server": {
    "respect_insomnia_game_rule": true
  },
  "client": {
    "color_3": 15430708,
    "color_4": 15412525,
    "do_recolor": true,
    "show_tutorial": false,
    "icon_x": 80,
    "icon_y": 10,
    "color_1": 16777215,
    "color_2": 16768256
  },
  "player": {
    "min_sleep_level": 1.0,
    "sleep_timeout": 400,
    "wake_up_effects": [
      {
        "ambient": true,
        "effect": "minecraft:regeneration",
        "duration": 100,
        "amplifier": 1
      }
    ],
    "tiredness_increase_per_minute": 0.025,
    "max_tiredness": 5.0
  },
  "phantom": {
    "tiredness_phantoms": true,
    "phantom_spawn_tiredness": 3.0,
    "spawn_required_sky_darken": 5,
    "disable_vanilla_phantom_spawner": true
  }
}
```

## Potion  
`liveliness_tiredness_modifier` - This is the Tiredness modifier for the [Liveliness Potion](https://github.com/Lemonszz/SleepRework/wiki/Mechanics#liveliness)
`drowsiness_tiredness_modifier` - This is the Tiredness modifier for the [Drowsiness Potion](https://github.com/Lemonszz/SleepRework/wiki/Mechanics#drowsiness)  
`liveliness_brewing_item` - The item required to brew Liveliness Potions

## Server  
`respect_insomnia_game_rule` - This is if Sleep Rework should respect the `doInsomnia` vanilla Game Rule

## Client
`color_1`, `color_2`, `color_3`, `color_4` - These are the colors that the Tiredness icon will fade between on specific tiredness values. They are the decimal format of Hex colors. Use a convertor such as [this](https://www.rapidtables.com/convert/number/hex-to-decimal.html) to help you.  
`do_recolor` - If the Tiredness icon will fade between colors  
`show_tutorial` - If the tutorial should be shown when the Tiredness icon is hovered. This value will automatically be set to false once the player interacts with the icon. It's suggested that mod pack developers leave this as `true`  
`icon_x`, `icon_y` - The position of the Tiredness icon within the Player's inventory, with 0, 0 being the top left corner.

## Player  
`tiredness_increase_per_minute` - The amount of tiredness that will be added to each player per minute  
`min_sleep_level` - The minimum amount of tiredness needed to sleep  
`max_tiredness` - The maximum level of tiredness a player can have  
`sleep_timeout` - How long (in ticks) before the player is considered to have slept (see [Sleep Timeout](https://github.com/Lemonszz/SleepRework/wiki/Mechanics#sleep-timeout))
`wake_up_effects` - A list of effects to apply to the player when they wake up. See [Mob Effect Spec](https://github.com/Lemonszz/SleepRework/wiki/Configuration#mob-effect-spec) below.

## Phantom  
`tiredness_phantoms` - If being tired should spawn phantoms  
`phantom_spawn_tiredness` - Tiredness level required to start spawning phantoms  
`disable_vanilla_phantom_spawner` - If the vanilla phantom spawner should still run (Recommended to disable `tiredness_phantoms`if this is false)  
`spawn_required_sky_darken` - How dark the sky needs to be to spawn phantoms

## Mob Effect Spec  
Mob Effects are added to the player when successfully waking up.

**Required:**
`effect` - an ID for the potion effect eg: `minecraft:regeneration`, `minecraft:fire_resistance`, `sleeprework:liveliness`  
`duration` - The duration of the effect (in ticks)  

**Optional**:
`amplifier` - Default 0, The potion level (starting at 0)  
`ambient` - Default false, if the effect is considered ambient. (Ambient effect particles are less visible)  
`visible` - Default true, if the effect is visible to the player  
`show_icon` - Default true, if the icon is shown

#### Examples:

```json
    "wake_up_effects": [
      {
        "ambient": true,
        "effect": "minecraft:regeneration",
        "duration": 100,
        "amplifier": 1
      },
      {
        "effect": "minecraft:poison",
        "duration": 40
      },
      {
        "effect": "minecraft:speed",
        "duration": 100,
        "amplifier": 10,
        "ambient": true,
        "visible": false,
        "show_icon": false
      }
    ],
```
