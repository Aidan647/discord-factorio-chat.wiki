# Settings
> ### GuildId
> **Type:** string  
> Discord guild ID  
> Example: `684508139646877708`  
> ***
> ### ChannelId
> **Type:** string  
> Discord channel id in discord server  
> Example: `690218013865017361`
> ***
> ### RconAddress
> **Type:** string  
> Rcon address:port  
> Example: `localhost:65535`
> ***
> ### LogPath
> **Type:** string  
> Path to the server log file using --console-log argument  
> Example: `E:/Factorio/log.txt`

# DiscordMessageFormat
**Type:** string  
**Custom fields:** user, message  
**Default:** `**{user}:** {message}`  
how message is sent to Discord  
***
# FactorioMessageFormat
**Type:** string  
**Custom fields:** user, message  
**Default:** `[{user}]: {message}`  
how message is sent to Factorio

# Chat
> ### ResolveItems
> **Type:** boolean  
> **Default:** `true`  
> Resolve items to human readable form

# Players
> ### VerifyInterval
> **Type:** number  
> **Default:** `60`  
> Interval time in seconds to sync online players to verify count  
> 0 to disable

# JoinLeave
> ### Enable
> **Type:** boolean  
> **Default:** `true`  
> Enable join/leave messages
> ***
> ### JoinMessage
> **Type:** string  
> **Custom fields:** user  
> **Default:** `{user} joined the server`  
> Message sent to Discord when user joins the server
> ***
> ### LeaveMessage
> **Type:** string  
> **Custom fields:** user  
> **Default:** `{user} left the server`  
> Message sent to Discord when user leaves the server

# ServerStatus
> ### Enable
> **Type:** boolean  
> **Default:** `true`  
> Send Server status messages to Discord
> ### Started
> **Type:** string  
> **Default:** `Server started`
> ### Stopped
> **Type:** string  
> **Default:** `Server stopped`

# Errors
> ### ErrorServerNotRunning
> **Type:** string  
> **Default:** `Server is not running! Your message will not be sent to the server.`  
> Error reply to message when the server is not running
> ***
> ### ErrorDelivering
> **Type:** string  
> **Default:** `Could not send message to server!`  
> Error reply to message when unknown error occurs
> ***
> ### DeleteTimeout
> **Type:** number  
> **Default:** `15`  
> Auto delete replied error messages in seconds  
> 0 to disable

# Bot
> ### AllowOtherBots
> **Type:** boolean  
> **Default:** `false`  
> Allow messages and commands from other bots

# Commands
> ### Enable
> **Type:** boolean  
> **Default:** `true`  
> Enable commands
> ***
> ### Prefix
> **Type:** string  
> **Default:** `!`  
> Command prefix
> ***
> ### _Other fields_
> See [Commands](https://github.com/Aidan647/discord-factorio-chat/wiki/Commands)

# Welcome
> ### InGame
> **Type:** boolean  
> **Default:** `true`  
> InGame welcome new players
> ***
> ### InGameMessage
> **Type:** string  
> **Custom fields:** user  
> **Default:** `Welcome to the server {user}!`  
> Welcome message to be sent in game
> ***
> ### Discord
> **Type:** boolean  
> **Default:** `true`  
> Welcome new players in Discord
> ***
> ### DiscordMessage
> **Type:** string  
> **Custom fields:** user  
> **Default:** `**{user}** joined the server for the first time!`  
> Welcome message to be sent in discord instead of [JoinMessage](#joinmessage)

# Other
> ### Kick
> **Type:** boolean  
> **Default:** `true`
> ***
> ### KickMessage
> **Type:** string  
> **Custom fields:** user, actionAuthor, reason  
> **Default:** `**{user}** was kicked by **{actionAuthor}**. Reason: **{reason}**.`  
> Message sent to Discord when user is kicked
> ***
> ### Ban
> **Type:** boolean  
> **Default:** `true`
> ***
> ### BanMessage
> **Type:** string  
> **Custom fields:** user, actionAuthor, reason  
> **Default:** `**{user}** was banned by **{actionAuthor}**. Reason: **{reason}**.`  
> Message sent to Discord when user is banned
> ***
> ### Unban
> **Type:** boolean  
> **Default:** `true`
> ***
> ### UnbanMessage
> **Type:** string  
> **Custom fields:** user, actionAuthor  
> **Default:** `**{user}** was unbanned by **{actionAuthor}**.`  
> Message sent to Discord when user is unbanned
> ***
> ### Promote
> **Type:** boolean  
> **Default:** `true`
> ***
> ### PromoteMessage
> **Type:** string  
> **Custom fields:** user, actionAuthor, role  
> **Default:** `**{user}** was promoted to {role} by **{actionAuthor}**.`  
> Message sent to Discord when user is promoted
> ***
> ### Demote
> **Type:** boolean  
> **Default:** `true`
> ***
> ### DemoteMessage
> **Type:** string  
> **Custom fields:** user, actionAuthor, role  
> **Default:** `**{user}** was demoted from {role} by **{actionAuthor}**.`