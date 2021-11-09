PlayerInfo is the class that represents Players.

## Variables

### ID
This is the player's ID, typically, you'd use to see if two players are the same.

### Name
The name of the player, a string.

### Hat
The player's hat ID.

### Skin
The player's skin ID.

### Pet
The player's pet ID.

### Role
The player's role. Specifically, its internal_name.

### Layer
The player's role's layer.

### Team
The player's role's team.

### Disconnected
Whether or not the player disconnected.

### IsDead
Whether or not the player is dead.

### PosX
The player's position on the X axis.

### PosY
The player's position on the Y axis.

### IsLocal
Whether or not the player is the client's player.

### InVent
Whether or not the player is in a vent.

### UserData
A list of ints, for official CE Builds, it only has 4 values.

## Functions

### SetUserDataValue(index,value)
Sets the UserData value for the specified index to the value.

Use example: `user.SetUserDataValue(1,1) --Sets the first value`