Welcome to the slashcox wiki!

Here, you can find most of the good stuff for tutorial how to use this bot to develop/contribute to this project. This wiki is fit for everyone!

# How to setup
You will need the python interpreter (I recommend using version 3.10) and poetry (install with `pip install poetry`).
1. Clone the repository (if you want to contribute create a fork on github and clone that).
2. Run `make init`.
3. Configure the bot (see [configuring-the-bot](#configuring-the-bot)).
4. Run `make run to start the bot`.

# Configuring the bot
To change the settings copy `.env.example` to a new file called `.env` and fill everything in.
Below are all the fields:
```
SLASHCOX_TOKEN=
```
This is the discord token of your bot.