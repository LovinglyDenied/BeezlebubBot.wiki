The server management extension is of importance if you run a server you want to add the bot to. It contains the commands you need to configure the bot for your server. (With the exception of the role select system, which is its own cog.) It could be split into two pars, one that creates the welcome messages when people join, and one that allows you to manage the general settings, and data collection. It contains one listener, for the welcome message, two listeners that get called when the bot leaves and joins the server, and four commands for management, all inside the `/server` command group.

---

### /server dump

This command returns you all the settings and other data that the bot stores on your server. Realistically, all of these are settings. this command can be useful when configuring the bot.

The bot will respond to this command with an ephemeral message that contains all settings.

Example:
```
/server dump
```

### /server settings

This command allows you to set the general settings for your server, which takes the setting you want to set, and the value you want to set it to, and is only available to the administrator of the server. Right now, there are only two boolean settings listed here: `save_settings_on_leave`, which defaults to False, and `run_welcome_message`, which defaults to True.

`save_settings_on_leave` controls if the bot will safe the data on your server when it leaves it. By default, all settings and other data on your server gets deleted immediately after you kick it form the server, but, in case you wish it to retain its settings for when you can set this setting to true to make that happen.

`run_welcome_message` controls weather or not the bot will run the welcome message in the system channel. This default to true, but can be set to false in case this functionality is not wished.

The bot will respond to this command with an ephemeral confirmation message.

Example:
```
/server settings save_settings_on_leave true
```

## /server welcome
This is a subcommand group that allows for management of the welcome message that is being sent, containing two commands that are split out because they take a different type of argument.

For the buttons with channel links, it is of course possible to change their meaning completely. In effect, the bot offers you three buttons, and you are allowed to do whatever you want with them, the names are just suggestions.

### /server welcome channels
This handles the channels that are used by the welcome message. The settings that can be set are the following:

`main` The channel it should send the welcome message in. This defaults to the system channel (the channel discord also sends the welcome messages in)

`rules_button` The channel that contains the rules of this server, such that the bot can create a link to it for the button. This defaults to the link to the rules channel of Lucifer's Lockup Lobby.

`roles_button` The channel that contains the roles of this server, such that the bot can create a link to it for the button. This defaults to the link to the roles channel of Lucifer's Lockup Lobby.

`guide_button` The channel that contains the guide of this server, such that the bot can create a link to it for the button. This defaults to the link to the guide channel of Lucifer's Lockup Lobby. 

The bot will respond to this command with an ephemeral confirmation message.

Example:
```
/server welcome channels roles_button #role_select
/server welcome channels main #welcome
```

### /server welcome channels
This handles the text that is used by the welcome message. The settings that can be set are the following:

`header` contains the header of the welcome message. This defaults to "Welcome to {server.name}".

`rules_button` contains the text to display on the button that links to the rules channel. This defaults to "Rules"

`roles_button` contains the text to display on the button that links to the roles channel. This defaults to "Role-select"

`guide_button` contains the text to display on the button that links to the guide channel. This defaults to "Bot command guide"

The bot will respond to this command with an ephemeral confirmation message.

Example:
```
/server welcome text header Welcome to my amazing server!
/server welcome text rules_button General rules
```

