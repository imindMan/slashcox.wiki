# Adding a command

If you want to add a command to this bot, you can basically do the same thing like discox. There's a little bit different.

First of all, create your file, let's call it "ping.py" (you can add a folder or anything, but it must have at least a file). From this file add this code

```python
# bot/commands/ping.py
from bot.base import BaseCommand


class cmd(BaseCommand):
    name = "helloworld"
    description = "Print hello world"


    async def execute(self, interaction, option: str):
        embed = Embed(title="Hello world")
        if option == "extra":
            embed.set_footer("Extra note")

        await interaction.response.send_message("Hello world")
```

A little bit of slashing commands vibe here. If you compare it to discox, you'll see a little bit different from the discox one.

1. The extended class that the cmd class will extend is `BaseCommand`, not `Command`
2. The execute function will get the interaction parameter instead of message (because it's slashing)
3. Arguments implementation is in the execute function directly, no need `usage` specified

For command implementation inside a folder: you don't have to specify a category in the `category.py` file anymore. That stuff's automatic

# Adding an event

Basically the same. You just need to add a file in bot/events (or anything) and then apply this kinda code.

```python
from bot.base import BaseEvent


class Event(BaseEvent):
    name = "on_message"

    async def execute(self, interaction):
        pass

```

I don't think I'll need to explain that. But the name attribute is always an existing event name in discord.py (read here https://discordpy.readthedocs.io/en/stable/api.html#discord-api-events)

# Implement database

Basically the same as discox
