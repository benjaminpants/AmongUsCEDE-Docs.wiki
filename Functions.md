### CE_WinGame(players,sound)
The players parameter is the players you want to win the game, and sound can be either a custom sound(not implemented yet) or one of three built in sounds:

* "default_impostor"
* "default_crewmate"
* "default_disconnect"

### CE_WinGameAlt(type)
type is a string that can be one of three values:
* "stalemate"
* "tie"
* "error"

### CE_MurderPlayer(user,target,animation)
user and target are players, user being the murderer and target being the person being murdered.

animation is a bool, if its false, the target dies without the user being teleported to their location or hearing the kill sound.

### CE_GetAllPlayers(mustbealive)
Returns all players, mustbealive is a bool that if true, excludes all dead players

### CE_GetAllPlayersOnLayer(layer,mustbealive)
Returns all players on the specified role display layer, mustbealive behaves exactly the same as it does for CE_GetAllPlayers

### CE_GetAllPlayersOnTeam(team,mustbealive)
Returns all players on the specified team, mustbealive behaves exactly the same as it does for CE_GetAllPlayers

### CE_AddRole
See [Adding Roles](https://github.com/benjaminpants/AmongUsCEDE-Docs/wiki/Adding-Roles).

### CE_AddHook
See [Hooks](https://github.com/benjaminpants/AmongUsCEDE-Docs/wiki/Hooks)

### CE_AddIntSetting(internal_name,visual_name,suffix,default,increment,min,max)
Adds an int setting, ints can only store whole numbers. So no decimal points.

internal_name is the a string and the internal name used by CE_GetNumberSetting.

visual_name is the a string and the external name displayed by the game.

suffix is what is put at the end of the number, any string is allowed but only values of "x" and "s" will show up in the options menu itself, everything else will only show up on the sidebar.

Everything else is an int(number with no decimal points)

Example:`CE_AddIntSetting("sus_setting","Sus Level"," sus points", 50, 10, 0, 100)`

### CE_AddFloatSetting(internal_name,visual_name,suffix,default,increment,min,max)

Almost identical to CE_AddIntSetting, but does support decimal points.

### CE_AddStringSetting(internal_name,visual_name, default, names)

default is the default value, starting at one.

Example: `CE_AddStringSetting("vent_setting","Who Can Vent", 1, {"Impostors Only","Everybody","Nobody"})`

### CE_GetNumberSetting(name)

Gets a custom numbersetting by the internal name.

### CE_GetBoolSetting(name)

Returns the current bool value of a Toggle Setting

### CE_GetInternalNumberSetting(name)

Gets a built-in setting by name.

Valid names are currently the following:
* impostor_count
* crewmate_vision
* impostor_vision
* max_players

### CE_AmHost()

returns whether or not the player the script is running on is the host

### CE_SendToHost(id,important,values)

id is a byte(number ranging from 0-255)
important is a bool, if its true, the client will send the packet instantly, be cautious when using "Important" as it will kick the client if the packet refuses to send
values is a list of pretty much anything



