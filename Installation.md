# Before you get into installation

Just warn you real quick, so you won't have to mess up with all the code to nowhere.

1. This tutorial assumes that you have known how to install discox before (not the database part because it's still in development). If you don't know how to do it, check https://github.com/v1rbox/discox/wiki and follow it alongside with this wiki.
2. This tutorial is **different** from discox wiki in anyways. That's why, we recommend you to read it carefully and also combine with discox wiki.

Below are just a quick recap on how you should install this bot.

# How to setup

You will need the python interpreter (I recommend using version 3.10) and poetry (install with `pip install poetry`).

1. Create your own bot in your discord developer portal (discox wiki). After that, copy your token and paste it under the `SLASHCOX_FIELD` in `.env` file (see [configuring-the-bot][#configuring-the-bot] for details)
2. Clone the repository (if you want to contribute create a fork on github and clone that).
3. Run `make init`.
4. Configure the bot (see [configuring-the-bot](#configuring-the-bot)).
5. Run `make run` to start the bot.
6. Set up your database like discox, quick recap: setup mysql (mariadb) (see this for more tutorial https://digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04), then run "CREATE DATABASE slashcox;" in mysql command-line interface to create a SLASHCOX database working on your system. For discox developers: go to the `config.py` file and change the DATABASE constant to `discox` if you want to implement discox data to slashcox. Note that this support isn't complete so it might be have some errors with the discox database itself

# Configuring the bot

To change the settings copy `.env.example` to a new file called `.env` and fill everything in.
For more information of all the fields in .env.example, check the original discox wiki.
