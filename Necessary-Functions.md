## What are "necessary functions"?

Necessary functions are functions that have to be implemented in a Gamemode in order for CE to accept it. There are only a few functions you have to implement:

### InitializeGamemode()
This is where you put your code that defines roles using the CE_AddRole function, along with that, it returns a table containing the internal name and the display name of the gamemode.

Example:

`return {"Base","base"}`

### SelectRoles(players)
This function selects the roles for all the Players, its a table with 2 tables representing each player and the role they should be assigned.

Example(The below code makes the host always the Impostor):

`return {{players[1],players[2],players[3],players[4]},{"impostor","crewmate","crewmate","crewmate"}}`

### CanUsePrimary(user,victim)
This function is called on the client of anyone who has the Primary ability(AKA the "kill" ability), the user is the client and the victim is the target. Returning true allows the client to attempt a Primary action on that person, returning false denies it.

### CheckEndCriteria(tasks_complete, sab_loss)
This function is called every frame on the host, tasks_complete is a bool that is true if tasks are complete, sab_loss is a bool that is true if a critical sabotage ran out.

### OnUsePrimary(user,victim)
This function is called on the host whenever anyone attempts to use their Primary, typically, you should add an if statement with CanUsePrimary to avoid code duplication.

### OnHostRecieve(sender,id,params)
When the host recieves a custom packet. If you don't plan on using custom packets, leave this blank.