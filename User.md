This Page documents all functions contained in the User table.

# User.isBot
Returns whether or not the given user is a Bot-Account.

# User.isSystem
Returns whether or not the given user is a System account, which includes the urgent message accountand the community updates bot.

# User.getId
returns the User Id.

# User.getName
returns the Usernam of the given User.

# User.getAsTag
returns the "tag" of the User.

# User.getAsMention
returns a mention for the User.

# User.getFlags
returns a table containing all flags of the user.

A list of all Flags:
* ACTIVE_DEVELOPER
* BOT_HTTP_INTERACTIONS
* BUG_HUNTER_LEVEL_1
* BUG_HUNTER_LEVEL_2
* CERTIFIED_MODERATOR
* EARLY_SUPPORTER
* HYPESQUAD
* HYPESQUAD_BALANCE
* HYPESQUAD_BRAVERY
* HYPESQUAD_BRILLIANCE
* PARTNER
* STAFF
* TEAM_USER
* UNKNOWN
* VERIFIED_BOT
* VIERIFED_DEVELOPER

# User.getFlagsRaw
Returns the bitmask representation of the UserFlags of the User.

# User.getTimeCreated
returns a table containing the date then the user was created.

Table structure:
| KEYs       |
| ---------- |
| year       |
| month      |
| day        |
| hour       |
| minute     |
| second     |
| milisecond |

# User.getDiscriminator
The discriminator of the [User]. Used to differentiate between users with the same usernames.  
This only contains the 4 digits after the username and the #.

# User.getAvatarId
The Discord ID for this user's avatar image.If the user has not set an image, this will return null.

# User.getAvatarUrl
The URL for the user's avatar image.If the user has not set an image, this will return null.

# User.getDefaultAvatarId
The Discord ID for this user's default avatar image.

# User.getDefaultAvatarUrl
The URL for the user's default avatar image.

# User.getEffectiveAvatarUrl
The URL for the user's avatar image.If they do not have an avatar set, this will return the URL of theirdefault avatar