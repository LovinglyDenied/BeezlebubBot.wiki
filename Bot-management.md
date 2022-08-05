The bot has four main components:
- A database to save settings, limits, tasks and other data
- Several "cogs" - These are classes containing the commands and listeners that run in discord.
  - Every cog corresponds with one of the functionalities of the bot
  - The rest of this wiki talks about one cog per page
- A library of large helper functions, to not crowd the cogs with logic (e.g. the function that selects a task for a player)
- The main bot and other things that glue the project together.

### Database

The database used is a MongoDB database, as interacted with with the [Ming](https://ming.readthedocs.io/en/latest/userguide.html) Object-Document mapper. All data, including server settings, tasks, limits, and so much more is stored here. The basic architectural idea is that everything that needs to import Ming should be a part of the database package, where all other systems should only import from database instead.


**CODE-NOTE**: You might wonder why this package does not have an `__init__.py`: this is because of the way python and ming work. Ming composes all classes as collections import, meaning that the database connection should have been initialised at that point. This leaves a chicken-or-egg problem that can be solved by simply not having an `__init__.py`, and importing only `connection.initialise` in `main.py`. The better way to solve this, of course, is to have the database be a separate system altogether, but I thought that would be excessive for such a small system. However, if you want to do it properly, or find a simpler way to do that, you can respectively go ahead or let me know. :-)

### Cogs

py-cord works with so-called [cogs](https://docs.pycord.dev/en/master/ext/commands/cogs.html), these are the classes that add commands and listeners (things that get executed when something happens) to the bot, all of them get loaded into the bot in `main.py`, and can be loaded, unloaded, and reloaded with the /cog command, only available to administrators on the development servers. Each cog corresponds to a single functionality of the bot. Every following wikipage talks about one cog, as it interfaces with all the other systems. The basic architectural idea is that cogs are the only parts that should import from discord  (with the exception of classes imported for typehints). All discord-API-related features should be handled here.

### Utils

These are the helper functions for the more complicated features. This will be things like the system that selects a task for a user, or the system that applies modifiers. The architectural idea is that both Cogs and Database import from the utils, where utils doesn't import from either of them. This is also the place the scheduler is configured, for example

### Main Bot

This is the file that binds it all together. This file sets all main variables (like derelict time) to their required setting sets up logging, and instantiates the bot. To keep Ming, Py-chord and python itself happy, the imports to this file are a mess. 

Two variables are read from the environment, the discord login token for the bot and the link (which can include a token) to the MongoDB client. The one thing of note for running the bot yourself, is that there are two lines of code that are commented out in main file:
```
# from dotenv import load_dotenv
# load_dotenv()
```
If you want to run the bot on your system, depending on how it handles environment variables, you might want to uncomment those to properly load them in.