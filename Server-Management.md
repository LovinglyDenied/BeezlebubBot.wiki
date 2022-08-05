The server management extension is of importance if you run a server you want to add the bot to. It contains the commands you need to configure the bot for your server. (With the exception of the role select system, which is its own cog.) It could be split into two pars, one that creates the welcome messages when people join, and one that allows you to manage the general settings, and data collection. It contains one listener, for the welcome message, two listeners that get called when the bot leaves and joins the server, and three commands for management.

### /get settings

This command returns you all the settings and other data that the bot stores on your server. Realistically, all of these are settings. this command can be useful when configuring the bot.

The bot will respond to this command with a message that contains all settings.

Example usage:
```
/get_settings
```