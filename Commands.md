# Default
Fields common for all commands
> ### Enable
> **Type:** boolean  
> **Default:** `true`  
> Enable command
> ***
> ### Request
> **Type:** string  
> **Example:** `online`  
> Command to trigger online command  
> Usage example will be `!online`
> ***
> ### Aliases
> **Type:** string[]  
> **Example:** `["o", "on", "who"]`  
> List of aliases for command  
> Usage example will be `!o` or `!on` ...

# Online
> ### Reply
> **Type:** string  
> **Custom fields:** online, onlineList  
> **Default:** `Online players: {onlineList}`  
> Reply message to send when someone uses command  
> another example: `{online} online players`
> ***
> ### NoPlayers
> **Type:** string  
> **Default:** `No players online`  
> Message to send when there are no players online
> ***
> ### ReplyServerOffline
> **Type:** string  
> **Default:** `Server is offline`  
> Message to send when server is offline