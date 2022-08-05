The Role Select extension contains one command and one listener. The listener listens to all reactions that are being added, the command allows the server administrator to set the role channel ID.

Unlike all other things in the bot, configuring the role select does not require navigating a maze of commands, instead, it requires some setup on the server side. First, set up the role channel ID with `/role_channel` (get the ID by turning developer mode on and right-clicking it.) Secondly, configure the channel such that members are not allowed to add reactions to messages in it. This will make them able only to react with roles that actually do something. Then, you can go ahead and add the messages to react to to the channel (beware, if you have more than 10 messages in the channel, the bot will only see the bottom 10.) Then, you have to add the emoji and the roles you want to link to each other to the server. Currently, this is done to only allow for custom emoji, where the name of the emoji is the same as the name of the role. There are four exceptions to this, the red, purple, blue, and green heart default emoji, which retrospectively correspond to the roles "she/her" "they/them" "he/him" and "safe". More customisation could be added if server owners request it. Once all this is done, you can simply add the emoji to the messages in the way you want to have them. The bot will automatically remove your reactions and add its own.

### /role_channel
This is the command that is used to configure the role-select channel.

The bot will respond to this command with an ephemeral message containing a confirmation. 

Example:
```
/role_channel 999107304437854248
```