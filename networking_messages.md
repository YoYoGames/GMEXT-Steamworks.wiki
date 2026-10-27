<a id="top"></a>

# **Networking Messages**

> **Steamworks Interface**: [ISteamNetworkingMessages](https://partner.steamgames.com/doc/api/ISteamnetworkingMessages)

The Networking Messages module of the Steamworks extension is intended to make it easy to port non-connection-oriented code to take advantage of P2P connectivity and [Steam Datagram Relay](https://partner.steamgames.com/doc/features/multiplayer/steamdatagramrelay).

While the [Networking Sockets](networking_sockets) module is connection-oriented (like TCP), meaning you need to listen and connect, and then you send messages using a connection handle. [Networking Messages](networking_messages), on the other hand, is more like UDP, in that you can just send messages to arbitrary peers at any time. The underlying connections are established implicitly.

See: [Steam Networking](https://partner.steamgames.com/doc/features/multiplayer/networking)

## General

The following are general functions for working with messages:

* [steam_net_messages_register_callbacks](networking_messages#steam_net_messages_register_callbacks)
* [steam_net_messages_unregister_callbacks](networking_messages#steam_net_messages_unregister_callbacks)
* [steam_net_messages_get_last_size](networking_messages#steam_net_messages_get_last_size)
* [steam_net_messages_get_last_steam_id](networking_messages#steam_net_messages_get_last_steam_id)

## Sending and receiving messages

The following functions are used for sending and receiving:

* [steam_net_messages_send](networking_messages#steam_net_messages_send)
* [steam_net_messages_receive_on_channel](networking_messages#steam_net_messages_receive_on_channel)

## Managing sessions with peers

The following functions are used for managing sessions:

* [steam_net_messages_accept_session](networking_messages#steam_net_messages_accept_session)
* [steam_net_messages_close_session](networking_messages#steam_net_messages_close_session)
* [steam_net_messages_close_channel](networking_messages#steam_net_messages_close_channel)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_messages_register_callbacks

> **Steamworks Function**: N / A

This function registers the internal Steam Networking Messages callback handler. It should be called once after Steam initialisation.

A call to this function is required to receive async events of type:

* `steam_net_message_on_session_request`
* `steam_net_message_on_session_failed`

Networking Messages establishes its underlying connections implicitly. Those connections can also emit `steam_net_message_on_state_change` events through the extension's shared Networking Sockets connection-status callback. That callback is separate from the callbacks registered by this function.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_net_messages_register_callbacks()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when a remote host is sending us a message, and we do not already have a session with them.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_net_message_on_session_request"`|
|steamid|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user's Steam ID|
|identity_string|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identity string|
|identity_type|[steam_net_identity_type](networking_sockets#steam_net_identity_type)|The type of identity|
|ip|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|IP address including the port number|
|is_local_host|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this identity is localhost|
|fake_ip_type|[steam_net_fake_ip_type](networking_sockets#steam_net_fake_ip_type)|The fake IP type|

<br>

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when we fail to establish a connection, or we detect that communications have been disrupted in an unusual way.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_net_message_on_session_failed"`|
|steamid|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user's Steam ID|
|state|[steam_net_connection_state](networking_sockets#steam_net_connection_state)|The high level state of the connection|
|end_reason|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The basic cause of the connection termination or problem (one of [ESteamNetConnectionEnd](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetConnectionEnd))|
|flags|[steam_net_send_flag](networking_sockets#steam_net_send_flag)|The send flags|
|user_data|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Arbitrary user data set by the local application code|
|listen_socket|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle to listen socket this was connected on (0 indicates invalid)|
|remote_pop|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|What data center is the remote host in?  (0 if we don't know.)|
|relay_pop|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|What relay are we using to communicate with the remote host? (0 if not applicable.)|
|remote_identity|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Who is on the other end?  Depending on the connection type and phase of the connection, we might not know|
|remote_addr|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Remote address. Might be all 0's if we don't know it, or if this is N/A. (E.g. Basically everything except direct UDP connection.)|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Debug description. This includes the connection handle, connection type (and peer information), and the app name. This string is used in various internal logging messages.|
|debug|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Human-readable, but non-localized explanation for connection termination or problem.  This is intended for debugging / diagnostic purposes only, not to display to users. It might have some details specific to the issue.|

<br>

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered whenever a connection established implicitly by Networking Messages is created, destroyed, or changes state. It is emitted by the extension's shared Networking Sockets connection-status callback.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_net_message_on_state_change"`|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|
|state|[steam_net_connection_state](networking_sockets#steam_net_connection_state)|The current state|
|old_state|[steam_net_connection_state](networking_sockets#steam_net_connection_state)|The previous state|
|end_reason|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The end reason (one of [ESteamNetConnectionEnd](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetConnectionEnd))|
|debug|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A debug message|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_messages_unregister_callbacks

> **Steamworks Function**: N / A

This function unregisters and deletes the callback handler created earlier. Call this when unloading or shutting down networking.

<br>

**Syntax:**

> ```gml
> steam_net_messages_unregister_callbacks()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_messages_send

> **Steamworks Function**: [ISteamnetworkingMessages::SendMessageToUser](https://partner.steamgames.com/doc/api/ISteamnetworkingMessages#SendMessageToUser)

This function sends a message to a specific Steam user on a given channel.

<br>

**Syntax:**

> ```gml
> steam_net_messages_send(steamid64, channel, buffer, size, send_flags)
> ```

|Argument|Type|Description|
|----|----|----|
|steamid64|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The remote user's SteamID64|
|channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The local channel number|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer containing the data|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to send|
|send_flags|[steam_net_send_flag](networking_sockets#steam_net_send_flag)|The send flags to use|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

-1 on error, positive values indicate a Steam [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) code

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_messages_accept_session

> **Steamworks Function**: [ISteamNetworkingMessages::AcceptSessionWithUser](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#AcceptSessionWithUser)

This function accepts a pending message session request from a user.

<br>

**Syntax:**

> ```gml
> steam_net_messages_accept_session(steamid64)
> ```

|Argument|Type|Description|
|----|----|----|
|steamid64|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The remote user's SteamID64|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_messages_close_session

> **Steamworks Function**: [ISteamNetworkingMessages::CloseSessionWithUser](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#CloseSessionWithUser)

This function closes any active message session with this user.

<br>

**Syntax:**

> ```gml
> steam_net_messages_close_session(steamid64)
> ```

|Argument|Type|Description|
|----|----|----|
|steamid64|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The remote user's SteamID64|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_messages_close_channel

> **Steamworks Function**: [ISteamNetworkingMessages::CloseChannelWithUser](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#CloseChannelWithUser)

This function closes a specific channel for messaging with that user.

<br>

**Syntax:**

> ```gml
> steam_net_messages_close_channel(steamid64)
> ```

|Argument|Type|Description|
|----|----|----|
|steamid64|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The remote user's SteamID64|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_messages_receive_on_channel

> **Steamworks Function**: [ISteamNetworkingMessages::ReceiveMessagesOnChannel](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#ReceiveMessagesOnChannel)

This function receives at most one message from the specified channel. Also records metadata for "last message" helpers.

The function returns one of the following:

* -1 on error (buffer not found or couldn't write to buffer)
* greater than or equal to 0 - The number of bytes copied

<br>

**Syntax:**

> ```gml
> steam_net_messages_receive_on_channel(channel, buffer, max_size)
> ```

|Argument|Type|Description|
|----|----|----|
|channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel number|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer to write the data into|
|max_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum allowed number of bytes to write|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_messages_get_last_size

> **Steamworks Function**: N / A

This function returns the FULL size of the last received message (even if it was truncated when written into a buffer).

<br>

**Syntax:**

> ```gml
> steam_net_messages_get_last_size()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_messages_get_last_steam_id

> **Steamworks Function**: N / A

This function returns the SteamID64 of the sender of the last received message, or 0 if the identity was not a SteamID.

<br>

**Syntax:**

> ```gml
> steam_net_messages_get_last_steam_id()
> ```

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---
