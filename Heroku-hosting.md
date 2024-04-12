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
If running the project locally, instead of looking through environment variables, the proejc will instead use config/json instead.

# SyncToHeroku.js
Uploads any changes to the code to the Heroku host.

extra params:
- `n``: the name of the Heroku app

Run as: ``node SyncToHeroku.js Aztec 4 4``

# Github
The Github project branch main stores backup game states everytime the game is closed. 

Uses github REST Api to push to main to update game state