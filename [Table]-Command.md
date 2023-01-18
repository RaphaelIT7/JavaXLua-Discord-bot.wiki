This page documents all functions contained in the Command(or SlashCommandInteractionEvent) table.

# Cmd.getId
returns the Id of the command as a String.

# Cmd.getIdLong
returns the Id of the command as a Long.

# Cmd.getName
The command name.

# Cmd.getUser
returns the User who executed the command.

# Cmd.getMember
returns the Member who executed the command.

# Cmd.getToken
The interaction token used for responding to an interaction.

# Cmd.getTypeRaw
The raw interaction type.

# Cmd.getUserLocale
Returns the selected language of the user who executed the command.

# Cmd.getTimeCreated
Returns the Time when the Command has been created.

# Cmd.getChannelType
The ChannelType for the channel this interaction came from.

A list of all ChannelTypes.
* CATEGORY
* FORUM
* GROUP
* GUILD_NEWS_THREAD
* GUILD_PRIVATE_THREAD
* GUILD_PUBLIC_THREAD
* NEWS
* PRIVATE
* STAGE
* TEXT
* UNKNOWN
* VOICE

# Cmd.getResponseNumber
The current sequence for this event.

# Cmd.getCommandId
The command id returned as a String.

# Cmd.getCommandType
The Type of command this interaction is for.

# Cmd.getCommandIdLong
The command id returned as a Long.

# Cmd.getCommandString
Gets the display string for this command. 

# Cmd.getFullCommandName
Combination of getName() getSubcommandGroup() and getSubcommandName()
. This will format the command into a path such as mod mute where mod would be the getName() and mute the getSubcommandName().

# Cmd.getSubcommandName
The subcommand name. 

# Cmd.getSubcommandGroup
The subcommand group name. 