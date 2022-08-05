The server management extension is of importance if you run a server you want to add the bot to. It contains the commands you need to configure the bot for your server. (With the exception of the role select system, which is its own cog.) It could be split into two pars, one that creates the welcome messages when people join, and one that allows you to manage the general settings, and data collection. It contains one listener, for the welcome message, two listeners that get called when the bot leaves and joins the server, and three commands for management.

### /get settings

This command returns you all the settings and other data that the bot stores on your server. Realistically, all of these are settings. this command can be useful when configuring the bot.

The bot will respond to this command with an ephemeral message that contains all settings.

Example:
```
/get_settings
```

### /serversettings

This command allows you to set the general settings for your server, which takes the setting you want to set, and the value you want to set it to. Right now, there are only two boolean settings listed here: `save_settings_on_leave`, which defaults to False, and `run_welcome_message`, which defaults to True.

`save_settings_on_leave` controls if the bot will safe the data on your server when it leaves it. By default, all settings and other data on your server gets deleted immediately after you kick it form the server, but, in case you wish it to retain its settings for when you can set this setting to true to make that happen.

`run_welcome_message` controls weather or not the bot will run the welcome message in the system channel. This default to true, but can be set to false in case this functionality is not wished.

The bot will respond to this command with an ephemeral confirmation message.

Example:
```
/serversettings save_settings_on_leave true
```

### /welcomesettings
This command is similar to `/serversettings`, but instead manages the settings of the welcome message. The settings that can be set are the following:

`welcome_message`:  
