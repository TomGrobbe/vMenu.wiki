# vMenu Configuration

**In this section, I will explain all possible configuration options for vMenu. This will _not_ cover the permissions system, for info about configuring permissions, checkout the permissions wiki page using the sidebar on the right ------>**


-----


# Convars

vMenu uses 'Convars' to configure the resource. You don't need to understand what convars are, just follow along and you will figure it out.

Below, you will find a table containing all possible convars. To use the convars, simply copy the "Example Usage" text for that specific convar and paste it **_ABOVE_** `start vMenu` inside your `server.cfg` file. If the convar changes a keybind, use [this](https://docs.fivem.net/game-references/controls/#controls) page to find the correct control ID to use.

|Convar|Example Usage|Default Value|Description|
|:-|:-|:-|:-|
|`vMenuDisableTimeAndWeatherSync`|`set vMenuDisableTimeAndWeatherSync "true"`|`"false"`|If you set this convar to `"true"` it will disable all weather and time (sync & set) options. This allows you to use another resource for time/weather management.|
|`vMenuDisableDynamicWeather`|`set vMenuDisableDynamicWeather "true"`|`"false"`|If you set this to `"true"` then it will disable Dynamic Weather changes by default (you can still enable it in-game through the menu if you have permissions for it).|
|`vMenuToggleMenuKey`|`set vMenuToggleMenuKey 244`|`244` ('M' key)|This convar allows you to change the key that opens the menu. It will only change on your keyboard keybinds. The controller keybind to open the menu will always be 'change camera' (hold it for ~1 second).|
|`vMenuNoClipKey`|`set vMenuNoClipKey 289`|`289` ('F2' key)|This allows you to change the keyboard keybind for the No Clip toggle.|
|`vMenuLogKickActions`|`set vMenuLogKickActions "true"`|`"false"`|If you set this to `"true"` then it will log all kick actions (staff member name, kicked player name, reason, date/time) to `vMenu.log` inside the `/resources/vMenu/` folder.|
|`vMenuLogBanActions`|`set vMenuLogBanActions "true"`|`"false"`|If you set this to `"true"` then it will log all ban actions (staff member name, banned player name, reason, date/time, [optionally] the ban duration) to the `vMenu.log` file inside the `/resources/vMenu/` folder.|

# Additional config options
There are a few options that you can change _without_ using convars inside the `server.cfg` file. These options can be changed inside the `__resource.lua` file (`/resources/vMenu/__resource.lua`).

**Please note that on every vMenu update you need to override the `__resource.lua` file with the one from the newly downloaded version, because I may add, remove or change things inside the __resource.lua file between updates.** You don't need to override the `permissions.cfg` file on every update, however I do encourage you to look through the patch notes because there may be some new permissions that you need to give to players or some that you may want to remove whenever new features get added.

|Option|Default Value|Description|
|:-|:-|:-|
|`client_debug_mode 'false'`|`'false'`|Enables client debugging mode. Do not turn this on unless Vespura has requested that you turn this on in order to help you find a problem. It will decrease your performance and will spam your client log as well as showing debug information on the screen when using certain parts of the menu. Not recommended for production servers. If you have been asked to enable this temporarily, make sure to set it to `'true'` and restart the server completely.|
|`server_debug_mode 'false'`|`'false'`|Same as above, but it will spam/log info to the server console for all server-sided debug actions. It will not log client side debug messages.|
|`experimental_features_enabled '0'`|`'0'`|If set to `'1'` it will enable some experimental features. **DO NOT USE** this on a production server, because the features can be buggy and cause loss of data for players.|

