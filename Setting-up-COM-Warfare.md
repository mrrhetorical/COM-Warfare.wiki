## Setting the lobby
The lobby is the location in COM-Warfare where players will be sent between games to wait for matches to start. The lobby location is needed to play COM-Warfare. To set the lobby, use the command `/cod set lobby`. Using the command will set the lobby location to your current location.

## Creating an arena
The second step in properly setting up COM-Warfare is to create an arena. You can do so by doing the following:
1. Create an arena using the command `/cod createMap (arenaNameWithNoSpaces)`. Make sure that you do not have any other arenas with this name, as it should be unique. An error message will be relayed if you attempt to create a map with a name that's already in use. During any point in the map creation process, you may type `/cod listMaps` to show a list of arenas, which includes a map state. If the map state is `UNFINISHED`, you will need to set up the map to be played with at least one game mode.
    1. To remove a map, use the command `/cod removeMap (arena name)`.
2. The next step in creating an arena is to set spawns. Depending on which modes you want to be play on the map, you will have to set up spawns in different ways. To set up spawns for team modes, skip to step 2.ii . To set up spawns for free-for-all based modes, continue to section 2.i .
    1. To create spawns for Free-for-all based modes (Free for all, One in the chamber, Gun Game) use the command `/cod set spawn (arena name) pink`. In order for free-for-all modes to be playable in an arena, you will need at **minimum** an amount of spawns equal to the `players.max` config value.
    2. To create spawns for team based modes (Team Deathmatch, Kill Confirmed, Domination, etc.) use the command `/cod set spawn (arena name) [red/blue]`. To set spawns for the red team, use `red` as the last parameter, and to set spawns for the blue team, use `blue` as the final argument.

## Setting flags
### Hardpoint
To create a flag for use in the game mode Hardpoint, assuming you already have a map created, you will use the command `/cod set flag (map name) hardpoint`. This will create the flag spawn point at your current location. For hardpoint, it is recommended to create at least 5 distinct flag spawns per map, however, the mode will be playable with only one.
### Capture the Flag
To create a flag for use in Capture the Flag, assuming you already have a map created, you will use the command `/cod set flag (map name) [red/blue]`, where as the final argument you would put `red` if you wanted to set the red flag, and `blue` if you wanted to set the blue flag. There may only be one red or blue flag spawn point per map. This will create the flag spawn point at your current location.
### Domination
To create a flag for use in the game mode Domination, assuming you already have a map created, you will use the command `/cod set flag (map name) [a/b/c]`, where the final argument you would put `a`, `b`, or `c`, to set either the Alpha, Bravo, or Charlie flag spawn point. There may only be one Alpha, Bravo, and Charlie flag spawn point per map. This will create the flag spawn point at your current location.

## Creating a gun
1. To create a gun, first create it with your gun plugin you are using.
    1. If you are plan to play one in the chamber, make sure that you create a separate gun for the mode that uses ammo directly from inventory, rather than using abstracted ammo.
2. Secondly, you will use the command `/cod createGun (Gun Name) [Primary/Secondary] [level/credits/both] (Ammo Amount) (Gun Material) (Ammo Material) (Level Unlock) (Cost)`. This is a bit of a hefty command, and will be supplemented with an easier to use gun creation GUI in a future update.

