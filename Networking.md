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
* [steam_networking_sockets_flush_messages_on_connection](networking#steam_networking_sockets_flush_messages_on_connection)
* [steam_networking_sockets_receive_messages_on_connection](networking#steam_networking_sockets_receive_messages_on_connection)
* [steam_networking_sockets_get_connection_info](networking#steam_networking_sockets_get_connection_info)
* [steam_networking_sockets_get_detailed_connection_status](networking#steam_networking_sockets_get_detailed_connection_status)
* [steam_networking_sockets_run_callbacks](networking#steam_networking_sockets_run_callbacks)
* [steam_networking_sockets_create_socket_pair](networking#steam_networking_sockets_create_socket_pair)
* [steam_networking_sockets_create_listen_socket_p2p](networking#steam_networking_sockets_create_listen_socket_p2p)
* [steam_networking_sockets_connect_p2p](networking#steam_networking_sockets_connect_p2p)
* [steam_networking_sockets_get_listen_socket_address](networking#steam_networking_sockets_get_listen_socket_address)
* [steam_networking_sockets_create_poll_group](networking#steam_networking_sockets_create_poll_group)
* [steam_networking_sockets_destroy_poll_group](networking#steam_networking_sockets_destroy_poll_group)
* [steam_networking_sockets_set_connection_poll_group](networking#steam_networking_sockets_set_connection_poll_group)
* [steam_networking_sockets_receive_messages_on_poll_group](networking#steam_networking_sockets_receive_messages_on_poll_group)

## Constants

These are the constants and enums of the Networking module:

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
* [SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_set_callback_session_request

> **Steamworks Function**: N / A

This function sets the function to be called when a remote host is sending us a message, and we do not already have a session with them.

See: [ISteamNetworkingMessages::SteamNetworkingMessagesSessionRequest_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionRequest_t)

See: [SteamNetworkingMessagesSessionRequest](networking#steamnetworkingmessagessessionrequest)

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

This function sets the function to be called when we fail to establish a connection, or we detect that communications have been disrupted in an unusual way. There is no notification when a peer proactively closes the session. ("Closed by peer" is not a concept of UDP-style communications, and ISteamNetworkingMessages is primarily intended to make porting UDP code easy.)

See: [ISteamNetworkingMessages::SteamNetworkingMessagesSessionFailed_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionFailed_t)

See: [SteamNetworkingMessagesSessionFailed](networking#steamnetworkingmessagessessionfailed)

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

This function sends a message to the specified host. If we don't already have a session with that user, a session is implicitly created. There might be some handshaking that needs to happen before we can actually begin sending message data. If this handshaking fails and we can't get through, an error will be posted via the callback [SteamNetworkingMessagesSessionFailed_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionFailed_t).

Sending a message to a host will also implicitly accept any incoming connection from that host.

It is guaranteed that reliable messages to the same host on the same channel will be received by the remote host (if they are received at all) exactly once, and in the same order that they were sent. No other order guarantees exist - unreliable messages may be dropped, received out of order, or received multiple times. Messages on different channels are not guaranteed to be received in the order they were sent.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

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

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamNetworkingMessages::SteamNetworkingMessagesSessionFailed_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionFailed_t)

Posted when we fail to establish a connection, or we detect that communications have been disrupted in an unusual way.

|Key|Type|Description|
|----|----|----|
|result|[SteamNetworkingMessagesSessionFailed](networking#steamnetworkingmessagessessionfailed)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_messages_receive_messages_on_channel

> **Steamworks Function**: [ISteamNetworkingMessages::ReceiveMessagesOnChannel](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#ReceiveMessagesOnChannel)

This function reads the next messages that have been sent from another user via [steam_networking_messages_send_message_to_user](networking#steam_networking_messages_send_message_to_user) on the given channel.

The function returns an array of structs, where each struct contains an offset into the buffer and a size.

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

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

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

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [SteamNetworkingMessagesSessionRequest_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionRequest_t)

Posted when a remote host is sending us a message, and we do not already have a session with them.

|Key|Type|Description|
|----|----|----|
|result|[SteamNetworkingMessagesSessionRequest](networking#steamnetworkingmessagessessionrequest)|The result of the operation.|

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

See: [ISteamNetworkingSockets::SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t)

See: [SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged)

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

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_networking_sockets_create_listen_socket_ip(port)
> ```

|Argument|Type|Description|
|----|----|----|
|port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The local port to bind the listen socket to.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The handle to the listen socket

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamNetworkingSockets::SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t)

Triggered whenever a connection is created, destroyed, or changes state.

|Key|Type|Description|
|----|----|----|
|data|[SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged)|The callback data.|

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

A [SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t) callback will be triggered when we start connecting, and then another one on either timeout or successful connection.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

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

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|data|[SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged)|The callback data.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_networking_sockets_accept_connection

> **Steamworks Function**: [ISteamNetworkingSockets::AcceptConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#AcceptConnection)

This function accepts an incoming connection that has been received on a listen socket.

When a connection attempt is received (perhaps after a few basic handshake packets have been exchanged to prevent trivial spoofing), a connection interface object is created in the `SteamNetworkingConnectionState.Connecting` state and a [SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t) is posted. At this point, your application MUST either accept or close the connection. (It may not ignore it.) Accepting the connection will transition it either into the connected state, or the finding route state, depending on the connection type.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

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

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamNetworkingSockets::SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t)

Posted whenever a connection is created, destroyed, or changes state.

|Key|Type|Description|
|----|----|----|
|result|[SteamNetworkingSocketsStatusChanged](networking#steamnetworkingsocketsstatuschanged)|The result of the operation.|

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

The two connections will immediately be placed into the connected state, and no callbacks will be posted immediately. After this, if you close either connection, the other connection will receive a callback, exactly as if they were communicating over the network. You must close *both* sides in order to fully clean up the resources!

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

This function works like [steam_networking_sockets_receive_messages_on_connection](networking#steam_networking_sockets_receive_messages_on_connection), but it returns messages from any connection in the poll group.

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

# SteamNetworkingIdentityType

> **Steamworks Enum**: [ESteamNetworkingIdentityType](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetworkingIdentityType)

This enum holds the types needed to describe network hosts.

These constants are referenced by the following functions:

* [steam_user_get_auth_session_ticket](user#steam_user_get_auth_session_ticket)

<br>

|Member|Description|
|----|----|
|`Invalid`|Dummy/unknown/invalid|
|`SteamId`|Basic platform-specific identifiers.|
|`IpAddress`|Use IP address (and port) as the "identity".|
|`GenericString`|Generic string.|
|`GenericBytes`|Generic binary blobs.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingConnectionEnd

> **Steamworks Struct**: [ESteamNetConnectionEnd](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetConnectionEnd)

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
|`Local_ManyRelayConnectivity`|We don't have any recent successful communication with any relay. We have evidence of recent failures to communicate with multiple relays.|
|`Local_HostedServerPrimaryRelay`|A hosted server is having trouble talking to the relay that the client was using, so the problem is most likely on our end.|
|`Local_NetworkConfig`|We're not able to get the network config. This is *almost* always a local issue, since the network config comes from the CDN.|
|`Local_Rights`|Steam rejected our request because we don't have rights to do this.|
|`Local_P2P_ICE_NoPublicAddresses`|Local_P2P_ICE_NoPublicAddresses.|
|`Local_Max`|Max system codes value.|
|`Remote_Min`|4xxx: Connection failed or ended, and it appears that the cause does NOT have to do with the local host or their connection to the Internet.  It could be caused by the remote host, or it could be somewhere in between.|
|`Remote_Timeout`|The connection was lost, and as far as we can tell our connection to relevant services (relays) has not been disrupted. This doesn't mean that the problem is "their fault", it just means that it doesn't appear that we are having network issues on our end.|
|`Remote_BadCrypt`|Something was invalid with the cert or crypt handshake info you gave me, I don't understand or like your key types, etc.|
|`Remote_BadCert`|You presented me with a cert that I was able to parseand *technically* we could use encrypted communication. But there was a problem that prevents me from checking your identity or ensuring that somebody int he middle can't observe our communication.|
|`Remote_BadProtocolVersion`|Remote_BadProtocolVersion.|
|`Remote_P2P_ICE_NoPublicAddresses`|Remote_P2P_ICE_NoPublicAddresses.|
|`Remote_Max`|Max "connection failed or ended" value.|
|`Misc_Min`|5xxx: Connection failed for some other reason.|
|`Misc_Generic`|A failure that isn't necessarily the result of a software bug, but that should happen rarely enough that it isn't worth specifically writing UI or making a localized message for. The debug string should contain further details.|
|`Misc_InternalError`|Generic failure that is most likely a software bug.|
|`Misc_Timeout`|The connection to the remote host timed out, but we don't know if the problem is on our end, in the middle, or on their end.|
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

<br>

|Member|Description|
|----|----|
|`None`|Dummy value used to indicate an error condition in the API.|
|`Connecting`|We are trying to establish whether peers can talk to each other, whether they WANT to talk to each other, perform basic auth, and exchange crypt keys.|
|`FindingRoute`|Some connection types use a back channel or trusted 3rd party for earliest communication. If the server accepts the connection, then these connections switch into the rendezvous state. During this state, we still have not yet established an end-to-end route (through the relay network), and so if you send any messages unreliable, they are going to be discarded.|
|`Connected`|We've received communications from our peer (and we know who they are) and are all good.|
|`ClosedByPeer`|Connection has been closed by our peer, but not closed locally.|
|`ProblemDetectedLocally`|A disruption in the connection has been detected locally. (E.g. timeout, local internet connection disrupted, etc.)|
|`FinWait`|We've disconnected on our side, and from an API perspective the connection is closed. No more data may be sent or received. All reliable data has been flushed, or else we've given up and discarded it. We do not yet know for sure that the peer knows the connection has been closed.|
|`Linger`|We've disconnected on our side, and from an API perspective the connection is closed. No more data may be sent or received. From a network perspective, however, on the wire, we have not yet given any indication to the peer that the connection is closed. We are in the process of flushing out the last bit of reliable data. Once that is done, we will inform the peer that the connection has been closed, and transition to the `FinWait` state.|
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
|`TimeoutInitial`|Timeout value (in ms) to use when first connecting|
|`TimeoutConnected`|Timeout value (in ms) to use after connection is established|
|`SendBufferSize`|Upper limit of buffered pending bytes to be sent, if this is reached SendMessage will return `SteamApiResult.LimitExceeded`)|
|`RecvBufferSize`|Upper limit of buffer used for receiving bytes.|
|`RecvBufferMessages`|Upper limit on the number of received messages that will be buffered waiting to be processed by the application. If this limit is exceeded, packets will be dropped.  This is to protect us from a malicious peer flooding us with messages faster than we can pull them off the wire.|
|`RecvMaxMessageSize`|Maximum message size that we are willing to receive. if a client attempts to send us a message larger than this, the connection will be immediately closed.|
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
|`Unauthenticated`|We don't have a certificate for the remote host.|
|`Unencrypted`|Information is being sent out over a wire unencrypted (by this library).|
|`LoopbackBuffers`|Internal loopback buffers. Won't be true for localhost. (You can check the address to determine that.) This implies `Fast`.|
|`Fast`|The connection is "fast" and "reliable". Either internal/localhost (check the address to find out), or the peer is on the same LAN. (Probably. It's based on the address and the ping time, this is actually hard to determine unambiguously).|
|`Relayed`|The connection is relayed somehow (SDR or TURN).|
|`DualWifi`|We're taking advantage of dual-wifi multi-path.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingMessagesSessionRequest

> **Steamworks Struct**: [ISteamNetworkingMessages::SteamNetworkingMessagesSessionRequest_t](https://partner.steamgames.com/doc/api/ISteamNetworkingMessages#SteamNetworkingMessagesSessionRequest_t)

This struct holds information posted when a remote host is sending us a message, and we do not already have a session with them.

This struct is referenced by the following functions:

* [steam_networking_messages_close_session_with_user](networking#steam_networking_messages_close_session_with_user)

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

* [steam_networking_messages_send_message_to_user](networking#steam_networking_messages_send_message_to_user)

<br>

|Member|Type|Description|
|----|----|----|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID associated with the remote identity.|
|end_reason|[SteamNetworkingConnectionEnd](networking#steamnetworkingconnectionend)|Basic cause of the connection termination or problem.|
|debug_msg|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Human-readable, but non-localized explanation for connection termination or problem.  This is intended for debugging / diagnostic purposes only, not to display to users.  It might have some details specific to the issue.|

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
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|For messages received on connections: what connection did this come from? For outgoing messages: what connection to send it to?|
|channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel number the message was received on.|
|flags|[SteamNetworkingSendFlags](networking#steamnetworkingsendflags)|A bitmask of [SteamNetworkingSendFlags](networking#steamnetworkingsendflags). For received messages, only the `SteamNetworkingSendFlags.Reliable` bit is valid. For outbound messages, all bits are relevant.|
|usec_time_received|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Local timestamp when the message was received.|
|message_number|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The message number assigned by the sender. This is not used for outbound messages.|
|conn_user_data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Arbitrary user data that you can use when sending messages using [steam_networking_sockets_send_message_to_connection](networking#steam_networking_sockets_send_message_to_connection).|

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
|end_debug|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Human-readable, but non-localized explanation for connection termination or problem.  This is intended for debugging / diagnostic purposes only, not to display to users.  It might have some details specific to the issue.|
|connection_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Debug description. This includes the connection handle, connection type (and peer information), and the app name. This string is used in various internal logging messages.|
|flags|[SteamNetworkingConnectionInfoFlags](networking#steamnetworkingconnectioninfoflags)|A bitmask of [SteamNetworkingConnectionInfoFlags](networking#steamnetworkingconnectioninfoflags).|
|state|[SteamNetworkingConnectionState](networking#steamnetworkingconnectionstate)|High level state of the connection.|
|steam_id_remote|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID associated with the remote identity.|
|addr_remote|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Remote address. Might be all 0's if we don't know it, or if this is N/A. (E.g. Basically everything except direct UDP connection.)|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamNetworkingSocketsStatusChanged

> **Steamworks Struct**: [ISteamNetworkingSockets::SteamNetConnectionStatusChangedCallback_t](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SteamNetConnectionStatusChangedCallback_t)

This struct holds the data passed to a callback that is posted whenever a connection is created, destroyed, or changes state. The `info` field will contain a complete description of the connection at the time the change occurred and the callback was posted. In particular, `info.state` will have the new connection state.

This struct is referenced by the following functions:

* [steam_networking_sockets_create_listen_socket_ip](networking#steam_networking_sockets_create_listen_socket_ip)
* [steam_networking_sockets_connect_by_ip_address](networking#steam_networking_sockets_connect_by_ip_address)
* [steam_networking_sockets_accept_connection](networking#steam_networking_sockets_accept_connection)

<br>

|Member|Type|Description|
|----|----|----|
|conn|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle.|
|old_state|[SteamNetworkingConnectionState](networking#steamnetworkingconnectionstate)|The prevoius state. (current state is in `info.state`)|
|info|[SteamNetworkingSocketsConnectionInfo](networking#steamnetworkingsocketsconnectioninfo)|Full connection info.|

<br>


---
