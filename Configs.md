# Framework
You can choose the framework you use by changing `Config.framework`.
```lua

Config.framework = 'QBCore' -- ESX or QBCore

```
Supported frameworks : 
* ESX : tested on 2024-02-20
* QBCore : tested on 2024-02-20

# Config.VTC
## General
```lua
Config.VTC = {
    general = {
        npc_drives_enabled = true,
        speed_unit = "MPH",
        job_required = "uverx_driver",
        item_required = "uverx_license",
    },
    ...
}
```
| key | values | description |
|-----|--------|-------------|
| npc_drives_enabled | true/false | Enable or disable the NPC drives generation (false = only player drives will be showed) |
| speed_unit | MPH/KPH | This will change the speed unit used in script |
| job_required | *job_name* / nil | You can define the job required to be a driver, `nil` means no job required |
| item_required | *item_name* / nil | You can define an item to be required to be a drive, `nil` means no item required |

## Course
```lua
Config.VTC = {
    ...
    course = {
        availability_time_npc = 10000,
        availability_time_player = 20000,
        malus_interval = 100,
        malus = {
            to_fast=0.05,
            to_slow=0.05,
            away=0.1,
            damage=2.0,
            music=0.1,
        }
    },
    ...
}
```
### General
| key | values | description |
|-----|--------|-------------|
| availability_time_npc | 10000 | Number of milliseconds a NPC drive request will be available while not accepted by any driver |
| availability_time_player | 20000 | Number of milliseconds a player drive request will be available while not accepted by any driver |
| malus_interval | 100 | Number of milliseconds between to check for possible malus during a NPC drive |

### Malus
During NPC drive, the customer satisfaction will depends on the events occuring during the drive and respect of his needs as seen on the screen capture.

![Example of customer needs](https://forum.cfx.re/uploads/default/original/5X/9/f/f/e/9ffe6fe98747a0f60f661fbcfc0f5c445c53bffb.png)

10 seconds after the NPC enters the driver's vehicle, a satisfaction thread starts and watch those needs and general rules.
The driver start with 100 points, every `malus_interval` he can loose the values indicated in the conf for each possible malus.

| key | values | description |
|-----|--------|-------------|
| to_fast | 0.05 | When the driver goes over the max speed accepted by the client |
| to_slow | 0.05 | When the driver goes under the min speed accepted by the client |
| away | 0.1 | When the driver goes out the car |
| damage | 2.0 | When the driver's car has damage since previous malus tick |
| music | 0.1 | When the radio station is not what the customer want |

## Generator
```lua
Config.VTC = {
    ...
    generator = {
        min_wait_time = 3000,               --Min time before the next NPC course generation
        max_wait_time = 15000,              --Max time before the next NPC course generation
        peds_radius_spawn = 3,              --Radius for NPC peds to spawn around the location
        max_number_of_ped = 3,              --Max number of Peds generated for 1 course
        money_per_meter = 0.5,              --Money gained per meters in the course
        min_distance = 500,                 --Minimum distance between the pickup location and destination
        range_min_maxspeed = 80,            --Minimum Max Speed for max speed constraint on NPC courses
        range_max_maxspeed = 120,           --Maximum Max Speed for max speed constraint on NPC courses
        range_min_minspeed = 20,            --Minimum Min Speed for min speed constraint on NPC courses
        range_max_minspeed = 50,            --Maximum Min Speed for min speed constraint on NPC courses
        peds_model = {
            'a_f_m_skidrow_01',
            ...
            'a_m_m_rurmeth_01',
        },
    ...
}
```
| key | values | description |
|-----|--------|-------------|
| min_wait_time | 3000 | Min time before the next NPC course generation |
| max_wait_time | 15000 | Max time before the next NPC course generation |
| peds_radius_spawn | 3 | Radius for NPC peds to spawn around the location |
| max_number_of_ped | 3 | Max number of Peds generated for a drive request |
| money_per_meter | 0.5 | Money cost per meters in the course |
| min_distance | 500 | Minimum distance between the pickup location and destination |
| range_min_maxspeed | 80 | Minimum Max Speed for max speed requirement on NPC courses |
| range_max_maxspeed | 120 | Maximum Max Speed for max speed requirement on NPC courses |
| range_min_minspeed | 20 | Minimum Min Speed for min speed requirement on NPC courses |
| range_max_minspeed | 50 | Maximum Min Speed for min speed requirement on NPC courses |
| peds_model | {'ped_model', ...} | List of ped models that can be spawned for drive |

**Warning :** When adding new ped models to the list, you'll have to regenerate the [client/peds_hashes.lua](https://github.com/jb-blanc/jbb-vtcjob/blob/main/client/peds_hashes.lua) .

Go to [this page](https://github.com/jb-blanc/jbb-vtcjob/wiki/How%E2%80%90To#generate-new-ped_hasheslua) to see how to do it.


## Player
```lua
Config.VTC = {
    ...
    player = {
        commission = 0.3
    },
}
```
| key | values | description |
|-----|--------|-------------|
| commission | 0.3 | Percentage of the drive price that will be earned by the driver. 0.3 means 30% |

# Config.VTCLocation
Those are the different locations on the map where NPC will spawn or ask to be transported to.
You can add as many as you want, location for pickup and drop will be taken randomly.

```lua
Config.VTCLocations = {
    vector3(306.39, -234.31, 54.07),
    ...
    vector3(-342.27, 659.36, 168)
}
```

# Config.VtcRadio
During NPC drive, they sometimes want some music and they may request a given radio station for you to play.
You can configure the radio station they will choose with this configuration.
You can find a list here : [4mmonium/gta-v-radiostations.md](https://gist.github.com/4mmonium/b47d6512a2d992cbf4eea15d9038b581)

Be careful, some radio station are only available in certain part of the map.

```lua
Config.VtcRadio = {
    "RADIO_35_DLC_HEI4_MLR",
    ...
    "RADIO_09_HIPHOP_OLD",
}
```