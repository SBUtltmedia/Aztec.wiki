Twine does not support multiplayer by default. Theyr is an addon that allows multiple players to sync up their game states.

# Webstack.js
Contains code for syncing up users' gamestates together

# Client.js
Contains code intended to run in tandem with the webpage produced by Twine

## Proxy
A proxy is used to detect every time a user makes a change to their game state. It will then send out a message to all other players alerting them of the change.

### Set Up
Upon Twine initalizing in the initTwine() section of ``Aztec.twee``, Sugarcube.state.varibles is replaced with a proxy of itself. This makes it so that whenever a varibale is Sugarcube.State.varibles is changed, the coed in ``createHandler()`` is run instead of just setting or getting the variable.

### createHandler()
This function is used to create the proxy the system is based on. 
* Set: Whenever a variable is set, it's full path will be found. This path will be used to post a message to other users about the update.
* Get: Will return part of its path for set's use

### TheyrException
``<<TheyrException _varName>>`` is a macro used to set a varibale as a TheyrException. This means that even if a user modfies the given variable, it will not be transmitted to other users. Use this for sensitive data.

## init()
Produces the blur effect at the start of the game

## changeStats()
Used to create stat setting widgets

# LoginDiscord/Index.js
Creates an instance of ``Webstack.js`` and starts hosting

## Heroku
Starts running index.js, uses environment variables and saves game state on github

## Local
Starts running index.js, uses config.json as environment variables, and saves game state on ``loginDiscord/testVars.json``
