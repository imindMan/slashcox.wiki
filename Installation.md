# Before you get into installation
Just warn you real quick, so you won't have to mess up with all the code to nowhere.

1. This tutorial assumes that you have known how to install discox before (not the database part because it's still in development). If you don't know how to do it, check https://github.com/v1rbox/discox/wiki and follow it alongside with this wiki.
2. This tutorial is **different** from discox wiki in anyways. That's why, we recommend you to read it carefully and also combine with discox wiki.

Below are just a quick recap on how you should install this bot.

# How to setup
You will need the python interpreter (I recommend using version 3.10) and poetry (install with `pip install poetry`).
1. Clone the repository (if you want to contribute create a fork on github and clone that).
2. Run `make init`.
3. Configure the bot (see [configuring-the-bot](#configuring-the-bot)).
4. Run `make run` to start the bot.

# Configuring the bot
To change the settings copy `.env.example` to a new file called `.env` and fill everything in.
For more information of all the fields in .env.example, check the original wiki.
