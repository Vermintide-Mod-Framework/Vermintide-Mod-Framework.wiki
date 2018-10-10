# Chat

This module provides functions to send chat messages to _other_ players.


To show messages to the local player or for general purpose logging, see the [Logging](modules/logging.md) module.

Other players need not have the mod installed to receive the messages.

If you just want to send a chat message as the current player:

```lua
Managers.chat:send_chat_message(1, "Hello everyone!")
--> Cousin Okri: Hello everyone!
```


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
