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