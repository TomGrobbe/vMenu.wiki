# A list of all permissions

## Specific Menu Access Permissions
**These permissions are used to give players access to certain (sub) menus.**

_**Note** these permissions do not grant access to the options inside each submenu. The "About" menu will always be available._

|Permission|Description|Default*|
|:-|:-|:-|
|`vMenu.menus.*`|Gives access to all menu's. All other `vMenu.menus.` permissions will be **ignored**.|no|
|`vMenu.menus.onlinePlayers`|Gives access to the **Online Players** menu.|yes|
|`vMenu.menus.playerOptions`|Gives access to the **Player Options** menu.|yes|
|`vMenu.menus.vehicleOptions`|Gives access to the **Vehicle Options** menu.|yes|
|`vMenu.menus.vehicleSpawner`|Gives access to the **Vehicle Spawner** menu.|yes|
|`vMenu.menus.savedVehicles`|Gives access to the **Saved Vehicles** menu.|yes|
|`vMenu.menus.time`|Gives access to the **Time Options** menu.|no|
|`vMenu.menus.weather`|Gives access to the **Weather Options** menu.|no|
|`vMenu.menus.weapons`|Gives access to the **Weapon Options** menu.|yes|
|`vMenu.menus.misc`|Gives access to the **Misc Settings** menu.|yes|
|`vMenu.menus.voicechat`|Gives access to the **Voice Chat** menu.|yes|

## Online Players Menu Permissions
**These permissions are used to give players access to specific features inside the <em>Online Players</em> menu.**

|Permission|Description|Default*|
|:-|:-|:-|
|`vMenu.onlinePlayers.*`|Gives access to all options. All other `vMenu.onlinePlayers.` permissions will be **ignored**.|no|
|`vMenu.onlinePlayers.teleport`|Gives access to the **Teleport To Player** option.|yes|
|`vMenu.onlinePlayers.waypoint`|Gives access to the **Set Waypoint To Player** option.|yes|
|`vMenu.onlinePlayers.spectate`|Gives access to the **Spectate Player** option.|yes|
|`vMenu.onlinePlayers.summon`|Gives access to the **Summon Player** option (teleports the selected player to you).|no|
|`vMenu.onlinePlayers.kill`|Gives access to the **Kill Player** option (kills the selected player).|no|
|`vMenu.onlinePlayers.kick`|Gives access to the **Kick Player** option (kicks the selected player from the server).|no|

------
>**`*` Allowed by default?**
>
>This is the default value of this permission when you use the provided `permissions.cfg` and don't edit it at all. This also assumes you're not added to any of the permission groups (just `builtin.everyone`).

------