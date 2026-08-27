# Features

Bots created with BotBot have a few features that are supported out-of-the-box.

Bots created with @BotBot will automatically respond to the following [standard Botrulez commands](https://github.com/jedevc/botrulez/blob/master/README.md#standard-commands), unless their responses are overridden by creating a [[statement|Syntax]] that responds to these commands with a different response.

- `!ping`
- `!ping @BotName`
- `!help`
- `!help @BotName`
- `!uptime @BotName`

Bots created with BotBot are forced to respond to the following commands in a specific way.
- `!pause @BotName`: Puts the bot into an inactive state where it does not respond to triggers until the `!restore @BotName` command is used.
- `!restore @BotName`: Puts the bot back into an active state after the `!pause @BotName` command has been used.
- `!kill @BotName`: Deletes the bot.

# Restrictions

Bots can become spammy, either intentionally or unintentionally, and end up hindering conversation in Euphoria. To prevent this, bots created with BotBot have certain restrictions.
- Bots may not interact with @BotBot.
- Bots may not send the `!ping` command.
- Bots may not `!restore`, `!pause`, or `!kill` other bots. <sup>(As of the current version, this can be bypassed using the [!to](https://github.com/ArkaneMoose/BotBot/wiki/Responses#inter-bot-communication) command)</sup>
- Bots that are triggered more than 10 times in 5 seconds are automatically paused.