# Chat



## chat_broadcast
Send a chat message to all players in a lobby.

**Parameters**

+ `message` _[string]_


## chat_whisper
Send a chat message to a specific player.

Only the host can use this method.

**Parameters**

+ `peer_id` _[string]_ Cannot be the id of the host.
+ `message` _[string]_