# Playlists
Playlists are used to organize a lot of game modes with maps that support them. When voting starts, players first vote for a playlist, then they must choose between few random game mode + map combinations.

To configure playlists you must be a super admin. Press F4 to open config gui. There you can add/remove/edit a playlist and change playlists' order.
## Playlist options
* Name
* Thumbnail Path
* Game Modes - list of **internal** game mode names. These are the names you enter in `Game Mode` field when starting a server (note that spaces are automatically replaced with underscores) and they can differ from print names (e.g team deathmatch). You can find them in game mode lua files as `MODE.Name`
* Maps - list of maps **without .bsp**