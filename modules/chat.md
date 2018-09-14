# Chat

VMF provides two functions to interact with

Two functions are provided to send chat messages to other players. In order to process chat commands, see the [commands](modules/commands.md) section.


<!--========================================================================-->
## `VMFMod:chat_broadcast`
Send a chat message to all players in a lobby.

**Parameters**

+ `message` _[string]_ Chat message.


<!--========================================================================-->
## `VMFMod:chat_whisper`
Send a chat message to a specific player.

Only the host can use this method, and they can only whisper to other players.

**Parameters**

+ `peer_id` _[string]_ Opaque peer id. Cannot be the id of the host.
+ `message` _[string]_ Chat message.