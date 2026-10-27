<a id="top"></a>

# **Networking Sockets**

> **Steamworks Interface**: [ISteamNetworkingSockets](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets)

The Networking Sockets module of the Steam extension provides a networking API similar to Berkeley sockets, but for games.

* It's a connection-oriented API (like TCP, not UDP). When sending and receiving messages, the peer is identified using a connection handle.
* But unlike TCP, it's message-oriented, not stream-oriented. (The boundaries between the messages are maintained by the API.)
* Both reliable and unreliable messages are supported.
* Large messages are split into multiple packets, small messages are combined into fewer packets.
* A robust ACK / reassembly / retransmission strategy.
* Strong encryption and authentication. When a player connects, you can be sure that if a certain SteamID is authenticated, that someone who has access to that person's account has authorized the connection. Eavesdropping / tampering requires hacking into the VAC-secured process. Impersonation requires access to the target's computer.
* Supports relayed connections through the Valve network. This prevents IP addresses from being revealed, protecting your players and gameservers from attack.
* Also supports standard connectivity over plain UDP using IPv4 or IPv6.

See: [Steam Networking](https://partner.steamgames.com/doc/features/multiplayer/networking)

## Connection Status Callback

This callback is triggered *any* time a connection changes state. This includes new incoming connections, successful outgoing connections, disconnections, failures, and transitions between internal states.

Steam will invoke this callback automatically whenever:

1. A remote peer starts connecting to your listen socket (incoming P2P or IP connection request)
2. You call [steam_net_sockets_connect_p2p](networking_sockets#steam_net_sockets_connect_p2p) or [steam_net_sockets_connect_by_ip](networking_sockets#steam_net_sockets_connect_by_ip) and the connection progresses through states:
  * Connecting
  * Finding Route
  * Connected
3. The connection encounters a problem:
  * Timed out
  * Lost route
  * Ended by peer
  * Rejected
4. You call [steam_net_sockets_accept_connection](networking_sockets#steam_net_sockets_accept_connection), [steam_net_sockets_close_connection](networking_sockets#steam_net_sockets_close_connection), etc.
5. Steam networking changes internal routing state (e.g., switching to relays, NAT punch-through events)

The extension will trigger a [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) of `event_type` `"steam_net_message_on_state_change"` for callbacks of this type.


## Basic Sockets

These are the basic functions for working with sockets:

* [steam_net_sockets_create_listen_socket_ip](networking_sockets#steam_net_sockets_create_listen_socket_ip)
* [steam_net_sockets_connect_by_ip](networking_sockets#steam_net_sockets_connect_by_ip)
* [steam_net_sockets_create_listen_socket_p2p](networking_sockets#steam_net_sockets_create_listen_socket_p2p)
* [steam_net_sockets_connect_p2p](networking_sockets#steam_net_sockets_connect_p2p)
* [steam_net_sockets_accept_connection](networking_sockets#steam_net_sockets_accept_connection)
* [steam_net_sockets_close_connection](networking_sockets#steam_net_sockets_close_connection)
* [steam_net_sockets_close_listen_socket](networking_sockets#steam_net_sockets_close_listen_socket)

## Socket Pair (Local Connection)

These functions allow working with socket pairs:

* [steam_net_sockets_create_socket_pair](networking_sockets#steam_net_sockets_create_socket_pair)

## Send / Receive Messages

The following functions can be used to send/receive messages:

* [steam_net_sockets_send_message](networking_sockets#steam_net_sockets_send_message)
* [steam_net_sockets_send_messages](networking_sockets#steam_net_sockets_send_messages)
* [steam_net_sockets_flush_messages_on_connection](networking_sockets#steam_net_sockets_flush_messages_on_connection)
* [steam_net_sockets_recv_messages_on_connection](networking_sockets#steam_net_sockets_recv_messages_on_connection)

## Poll Groups

The following functions can be used to create and use poll groups:

* [steam_net_sockets_create_poll_group](networking_sockets#steam_net_sockets_create_poll_group)
* [steam_net_sockets_destroy_poll_group](networking_sockets#steam_net_sockets_destroy_poll_group)
* [steam_net_sockets_set_connection_poll_group](networking_sockets#steam_net_sockets_set_connection_poll_group)
* [steam_net_sockets_recv_messages_on_poll_group](networking_sockets#steam_net_sockets_recv_messages_on_poll_group)

## Connection Info

The following functions provide info about a connection:

* [steam_net_sockets_get_connection_info](networking_sockets#steam_net_sockets_get_connection_info)
* [steam_net_sockets_get_connection_real_time_status](networking_sockets#steam_net_sockets_get_connection_real_time_status)
* [steam_net_sockets_get_detailed_connection_status](networking_sockets#steam_net_sockets_get_detailed_connection_status)

## User Data / Connection Name

These functions get info on user data and the connection name:

* [steam_net_sockets_set_connection_user_data](networking_sockets#steam_net_sockets_set_connection_user_data)
* [steam_net_sockets_get_connection_user_data](networking_sockets#steam_net_sockets_get_connection_user_data)
* [steam_net_sockets_set_connection_name](networking_sockets#steam_net_sockets_set_connection_name)
* [steam_net_sockets_get_connection_name](networking_sockets#steam_net_sockets_get_connection_name)

## Connection Lanes

The following function allows configuring connection lanes:

* [steam_net_sockets_configure_connection_lanes](networking_sockets#steam_net_sockets_configure_connection_lanes)

## Addresses / Identity / Auth

These functions are used to work with addresses, identities and authentication:

* [steam_net_sockets_get_listen_socket_address](networking_sockets#steam_net_sockets_get_listen_socket_address)
* [steam_net_sockets_get_identity](networking_sockets#steam_net_sockets_get_identity)
* [steam_net_sockets_init_authentication](networking_sockets#steam_net_sockets_init_authentication)
* [steam_net_sockets_get_authentication_status](networking_sockets#steam_net_sockets_get_authentication_status)

## Constants

These are the constants used by the Steam extension's networking sockets and messages modules:

* [steam_net_fake_ip_type](networking_sockets#steam_net_fake_ip_type)
* [steam_net_identity_type](networking_sockets#steam_net_identity_type)
* [steam_net_availability](networking_sockets#steam_net_availability)
* [steam_net_send_flag](networking_sockets#steam_net_send_flag)
* [steam_net_connection_state](networking_sockets#steam_net_connection_state)

## Structs

These are the structs used by the Steam extension's networking sockets and messages modules:

* [Identity](networking_sockets#identity)
* [ConnectionInfo](networking_sockets#connectioninfo)
* [ConnectionRealTimeStatus](networking_sockets#connectionrealtimestatus)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_create_listen_socket_ip

> **Steam Function**: [ISteamnetworkingSockets::CreateListenSocketIP](https://partner.steamgames.com/doc/api/ISteamnetworkingSockets#CreateListenSocketIP)

This function creates a "server" socket that listens for clients to connect to by calling [steam_net_sockets_connect_by_ip](networking_sockets#steam_net_sockets_connect_by_ip), over ordinary UDP (IPv4 or IPv6). You must select a specific local port to listen on and set it as the port field of the local address.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_create_listen_socket_ip(ip, port)
> ```

|Argument|Type|Description|
|----|----|----|
|ip|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local IP address|
|port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The local port to listen on|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Listen socket handle (>= 0) or -1

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_connect_by_ip

> **Steam Function**: [ISteamNetworkingSockets::ConnectByIPAddress](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ConnectByIPAddress)

This function creates a connection and begins talking to a "server" over UDP at the given IPv4 or IPv6 address. The remote host must be listening with a matching call to [steam_net_sockets_create_listen_socket_ip](networking_sockets#steam_net_sockets_create_listen_socket_ip) on the specified port.

A [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) will be triggered when we start connecting, and then another one on either timeout or successful connection.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_net_sockets_connect_by_ip(ip, port)
> ```

|Argument|Type|Description|
|----|----|----|
|ip|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The IP address to connect to|
|port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The port to connect to|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Connection handle (>= 0) or -1

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered whenever a connection is created, destroyed, or changes state.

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

# steam_net_sockets_create_listen_socket_p2p

> **Steam Function**: [ISteamNetworkingSockets::CreateListenSocketP2P](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CreateListenSocketP2P)

This function works like [steam_net_sockets_create_listen_socket_ip](networking_sockets#steam_net_sockets_create_listen_socket_ip), but clients will connect using [steam_net_sockets_connect_p2p](networking_sockets#steam_net_sockets_connect_p2p). The connection will be relayed through the Valve network.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_create_listen_socket_p2p(local_virtual_port)
> ```

|Argument|Type|Description|
|----|----|----|
|local_virtual_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This specifies how clients can connect to this socket using [steam_net_sockets_connect_p2p](networking_sockets#steam_net_sockets_connect_p2p). It's very common for applications to only have one listening socket; in that case, use zero. If you need to open multiple listen sockets and have clients be able to connect to one or the other, then this should be a small integer (<1000) unique to each listen socket you create.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Listen socket handle (>= 0) or -1

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_connect_p2p

> **Steam Function**: [ISteamNetworkingSockets::ConnectP2P](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ConnectP2P)

This function begins connecting to a peer that is identified using a platform-specific identifier. This uses the default rendezvous service, which depends on the platform and library configuration. (E.g. on Steam, it goes through the Steam backend.) The traffic is relayed over the Steam Datagram Relay network.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_net_sockets_connect_p2p(steam_id64, virtual_port)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id64|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The SteamID to connect to|
|virtual_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The virtual port to use|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Connection handle (>= 0) or -1

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered whenever a connection is created, destroyed, or changes state.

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

# steam_net_sockets_accept_connection

> **Steam Function**: [ISteamNetworkingSockets::AcceptConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#AcceptConnection)

This function accepts an incoming connection that has been received on a listen socket.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_net_sockets_accept_connection(connection)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The Steam [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) code

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered whenever a connection is created, destroyed, or changes state.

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

# steam_net_sockets_close_connection

> **Steam Function**: [ISteamNetworkingSockets::CloseConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CloseConnection)

This function disconnects from the remote host and invalidates the connection handle. Any unread data on the connection is discarded.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_net_sockets_close_connection(connection, reason, debug=undefined, linger)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection to a peer|
|reason|[steam_net_connection_state](networking_sockets#steam_net_connection_state)|An application defined code that will be received on the other end and recorded (when possible) in backend analytics|
|debug|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An optional human-readable diagnostic string that will be received by the remote host and recorded (when possible) in backend analytics|
|linger|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Set to `true` to attempt to deliver any remaining outbound reliable messages before actually closing the connection. Otherwise any unsent reliable data is discarded.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered whenever a connection is created, destroyed, or changes state.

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

# steam_net_sockets_close_listen_socket

> **Steam Function**: [ISteamNetworkingSockets::CloseListenSocket](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CloseListenSocket)

This function destroys a listen socket. All the connections that were accepted on the listen socket are closed ungracefully.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_close_listen_socket(listen_socket)
> ```

|Argument|Type|Description|
|----|----|----|
|listen_socket|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The listen socket to destroy|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_create_socket_pair

> **Steam Function**: [ISteamNetworkingSockets::CreateSocketPair](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CreateSocketPair)

This function creates a pair of connections that are talking to each other, e.g. a loopback connection. This is very useful for testing, or so that your client/server code can work the same even when you are running a local "server".

The two connections will immediately be placed into the connected state, and no callbacks will be posted immediately. After this, if you close either connection, the other connection will receive a callback, exactly as if they were communicating over the network. You must close *both* sides in order to fully clean up the resources!

Note that this extension function doesn't support assigning a specific identity to either connection.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_create_socket_pair(use_loopback)
> ```

|Argument|Type|Description|
|----|----|----|
|use_loopback|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Set to `true` to cause the socket pair to send packets through the local network loopback device (127.0.0.1) on ephemeral ports. Fake lag and loss are supported in this case, and CPU time is expended to encrypt and decrypt.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)

An array holding a struct for each connection, with each struct having `connection` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)), `identity` ([String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)) and `loopback` ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) variables

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_send_message

> **Steam Function**: [ISteamNetworkingSockets::SendMessageToConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SendMessageToConnection)

This function sends a single message to the remote host on the specified connection.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_send_message(connection, buffer, size, send_flags)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection to send the message to|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer holding the message data to send|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to send|
|send_flags|[steam_net_send_flag](networking_sockets#steam_net_send_flag)|A bitmask of send flags. Determines the delivery guarantees that will be provided, when data should be buffered, etc.|

<br>

**Returns:**

> [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)

A struct holding the Steam [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) code (`result`) and the message number assigned to the message (`message_id`), if sending was successful

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_send_messages

> **Steam Function**: [ISteamNetworkingSockets::SendMessages](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SendMessages)

This function sends the same message to all connections in the provided array. This is the most efficient way to send messages.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_send_messages(connection_array, buffer, size, send_flags, lane=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|connection_array|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array storing the connection handles|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer holding the message data to send|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to send (-1 sends all of the buffer's contents)|
|send_flags|[steam_net_send_flag](networking_sockets#steam_net_send_flag)|A bitmask of send flags. Determines the delivery guarantees that will be provided, when data should be buffered, etc.|
|lane|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lane to use|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The Steam [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) code, or -1 if an case of an error

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_flush_messages_on_connection

> **Steam Function**: [ISteamNetworkingSockets::FlushMessagesOnConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#FlushMessagesOnConnection)

This function flushes any messages waiting on the Nagle timer and sends them at the next transmission opportunity (often that means right now).

If Nagle is enabled (it's on by default) then when calling [steam_net_sockets_send_message](networking_sockets#steam_net_sockets_send_message) the message will be buffered, up to the Nagle time before being sent, to merge small messages into the same packet. (See k_ESteamNetworkingConfig_NagleTime).

<br>

**Syntax:**

> ```gml
> steam_net_sockets_flush_messages_on_connection(connection)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The Steam [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) code

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_recv_messages_on_connection

> **Steam Function**: [ISteamNetworkingSockets::ReceiveMessagesOnConnection](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ReceiveMessagesOnConnection)

This function fetches the next available message(s) from the given connection (if any) and writes their data to the given buffer. It does this for up to up to `max_messages` messages.

The function returns an array with a struct element containing offset and size for each message.

A `max_size` value can also be specified to limit the number of bytes written.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_recv_messages_on_connection(connection, buffer, max_messages, max_size)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection to receive messages on|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer to write the messages to|
|max_messages|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of messages to retrieve (32 by default, capped to a maximum value of 256)|
|max_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of bytes to write in this function call for all messages combined|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)

An array containing structs with the `offset` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) and `size` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) of each message in the buffer and whether that message was `truncated` or not ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm))

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_create_poll_group

> **Steam Function**: [ISteamNetworkingSockets::CreatePollGroup](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#CreatePollGroup)

This function creates a new poll group.

You should destroy the poll group when you are done using [steam_net_sockets_destroy_poll_group](networking_sockets#steam_net_sockets_destroy_poll_group).

<br>

**Syntax:**

> ```gml
> steam_net_sockets_create_poll_group()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The poll group handle, or -1 in case something went wrong

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_destroy_poll_group

> **Steam Function**: [ISteamNetworkingSockets::DestroyPollGroup](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#DestroyPollGroup)

This function destroys a poll group created with [steam_net_sockets_create_poll_group](networking_sockets#steam_net_sockets_create_poll_group).

<br>

**Syntax:**

> ```gml
> steam_net_sockets_destroy_poll_group(poll_group)
> ```

|Argument|Type|Description|
|----|----|----|
|poll_group|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The poll group handle|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether successful or not

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_set_connection_poll_group

> **Steam Function**: [ISteamNetworkingSockets::SetConnectionPollGroup](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SetConnectionPollGroup)

This function assigns a connection to a poll group. Note that a connection may only belong to a single poll group. Adding a connection to a poll group implicitly removes it from any other poll group it is in.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_set_connection_poll_group(connection, poll_group)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|
|poll_group|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The poll group to assign the connection to|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether successful or not

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_recv_messages_on_poll_group

> **Steam Function**: [ISteamNetworkingSockets::ReceiveMessagesOnPollGroup](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ReceiveMessagesOnPollGroup)

This function is the same as [steam_net_sockets_recv_messages_on_connection](networking_sockets#steam_net_sockets_recv_messages_on_connection), but will return the next messages available on any connection in the poll group. Examine a struct's `connection` to know which connection.

Delivery order of messages among different connections will usually match the order that the last packet was received which completed the message. But this is not a strong guarantee, especially for packets received right as a connection is being assigned to poll group.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_recv_messages_on_poll_group(poll_group, buffer, max_messages, max_size)
> ```

|Argument|Type|Description|
|----|----|----|
|poll_group|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The poll group on which to receive messages|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer to write the messages to|
|max_messages|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of messages to write|
|max_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of bytes to write|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)

An array of structs holding `offset` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) and `size` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)),  `connection` handle ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)), `flags` ([steam_net_send_flag](networking_sockets#steam_net_send_flag)) and `lane` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) of each message

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_get_connection_info

> **Steam Function**: [ISteamNetworkingSockets::GetConnectionInfo](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetConnectionInfo)

This function returns a struct that holds basic information about the high-level state of the connection.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_get_connection_info(connection)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|

<br>

**Returns:**

> [ConnectionInfo](networking_sockets#connectioninfo)

Connection info struct, `undefined` if the information couldn't be retrieved, or the [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) error code if the function returned an error

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_get_connection_real_time_status

> **Steam Function**: [ISteamNetworkingSockets::GetConnectionRealTimeStatus](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetConnectionRealTimeStatus)

This function returns a small set of information about the real-time state of the connection and the queue status of each lane.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_get_connection_real_time_status(connection)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|

<br>

**Returns:**

> [ConnectionRealTimeStatus](networking_sockets#connectionrealtimestatus)

A struct holding real-time info about the connection, the [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) error code if the Steam function returned one, or `undefined` if there was another issue

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_get_detailed_connection_status

> **Steam Function**: [ISteamNetworkingSockets::GetDetailedConnectionStatus](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetDetailedConnectionStatus)

This function returns very detailed connection stats in diagnostic text format. Useful for dumping to a log, etc. The format of this information is subject to change.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_get_detailed_connection_status(connection, buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer to write the data to|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

A string holding the connection status, or `undefined` if an error occurred

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_set_connection_user_data

> **Steam Function**: [ISteamNetworkingSockets::SetConnectionUserData](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SetConnectionUserData)

This function sets connection user data. The data is used in the following places:

* You can query it using [steam_net_sockets_get_connection_user_data](networking_sockets#steam_net_sockets_get_connection_user_data).
* Networking messages (The Steam `SteamNetworkingMessage_t` structure.)
* The [ConnectionInfo](networking_sockets#connectioninfo) struct.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_set_connection_user_data(connection, user_data)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|
|user_data|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user data|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`false` if the handle is invalid, `true` otherwise

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_get_connection_user_data

> **Steam Function**: [ISteamNetworkingSockets::GetConnectionUserData](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetConnectionUserData)

This fetches connection user data. Returns -1 if the handle is invalid or if you haven't set any user data on the connection.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_get_connection_user_data(connection)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_set_connection_name

> **Steam Function**: [ISteamNetworkingSockets::SetConnectionName](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#SetConnectionName)

This function sets a name for the connection, used mostly for debugging.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_set_connection_name(connection, name)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name to use|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_get_connection_name

> **Steam Function**: [ISteamNetworkingSockets::GetConnectionName](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetConnectionName)

This function fetches the connection name, or returns an empty string `""` if the handle is invalid.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_get_connection_name(connection)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_configure_connection_lanes

> **Steam Function**: [ISteamNetworkingSockets::ConfigureConnectionLanes](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#ConfigureConnectionLanes)

This function configures multiple outbound message streams ("lanes") on a connection, and controls head-of-line blocking between them. Messages within a given lane are always sent in the order they are queued, but messages from different lanes may be sent out of order. Each lane has its own message number sequence. The first message sent on each lane will be assigned the number 1.

Each lane has a "priority". Lower priority lanes will only be processed when all higher-priority lanes are empty. The magnitudes of the priority values are not relevant, only their sort order. Higher numeric values take priority over lower numeric values.

Each lane also is assigned a weight, which controls the approximate proportion of the bandwidth that will be consumed by the lane, relative to other lanes of the same priority. (This is assuming the lane stays busy. An idle lane does not build up "credits" to be spent once a message is queued.) This value is only meaningful as a proportion, relative to other lanes with the same priority. For lanes with different priorities, the strict priority order will prevail, and their weights relative to each other are not relevant. Thus, if a lane has a unique priority value, the weight value for that lane is not relevant.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_configure_connection_lanes(connection, lane_count, priorities_buffer, weights_buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|connection|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection handle|
|lane_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of lanes|
|priorities_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|buffer storing the priorities as `buffer_s32` values|
|weights_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|buffer storing the weights as `buffer_u16` values|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_get_listen_socket_address

> **Steam Function**: [ISteamNetworkingSockets::GetListenSocketAddress](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetListenSocketAddress)

This function returns the local IP and port that a listen socket created using [steam_net_sockets_create_listen_socket_ip](networking_sockets#steam_net_sockets_create_listen_socket_ip) is bound to.

Specific IPv6/IPv4 addresses may be returned if you bound the socket to a particular interface.\
An IPv6 address of ::0 means "any IPv4 or IPv6"\
An IPv6 address of ::ffff:0000:0000 means "any IPv4"

<br>

**Syntax:**

> ```gml
> steam_net_sockets_get_listen_socket_address(listen_socket)
> ```

|Argument|Type|Description|
|----|----|----|
|listen_socket|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The listen socket|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

A string holding the address as "ip:port", or an empty string `""` if the handle is invalid or the information is not available for that type of listen socket

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_get_identity

> **Steam Function**: [ISteamNetworkingSockets::GetIdentity](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetIdentity)

This function gets the identity assigned to this interface.

E.g. on Steam, this is the user's SteamID, or for the gameserver interface, the SteamID assigned to the gameserver. Returns `false` in the `success` key if we don't know our identity yet. (E.g. GameServer has not logged in. On Steam, the user will know their SteamID even if they are not signed into Steam.)

<br>

**Syntax:**

> ```gml
> steam_net_sockets_get_identity()
> ```

<br>

**Returns:**

> [Identity](networking_sockets#identity)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_init_authentication

> **Steam Function**: [ISteamNetworkingSockets::InitAuthentication](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#InitAuthentication)

This function indicates our desire to be ready participate in authenticated communications. If we are currently not ready, then steps will be taken to obtain the necessary certificates. (This includes a certificate for us, as well as any CA certificates needed to authenticate peers.)

You can use [steam_net_sockets_get_authentication_status](networking_sockets#steam_net_sockets_get_authentication_status) to monitor the status.

Returns the current value that would be returned from [steam_net_sockets_get_authentication_status](networking_sockets#steam_net_sockets_get_authentication_status).

<br>

**Syntax:**

> ```gml
> steam_net_sockets_init_authentication()
> ```

<br>

**Returns:**

> [steam_net_availability](networking_sockets#steam_net_availability)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_sockets_get_authentication_status

> **Steam Function**: [ISteamNetworkingSockets::GetAuthenticationStatus](https://partner.steamgames.com/doc/api/ISteamNetworkingSockets#GetAuthenticationStatus)

This function queries our readiness to participate in authenticated communications.

<br>

**Syntax:**

> ```gml
> steam_net_sockets_get_authentication_status()
> ```

<br>

**Returns:**

> [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)

A struct containing variables `availability` ([steam_net_availability](networking_sockets#steam_net_availability)) and `debug_message` ([String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)), or `undefined` if the status could not be retrieved

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_fake_ip_type

> **Steamworks**: [ESteamNetworkingFakeIPType]()

This set of constants hold the types of fake IP.

> [!NOTE]
>
>  Alternatively, you can use the `STEAMWORKS_NET_FAKE_IP_TYPE` enum.

These constants are referenced by the following functions:

* [steam_net_messages_register_callbacks](networking_messages#steam_net_messages_register_callbacks)

<br>

|Member|Description|
|----|----|
|`steam_net_fake_ip_type_invalid`|Error, argument was not even an IP address, etc.|
|`steam_net_fake_ip_type_not_fake`|Argument was a valid IP, but was not from the reserved "fake" range|
|`steam_net_fake_ip_type_global_ipv4`|Globally unique (for a given app) IPv4 address. Address space managed by Steam|
|`steam_net_fake_ip_type_local_ipv4`|Locally unique IPv4 address. Address space managed by the local process. For internal use only; should not be shared!|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_identity_type

> **Steamworks Enumeration**: [ESteamNetworkingIdentityType](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetworkingIdentityType)

This set of constants holds the different types of identities that a remote host can have. Most of the time on Steam, this will be a SteamID. However, in some cases you can disable authentication, in which case a more generic identity will be used.

> [!NOTE]
>
>  Alternatively, you can use the `STEAMWORKS_NET_IDENTITY_TYPE` enum.

These constants are referenced by the following functions:

* [steam_net_messages_register_callbacks](networking_messages#steam_net_messages_register_callbacks)

These constants are referenced by the following structs:

* [Identity](networking_sockets#identity)

<br>

|Member|Description|
|----|----|
|`steam_net_identity_type_invalid`|Dummy/unknown/invalid|
|`steam_net_identity_type_steam_id`|64-bit SteamID|
|`steam_net_identity_type_xbox_pairwise_id`|64-bit SteamID|
|`steam_net_identity_type_sony_psn`|64-bit SteamID|
|`steam_net_identity_type_ip_address`|Use an IP address (and port) as the "identity".|
|`steam_net_identity_type_generic_string`|Generic string. It's up to your app to interpret this.|
|`steam_net_identity_type_generic_bytes`|Generic binary blobs. It's up to your app to interpret this.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_availability

> **Steamworks Enumeration**: [ESteamNetworkingAvailability]()

This set of constants holds the different states of networking availability.

> [!NOTE]
>
>  Alternatively, you can use the `STEAMWORKS_NET_AVAILABILITY` enum.

These constants are referenced by the following functions:

* [steam_net_sockets_init_authentication](networking_sockets#steam_net_sockets_init_authentication)

<br>

|Member|Description|
|----|----|
|`steam_net_availability_cannot_try`|A dependent resource is missing, so this service is unavailable. (E.g. we cannot talk to routers because Internet is down or we don't have the network config.)|
|`steam_net_availability_failed`|We have tried for enough time that we would expect to have been successful by now. We have never been successful.|
|`steam_net_availability_previously`|We tried and were successful at one time, but now it looks like we have a problem.|
|`steam_net_availability_retrying`|We previously failed and are currently retrying.|
|`steam_net_availability_never_tried`|We don't know because we haven't ever checked/tried.|
|`steam_net_availability_waiting`|We're waiting on a dependent resource to be acquired. (E.g. we cannot obtain a cert until we are logged into Steam. We cannot measure latency to relays until we have the network config.)|
|`steam_net_availability_attempting`|We're actively trying now, but are not yet successful.|
|`steam_net_availability_current`|Resource is online/available.|
|`steam_net_availability_unknown`|Internal dummy/sentinel, or value is not applicable in this context|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_send_flag

> **Steamworks Flags**: [k_nSteamNetworkingSend_*](https://partner.steamgames.com/doc/api/steamnetworkingtypes#message_sending_flags)

These constants are used in bitmask parameters to functions for message sending such as [steam_net_sockets_send_message](networking_sockets#steam_net_sockets_send_message).

> [!NOTE]
>
>  Alternatively, you can use the `STEAMWORKS_NET_SEND_FLAG` enum.

These constants are referenced by the following functions:

* [steam_net_messages_register_callbacks](networking_messages#steam_net_messages_register_callbacks)
* [steam_net_messages_send](networking_messages#steam_net_messages_send)
* [steam_net_sockets_send_message](networking_sockets#steam_net_sockets_send_message)
* [steam_net_sockets_send_messages](networking_sockets#steam_net_sockets_send_messages)

These constants are referenced by the following structs:

* [ConnectionInfo](networking_sockets#connectioninfo)

<br>

|Member|Description|
|----|----|
|`steam_net_send_flag_unreliable`|Send the message unreliably. Can be lost. Messages *can* be larger than a single MTU (UDP packet), but there is no retransmission, so if any piece of the message is lost, the entire message will be dropped.|
|`steam_net_send_flag_no_nagle`|Disable [Nagle's algorithm](https://en.wikipedia.org/wiki/Nagle%27s_algorithm).|
|`steam_net_send_flag_unreliable_no_nagle`|Send a message unreliably, bypassing Nagle's algorithm for this message and any messages currently pending on the Nagle timer.|
|`steam_net_send_flag_no_delay`|If the message cannot be sent very soon (because the connection is still doing some initial handshaking, route negotiations, etc), then just drop it. This is only applicable for unreliable messages. Using this flag on reliable messages is invalid.|
|`steam_net_send_flag_unreliable_no_delay`|Send an unreliable message, but if it cannot be sent relatively quickly, just drop it instead of queuing it. This is useful for messages that are not useful if they are excessively delayed, such as voice data.|
|`steam_net_send_flag_reliable`|Reliable message send. Can send up to k_cbMaxSteamNetworkingSocketsMessageSizeSend bytes in a single message. Does fragmentation/re-assembly of messages under the hood, as well as a sliding window for efficient sends of large chunks of data.|
|`steam_net_send_flag_reliable_no_nagle`|Send a message reliably, but bypass Nagle's algorithm.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_net_connection_state

> **Steamworks Enumeration**: [ESteamNetworkingConnectionState](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetworkingConnectionState)

This enumeration holds the possible high level connection states.

> [!NOTE]
>
>  Alternatively, you can use the `STEAMWORKS_NET_CONNECTION_STATE` enum.

These constants are referenced by the following functions:

* [steam_net_messages_register_callbacks](networking_messages#steam_net_messages_register_callbacks)
* [steam_net_sockets_connect_by_ip](networking_sockets#steam_net_sockets_connect_by_ip)
* [steam_net_sockets_connect_p2p](networking_sockets#steam_net_sockets_connect_p2p)
* [steam_net_sockets_accept_connection](networking_sockets#steam_net_sockets_accept_connection)
* [steam_net_sockets_close_connection](networking_sockets#steam_net_sockets_close_connection)

These constants are referenced by the following structs:

* [ConnectionInfo](networking_sockets#connectioninfo)
* [ConnectionRealTimeStatus](networking_sockets#connectionrealtimestatus)

<br>

|Member|Description|
|----|----|
|`steam_net_connection_state_none`|Dummy value used to indicate an error condition in the API. Specified connection doesn't exist or has already been closed.|
|`steam_net_connection_state_connecting`|We are trying to establish whether peers can talk to each other, whether they WANT to talk to each other, perform basic auth, and exchange crypt keys.|
|`steam_net_connection_state_find_route`|Some connection types use a back channel or trusted 3rd party for earliest communication. If the server accepts the connection, then these connections switch into the rendezvous state. During this state, we still have not yet established an end-to-end route (through the relay network), and so if you send any messages unreliable, they are going to be discarded.|
|`steam_net_connection_state_connected`|We've received communications from our peer (and we know who they are) and are all good.|
|`steam_net_connection_state_closed_by_peer`|Connection has been closed by our peer, but not closed locally.|
|`steam_net_connection_state_problem_detected_locally`|A disruption in the connection has been detected locally. (E.g. timeout, local internet connection disrupted, etc.)|
|`steam_net_connection_state_fin_wait`|We've disconnected on our side, and from an API perspective the connection is closed. No more data may be sent or received.  All reliable data has been flushed, or else we've given up and discarded it. We do not yet know for sure that the peer knows the connection has been closed.|
|`steam_net_connection_state_linger`|We've disconnected on our side, and from an API perspective the connection is closed. No more data may be sent or received.  From a network perspective, however, on the wire, we have not yet given any indication to the peer that the connection is closed. We are in the process of flushing out the last bit of reliable data.  Once that is done, we will inform the peer that the connection has been closed, and transition to the `FIN_WAIT` state.|
|`steam_net_connection_state_dead`|Connection is completely inactive and ready to be destroyed.|
|`steam_net_connection_state_terminated`|Connection was terminated|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# Identity

> **Steamworks Struct**: [SteamNetworkingIdentity](https://partner.steamgames.com/doc/api/steamnetworkingtypes#SteamNetworkingIdentity)

This struct represents an abstract way to represent the identity of a network host.

This struct is referenced by the following functions:

* [steam_net_sockets_get_identity](networking_sockets#steam_net_sockets_get_identity)

<br>

|Member|Type|Description|
|----|----|----|
|type|[steam_net_identity_type](networking_sockets#steam_net_identity_type)|The type of identity|
|type_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identity type as a string|
|identity_string|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable string version of the identity. This is suitable for debug messages or any other time you need to encode the identity as a string. It has a URL-like format (type:<type-data>).|
|steam_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The SteamID as a raw 64-bit number|
|xbox_pairwise_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Publisher-specific user identity, as string|
|psn_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|64-bit PSN ID|
|generic_string|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A generic string value|
|generic_bytes|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A Base64-encoded string holding generic byte data|
|generic_bytes_len|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The number of bytes in `generic_bytes`|
|ip|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identity's IP address|
|is_local_host|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if this identity is localhost, `false` otherwise|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# ConnectionInfo

> **Steamworks Struct**: [SteamNetConnectionInfo_t](https://partner.steamgames.com/doc/api/steamnetworkingtypes#SteamNetConnectionInfo_t)

This struct describes the state of a connection.

This struct is referenced by the following functions:

* [steam_net_sockets_get_connection_info](networking_sockets#steam_net_sockets_get_connection_info)

<br>

|Member|Type|Description|
|----|----|----|
|state|[steam_net_connection_state](networking_sockets#steam_net_connection_state)|The connection state|
|end_reason|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The reason the connection was ended (one of [ESteamNetConnectionEnd](https://partner.steamgames.com/doc/api/steamnetworkingtypes#ESteamNetConnectionEnd))|
|flags|[steam_net_send_flag](networking_sockets#steam_net_send_flag)|A bitmask of the flags|
|user_data|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Arbitrary user data set by the local application code|
|listen_socket|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The listen socket|
|remote_pop|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|What data center is the remote host in?  (0 if we don't know.)|
|relay_pop|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|What relay are we using to communicate with the remote host? (0 if not applicable.)|
|remote_identity|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Who is on the other end?  Depending on the connection type and phase of the connection, we might not know|
|remote_addr|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Remote address. Might be all 0's if we don't know it, or if this is N/A. (E.g. Basically everything except direct UDP connection.)|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Debug description. This includes the connection handle, connection type (and peer information), and the app name. This string is used in various internal logging messages.|
|debug|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Human-readable, but non-localized explanation for connection termination or problem.  This is intended for debugging / diagnostic purposes only, not to display to users. It might have some details specific to the issue.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# ConnectionRealTimeStatus

> **Steamworks Struct**: [SteamNetConnectionRealTimeStatus_t]()

This struct holds information on the connection state.

This struct is referenced by the following functions:

* [steam_net_sockets_get_connection_real_time_status](networking_sockets#steam_net_sockets_get_connection_real_time_status)

<br>

|Member|Type|Description|
|----|----|----|
|state|[steam_net_connection_state](networking_sockets#steam_net_connection_state)|The high level state of the connection|
|ping|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current ping (ms)|
|local_quality|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Connection quality measured locally, 0...1. (Percentage of packets delivered end-to-end in order).|
|remote_quality|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Packet delivery success rate as observed from remote host|
|out_packets_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Current out packets per second from recent history|
|out_bytes_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Current out bytes per second from recent history|
|in_packets_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Current in packets per second from recent history|
|in_bytes_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Current in bytes per second from recent history|
|send_rate_bytes_per_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Estimate rate that we believe that we can send data to our peer.|
|pending_unreliable|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of bytes pending to be sent. This is data that you have recently requested to be sent but has not yet actually been put on the wire.|
|pending_reliable|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This number also includes data that was previously placed on the wire, but has now been scheduled for re-transmission.|
|sent_unacked_reliable|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of bytes of reliable data that has been placed the wire, but for which we have not yet received an acknowledgment, and thus we may have to re-transmit.|
|queue_time_usec|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If you queued a message right now, approximately how long would that message wait in the queue before we actually started putting its data on the wire in a packet?|

<br>


---
