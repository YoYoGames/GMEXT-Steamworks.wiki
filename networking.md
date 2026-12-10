<a id="top"></a>

# **Networking**

> **Steamworks Interfaces**: [ISteamNetworking](https://partner.steamgames.com/doc/api/ISteamNetworking), [ISteamNetworkingMessages](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages), [ISteamNetworkingSockets](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets)

This module contains networking functions for making connections and sending data between clients, traversing NATs when possible.

> [!NOTE]
>
>  The [ISteamNetworking](https://partner.steamgames.com/doc/api/ISteamNetworking) API is deprecated. This module groups the functionality of the [ISteamNetworkingMessages](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages) and [ISteamNetworkingSockets](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets). See the [Steam Networking](https://partner.steamgames.com/doc/features/multiplayer/networking) overview for more information.

## Networking Messages

These are the functions available when using the Messages module:

* [steam_networking_messages_set_callback_session_request](networking#steam_networking_messages_set_callback_session_request)
* [steam_networking_messages_clear_callback_session_request](networking#steam_networking_messages_clear_callback_session_request)
* [steam_networking_messages_set_callback_session_failed](networking#steam_networking_messages_set_callback_session_failed)
* [steam_networking_messages_clear_callback_session_failed](networking#steam_networking_messages_clear_callback_session_failed)
* [steam_networking_messages_send_message_to_user](networking#steam_networking_messages_send_message_to_user)
* [steam_networking_messages_receive_messages_on_channel](networking#steam_networking_messages_receive_messages_on_channel)
* [steam_networking_messages_receive_message_on_channel](networking#steam_networking_messages_receive_message_on_channel)
* [steam_networking_messages_discard_held_message](networking#steam_networking_messages_discard_held_message)
* [steam_networking_messages_get_last_message_steam_id](networking#steam_networking_messages_get_last_message_steam_id)
* [steam_networking_messages_get_last_message_size](networking#steam_networking_messages_get_last_message_size)
* [steam_networking_messages_accept_session_with_user](networking#steam_networking_messages_accept_session_with_user)
* [steam_networking_messages_close_session_with_user](networking#steam_networking_messages_close_session_with_user)
* [steam_networking_messages_close_channel_with_user](networking#steam_networking_messages_close_channel_with_user)

## Networking Sockets

These are the functions available when using the Sockets module:

* [steam_networking_sockets_set_callback_connection_status_changed](networking#steam_networking_sockets_set_callback_connection_status_changed)
* [steam_networking_sockets_clear_callback_connection_status_changed](networking#steam_networking_sockets_clear_callback_connection_status_changed)
* [steam_networking_sockets_create_listen_socket_ip](networking#steam_networking_sockets_create_listen_socket_ip)
* [steam_networking_sockets_close_listen_socket](networking#steam_networking_sockets_close_listen_socket)
* [steam_networking_sockets_connect_by_ip_address](networking#steam_networking_sockets_connect_by_ip_address)
* [steam_networking_sockets_accept_connection](networking#steam_networking_sockets_accept_connection)
* [steam_networking_sockets_close_connection](networking#steam_networking_sockets_close_connection)
* [steam_networking_sockets_set_connection_user_data](networking#steam_networking_sockets_set_connection_user_data)
* [steam_networking_sockets_get_connection_user_data](networking#steam_networking_sockets_get_connection_user_data)
* [steam_networking_sockets_set_connection_name](networking#steam_networking_sockets_set_connection_name)
* [steam_networking_sockets_get_connection_name](networking#steam_networking_sockets_get_connection_name)
* [steam_networking_sockets_send_message_to_connection](networking#steam_networking_sockets_send_message_to_connection)
* [steam_networking_sockets_send_messages](networking#steam_networking_sockets_send_messages)
* [steam_networking_sockets_configure_connection_lanes](networking#steam_networking_sockets_configure_connection_lanes)
* [steam_networking_sockets_get_connection_real_time_status](networking#steam_networking_sockets_get_connection_real_time_status)
* [steam_networking_sockets_flush_messages_on_connection](networking#steam_networking_sockets_flush_messages_on_connection)
* [steam_networking_sockets_receive_messages_on_connection](networking#steam_networking_sockets_receive_messages_on_connection)
* [steam_networking_sockets_get_connection_info](networking#steam_networking_sockets_get_connection_info)
* [steam_networking_sockets_get_detailed_connection_status](networking#steam_networking_sockets_get_detailed_connection_status)
* [steam_networking_sockets_run_callbacks](networking#steam_networking_sockets_run_callbacks)
* [steam_networking_sockets_create_socket_pair](networking#steam_networking_sockets_create_socket_pair)
* [steam_networking_sockets_create_listen_socket_p2p](networking#steam_networking_sockets_create_listen_socket_p2p)
* [steam_networking_sockets_connect_p2p](networking#steam_networking_sockets_connect_p2p)
* [steam_networking_sockets_init_authentication](networking#steam_networking_sockets_init_authentication)
* [steam_networking_sockets_get_authentication_status](networking#steam_networking_sockets_get_authentication_status)
* [steam_networking_sockets_get_identity](networking#steam_networking_sockets_get_identity)
* [steam_networking_sockets_get_listen_socket_address](networking#steam_networking_sockets_get_listen_socket_address)
* [steam_networking_sockets_create_poll_group](networking#steam_networking_sockets_create_poll_group)
* [steam_networking_sockets_destroy_poll_group](networking#steam_networking_sockets_destroy_poll_group)
* [steam_networking_sockets_set_connection_poll_group](networking#steam_networking_sockets_set_connection_poll_group)
* [steam_networking_sockets_receive_messages_on_poll_group](networking#steam_networking_sockets_receive_messages_on_poll_group)

## Constants

These are the constants and enums of the Networking module:

* [SteamNetworkingAvailability](networking#steamnetworkingavailability)
* [SteamNetworkingIdentityType](networking#steamnetworkingidentitytype)
* [SteamNetworkingConnectionEnd](networking#steamnetworkingconnectionend)
* [SteamNetworkingConnectionState](networking#steamnetworkingconnectionstate)
* [SteamNetworkingSendFlags](networking#steamnetworkingsendflags)
* [SteamNetworkingConfigValue](networking#steamnetworkingconfigvalue)
* [SteamNetworkingConnectionInfoFlags](networking#steamnetworkingconnectioninfoflags)

## Structs

These are the structs of the Networking module:

* [SteamNetworkingMessagesSessionRequest](networking#steamnetworkingmessagessessionrequest)
* [SteamNetworkingMessagesSessionFailed](networking#steamnetworkingmessagessessionfailed)
* [SteamNetworkingMessage](networking#steamnetworkingmessage)
* [SteamNetworkingSocketsConnectionInfo](networking#steamnetworkingsocketsconnectioninfo)
* [SteamNetworkingAuthenticationStatus](networking#steamnetworkingauthenticationstatus)
* [SteamNetworkingIdentity](networking#steamnetworkingidentity)
* [SteamNetworkingSendResult](networking#steamnetworkingsendresult)
* [SteamNetworkingRealTimeLaneStatus](networking#steamnetworkingrealtimelanestatus)
* [SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged)
* [SteamNetworkingRealTimeStatus](networking#steamnetworkingrealtimestatus)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_set_callback_session_request

> **Steamworks Function**: N / A

This function sets the function to be called when a remote host sends a message and no session with that host exists yet.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_networking_messages_set_callback_session_request(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a session request event occurs.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamNetworkingMessages::SteamNetworkingMessagesSessionRequest_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionRequest_t)

Called when a remote host sends a message and no session with that host exists yet.

|Key|Type|Description|
|----|----|----|
|result|[SteamNetworkingMessagesSessionRequest](networking#steamnetworkingmessagessessionrequest)|The details of the session request.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_clear_callback_session_request

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_networking_messages_set_callback_session_request](networking#steam_networking_messages_set_callback_session_request).

<br>

**Syntax:**

> ```gml
> steam_networking_messages_clear_callback_session_request()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_set_callback_session_failed

> **Steamworks Function**: N / A

This function sets the function to be called when a connection could not be established, or an existing session was disrupted in an unusual way. There is no notification when a peer proactively closes the session. ("Closed by peer" is not a concept of UDP-style communications, and ISteamNetworkingMessages is primarily intended to make porting UDP code easy.)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_networking_messages_set_callback_session_failed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a session failed event occurs.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamNetworkingMessages::SteamNetworkingMessagesSessionFailed_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionFailed_t)

Called when a connection could not be established, or an existing session was disrupted in an unusual way.

|Key|Type|Description|
|----|----|----|
|result|[SteamNetworkingMessagesSessionFailed](networking#steamnetworkingmessagessessionfailed)|The details of the failure.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_clear_callback_session_failed

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_networking_messages_set_callback_session_failed](networking#steam_networking_messages_set_callback_session_failed).

<br>

**Syntax:**

> ```gml
> steam_networking_messages_clear_callback_session_failed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_send_message_to_user

> **Steamworks Function**: [ISteamNetworkingMessages::SendMessageToUser](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SendMessageToUser)

This function sends a message to the specified host. If no session with that user exists yet, one is implicitly created. Some handshaking might need to happen before message data can actually be sent. If this handshaking fails, an error is posted via the callback [SteamNetworkingMessagesSessionFailed_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionFailed_t).

Sending a message to a host will also implicitly accept any incoming connection from that host.

It is guaranteed that reliable messages to the same host on the same channel will be received by the remote host (if they are received at all) exactly once, and in the same order that they were sent. No other order guarantees exist - unreliable messages may be dropped, received out of order, or received multiple times. Messages on different channels are not guaranteed to be received in the order they were sent.

Note that a failure to establish or keep the session is reported through the callback set with [steam_networking_messages_set_callback_session_failed](networking#steam_networking_messages_set_callback_session_failed).

<br>

**Syntax:**

> ```gml
> steam_networking_messages_send_message_to_user(steam_id_remote, data, send_flags, remote_channel, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identity of the host to send the message to; if a session does not already exist with that user, one is implicitly created.|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer holding the message data to send.|
|send_flags|[SteamNetworkingSendFlags](networking#steamnetworkingsendflags)|A bitmask of [SteamNetworkingSendFlags](networking#steamnetworkingsendflags) options that determine the delivery guarantees for the message.|
|remote_channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A routing channel number you can use to help route the message to different systems on the remote host.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to write. Defaults to the buffer size minus the offset.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The number of messages returned into your list. (0 if no messages are available on that channel.)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_receive_messages_on_channel

> **Steamworks Function**: [ISteamNetworkingMessages::ReceiveMessagesOnChannel](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#ReceiveMessagesOnChannel)

This function reads the next messages that have been sent from another user via [steam_networking_messages_send_message_to_user](networking#steam_networking_messages_send_message_to_user) on the given channel.

The function returns an array of structs, where each struct contains an offset into the buffer and a size.

The messages are written one after another from the start of the buffer, up to `count` of them. A message that doesn't fit in what's left of the buffer isn't lost: it's kept, with any after it, and the next receive on this channel returns it first, whether that's this function or [steam_networking_messages_receive_message_on_channel](networking#steam_networking_messages_receive_message_on_channel). If a message is bigger than the whole buffer, [steam_api_last_error](api#steam_api_last_error) gives the size needed and the message stays kept, with any after it; when it's the next message, the function returns an empty array and takes nothing more from Steam. The message stays kept, until a receive with a big enough buffer or [steam_networking_messages_discard_held_message](networking#steam_networking_messages_discard_held_message) releases it.

<br>

**Syntax:**

> ```gml
> steam_networking_messages_receive_messages_on_channel(local_channel, out_data, count)
> ```

|Argument|Type|Description|
|----|----|----|
|local_channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel to read messages from (must match the channel used when sending).|
|out_data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer that receives the message data.|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of messages to receive.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamNetworkingMessage](networking#steamnetworkingmessage)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_receive_message_on_channel

> **Steamworks Function**: [ISteamNetworkingMessages::ReceiveMessagesOnChannel](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#ReceiveMessagesOnChannel)

This function reads the next message sent to you on the given channel via [steam_networking_messages_send_message_to_user](networking#steam_networking_messages_send_message_to_user), and writes its data into a buffer at the given offset. Unlike [steam_networking_messages_receive_messages_on_channel](networking#steam_networking_messages_receive_messages_on_channel), it creates no array or struct, so it suits games that receive every frame: call it in a loop until it returns 0.

The function returns one of the following:

* greater than 0 - The message's size in bytes, written to the buffer at `buffer_offset`.
* 0 - No message is waiting on that channel (or the Steam API isn't initialised; see [steam_api_last_error](api#steam_api_last_error)).
* `STEAM_NETWORKING_MESSAGES_RECEIVE_DOES_NOT_FIT` - The message doesn't fit in the buffer from `buffer_offset`. Nothing is written and the message isn't lost: it's held, and the next call on this channel returns it. Make room (handle what you've already read and read again at offset 0, or resize the buffer) or release it with [steam_networking_messages_discard_held_message](networking#steam_networking_messages_discard_held_message).

In either of the last two cases, the sender and full size of the message are available from [steam_networking_messages_get_last_message_steam_id](networking#steam_networking_messages_get_last_message_steam_id) and [steam_networking_messages_get_last_message_size](networking#steam_networking_messages_get_last_message_size). Messages with no data are skipped.

> [!NOTE]
>
>  Size the buffer to `STEAM_NETWORKING_SOCKETS_MAX_MESSAGE_SIZE_SEND` and read at offset 0 to make sure every message fits.

A held message is returned first by the next receive on the channel, whether that's this function or [steam_networking_messages_receive_messages_on_channel](networking#steam_networking_messages_receive_messages_on_channel), so the two can be mixed on a channel without changing the order.

<br>

**Syntax:**

> ```gml
> steam_networking_messages_receive_message_on_channel(local_channel, out_data, buffer_offset=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel to read messages from (must match the channel used when sending).|
|out_data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer that receives the message data.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes, at which to write the message. Defaults to 0.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
/// Step Event
var _size = steam_networking_messages_receive_message_on_channel(0, receive_buffer);
while (_size > 0)
{
    handle_message(receive_buffer, _size, steam_networking_messages_get_last_message_steam_id());
    _size = steam_networking_messages_receive_message_on_channel(0, receive_buffer);
}
```
The above code handles every message waiting on channel 0, each read to the start of `receive_buffer` along with the Steam ID of its sender.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_discard_held_message

> **Steamworks Function**: N / A

This function releases the oldest message held on a channel: one that didn't fit an earlier receive on that channel, by [steam_networking_messages_receive_message_on_channel](networking#steam_networking_messages_receive_message_on_channel) (after it returned `STEAM_NETWORKING_MESSAGES_RECEIVE_DOES_NOT_FIT`) or [steam_networking_messages_receive_messages_on_channel](networking#steam_networking_messages_receive_messages_on_channel). Use it for a message too big for any buffer you're willing to give it. There can be more than one held message on a channel; this releases only the oldest. It returns whether a message was held.

<br>

**Syntax:**

> ```gml
> steam_networking_messages_discard_held_message(local_channel)
> ```

|Argument|Type|Description|
|----|----|----|
|local_channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel whose held message to release.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_get_last_message_steam_id

> **Steamworks Function**: N / A

This function returns the Steam ID of the sender of the last message [steam_networking_messages_receive_message_on_channel](networking#steam_networking_messages_receive_message_on_channel) read or held.

<br>

**Syntax:**

> ```gml
> steam_networking_messages_get_last_message_steam_id()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_get_last_message_size

> **Steamworks Function**: N / A

This function returns the full size, in bytes, of the last message [steam_networking_messages_receive_message_on_channel](networking#steam_networking_messages_receive_message_on_channel) read or held.

<br>

**Syntax:**

> ```gml
> steam_networking_messages_get_last_message_size()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_accept_session_with_user

> **Steamworks Function**: [ISteamNetworkingMessages::AcceptSessionWithUser](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#AcceptSessionWithUser)

This function is called in response to a [SteamNetworkingMessagesSessionRequest_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionRequest_t) callback, which is posted when a user attempts to message you first.

SteamNetworkingMessagesSessionRequest_t ([SteamNetworkingMessagesSessionRequest](networking#steamnetworkingmessagessessionrequest)) are posted when a user tries to send you a message, and you haven't tried to talk to them first. If you don't want to talk to them, just ignore the request. If the user continues to send you messages, SteamNetworkingMessagesSessionRequest_t callbacks will continue to be posted periodically.

Calling [steam_networking_messages_send_message_to_user](networking#steam_networking_messages_send_message_to_user) will implicitly accept any pending session request to that user.

<br>

**Syntax:**

> ```gml
> steam_networking_messages_accept_session_with_user(steam_id_remote)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identity of the remote user whose session request you are accepting.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_close_session_with_user

> **Steamworks Function**: [ISteamNetworkingMessages::CloseSessionWithUser](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#CloseSessionWithUser)

This function is called when you're done talking to a user on a specific channel to immediately free up resources under-the-hood. If the remote user tries to send data to you again, another [SteamNetworkingMessagesSessionRequest_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionRequest_t) callback will be posted.

Note that sessions that go unused for a few minutes are automatically timed out.

Note that if the remote host sends another message afterwards, a new session request arrives through the callback set with [steam_networking_messages_set_callback_session_request](networking#steam_networking_messages_set_callback_session_request).

<br>

**Syntax:**

> ```gml
> steam_networking_messages_close_session_with_user(steam_id_remote)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identity of the remote user whose session you want to close.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_close_channel_with_user

> **Steamworks Function**: [ISteamNetworkingMessages::CloseChannelWithUser](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#CloseChannelWithUser)

This function is called when you're done talking to a user on a specific channel. Once all open channels to a user have been closed, the open session to the user will be closed, and any new data from this user will trigger a [SteamNetworkingMessagesSessionRequest_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionRequest_t) callback ([SteamNetworkingMessagesSessionRequest](networking#steamnetworkingmessagessessionrequest)).

<br>

**Syntax:**

> ```gml
> steam_networking_messages_close_channel_with_user(steam_id_remote, local_channel)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identity of the remote user whose channel you want to close.|
|local_channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The specific channel to close with the user.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_set_callback_connection_status_changed

> **Steamworks Function**: N / A

This function sets the function to be called whenever a connection is created, destroyed, or changes state.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_set_callback_connection_status_changed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the connection status changes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamNetworkingSockets::SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t)

Called whenever a connection is created, destroyed or changes state.

|Key|Type|Description|
|----|----|----|
|result|[SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged)|The details of the state change.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_clear_callback_connection_status_changed

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_networking_sockets_set_callback_connection_status_changed](networking#steam_networking_sockets_set_callback_connection_status_changed).

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_clear_callback_connection_status_changed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_create_listen_socket_ip

> **Steamworks Function**: [ISteamNetworkingSockets::CreateListenSocketIP](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CreateListenSocketIP)

This function creates a "server" socket that listens for clients to connect to by calling [steam_networking_sockets_connect_by_ip_address](networking#steam_networking_sockets_connect_by_ip_address), over ordinary UDP (IPv4 or IPv6).

You must select a specific local port to listen on and set it as the port field of the local address.

When a client attempts to connect, a [SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t) [SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged) will be posted. The connection will be in the `SteamNetworkingConnectionState.Connecting` state.

Note that incoming connection attempts are reported through the callback set with [steam_networking_sockets_set_callback_connection_status_changed](networking#steam_networking_sockets_set_callback_connection_status_changed).

> [!NOTE]
>
>  Call [steam_networking_sockets_init_authentication](networking#steam_networking_sockets_init_authentication) first, on both ends, and wait for [steam_networking_sockets_get_authentication_status](networking#steam_networking_sockets_get_authentication_status) to report `SteamNetworkingAvailability.Current`. Until Steam has its certificates, a connection can fail during the handshake with an `end_debug` message like "Bad cert: CA key ... is not known to us".

By default the socket listens on all local addresses. Pass `address` to listen on one of them only, for example `"127.0.0.1"` for connections from this machine, or a LAN address. The address is an IPv4 or IPv6 address without a port. If it can't be parsed, or it has a port (such as `"127.0.0.1:1234"`), the function returns 0 and [steam_api_last_error](api#steam_api_last_error) says why.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_create_listen_socket_ip(port, address=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The local port to bind the listen socket to.|
|address|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local IPv4 or IPv6 address to bind to, without a port. Omit it, or pass `""`, to listen on all local addresses.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The handle to the listen socket, or 0 if it couldn't be created

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_close_listen_socket

> **Steamworks Function**: [ISteamNetworkingSockets::CloseListenSocket](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CloseListenSocket)

This function destroys a listen socket. All the connections that were accepted on the listen socket are closed ungracefully.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_close_listen_socket(listen_socket)
> ```

|Argument|Type|Description|
|----|----|----|
|listen_socket|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The listen socket to destroy; all connections accepted on it are closed ungracefully.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_connect_by_ip_address

> **Steamworks Function**: [ISteamNetworkingSockets::ConnectByIPAddress](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ConnectByIPAddress)

This function creates a connection and begins talking to a "server" over UDP at the given IPv4 or IPv6 address. The remote host must be listening with a matching call to [steam_networking_sockets_create_listen_socket_ip](networking#steam_networking_sockets_create_listen_socket_ip) on the specified port.

A [SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t) callback is triggered when the connection attempt starts, and another one on either timeout or successful connection.

Note that the progress of the connection is reported through the callback set with [steam_networking_sockets_set_callback_connection_status_changed](networking#steam_networking_sockets_set_callback_connection_status_changed).

> [!NOTE]
>
>  Call [steam_networking_sockets_init_authentication](networking#steam_networking_sockets_init_authentication) first, on both ends, and wait for [steam_networking_sockets_get_authentication_status](networking#steam_networking_sockets_get_authentication_status) to report `SteamNetworkingAvailability.Current`. Until Steam has its certificates, a connection can fail during the handshake with an `end_debug` message like "Bad cert: CA key ... is not known to us".

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_connect_by_ip_address(ip, port)
> ```

|Argument|Type|Description|
|----|----|----|
|ip|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The IPv4 or IPv6 address of the server to connect to.|
|port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The port of the server to connect to.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_accept_connection

> **Steamworks Function**: [ISteamNetworkingSockets::AcceptConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#AcceptConnection)

This function accepts an incoming connection that has been received on a listen socket.

When a connection attempt is received (perhaps after a few basic handshake packets have been exchanged to prevent trivial spoofing), a connection interface object is created in the `SteamNetworkingConnectionState.Connecting` state and a [SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t) is posted. At this point, your application MUST either accept or close the connection. (It may not ignore it.) Accepting the connection will transition it either into the connected state, or the finding route state, depending on the connection type.

Note that the state changes of the accepted connection are reported through the callback set with [steam_networking_sockets_set_callback_connection_status_changed](networking#steam_networking_sockets_set_callback_connection_status_changed).

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_accept_connection(conn)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the incoming connection to accept.|

<br>

**Returns:**

> [SteamApiResult](api#steamapiresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_close_connection

> **Steamworks Function**: [ISteamNetworkingSockets::CloseConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CloseConnection)

This function disconnects from the remote host and invalidates the connection handle. Any unread data on the connection is discarded.

If the connection has already ended (`SteamNetworkingConnectionState.ClosedByPeer` or `SteamNetworkingConnectionState.ProblemDetectedLocally`) and you are just freeing up the connection object, then `reason`, `debug` and `linger` are ignored.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_close_connection(conn, reason, debug, linger)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection to disconnect.|
|reason|[SteamNetworkingConnectionEnd](networking#steamnetworkingconnectionend)|An application-defined code that will be received on the other end and recorded for diagnostic purposes.|
|debug|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An optional human-readable diagnostic string that will be received on the other end.|
|linger|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to attempt to flush any remaining reliable messages before actually closing the connection.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_set_connection_user_data

> **Steamworks Function**: [ISteamNetworkingSockets::SetConnectionUserData](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SetConnectionUserData)

This function sets the connection user data, which is returned in various queries and structures.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_set_connection_user_data(conn, user_data)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle whose user data you want to set.|
|user_data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user data value to associate with the connection.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_get_connection_user_data

> **Steamworks Function**: [ISteamNetworkingSockets::GetConnectionUserData](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetConnectionUserData)

This function fetches connection user data.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_get_connection_user_data(conn)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle whose user data you want to fetch.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The user data value, or -1 if the handle is invalid or if you haven't set any userdata on the connection

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_set_connection_name

> **Steamworks Function**: [ISteamNetworkingSockets::SetConnectionName](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SetConnectionName)

This function sets a name for the connection, used mostly for debugging.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_set_connection_name(conn, name)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle whose name you want to set.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name to assign to the connection, used mostly for debugging.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_get_connection_name

> **Steamworks Function**: [ISteamNetworkingSockets::GetConnectionName](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetConnectionName)

This function fetches the connection name.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_get_connection_name(conn)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle whose name you want to fetch.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The connection name, or an empty string `""` if the handle is invalid

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_send_message_to_connection

> **Steamworks Function**: [ISteamNetworkingSockets::SendMessageToConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SendMessageToConnection)

This function sends a message to the remote host on the specified connection.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_send_message_to_connection(conn, data, send_flags, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection to send the message on.|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer holding the message data to send.|
|send_flags|[SteamNetworkingSendFlags](networking#steamnetworkingsendflags)|The send flags that determine the delivery guarantees, buffering behaviour, etc., for the message.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to write. Defaults to the buffer size minus the offset.|

<br>

**Returns:**

> [SteamApiResult](api#steamapiresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_send_messages

> **Steamworks Function**: [ISteamNetworkingSockets::SendMessages](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SendMessages)

This function sends the same message to each of several connections in one call, for example a game state update to every player connected to a host.

It returns one [SteamNetworkingSendResult](networking#steamnetworkingsendresult) per connection, in the order of `conns`. A message that is sent gets a message number, which is the `message_number` of the [SteamNetworkingMessage](networking#steamnetworkingmessage) the other end receives. A connection that fails, for example one that is closed, doesn't stop the message going to the others. A connection can be given more than once, and gets the message once for each time; once a send to it fails, the later ones to it aren't attempted and get the same result.

If `buffer_offset` and `buffer_count` are outside the buffer, nothing is sent, and every result is `SteamApiResult.InvalidParam`.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_send_messages(conns, data, send_flags, buffer_offset=undefined, buffer_count=undefined, lane=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|conns|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connections to send the message on.|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer holding the message data to send.|
|send_flags|[SteamNetworkingSendFlags](networking#steamnetworkingsendflags)|The send flags that determine the delivery guarantees, buffering behaviour, etc., for the message.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to send. Defaults to the buffer size minus the offset.|
|lane|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lane to send the message on, set up with [steam_networking_sockets_configure_connection_lanes](networking#steam_networking_sockets_configure_connection_lanes). Defaults to 0. A lane the connection doesn't have fails with `SteamApiResult.InvalidParam`.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamNetworkingSendResult](networking#steamnetworkingsendresult)

<br>

**Example:**

```gml
var _results = steam_networking_sockets_send_messages(clients, state_buffer, SteamNetworkingSendFlags.Unreliable, 0, state_size);
for (var i = 0; i < array_length(_results); i++)
{
    if (_results[i].result != SteamApiResult.OK)
    {
        show_debug_message($"Couldn't send to connection {_results[i].conn}: {_results[i].result}");
    }
}
```
The above code sends the first `state_size` bytes of a buffer to every connection in the `clients` array and reports any connection the message couldn't be sent to.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_configure_connection_lanes

> **Steamworks Function**: [ISteamNetworkingSockets::ConfigureConnectionLanes](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ConfigureConnectionLanes)

This function sets up lanes on a connection, so that some messages can go ahead of others. Each lane has a priority: messages on a lane with a lower priority value are sent before messages on lanes with higher values. Lanes with the same priority share the bandwidth in proportion to their weights.

A connection has one lane, lane 0, until this function is called. Send on a lane with the `lane` argument of [steam_networking_sockets_send_messages](networking#steam_networking_sockets_send_messages); a received [SteamNetworkingMessage](networking#steamnetworkingmessage) says which lane it came on.

Reliable messages on the same lane are received in the order they were sent. There's no guarantee of order between lanes. Lanes are set up by each end for the messages it sends.

> [!NOTE]
>
>  Keep to a few lanes. Messages on lanes other than 0 cost a little more on the wire, so use lane 0 for the most common messages. You can add lanes later, but not take them away.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_configure_connection_lanes(conn, priorities, weights=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection to set up the lanes of.|
|priorities|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The priority of each lane, from lane 0. The number of lanes is the length of this array (1 to 255).|
|weights|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The weight of each lane, from 1 to 65535, one per lane. Omit it to share bandwidth equally between lanes of the same priority.|

<br>

**Returns:**

> [SteamApiResult](api#steamapiresult)

`SteamApiResult.InvalidParam` for a bad number of lanes or weights, or fewer lanes than before

<br>

**Example:**

```gml
// Lane 0 for game state, sent first; lanes 1 and 2 share the rest 4:1
steam_networking_sockets_configure_connection_lanes(conn, [0, 10, 10], [1, 4, 1]);
steam_networking_sockets_send_messages([conn], chat_buffer, SteamNetworkingSendFlags.Reliable, 0, chat_size, 2);
```
The above code sets up three lanes on a connection and sends a chat message on the third.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_get_connection_real_time_status

> **Steamworks Function**: [ISteamNetworkingSockets::GetConnectionRealTimeStatus](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetConnectionRealTimeStatus)

This function returns the real-time state of a connection: its ping, quality, send and receive rates, and how much data is waiting to be sent. Pass `lane_count` to also get the queue of each of the first `lane_count` lanes.

It returns `undefined` if the connection is invalid or closed, or if `lane_count` is more than the lanes the connection has; [steam_api_last_error](api#steam_api_last_error) says which.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_get_connection_real_time_status(conn, lane_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection to get the status of.|
|lane_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of lanes to get the queues of, from lane 0. Defaults to 0.|

<br>

**Returns:**

> [SteamNetworkingRealTimeStatus](networking#steamnetworkingrealtimestatus)

<br>

**Example:**

```gml
var _status = steam_networking_sockets_get_connection_real_time_status(conn);
if (_status != undefined)
{
    var _quality = (_status.connection_quality_local < 0) ? "unknown" : $"{_status.connection_quality_local * 100}%";
    draw_text(10, 10, $"Ping: {_status.ping} ms, quality: {_quality}");
}
```
The above code draws a connection's ping and the share of packets that arrive, which is negative until Steam knows it.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_flush_messages_on_connection

> **Steamworks Function**: [ISteamNetworkingSockets::FlushMessagesOnConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#FlushMessagesOnConnection)

This function flushes any messages waiting on the Nagle timer and sends them at the next transmission opportunity.

If Nagle is enabled (it's on by default) then when calling [steam_networking_sockets_send_message_to_connection](networking#steam_networking_sockets_send_message_to_connection) the message will be buffered, up to the Nagle time before being sent, to merge small messages into the same packet. (See `SteamNetworkingConfigValue.NagleTime`)

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_flush_messages_on_connection(conn)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection whose Nagle-buffered messages should be flushed.|

<br>

**Returns:**

> [SteamApiResult](api#steamapiresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_receive_messages_on_connection

> **Steamworks Function**: [ISteamNetworkingSockets::ReceiveMessagesOnConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ReceiveMessagesOnConnection)

This function fetches the next available messages from the connection, if any.

The order of the messages returned in the array is relevant. Reliable messages will be received in the order they were sent.

Unreliable messages may be dropped, or delivered out of order with respect to each other or with respect to reliable messages.

The messages are written one after another from the start of the buffer, up to `count` of them. A message that doesn't fit in what's left of the buffer isn't lost: it's kept, with any after it, and the next receive on this connection (or on its poll group) returns it first. If a message is bigger than the whole buffer, [steam_api_last_error](api#steam_api_last_error) gives the size needed and the message stays kept, with any after it; when it's the next message, the function returns an empty array and takes nothing more from Steam.

> [!NOTE]
>
>  Size the buffer to `STEAM_NETWORKING_SOCKETS_MAX_MESSAGE_SIZE_SEND` to make sure any single message fits.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_receive_messages_on_connection(conn, out_data, count)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection to read messages from.|
|out_data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer into which the received message data will be written.|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of messages to receive.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamNetworkingMessage](networking#steamnetworkingmessage)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_get_connection_info

> **Steamworks Function**: [ISteamNetworkingSockets::GetConnectionInfo](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetConnectionInfo)

This function returns basic information about the high-level state of the connection.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_get_connection_info(conn)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle to query for basic high-level state information.|

<br>

**Returns:**

> [SteamNetworkingSocketsConnectionInfo](networking#steamnetworkingsocketsconnectioninfo)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_get_detailed_connection_status

> **Steamworks Function**: [ISteamNetworkingSockets::GetDetailedConnectionStatus](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetDetailedConnectionStatus)

This function returns very detailed connection stats in diagnostic text format. Useful for dumping to a log, etc. The format of this information is subject to change.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_get_detailed_connection_status(conn)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle to query for detailed diagnostic status.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

Connection stats, or an empty string `""` on failure

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_run_callbacks

> **Steamworks Function**: [ISteamNetworkingSockets::RunCallbacks](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#RunCallbacks)

This function runs the callbacks related to Steamworks' Networking Sockets functionality.

> [!NOTE]
>
>  These are normally run automatically when you call [steam_api_run_callbacks](api#steam_api_run_callbacks). If you do not want to use Steam's callback dispatch mechanism and you want to use the same callback on all (or most) listen sockets and connections, then you can use this function.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_run_callbacks()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_create_socket_pair

> **Steamworks Function**: [ISteamNetworkingSockets::CreateSocketPair](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CreateSocketPair)

This function creates a pair of connections that are talking to each other, e.g. a loopback connection. This is very useful for testing, or so that your client/server code can work the same even when you are running a local "server".

The two connections will immediately be placed into the connected state, and no callbacks will be posted immediately. After this, if you close either connection, the other connection will receive a callback, exactly as if they were communicating over the network. You must close *both* sides in order to fully clean up the resources.

Both connections will assume a generic "localhost" identity.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_create_socket_pair(use_network_loopback)
> ```

|Argument|Type|Description|
|----|----|----|
|use_network_loopback|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If true, traffic is sent through the local loopback (127.0.0.1), supporting simulated lag and loss; otherwise internal buffers are used.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_create_listen_socket_p2p

> **Steamworks Function**: [ISteamNetworkingSockets::CreateListenSocketP2P](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CreateListenSocketP2P)

This function works like [steam_networking_sockets_create_listen_socket_ip](networking#steam_networking_sockets_create_listen_socket_ip), but the clients connect using [steam_networking_sockets_connect_p2p](networking#steam_networking_sockets_connect_p2p), with the traffic relayed through the Valve network.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_create_listen_socket_p2p(local_virtual_port)
> ```

|Argument|Type|Description|
|----|----|----|
|local_virtual_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The local virtual port that specifies how clients can connect to this socket using ConnectP2P; use zero for a single socket.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_connect_p2p

> **Steamworks Function**: [ISteamNetworkingSockets::ConnectP2P](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ConnectP2P)

This function begins connecting to a peer that is identified using a platform-specific identifier.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_connect_p2p(steam_id_remote, remote_virtual_port)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The platform-specific identity of the remote peer to connect to.|
|remote_virtual_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The remote virtual port on the peer to connect to.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_init_authentication

> **Steamworks Function**: [ISteamNetworkingSockets::InitAuthentication](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#InitAuthentication)

This function tells Steam to get ready for authenticated connections: connections by IP address ([steam_networking_sockets_create_listen_socket_ip](networking#steam_networking_sockets_create_listen_socket_ip) and [steam_networking_sockets_connect_by_ip_address](networking#steam_networking_sockets_connect_by_ip_address)) and P2P connections. Steam fetches the certificates they need in the background.

Call it early, for example once Steam is initialised, on both ends of a connection. It returns straight away with the status at that moment, which is usually not `SteamNetworkingAvailability.Current` yet. Use [steam_networking_sockets_get_authentication_status](networking#steam_networking_sockets_get_authentication_status) to see when it's ready. Connecting before then can fail during the handshake.

Calling it again is harmless. If an earlier attempt failed, it tries again.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_init_authentication()
> ```

<br>

**Returns:**

> [SteamNetworkingAvailability](networking#steamnetworkingavailability)

The status now

<br>

**Example:**

```gml
// Create event
steam_networking_sockets_init_authentication();

// Step event
var _auth = steam_networking_sockets_get_authentication_status();
if (_auth.availability == SteamNetworkingAvailability.Current && !connected)
{
    conn = steam_networking_sockets_connect_by_ip_address("192.168.1.10", 27020);
    connected = true;
}
```
The above code starts authentication in the Create event, and connects to a server by IP address once this machine is ready.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_get_authentication_status

> **Steamworks Function**: [ISteamNetworkingSockets::GetAuthenticationStatus](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetAuthenticationStatus)

This function returns whether this machine is ready for authenticated connections. See [steam_networking_sockets_init_authentication](networking#steam_networking_sockets_init_authentication).

The `availability` is `SteamNetworkingAvailability.Current` when ready. A negative value means a problem; calling [steam_networking_sockets_init_authentication](networking#steam_networking_sockets_init_authentication) again tries again.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_get_authentication_status()
> ```

<br>

**Returns:**

> [SteamNetworkingAuthenticationStatus](networking#steamnetworkingauthenticationstatus)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_get_identity

> **Steamworks Function**: [ISteamNetworkingSockets::GetIdentity](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetIdentity)

This function returns the identity this machine has on the network, which is the identity the other end of a connection sees. For a signed-in Steam user it's their Steam ID.

It returns `undefined` if the identity isn't known yet, for example right after start-up while Steam is still signing in.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_get_identity()
> ```

<br>

**Returns:**

> [SteamNetworkingIdentity](networking#steamnetworkingidentity)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_get_listen_socket_address

> **Steamworks Function**: [ISteamNetworkingSockets::GetListenSocketAddress](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetListenSocketAddress)

This function returns the local IP and port that a listen socket created via [steam_networking_sockets_create_listen_socket_ip](networking#steam_networking_sockets_create_listen_socket_ip) is bound to.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_get_listen_socket_address(listen_socket)
> ```

|Argument|Type|Description|
|----|----|----|
|listen_socket|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The listen socket whose bound local IP and port you want to retrieve.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_create_poll_group

> **Steamworks Function**: [ISteamNetworkingSockets::CreatePollGroup](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CreatePollGroup)

This function creates a new poll group.

You should destroy the poll group when you are done using [steam_networking_sockets_destroy_poll_group](networking#steam_networking_sockets_destroy_poll_group).

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_create_poll_group()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The poll group handle

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_destroy_poll_group

> **Steamworks Function**: [ISteamNetworkingSockets::DestroyPollGroup](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#DestroyPollGroup)

This function destroys a poll group created with [steam_networking_sockets_create_poll_group](networking#steam_networking_sockets_create_poll_group).

If there are any connections in the poll group, they are removed from the group, and left in a state where they are not part of any poll group. Returns `false` if passed an invalid poll group handle.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_destroy_poll_group(poll_group)
> ```

|Argument|Type|Description|
|----|----|----|
|poll_group|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The poll group to destroy.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_set_connection_poll_group

> **Steamworks Function**: [ISteamNetworkingSockets::SetConnectionPollGroup](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SetConnectionPollGroup)

This function assigns a connection to a poll group. Note that a connection may only belong to a single poll group. Adding a connection to a poll group implicitly removes it from any other poll group it is in.

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_set_connection_poll_group(conn, poll_group)
> ```

|Argument|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection to assign to the poll group.|
|poll_group|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The target poll group; pass an invalid handle (`STEAM_NETWORKING_POLL_GROUP_INVALID`) to remove the connection from any group.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_receive_messages_on_poll_group

> **Steamworks Function**: [ISteamNetworkingSockets::ReceiveMessagesOnPollGroup](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ReceiveMessagesOnPollGroup)

This function works like [steam_networking_sockets_receive_messages_on_connection](networking#steam_networking_sockets_receive_messages_on_connection), but it returns messages from any connection in the poll group. Messages that didn't fit an earlier receive are returned first, whether that receive was on the poll group or on one of its connections, in the order they arrived. A message that doesn't fit stops only its own connection: that connection's later messages stay behind it, and messages from the group's other connections are still returned. If a connection's next message is bigger than the whole buffer, every receive sets [steam_api_last_error](api#steam_api_last_error) with the size needed (the largest, if several connections are stuck) until you receive with a buffer that big. Once such a connection has 256 or more messages held, no more messages are taken from Steam for the group until a big enough buffer frees it (the check is made before each fetch, so the held count can go over 256 by up to `count`). Size the buffer to `STEAM_NETWORKING_SOCKETS_MAX_MESSAGE_SIZE_SEND` if peers can send messages that large.

The function returns an array of structs, where each struct contains an offset into the buffer and a size.

You can pass `STEAM_NETWORKING_POLL_GROUP_INVALID` to remove a connection from its current poll group without adding it to a new poll group.

If there are received messages currently pending on the connection, an attempt is made to add them to the queue of messages for the poll group in approximately the order that would have applied if the connection was already part of the poll group at the time that the messages were received.

Returns `false` if the connection handle is invalid, or if the poll group handle is invalid (and not `STEAM_NETWORKING_POLL_GROUP_INVALID`).

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_receive_messages_on_poll_group(poll_group, out_data, count)
> ```

|Argument|Type|Description|
|----|----|----|
|poll_group|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The poll group to read messages from.|
|out_data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer into which the received message data will be written.|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of messages to receive.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamNetworkingMessage](networking#steamnetworkingmessage)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingAvailability

> **Steamworks Enum**: [ESteamNetworkingAvailability](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetworkingAvailability)

This enum says whether a networking resource, such as the certificates for authenticated connections, is ready. Negative values are problems.

These constants are referenced by the following functions:

* [steam_networking_sockets_init_authentication](networking#steam_networking_sockets_init_authentication)

These constants are referenced by the following structs:

* [SteamNetworkingAuthenticationStatus](networking#steamnetworkingauthenticationstatus)

<br>

|Member|Description|
|----|----|
|`CannotTry`|Something it depends on is missing, for example there's no internet connection, so it can't be tried.|
|`Failed`|It has been tried for long enough that it should have worked by now, and it never has.|
|`Previously`|It worked before, but now there's a problem.|
|`Retrying`|It failed before and is being tried again.|
|`Unknown`|The status couldn't be read, for example because Steam isn't initialised.|
|`NeverTried`|It hasn't been tried yet.|
|`Waiting`|It's waiting for something it depends on, for example for Steam to sign in.|
|`Attempting`|It's being tried now.|
|`Current`|It's ready.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingIdentityType

> **Steamworks Enum**: [ESteamNetworkingIdentityType](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetworkingIdentityType)

This enum holds the types needed to describe network hosts.

These constants are referenced by the following functions:

* [steam_user_get_auth_session_ticket](user#steam_user_get_auth_session_ticket)

These constants are referenced by the following structs:

* [SteamNetworkingIdentity](networking#steamnetworkingidentity)

<br>

|Member|Description|
|----|----|
|`Invalid`|Dummy, unknown or invalid.|
|`SteamId`|Basic platform-specific identifiers.|
|`IpAddress`|Use IP address (and port) as the "identity".|
|`GenericString`|Generic string.|
|`GenericBytes`|Generic binary blobs.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingConnectionEnd

> **Steamworks Enum**: [ESteamNetConnectionEnd](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetConnectionEnd)

This enum holds the reason codes for a connection being closed. The named members are the boundaries and generic values of each range; a specific code lies between them.

These constants are referenced by the following functions:

* [steam_networking_sockets_close_connection](networking#steam_networking_sockets_close_connection)

These constants are referenced by the following structs:

* [SteamNetworkingMessagesSessionFailed](networking#steamnetworkingmessagessessionfailed)
* [SteamNetworkingSocketsConnectionInfo](networking#steamnetworkingsocketsconnectioninfo)

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid/sentinel value.|
|`App_Min`|1xxx: Application ended the connection in a "usual" manner. E.g.: user intentionally disconnected from the server, gameplay ended normally, etc.|
|`App_Generic`|Application ended the connection in a "usual" manner.|
|`App_Max`|Max generic value.|
|`AppException_Min`|2xxx: Application ended the connection in some sort of exceptional or unusual manner that might indicate a bug or configuration issue.|
|`AppException_Generic`|Application ended the connection in some sort of exceptional or unusual manner that might indicate a bug or configuration issue.|
|`AppException_Max`|Max app exception value.|
|`Local_Min`|3xxx: Connection failed or ended because of problem with the local host or their connection to the Internet.|
|`Local_OfflineMode`|You cannot do what you want to do because you're running in offline mode.|
|`Local_ManyRelayConnectivity`|There has been no recent successful communication with any relay, and there is evidence of recent failures to communicate with multiple relays.|
|`Local_HostedServerPrimaryRelay`|A hosted server is having trouble talking to the relay that the client was using, so the problem is most likely on our end.|
|`Local_NetworkConfig`|The network config could not be retrieved. This is *almost* always a local issue, since the network config comes from the CDN.|
|`Local_Rights`|Steam rejected the request because the local user does not have the rights to do this.|
|`Local_P2P_ICE_NoPublicAddresses`|Local_P2P_ICE_NoPublicAddresses.|
|`Local_Max`|Max system codes value.|
|`Remote_Min`|4xxx: Connection failed or ended, and it appears that the cause does NOT have to do with the local host or their connection to the Internet.  It could be caused by the remote host, or it could be somewhere in between.|
|`Remote_Timeout`|The connection was lost, and as far as can be told the local connection to the relevant services (relays) has not been disrupted. This does not mean that the problem is on the remote side, only that there do not appear to be network issues on the local side.|
|`Remote_BadCrypt`|Something was invalid with the cert or crypt handshake info you gave me, I don't understand or like your key types, etc.|
|`Remote_BadCert`|The remote host presented a certificate that could be parsed, so encrypted communication was technically possible, but a problem prevents its identity from being checked or a man-in-the-middle from being ruled out.|
|`Remote_BadProtocolVersion`|Remote_BadProtocolVersion.|
|`Remote_P2P_ICE_NoPublicAddresses`|Remote_P2P_ICE_NoPublicAddresses.|
|`Remote_Max`|Max "connection failed or ended" value.|
|`Misc_Min`|5xxx: Connection failed for some other reason.|
|`Misc_Generic`|A failure that isn't necessarily the result of a software bug, but that should happen rarely enough that it isn't worth specifically writing UI or making a localised message for. The debug string should contain further details.|
|`Misc_InternalError`|Generic failure that is most likely a software bug.|
|`Misc_Timeout`|The connection to the remote host timed out, but it is not known whether the problem is on the local side, in the middle, or on the remote side.|
|`Misc_SteamConnectivity`|There's some trouble talking to Steam.|
|`Misc_NoRelaySessionsToClient`|A server in a dedicated hosting situation has no relay sessions active with which to talk back to a client.  (It's the client's job to open and maintain those sessions.)|
|`Misc_P2P_Rendezvous`|Misc_P2P_Rendezvous.|
|`Misc_P2P_NAT_Firewall`|Misc_P2P_NAT_Firewall.|
|`Misc_PeerSentNoConnection`|Misc_PeerSentNoConnection.|
|`Misc_Max`|Max "connection failed for some other reason" value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingConnectionState

> **Steamworks Enum**: [ESteamNetworkingState](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetworkingState)

This enum holds high level connection states.

These constants are referenced by the following structs:

* [SteamNetworkingSocketsConnectionInfo](networking#steamnetworkingsocketsconnectioninfo)
* [SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged)
* [SteamNetworkingRealTimeStatus](networking#steamnetworkingrealtimestatus)

<br>

|Member|Description|
|----|----|
|`None`|Dummy value used to indicate an error condition in the API.|
|`Connecting`|The connection is establishing whether the peers can talk to each other and want to talk to each other, performing basic authentication and exchanging cryptographic keys.|
|`FindingRoute`|Some connection types use a back channel or trusted 3rd party for earliest communication. If the server accepts the connection, then these connections switch into the rendezvous state. During this state an end-to-end route (through the relay network) has not yet been established, so any messages sent unreliably are discarded.|
|`Connected`|Communications have been received from the peer, its identity is known, and the connection is fully usable.|
|`ClosedByPeer`|Connection has been closed by our peer, but not closed locally.|
|`ProblemDetectedLocally`|A disruption in the connection has been detected locally. (E.g. timeout, local internet connection disrupted, etc.)|
|`FinWait`|The local side has disconnected, and from an API perspective the connection is closed. No more data may be sent or received. All reliable data has been flushed, or has been given up on and discarded. It is not yet certain that the peer knows the connection has been closed.|
|`Linger`|The local side has disconnected, and from an API perspective the connection is closed. No more data may be sent or received. On the wire, however, the peer has not yet been told that the connection is closed: the last of the reliable data is still being flushed. Once that is done the peer is informed that the connection has been closed, and the connection transitions to the `FinWait` state.|
|`Dead`|Connection is completely inactive and ready to be destroyed.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingSendFlags

> **Steamworks Flags**: [k_nSteamNetworkingSend_*](https://partner.steamgames.com/doc/api/steamnetworkingtypes#message_sending_flags)

This enum holds values that are used in bitmask parameters to functions such as [steam_networking_sockets_send_message_to_connection](networking#steam_networking_sockets_send_message_to_connection).

These constants are referenced by the following functions:

* [steam_networking_messages_send_message_to_user](networking#steam_networking_messages_send_message_to_user)
* [steam_networking_sockets_send_message_to_connection](networking#steam_networking_sockets_send_message_to_connection)
* [steam_networking_sockets_send_messages](networking#steam_networking_sockets_send_messages)

These constants are referenced by the following structs:

* [SteamNetworkingMessage](networking#steamnetworkingmessage)

<br>

|Member|Description|
|----|----|
|`Unreliable`|Send the message unreliably. Can be lost. Messages *can* be larger than a single MTU (UDP packet), but there is no retransmission, so if any piece of the message is lost, the entire message will be dropped.|
|`NoNagle`|Disable [Nagle's algorithm](https://en.wikipedia.org/wiki/Nagle%27s_algorithm).|
|`UnreliableNoNagle`|Send a message unreliably, bypassing Nagle's algorithm for this message and any messages currently pending on the Nagle timer.|
|`NoDelay`|If the message cannot be sent very soon (because the connection is still doing some initial handshaking, route negotiations, etc), then just drop it. This is only applicable for unreliable messages. Using this flag on reliable messages is invalid.|
|`UnreliableNoDelay`|Send an unreliable message, but if it cannot be sent relatively quickly, just drop it instead of queuing it. This is useful for messages that are not useful if they are excessively delayed, such as voice data.|
|`Reliable`|Reliable message send. Can send up to `STEAM_NETWORKING_SOCKETS_MAX_MESSAGE_SIZE_SEND` bytes in a single message. Does fragmentation/re-assembly of messages under the hood, as well as a sliding window for efficient sends of large chunks of data.|
|`ReliableNoNagle`|Send a message reliably, but bypass Nagle's algorithm.|
|`UseCurrentThread`|UseCurrentThread.|
|`AutoRestartBrokenSession`|AutoRestartBrokenSession.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingConfigValue

> **Steamworks Flags**: [ESteamNetworkingConfigValue](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetworkingConfigValue)

This enumeration holds named identifiers for various config values.

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid.|
|`TimeoutInitial`|The timeout value to use when first connecting (in ms).|
|`TimeoutConnected`|The timeout value to use after the connection is established (in ms).|
|`SendBufferSize`|Upper limit of buffered pending bytes to be sent, if this is reached SendMessage will return `SteamApiResult.LimitExceeded`)|
|`RecvBufferSize`|Upper limit of buffer used for receiving bytes.|
|`RecvBufferMessages`|Upper limit on the number of received messages that will be buffered waiting to be processed by the application. If this limit is exceeded, packets will be dropped.  This protects against a malicious peer flooding the local side with messages faster than they can be pulled off the wire.|
|`RecvMaxMessageSize`|The maximum message size the local side is willing to receive. If a client attempts to send a message larger than this, the connection is immediately closed.|
|`RecvMaxSegmentsPerPacket`|Max number of segments per packet.|
|`ConnectionUserData`|Get/set userdata as a configuration option.|
|`SendRateMin`|Minimum send rate clamp, 0 is no limit.|
|`SendRateMax`|Maximum send rate clamp, 0 is no limit.|
|`NagleTime`|Nagle time, in microseconds.|
|`IPAllowWithoutAuth`|Don't automatically fail IP connections that don't have strong auth.|
|`MTUSize`|Maximum Transmission Unit size.|
|`LogLevelAcknowledged`|Log level for RTT acknowledged.|
|`LogLevelAlerts`|Log level for alerts.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingConnectionInfoFlags

> **Steamworks Flags**: [k_nSteamNetworkConnectionInfoFlags_*](https://partner.steamgames.com/doc/api/steamnetworkingtypes#SteamNetConnectionInfo_t)

This enum holds the misc flags found on [SteamNetworkingSocketsConnectionInfo](networking#steamnetworkingsocketsconnectioninfo)'s `flags` member.

These constants are referenced by the following structs:

* [SteamNetworkingSocketsConnectionInfo](networking#steamnetworkingsocketsconnectioninfo)

<br>

|Member|Description|
|----|----|
|`Unauthenticated`|There is no certificate for the remote host.|
|`Unencrypted`|Information is being sent out over a wire unencrypted (by this library).|
|`LoopbackBuffers`|Internal loopback buffers. Won't be true for localhost. (You can check the address to determine that.) This implies `Fast`.|
|`Fast`|The connection is "fast" and "reliable". Either internal/localhost (check the address to find out), or the peer is on the same LAN. (Probably. It's based on the address and the ping time, this is actually hard to determine unambiguously).|
|`Relayed`|The connection is relayed somehow (SDR or TURN).|
|`DualWifi`|The connection is taking advantage of dual-wifi multi-path.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingMessagesSessionRequest

> **Steamworks Struct**: [ISteamNetworkingMessages::SteamNetworkingMessagesSessionRequest_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionRequest_t)

This struct holds the information posted when a remote host sends a message and no session with that host exists yet.

This struct is referenced by the following functions:

* [steam_networking_messages_set_callback_session_request](networking#steam_networking_messages_set_callback_session_request)

<br>

|Member|Type|Description|
|----|----|----|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID associated with the remote identity.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingMessagesSessionFailed

> **Steamworks Struct**: [ISteamNetworkingMessages::SteamNetworkingMessagesSessionFailed_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionFailed_t)

This struct holds information passed to a `SteamNetworkingMessagesSessionFailed_t` callback.

This struct is referenced by the following functions:

* [steam_networking_messages_set_callback_session_failed](networking#steam_networking_messages_set_callback_session_failed)

<br>

|Member|Type|Description|
|----|----|----|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID associated with the remote identity.|
|end_reason|[SteamNetworkingConnectionEnd](networking#steamnetworkingconnectionend)|Basic cause of the connection termination or problem.|
|debug_msg|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Human-readable, but non-localised explanation for connection termination or problem.  This is intended for debugging / diagnostic purposes only, not to display to users.  It might have some details specific to the issue.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingMessage

> **Steamworks Struct**: [SteamNetworkingMessage_t](https://partner.steamgames.com/doc/api/steamnetworkingtypes#SteamNetworkingMessage_t)

This struct holds information about a message that has been received.

This struct is referenced by the following functions:

* [steam_networking_messages_receive_messages_on_channel](networking#steam_networking_messages_receive_messages_on_channel)
* [steam_networking_sockets_receive_messages_on_connection](networking#steam_networking_sockets_receive_messages_on_connection)
* [steam_networking_sockets_receive_messages_on_poll_group](networking#steam_networking_sockets_receive_messages_on_poll_group)

<br>

|Member|Type|Description|
|----|----|----|
|offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset in the buffer (in bytes) at which the message data starts.|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the message data, in bytes.|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The SteamID of the user who sent this message.|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection the message was received on, or, for outgoing messages, the connection to send it to.|
|channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel number the message was received on.|
|flags|[SteamNetworkingSendFlags](networking#steamnetworkingsendflags)|A bitmask of [SteamNetworkingSendFlags](networking#steamnetworkingsendflags). For received messages, only the `SteamNetworkingSendFlags.Reliable` bit is valid. For outbound messages, all bits are relevant.|
|usec_time_received|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Local timestamp when the message was received.|
|message_number|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The message number assigned by the sender. This is not used for outbound messages.|
|conn_user_data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Arbitrary user data that you can use when sending messages using [steam_networking_sockets_send_message_to_connection](networking#steam_networking_sockets_send_message_to_connection).|
|lane|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lane the message was sent on (see [steam_networking_sockets_configure_connection_lanes](networking#steam_networking_sockets_configure_connection_lanes)). Always 0 for Networking Messages.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingSocketsConnectionInfo

> **Steamworks Struct**: [SteamNetConnectionInfo_t](https://partner.steamgames.com/doc/api/steamnetworkingtypes#SteamNetConnectionInfo_t)

This struct describes the state of a connection.

This struct is referenced by the following functions:

* [steam_networking_sockets_get_connection_info](networking#steam_networking_sockets_get_connection_info)

This struct is referenced by the following structs:

* [SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged)

<br>

|Member|Type|Description|
|----|----|----|
|user_data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Arbitrary user data set by the local application code.|
|end_reason|[SteamNetworkingConnectionEnd](networking#steamnetworkingconnectionend)|Basic cause of the connection termination or problem.|
|end_debug|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Human-readable, but non-localised explanation for connection termination or problem.  This is intended for debugging / diagnostic purposes only, not to display to users.  It might have some details specific to the issue.|
|connection_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Debug description. This includes the connection handle, connection type (and peer information), and the app name. This string is used in various internal logging messages.|
|flags|[SteamNetworkingConnectionInfoFlags](networking#steamnetworkingconnectioninfoflags)|A bitmask of [SteamNetworkingConnectionInfoFlags](networking#steamnetworkingconnectioninfoflags).|
|state|[SteamNetworkingConnectionState](networking#steamnetworkingconnectionstate)|High level state of the connection.|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID associated with the remote identity.|
|addr_remote|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The remote address. Might be all zeros if it is unknown or not applicable (basically everything except a direct UDP connection).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingAuthenticationStatus

> **Steamworks Struct**: [SteamNetAuthenticationStatus_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetAuthenticationStatus_t)

This struct says whether this machine is ready for authenticated connections, as returned by [steam_networking_sockets_get_authentication_status](networking#steam_networking_sockets_get_authentication_status).

This struct is referenced by the following functions:

* [steam_networking_sockets_get_authentication_status](networking#steam_networking_sockets_get_authentication_status)

<br>

|Member|Type|Description|
|----|----|----|
|availability|[SteamNetworkingAvailability](networking#steamnetworkingavailability)|`SteamNetworkingAvailability.Current` when ready.|
|debug_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|What Steam is doing, or what went wrong, in English. For debugging only.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingIdentity

> **Steamworks Struct**: [SteamNetworkingIdentity](https://partner.steamgames.com/doc/api/steamnetworkingtypes#SteamNetworkingIdentity)

This struct describes an identity on the network, as returned by [steam_networking_sockets_get_identity](networking#steam_networking_sockets_get_identity).

This struct is referenced by the following functions:

* [steam_networking_sockets_get_identity](networking#steam_networking_sockets_get_identity)

<br>

|Member|Type|Description|
|----|----|----|
|identity_type|[SteamNetworkingIdentityType](networking#steamnetworkingidentitytype)|The kind of identity.|
|steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID, or 0 if the identity isn't a Steam ID.|
|identity_string|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identity as text, for example `"steamid:76561197960287930"`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingSendResult

This struct holds the result of sending a message to one connection with [steam_networking_sockets_send_messages](networking#steam_networking_sockets_send_messages).

This struct is referenced by the following functions:

* [steam_networking_sockets_send_messages](networking#steam_networking_sockets_send_messages)

<br>

|Member|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection the message was sent on.|
|result|[SteamApiResult](api#steamapiresult)|`SteamApiResult.OK` if the message was sent, otherwise why it wasn't (see [SendMessageToConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SendMessageToConnection) for the possible results).|
|message_number|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number given to the message if it was sent, 0 if it wasn't. Each lane of a connection numbers its messages separately.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingRealTimeLaneStatus

> **Steamworks Struct**: [SteamNetConnectionRealTimeLaneStatus_t](https://partner.steamgames.com/doc/api/steamnetworkingtypes#SteamNetConnectionRealTimeLaneStatus_t)

This struct holds the queue of one lane of a connection, in [SteamNetworkingRealTimeStatus](networking#steamnetworkingrealtimestatus).

This struct is referenced by the following structs:

* [SteamNetworkingRealTimeStatus](networking#steamnetworkingrealtimestatus)

<br>

|Member|Type|Description|
|----|----|----|
|pending_unreliable|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The bytes of unreliable messages waiting to be sent on this lane.|
|pending_reliable|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The bytes of reliable messages waiting to be sent on this lane.|
|sent_unacked_reliable|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The bytes of reliable messages sent on this lane but not yet acknowledged.|
|queue_time_usec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|About how long a message sent on this lane now would wait before being sent, in microseconds.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingSocketsStatusChanged

> **Steamworks Struct**: [ISteamNetworkingSockets::SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t)

This struct holds the data passed to a callback that is posted whenever a connection is created, destroyed, or changes state. The `info` field will contain a complete description of the connection at the time the change occurred and the callback was posted. In particular, `info.state` will have the new connection state.

This struct is referenced by the following functions:

* [steam_networking_sockets_set_callback_connection_status_changed](networking#steam_networking_sockets_set_callback_connection_status_changed)

<br>

|Member|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle.|
|old_state|[SteamNetworkingConnectionState](networking#steamnetworkingconnectionstate)|The prevoius state. (current state is in `info.state`)|
|info|[SteamNetworkingSocketsConnectionInfo](networking#steamnetworkingsocketsconnectioninfo)|Full connection info.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingRealTimeStatus

> **Steamworks Struct**: [SteamNetConnectionRealTimeStatus_t](https://partner.steamgames.com/doc/api/steamnetworkingtypes#SteamNetConnectionRealTimeStatus_t)

This struct holds the real-time state of a connection, returned by [steam_networking_sockets_get_connection_real_time_status](networking#steam_networking_sockets_get_connection_real_time_status).

This struct is referenced by the following functions:

* [steam_networking_sockets_get_connection_real_time_status](networking#steam_networking_sockets_get_connection_real_time_status)

<br>

|Member|Type|Description|
|----|----|----|
|state|[SteamNetworkingConnectionState](networking#steamnetworkingconnectionstate)|The state of the connection.|
|ping|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current ping, in milliseconds.|
|connection_quality_local|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The share of packets from the other end that arrived, from 0 to 1, or a negative value if not known.|
|connection_quality_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The share of packets to the other end that arrived, as the other end reports it, from 0 to 1, or a negative value if not known.|
|out_packets_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current rate of packets sent.|
|out_bytes_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current rate of bytes sent.|
|in_packets_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current rate of packets received.|
|in_bytes_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current rate of bytes received.|
|send_rate_bytes_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The estimated rate the connection can send at, in bytes per second.|
|pending_unreliable|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The bytes of unreliable messages waiting to be sent.|
|pending_reliable|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The bytes of reliable messages waiting to be sent.|
|sent_unacked_reliable|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The bytes of reliable messages sent but not yet acknowledged, which may need to be sent again.|
|queue_time_usec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|About how long a message sent now would wait before being sent, in microseconds. With more than one lane, use each lane's value instead.|
|lanes|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamNetworkingRealTimeLaneStatus](networking#steamnetworkingrealtimelanestatus)|The queues of the lanes asked for, from lane 0.|

<br>


---
