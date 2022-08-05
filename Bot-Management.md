The bot management cog is a special case, it is the only cog not listed as an extension internally, with good reason. This is the cog that allows for management of all the other cogs It contains one command, `/cog`, that allows for this functionality, and one listener, which sets the bots status to "watching over you".

---

### /cog
the /cog command has thee subcommands, which each correspond the the action they describe, `load` `unload` and `reload` and takes one argument, which is the extension/cog you want to perform the action on, or `all`, which does the action for all extensions. It cannot target this extension itself. To be able to use this command, you need to be a server administrator, and your account needs to be listed as a bot administrator, which is the case if you're either me (Janice) or if another administrator makes you one.

The bot will respond to this command with an ephemeral message that contains either a confirmation or an error.  

Example:
```
/cog reload player_management
/cog unload all
```