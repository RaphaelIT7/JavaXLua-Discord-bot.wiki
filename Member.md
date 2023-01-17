This page documents all functions in the Member table

# Member.canInteract
#### Member
The Id of the member to check or the table of the member.

---
Whether this Member can interact with the provided Member(kick/ban/etc.)

# Member.canInteractRole
#### Role
The Id of the role to check or the bale of the role.

---
Whether this Member can interact with the provided Role(kick/ban/move/modify/delete/etc.)

# Member.isOwner
Checks whether this member is the owner of its related Guild.

# Member.isPending
Checks whether this member has passed the Guild's Membership Screening requirements.

# Member.isTimedOut
Whether this Member is in time out. 

# Member.isBoosting
Returns whether a member is boosting the guild or not.

# Member.getId
The Id of the Member object.

# Member.getIdLong
The Id of the Member object returned as a Long.

# Member.getGuild
Returns the Guild of the Member.

# Member.getRoles
Returns the Roles of the Member.

Table Structure:
Key = Role Name.
Value = Role Table.

# Member.getColor
The Color of this Member's name in a Guild.

# Member.getColorRaw
The raw RGB value for the color of this member. 

# Member.getNickname
Returns the current nickname of this Member for the parent Guild.

# Member.getAsMention
Retrieve a Mention for this Entity.

# Member.getAvatarId
The Discord Id for this member's per guild avatar image.If the member has not set a per guild avatar, this will return null.

# Member.getAvatarUrl
The URL for the member's per guild avatar image.If the member has not set a per guild avatar, this will return null.

# Member.getActivities
Returns a Table containing all activitys the Member.

# Member.getPermissions
Returns a Table containing all Permissions of the Member.

A list of all Permissions:
* ADMINISTRATOR
* ALL_CHANNEL_PERMISSIONS
* ALL_GUILD_PERMISSIONS
* ALL_PERMISSIONS
* ALL_TEXT_PERMISSIONS
* ALL_VOICE_PERMISSIONS
* BAN_MEMBERS
* CREATE_INSTANT_INVITE
* CREATE_PRIVATE_THREADS
* CREATE_PUBLIC_THREADS
* KICK_MEMBERS
* MANAGE_CHANNEL
* MANAGE_EMOJIS_AND_STICKERS
* MANAGE_ROLES
* MANAGE_SERVER
* MANAGE_THREADS
* MANAGE_WEBHOOKS
* MESSAGE_ADD_REACTION
* MESSAGE_ATTACH_FILE
* MESSAGE_EMBED_LINKS
* MESSAGE_EXT_EMOJI
* MESSAGE_EXT_STICKER
* MESSAGE_HISTORY
* MESSAGE_MANAGE
* MESSAGE_MENTION_EVERYONE
* MESSAGE_SEND
* MESSAGE_SEND_IN_THREADS
* MESSAGE_TTS
* MODERATE_MEMBERS
* NICKNAME_CHANGE
* NICKNAME_MANAGE
* PRIORITY_SPEAKER
* REQUEST_TO_SPEAK
* UNKNOWN
* USE_APPLICATION_COMMANDS
* VIEW_AUDIT_LOGS
* VIEW_CHANNEL
* VIEW_GUILD_INSIGHTS
* VOICE_CONNECT
* VOICE_DEAF_OTHERS
* VOICE_MOVE_OTHERS
* VOICE_MUTE_OTHERS
* VOICE_SPEAK
* VOICE_START_ACTIVITIES
* VOICE_STREAM
* VOICE_USE_VAD

# Member.getOnlineStatus
Returns the Online status of the Member.

A list of all Statuses:
* DO_NOT_DISTURB
* IDLE
* INVISIBLE
* OFFLINE
* ONLINE
* UNKNOWN

# Member.getActiveClients
returns a Table containing all Active clients of the Member.


A list of all Client types:
* DESKTOP
* WEB
* MOBILE
* UNKNOWN

# Member.getEffectiveAvatarUrl
The URL for the member's effective avatar image.If they do not have a per guild avatar set, this will return the URL oftheir effective User Avatar.
