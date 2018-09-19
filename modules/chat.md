# Chat

This module provides functions to send chat messages.


> If you want For logging features, see [logging](modules/logging.md).

> To define custom chat commands, check out the [commands](modules/commands.md) module.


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