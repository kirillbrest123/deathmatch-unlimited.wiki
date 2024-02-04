# Map Entitites
This is a list of entities that you can use with [MMM](https://steamcommunity.com/sharedfiles/filedetails/?id=2966527753). For comfortable editing experience I advise you to play in `Sandbox` game mode (not to be confused with GMod's Sandbox gamemode) with sandbox mode (`dmu_server_sandbox`) enabled. For some reason, Hammer keyvalues don't work with MMM. Because of that you need to use different keyvalues (right click -> edit keyvalues).

## dmu_weapon_spawner
![](https://i.imgur.com/ncahk0a.jpg)
## dmu_pickup_medkit / dmu_pickup_healthvial / dmu_pickup_battery
![](https://i.imgur.com/9G7ddfx.jpg)
## dmu_hold_zone
This is trigger_dmu_hold_zone but for MMM. **Hills get deleted automatically** when playing in a game mode that doesn't use them. Also note that **a hill can't be moved around when `dmu_server_sandbox` is 0**. This is done to avoid shenanigans with collisions. Identifier is a number between 0 and 4 correspoding to letters A-E. Identifier will update for clients only after it or another hill gets updated (e.g. gets captured).
![](https://i.imgur.com/OvTHWu1.jpg)