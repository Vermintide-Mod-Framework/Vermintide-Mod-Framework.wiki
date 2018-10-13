# Chat

This module provides functions to send chat notifications to _other_ players.

Recipients do not need VMF to display the messages.

If you want to…

+ Show a message to the local player, use [`VMFMod:echo`](modules/logging.md#VMFModecho).
+ Do general purpose logging, see [Logging](modules/logging.md).
+ Send a chat message _as_ the local player:
    ```lua
    -- Vermintide 1
    Managers.chat:send_chat_message(1, "Hello everyone!")
    -- Vermintide 2
    Managers.chat:send_chat_message(1, 1, "Hello everyone!")
    ```

<!--========================================================================-->
## Functions

<!--========================================================================-->
### `VMFMod:chat_broadcast`
Send a chat message to all players in a lobby.

**Parameters**

+ `message` _[string]_ Chat message.


<!--========================================================================-->
### `VMFMod:chat_whisper`
Send a chat message to a specific player.

Only the host can use this method, and they can only whisper to other players.

**Parameters**

+ `peer_id` _[string]_ Opaque peer id. Cannot be the id of the host.
+ `message` _[string]_ Chat message.
