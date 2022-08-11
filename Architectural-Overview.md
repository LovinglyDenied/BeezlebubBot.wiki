The bot has the following main components:
- A database to save settings, limits, tasks and other data
- A library of generic helper functions and classes, to not crowd the cogs with logic.
- A library of models of high-level abstractions that deal with common error response messages automatically when instantiating these abstractions.
- Several "cogs" - These are classes containing the commands and listeners that run in discord.
  - Every cog corresponds with one of the functionalities of the bot
  - Usually, each cog contains only a single command group
  - The rest of this wiki talks about one cog per page
- The main bot and other things that glue the project together.

### Database

The database used is a MongoDB database, as interacted with with the [Ming](https://ming.readthedocs.io/en/latest/userguide.html) Object-Document mapper. All data, including server settings, tasks, limits, and so much more is stored here. The basic architectural idea is that everything that needs to import Ming should be a part of the database package, where all other systems should only import from database instead.


**CODE-NOTE**: You might wonder why this package does not have an `__init__.py`: this is because of the way python and ming work. Ming composes all classes as collections import, meaning that the database connection should have been initialised at that point. This leaves a chicken-or-egg problem that can be solved by simply not having an `__init__.py`, and importing only `connection.initialise` in `main.py`. The better way to solve this, of course, is to have the database be a separate system with a separate main altogether, but I thought that would be excessive for such a small system. However, if you want to do it properly, or find a simpler way to do that, you can respectively go ahead or let me know. :-)

### Utils

These are the helper functions for common actions, like converting a mention string to an ID, or getting the scheduler. The architectural idea is that  Cogs, models and Database import from the utils, where utils doesn't import from them.

### Models

These are the classes that handle the abstractions the bot actually deals with. Most notably, this is the "player" which can contain data from the database, the discord user data, as well as a future connection to the chaster API. One of the most important parts of these models is that they handle their own errors, which is to say that they respond to the application context, or message in the channel, and exit out of the function automatically, if, for example, a user with a given ID cannot be found. Next to these, they also contain regular functions and property methods that make sense to be on this abstraction, like a "get_owner" for a player. In order not to have everything be an async function, these classes work with initialisation scopes, where functions can require the object to have certain scopes, where only the scope initialisation functions (and therefore factory methods) have to be async for responding-to-error reasons. Most notably, this allows for the usage of the `@property` decorator. Architecturally, models can import from everything but cogs, and cogs are the only thing that can import from models.

### Cogs

py-cord works with so-called [cogs](https://docs.pycord.dev/en/master/ext/commands/cogs.html), these are the classes that add commands and listeners (things that get executed when something happens) to the bot, all of them get loaded into the bot in `main.py`, and can be loaded, unloaded, and reloaded with the /cog command, only available to the bot owner. Each cog corresponds to a single functionality of the bot, which usually also means a single command group. Every following wikipage talks about one cog, as it interfaces with all the other systems. The basic architectural idea is that cogs are the only parts that should interact with the discord API (with the exception of errors thrown by the abstract models). Next to the models, these are also the only things that import from discord for anything other than typehints. Nothing imports from cogs. 

### Main Bot

This is the file that binds it all together. This file sets all main variables (like derelict time) to their required setting sets up logging, and instantiates the bot. To keep Ming, Py-chord and python itself happy, the imports to this file are a mess. 

Two variables are read from the environment, the discord login token for the bot and the link (which can include a token) to the MongoDB client. The one thing of note for running the bot yourself, is that there are two lines of code that are commented out in main file:
```
# from dotenv import load_dotenv
# load_dotenv()
```
If you want to run the bot on your system, depending on how it handles environment variables, you might want to uncomment those to properly load them in.