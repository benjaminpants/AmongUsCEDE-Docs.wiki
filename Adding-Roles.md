CE_AddRole has a lot of parameters, so its worthy of its own page.

## internal_name
The internal name for the role, is required.
## name
The display name for the role, is required.
## specials
The available "specials", its an enum, so either numbers ranging from 0-3 or the listed enums below are valid:
* RS_Primary (0)
* RS_Sabotage (1)
* RS_Vent (2)
* RS_Report (3)
## has_tasks
Determines whether or not a role has tasks.
## task_text
The text that displays if the role does not have to do tasks.
## role_vis
The visibility of the role to other players, valid values range from 0-5 or the following enums:
* RV_None (0)
* RV_SameRole (1)
* RV_SameTeam (2)
* RV_SameLayer (3)
* RV_Script (4)
* RV_Everyone (5)
## layer
The "layer" determines who is seen on the role reveal screen, 255 is a special exception, roles on layer 255 see all players regardless of layer
## team
The "team" determines which "team" this role is on. Typically used for CE_GetAllPlayersOnTeam, this is separate from layer as some roles may pretend to be a part of another team.
## color
Defaulting to white, this is the color of the role.
## name_color
Defaulting to color, this is the color of the name text when a person has this role. Exists so crewmates can have white text without the role color itself being white.
## primary_valid_targets
If the role has primary, this controls the valid targets. valid numbers range from 0-2 or the following enums:
* VPT_Others (0)
* VPT_Self (1)
* VPT_SelfIfNone (2)
## immune_to_light_affectors
If enabled, people with this role are immune to light affectors, primarily the darkroom in Airship
