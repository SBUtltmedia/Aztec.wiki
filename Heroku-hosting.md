# Heroku
The  project is hosted on Heroku

## Environment variables
listed in heroku and config variables, these are needed to set up meta information
* ``clientId``: The discord server id
* ``clientSecret``: The discord server secret taken from discord dev mode
* ``discordChannelNames``: Any var names listed here are noted to be  a discord channel name
    * ``_discordChannelName``: the link to a discord channel's chat webhook
* ``fileName``: The name of the project
* ``port``: What port the project will run on rwhen testing locally
* ``twinePath``: Link to the twine html
* ``githubToken``: The github auth token
* ``githubUser``: The github username
* ``githubRepo``: Name of github repo
* ``appIndex``: which instance of project

## Local Hosting
If running the project locally, instead of looking through environment variables, the project will instead use config.json instead.

# SyncToHeroku.js
Uploads any changes to the code to the Heroku host.
1. login to Heroku using heroku login in the terminal
2. Use the command node SyncToHeroku.js
    2a. Optional parameteras, a b to determine which instance of discord to setup

## Updating html file
Heroku will display the Aztec.html file you give it. To make sure the file is up to date, make sure you run npm start, then save the Aztec.twee file and confirm you receive the message: ``Aztec.twee was changed``.

extra params:
- `n``: the name of the Heroku app

Run as: ``node SyncToHeroku.js Aztec 4 4``

# Github
The Github project branch main stores backup game states everytime the game is closed. 

Uses github REST Api to push to main to update game state