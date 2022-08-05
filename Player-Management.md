The player management cog handles all basic interactions that have to do with adding and removing users from the database, and the data that is stored. It contains five commands and five listeners.

The basic idea is the following: Every player that is in a server that has the bot in it should, by default, have an entry in the database to allow the operation of certain commands. Every player should have the ability to unregister, at which point their data will be removed and they will not be readded to the database unless they do so themselves, either by using the `/register` command or by joining a server with the bot it it or having the bot enter a server with them in it.
Once the player is no longer on any server that has the bot on it, all their data should be removed iff (Raise your hand iff you studied formal logic) they never interacted with the bot. Iff they did react with the bot, a timer should start that removes them iff they don't come back before they have fully gone derelict.

To implement this, all players have a reference counter that is updated to keep track of the amount of servers with the bot they're on. additionally, they have a last active time, that is updated by every slash command that they use. (except for the ones in this cog, to prevent undefined behaviour).

To update the reference counter in case people join when the bot is offline, the scheduler calls an update function every day at 2AM UTC.

The commands in this cog are the following:

---

### /register

This commands registers the user, if this was not done already.

The bot will respond to this command with an ephemeral message that is either a confirmation, in case the user was not registered jet, or a notion that the player was already registered.

Example:
```
/register
```

### /unregister

This command unregisters the user, if they are registered.

The bot will respond to this command with an ephemeral message that is either a confirmation, in case the user was registered, or a notion that the player was not registered.

Example:
```
/unregister
```

### /update

This command updates the user's last active. All slash commands in other cogs already have this functionality, this command is there for redundancy. 

The bot will respond to this command with an ephemeral message.

Example:
```
/update
```

### /get_data

This command returns all the data that is stored for your user, including data from databases linked to your user, like your kink levels. Running this command might spoil the fun, which is why it is not listed in the normal introduction

The bot will respond with the data.

Example:
```
/get_data
```

### /update_data

This command will update the reference counter of all players, in the same way as the scheduler does at 2AM every time. To be able to use this command, you need to be a server administrator, and your account needs to be listed as a bot administrator, which is the case if you're either me (Janice) or if another administrator makes you one.

The bot will respond with a confirmation message.

Example:
```
/update_data
```