The server management extension is of importance if you run a server you want to add the bot to. It contains the commands you need to configure the bot for your server. (With the exception of the role select system, which is its own cog.) It could be split into two pars, one that creates the welcome messages when people join, and one that allows you to manage the general settings, and data collection. It contains one listener, for the welcome message, two listeners that get called when the bot leaves and joins the server, and three commands for management.

### /get settings

This command returns you all the settings and other data that the bot stores on your server. Realistically, all of these are settings. this command can be useful when configuring the bot.

The bot will respond to this command with an ephemeral message that contains all settings.

Example:
```
/get_settings
```

### /serversettings

This command allows you to set the general settings for your server, which takes the setting you want to set, and the value you want to set it to, and is only available to the administrator of the server. Right now, there are only two boolean settings listed here: `save_settings_on_leave`, which defaults to False, and `run_welcome_message`, which defaults to True.

`save_settings_on_leave` controls if the bot will safe the data on your server when it leaves it. By default, all settings and other data on your server gets deleted immediately after you kick it form the server, but, in case you wish it to retain its settings for when you can set this setting to true to make that happen.

`run_welcome_message` controls weather or not the bot will run the welcome message in the system channel. This default to true, but can be set to false in case this functionality is not wished.

The bot will respond to this command with an ephemeral confirmation message.

Example:
```
/serversettings save_settings_on_leave true
```

### /welcomesettings
This command is similar to `/serversettings`, but instead manages the settings of the welcome message. The settings that can be set are the following:

`welcome_message` contains the header of the welcome message. This defaults to "Welcome to {server.name}".

`welcome_channel` contains the channel ID it should send the welcome message in. This defaults to the system channel (the channel discord also sends the welcome messages in)

`rules_link` contains the clickable link to the channel that contains the rules of this server, such that the bot can create a link to it for the button. This defaults to the link to the rules channel of Lucifer's Lockup Lobby.

`rules_message` contains the text to display on the button that links to the rules channel.

`roles_link` contains the clickable link to the channel that contains the roles of this server, such that the bot can create a link to it for the button. This defaults to the link to the roles channel of Lucifer's Lockup Lobby.

`roles_message` contains the text to display on the button that links to the roles channel.

`guide_link` contains the clickable link to the channel that contains the guide of this server, such that the bot can create a link to it for the button. This defaults to the link to the guide channel of Lucifer's Lockup Lobby. 

`guide_message` contains the text to display on the button that links to the guide channel.

For the channels and buttons, it is of course possible to change their meaning completely. In effect, the bot offers you three buttons, and you are allowed to do whatever you want with them, the names are just suggestions.

The bot will respond to this command with an ephemeral confirmation message.

Example:
```
/welcomesettings welcome_message hello there!
/welcomesettings rules_link https://discord.com/channels/979520017215393852/979527791148146688
/welcomesettings welcome_channel 979526564284874772
```

