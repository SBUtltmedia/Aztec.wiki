Aztec.twee is worked on by Elizabeth and Ashley

# Data
## $users
The individual data of each player is stored in the ``$users`` object, with their role as the key
* lastSeen: The last time the user was online
* stats: The strength, wisdom and intelligence of the user, used for game checks
* passage: The name of the Twine passage the player is on
* userId: The user's discord Id, used to link to their profile
* character: The official name of the role the user is playing as, includes special characters.
* isLeader: True or false to determine if user was voted as leader
* choices: An object containing the choices a user has made throughout the game 
* username: An user's discord username
* faction: The faction the user belongs to (aztecs, tlaxs, spaniards)

# Macros
Discord contains macros that act as functions

## Discord ``_name``
Sends a message to discord channel ``_name``


