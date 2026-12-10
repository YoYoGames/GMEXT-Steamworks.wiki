<a id="top"></a>

# **Matchmaking**

> **Steamworks Interface**: [ISteamMatchmaking](https://partner.steamgames.com/doc/api/ISteamMatchmaking)

This module contains functions for clients to access matchmaking services, favourites, and to operate on game lobbies.

See [Steam Matchmaking & Lobbies](https://partner.steamgames.com/doc/features/multiplayer/matchmaking) for more information.

## Functions

These are the functions of the Matchmaking module:

* [steam_matchmaking_set_callback_lobby_data_update](matchmaking#steam_matchmaking_set_callback_lobby_data_update)
* [steam_matchmaking_clear_callback_lobby_data_update](matchmaking#steam_matchmaking_clear_callback_lobby_data_update)
* [steam_matchmaking_set_callback_lobby_chat_update](matchmaking#steam_matchmaking_set_callback_lobby_chat_update)
* [steam_matchmaking_clear_callback_lobby_chat_update](matchmaking#steam_matchmaking_clear_callback_lobby_chat_update)
* [steam_matchmaking_set_callback_lobby_chat_msg](matchmaking#steam_matchmaking_set_callback_lobby_chat_msg)
* [steam_matchmaking_clear_callback_lobby_chat_msg](matchmaking#steam_matchmaking_clear_callback_lobby_chat_msg)
* [steam_matchmaking_set_callback_lobby_game_created](matchmaking#steam_matchmaking_set_callback_lobby_game_created)
* [steam_matchmaking_clear_callback_lobby_game_created](matchmaking#steam_matchmaking_clear_callback_lobby_game_created)
* [steam_matchmaking_set_callback_lobby_invite](matchmaking#steam_matchmaking_set_callback_lobby_invite)
* [steam_matchmaking_clear_callback_lobby_invite](matchmaking#steam_matchmaking_clear_callback_lobby_invite)
* [steam_matchmaking_create_lobby](matchmaking#steam_matchmaking_create_lobby)
* [steam_matchmaking_join_lobby](matchmaking#steam_matchmaking_join_lobby)
* [steam_matchmaking_request_lobby_list](matchmaking#steam_matchmaking_request_lobby_list)
* [steam_matchmaking_add_request_lobby_list_string_filter](matchmaking#steam_matchmaking_add_request_lobby_list_string_filter)
* [steam_matchmaking_add_request_lobby_list_numerical_filter](matchmaking#steam_matchmaking_add_request_lobby_list_numerical_filter)
* [steam_matchmaking_add_request_lobby_list_near_value_filter](matchmaking#steam_matchmaking_add_request_lobby_list_near_value_filter)
* [steam_matchmaking_add_request_lobby_list_distance_filter](matchmaking#steam_matchmaking_add_request_lobby_list_distance_filter)
* [steam_matchmaking_add_request_lobby_list_result_count_filter](matchmaking#steam_matchmaking_add_request_lobby_list_result_count_filter)
* [steam_matchmaking_get_lobby_by_index](matchmaking#steam_matchmaking_get_lobby_by_index)
* [steam_matchmaking_leave_lobby](matchmaking#steam_matchmaking_leave_lobby)
* [steam_matchmaking_set_lobby_owner](matchmaking#steam_matchmaking_set_lobby_owner)
* [steam_matchmaking_get_lobby_owner](matchmaking#steam_matchmaking_get_lobby_owner)
* [steam_matchmaking_get_num_lobby_members](matchmaking#steam_matchmaking_get_num_lobby_members)
* [steam_matchmaking_get_lobby_member_by_index](matchmaking#steam_matchmaking_get_lobby_member_by_index)
* [steam_matchmaking_set_lobby_data](matchmaking#steam_matchmaking_set_lobby_data)
* [steam_matchmaking_get_lobby_data](matchmaking#steam_matchmaking_get_lobby_data)
* [steam_matchmaking_delete_lobby_data](matchmaking#steam_matchmaking_delete_lobby_data)
* [steam_matchmaking_get_lobby_data_count](matchmaking#steam_matchmaking_get_lobby_data_count)
* [steam_matchmaking_get_lobby_data_by_index](matchmaking#steam_matchmaking_get_lobby_data_by_index)
* [steam_matchmaking_set_lobby_member_data](matchmaking#steam_matchmaking_set_lobby_member_data)
* [steam_matchmaking_get_lobby_member_data](matchmaking#steam_matchmaking_get_lobby_member_data)
* [steam_matchmaking_send_lobby_chat_msg](matchmaking#steam_matchmaking_send_lobby_chat_msg)
* [steam_matchmaking_get_lobby_chat_entry](matchmaking#steam_matchmaking_get_lobby_chat_entry)
* [steam_matchmaking_add_request_lobby_list_filter_slots_available](matchmaking#steam_matchmaking_add_request_lobby_list_filter_slots_available)
* [steam_matchmaking_request_lobby_data](matchmaking#steam_matchmaking_request_lobby_data)
* [steam_matchmaking_set_lobby_joinable](matchmaking#steam_matchmaking_set_lobby_joinable)
* [steam_matchmaking_set_lobby_member_limit](matchmaking#steam_matchmaking_set_lobby_member_limit)
* [steam_matchmaking_get_lobby_member_limit](matchmaking#steam_matchmaking_get_lobby_member_limit)
* [steam_matchmaking_set_lobby_type](matchmaking#steam_matchmaking_set_lobby_type)
* [steam_matchmaking_invite_user_to_lobby](matchmaking#steam_matchmaking_invite_user_to_lobby)
* [steam_matchmaking_set_lobby_game_server](matchmaking#steam_matchmaking_set_lobby_game_server)
* [steam_matchmaking_set_linked_lobby](matchmaking#steam_matchmaking_set_linked_lobby)
* [steam_matchmaking_get_lobby_game_server](matchmaking#steam_matchmaking_get_lobby_game_server)
* [steam_matchmaking_get_favorite_game_count](matchmaking#steam_matchmaking_get_favorite_game_count)
* [steam_matchmaking_get_favorite_game](matchmaking#steam_matchmaking_get_favorite_game)
* [steam_matchmaking_add_favorite_game](matchmaking#steam_matchmaking_add_favorite_game)
* [steam_matchmaking_remove_favorite_game](matchmaking#steam_matchmaking_remove_favorite_game)

## Constants

These are the constants and enums of the Matchmaking module:

* [SteamMatchmakingLobbyType](matchmaking#steammatchmakinglobbytype)
* [SteamMatchmakingLobbyComparison](matchmaking#steammatchmakinglobbycomparison)
* [SteamMatchmakingLobbyDistanceFilter](matchmaking#steammatchmakinglobbydistancefilter)
* [SteamMatchmakingChatMemberStateChange](matchmaking#steammatchmakingchatmemberstatechange)
* [SteamMatchmakingChatRoomEnterResponse](matchmaking#steammatchmakingchatroomenterresponse)

## Structs

These are the structs of the Matchmaking module:

* [SteamMatchmakingLobbyCreated](matchmaking#steammatchmakinglobbycreated)
* [SteamMatchmakingLobbyEnter](matchmaking#steammatchmakinglobbyenter)
* [SteamMatchmakingLobbyMatchList](matchmaking#steammatchmakinglobbymatchlist)
* [SteamMatchmakingLobbyDataUpdate](matchmaking#steammatchmakinglobbydataupdate)
* [SteamMatchmakingLobbyChatUpdate](matchmaking#steammatchmakinglobbychatupdate)
* [SteamMatchmakingLobbyChatMsg](matchmaking#steammatchmakinglobbychatmsg)
* [SteamMatchmakingLobbyGameCreated](matchmaking#steammatchmakinglobbygamecreated)
* [SteamMatchmakingLobbyInvite](matchmaking#steammatchmakinglobbyinvite)
* [SteamMatchmakingLobbyChatEntry](matchmaking#steammatchmakinglobbychatentry)
* [SteamMatchmakingLobbyDataEntry](matchmaking#steammatchmakinglobbydataentry)
* [SteamMatchmakingLobbyGameServer](matchmaking#steammatchmakinglobbygameserver)
* [SteamMatchmakingFavoriteGame](matchmaking#steammatchmakingfavoritegame)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_callback_lobby_data_update

> **Steamworks Function**: N / A

This function sets the function to be called when the lobby metadata has changed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_callback_lobby_data_update(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when lobby data is updated.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMatchmaking::LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

Called when the metadata of a lobby, or of a member of the lobby, has changed.

|Key|Type|Description|
|----|----|----|
|result|[SteamMatchmakingLobbyDataUpdate](matchmaking#steammatchmakinglobbydataupdate)|The details of the update.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_clear_callback_lobby_data_update

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_matchmaking_set_callback_lobby_data_update](matchmaking#steam_matchmaking_set_callback_lobby_data_update).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_clear_callback_lobby_data_update()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_callback_lobby_chat_update

> **Steamworks Function**: N / A

This function sets the function to be called when a lobby chat room state has changed. This is usually sent when a user has joined or left the lobby.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_callback_lobby_chat_update(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a lobby chat update event occurs (a user joins, leaves or disconnects).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMatchmaking::LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

Called when the state of a lobby chat room changes, usually because a user joined or left the lobby.

|Key|Type|Description|
|----|----|----|
|result|[SteamMatchmakingLobbyChatUpdate](matchmaking#steammatchmakinglobbychatupdate)|The details of the change.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_clear_callback_lobby_chat_update

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_matchmaking_clear_callback_lobby_chat_update](matchmaking#steam_matchmaking_clear_callback_lobby_chat_update).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_clear_callback_lobby_chat_update()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_callback_lobby_chat_msg

> **Steamworks Function**: N / A

This function sets the function to be called when a chat (text or binary) message for this lobby has been received. After getting this you must use [steam_matchmaking_get_lobby_chat_entry](matchmaking#steam_matchmaking_get_lobby_chat_entry) to retrieve the contents of this message.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_callback_lobby_chat_msg(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a lobby chat message is received.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMatchmaking::LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

Called when a chat message (text or binary) has been received for a lobby.

|Key|Type|Description|
|----|----|----|
|result|[SteamMatchmakingLobbyChatMsg](matchmaking#steammatchmakinglobbychatmsg)|The details of the received message.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_clear_callback_lobby_chat_msg

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_matchmaking_set_callback_lobby_chat_msg](matchmaking#steam_matchmaking_set_callback_lobby_chat_msg).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_clear_callback_lobby_chat_msg()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_callback_lobby_game_created

> **Steamworks Function**: N / A

This function sets the function to be called when a game server has been set via [steam_matchmaking_set_lobby_game_server](matchmaking#steam_matchmaking_set_lobby_game_server) for all of the members of the lobby to join. It's up to the individual clients to take action on this; the typical game behaviour is to leave the lobby and connect to the specified game server; but the lobby may stay open throughout the session if desired.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_callback_lobby_game_created(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a game server is set for a lobby.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMatchmaking::LobbyGameCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyGameCreated_t)

Called when a game server has been set for the lobby with [steam_matchmaking_set_lobby_game_server](matchmaking#steam_matchmaking_set_lobby_game_server).

|Key|Type|Description|
|----|----|----|
|result|[SteamMatchmakingLobbyGameCreated](matchmaking#steammatchmakinglobbygamecreated)|The details of the game server.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_clear_callback_lobby_game_created

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_matchmaking_set_callback_lobby_game_created](matchmaking#steam_matchmaking_set_callback_lobby_game_created).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_clear_callback_lobby_game_created()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_callback_lobby_invite

> **Steamworks Function**: N / A

This function sets the function to be called when someone has invited you to join a Lobby. Normally you don't need to do anything with this, as the Steam UI will also display a '<user> has invited you to the lobby, join?' notification and message.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_callback_lobby_invite(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the user receives a lobby invitation.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMatchmaking::LobbyInvite_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyInvite_t)

Called when the user has been invited to join a lobby.

|Key|Type|Description|
|----|----|----|
|result|[SteamMatchmakingLobbyInvite](matchmaking#steammatchmakinglobbyinvite)|The details of the invite.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_clear_callback_lobby_invite

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_matchmaking_set_callback_lobby_invite](matchmaking#steam_matchmaking_set_callback_lobby_invite).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_clear_callback_lobby_invite()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_create_lobby

> **Steamworks Function**: [ISteamMatchmaking::CreateLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#CreateLobby)

This function creates a new matchmaking lobby.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_create_lobby(lobby_type, max_members, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_type|[SteamMatchmakingLobbyType](matchmaking#steammatchmakinglobbytype)|The type and visibility of this lobby. This can be changed later via the lobby type setting.|
|max_members|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of players that can join this lobby. This can not be above 250.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMatchmaking::LobbyCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyCreated_t)

Result of our request to create a Lobby. At this point, the lobby has been joined and is ready for use, a [LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t) callback will also be received (since the local user is joining their own lobby).

|Key|Type|Description|
|----|----|----|
|result|[SteamMatchmakingLobbyCreated](matchmaking#steammatchmakinglobbycreated)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_join_lobby

> **Steamworks Function**: [ISteamMatchmaking::JoinLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#JoinLobby)

This function joins an existing lobby.

The lobby Steam ID can be obtained either from a search with [steam_matchmaking_request_lobby_list](matchmaking#steam_matchmaking_request_lobby_list), joining on a friend, or from an invite.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_join_lobby(lobby_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to join.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMatchmaking::LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

Received upon attempting to enter a lobby. Lobby metadata is available to use immediately after receiving this.

|Key|Type|Description|
|----|----|----|
|result|[SteamMatchmakingLobbyEnter](matchmaking#steammatchmakinglobbyenter)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_request_lobby_list

> **Steamworks Function**: [ISteamMatchmaking::RequestLobbyList](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyList)

This function gets a filtered list of relevant lobbies.

There can only be one active lobby search at a time. The old request will be cancelled if a new one is started. Depending on the user's connection to the Steam back-end, this call can take from 300ms to 5 seconds to complete, and has a timeout of 20 seconds.

> [!NOTE]
>
>  To filter the results you MUST call the `steam_matchmaking_add_request_lobby_list_*` functions before calling this. The filters are cleared on each call to this function.

> [!NOTE]
>
>  If [steam_matchmaking_add_request_lobby_list_distance_filter](matchmaking#steam_matchmaking_add_request_lobby_list_distance_filter) is not called, `SteamMatchmakingLobbyDistanceFilter.Default` will be used, which will only find matches in the same or nearby regions.

> [!NOTE]
>
>  This will only return lobbies that are not full, and only lobbies that are `SteamMatchmakingLobbyType.Public` or `SteamMatchmakingLobbyType.Invisible`, and are set to joinable with [steam_matchmaking_set_lobby_joinable](matchmaking#steam_matchmaking_set_lobby_joinable).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_request_lobby_list(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMatchmaking::LobbyMatchList_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyMatchList_t)

Result when requesting the lobby list.

|Key|Type|Description|
|----|----|----|
|result|[SteamMatchmakingLobbyMatchList](matchmaking#steammatchmakinglobbymatchlist)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_add_request_lobby_list_string_filter

> **Steamworks Function**: [ISteamMatchmaking::AddRequestLobbyListStringFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListStringFilter)

This function adds a string comparison filter to the next [steam_matchmaking_request_lobby_list](matchmaking#steam_matchmaking_request_lobby_list) call.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_add_request_lobby_list_string_filter(key, value, comparison)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filter key name to match. This can not be longer than the maximum lobby key length.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string to match.|
|comparison|[SteamMatchmakingLobbyComparison](matchmaking#steammatchmakinglobbycomparison)|The type of comparison to make.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_add_request_lobby_list_numerical_filter

> **Steamworks Function**: [ISteamMatchmaking::AddRequestLobbyListNumericalFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNumericalFilter)

This function adds a numerical comparison filter to the next [steam_matchmaking_request_lobby_list](matchmaking#steam_matchmaking_request_lobby_list) call.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_add_request_lobby_list_numerical_filter(key, value, comparison)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filter key name to match. This can not be longer than the maximum lobby key length.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number to match.|
|comparison|[SteamMatchmakingLobbyComparison](matchmaking#steammatchmakinglobbycomparison)|The type of comparison to make.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_add_request_lobby_list_near_value_filter

> **Steamworks Function**: [ISteamMatchmaking::AddRequestLobbyListNearValueFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNearValueFilter)

This function sorts the results closest to the specified value. Near filters don't actually filter out values, they just influence how the results are sorted. You can specify multiple near filters, with the first near filter influencing the most, and the last near filter influencing the least.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_add_request_lobby_list_near_value_filter(key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filter key name to match. This can not be longer than the maximum lobby key length.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value that lobbies will be sorted on.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_add_request_lobby_list_distance_filter

> **Steamworks Function**: [ISteamMatchmaking::AddRequestLobbyListDistanceFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListDistanceFilter)

This function sets the physical distance within which to search for lobbies. This is based on the user's IP address and an IP location map on the Steam back-end.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_add_request_lobby_list_distance_filter(distance)
> ```

|Argument|Type|Description|
|----|----|----|
|distance|[SteamMatchmakingLobbyDistanceFilter](matchmaking#steammatchmakinglobbydistancefilter)|Specifies the maximum distance.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_add_request_lobby_list_result_count_filter

> **Steamworks Function**: [ISteamMatchmaking::AddRequestLobbyListResultCountFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListResultCountFilter)

This function sets the maximum number of lobbies to return. The lower the count the faster it is to download the lobby results & details to the client.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_add_request_lobby_list_result_count_filter(max_results)
> ```

|Argument|Type|Description|
|----|----|----|
|max_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of lobbies to return.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_by_index

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyByIndex)

This function gets the Steam ID of the lobby at the specified index after receiving the [steam_matchmaking_request_lobby_list](matchmaking#steam_matchmaking_request_lobby_list) results.

> [!NOTE]
>
>  This should only be called after a [LobbyMatchList_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyMatchList_t) call result is received.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the lobby to get the Steam ID of, from 0 to the number of matching lobbies.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_leave_lobby

> **Steamworks Function**: [ISteamMatchmaking::LeaveLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LeaveLobby)

This function leaves a lobby that the user is currently in; this takes effect immediately on the client side, other users in the lobby will be notified by a [LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t) callback.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_leave_lobby(lobby_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to leave.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_lobby_owner

> **Steamworks Function**: [ISteamMatchmaking::SetLobbyOwner](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyOwner)

This function changes who the lobby owner is.

This can only be set by the owner of the lobby. This will trigger a [LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t) for all of the users in the lobby, each user should update their local state to reflect the new owner. This is typically accomplished by displaying a crown icon next to the owner's name.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_lobby_owner(lobby_id, new_owner_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby where the owner change will take place.|
|new_owner_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user that will be the new owner of the lobby; they must be in the lobby.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_owner

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyOwner](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyOwner)

This function returns the current lobby owner.

There is always one lobby owner - if the current owner leaves, another user in the lobby will become the owner automatically. It is possible (but rare) to join a lobby just as the owner is leaving, thus entering a lobby with self as the owner.

> [!NOTE]
>
>  You must be a member of the lobby to access this.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_owner(lobby_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to get the owner of.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_num_lobby_members

> **Steamworks Function**: [ISteamMatchmaking::GetNumLobbyMembers](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetNumLobbyMembers)

This function gets the number of users in a lobby.

This is used for iteration, after calling this then [steam_matchmaking_get_lobby_member_by_index](matchmaking#steam_matchmaking_get_lobby_member_by_index) can be used to get the Steam ID of each person in the lobby. Persona information for other lobby members (name, avatar, etc.) is automatically received and accessible via the [Friends](friends) module.

> [!NOTE]
>
>  The current user must be in the lobby to retrieve the Steam IDs of other users in that lobby.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_num_lobby_members(lobby_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to get the number of members of.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_member_by_index

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyMemberByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberByIndex)

This function gets the Steam ID of the lobby member at the given index.

> [!NOTE]
>
>  You must call [steam_matchmaking_get_num_lobby_members](matchmaking#steam_matchmaking_get_num_lobby_members) before calling this.

> [!NOTE]
>
>  The current user must be in the lobby to retrieve the Steam IDs of other users in that lobby.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_member_by_index(lobby_id, member_index)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This MUST be the same lobby used in the previous call to [steam_matchmaking_get_num_lobby_members](matchmaking#steam_matchmaking_get_num_lobby_members).|
|member_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An index between 0 and the number of lobby members.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_lobby_data

> **Steamworks Function**: [ISteamMatchmaking::SetLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyData)

This function sets a key/value pair in the lobby metadata. This can be used to set the the lobby name, current map, game mode, etc.

This can only be set by the owner of the lobby. Lobby members should use [steam_matchmaking_set_lobby_member_data](matchmaking#steam_matchmaking_set_lobby_member_data) instead.

Each user in the lobby will be receive notification of the lobby data change via a [LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t) callback, and any new users joining will receive any existing data.

This will only send the data if it has changed. There is a slight delay before sending the data so you can call this repeatedly to set all the data you need to and it will automatically be batched up and sent after the last sequential call.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_lobby_data(lobby_id, key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to set the metadata for.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to set the data for. This can not be longer than the maximum lobby key length.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to set. This can not be longer than the maximum chat metadata size.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_data

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyData)

This function gets the metadata associated with the specified key from the specified lobby.

> [!NOTE]
>
>  This can only get metadata from lobbies that the client knows about, either after receiving a list of lobbies from [LobbyMatchList_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyMatchList_t), retrieving the data with [steam_matchmaking_request_lobby_data](matchmaking#steam_matchmaking_request_lobby_data) or after joining a lobby.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_data(lobby_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to get the metadata from.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to get the value of.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_delete_lobby_data

> **Steamworks Function**: [ISteamMatchmaking::DeleteLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#DeleteLobbyData)

This function removes a metadata key from the lobby.

This can only be done by the owner of the lobby.

This will only send the data if the key existed. There is a slight delay before sending the data so you can call this repeatedly to set all the data you need to and it will automatically be batched up and sent after the last sequential call.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_delete_lobby_data(lobby_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to delete the metadata for.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to delete the data for.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_data_count

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyDataCount](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyDataCount)

This function gets the number of metadata keys set on the specified lobby.

This is used for iteration, after calling this then [steam_matchmaking_get_lobby_data_by_index](matchmaking#steam_matchmaking_get_lobby_data_by_index) can be used to get the key/value pair of each piece of metadata.

> [!NOTE]
>
>  This can only get metadata from lobbies that the client knows about, either after receiving a list of lobbies from [LobbyMatchList_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyMatchList_t), retrieving the data with [steam_matchmaking_request_lobby_data](matchmaking#steam_matchmaking_request_lobby_data) or after joining a lobby.

> [!NOTE]
>
>  This should typically only ever be used for debugging purposes.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_data_count(lobby_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to get the data count from.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_data_by_index

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyDataByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyDataByIndex)

This function gets a lobby metadata key/value pair by index.

> [!NOTE]
>
>  You must call [steam_matchmaking_get_lobby_data_count](matchmaking#steam_matchmaking_get_lobby_data_count) before calling this.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_data_by_index(lobby_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This MUST be the same lobby used in the previous call to [steam_matchmaking_get_lobby_data_count](matchmaking#steam_matchmaking_get_lobby_data_count).|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An index between 0 and the lobby data count.|

<br>

**Returns:**

> [SteamMatchmakingLobbyDataEntry](matchmaking#steammatchmakinglobbydataentry)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_lobby_member_data

> **Steamworks Function**: [ISteamMatchmaking::SetLobbyMemberData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyMemberData)

This function sets per-user metadata for the local user.

Each user in the lobby will be receive notification of the lobby data change via a [LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t) callback, and any new users joining will receive any existing data.

There is a slight delay before sending the data so you can call this repeatedly to set all the data you need to and it will automatically be batched up and sent after the last sequential call.

Note that the change is announced to every member of the lobby through the callback set with [steam_matchmaking_set_callback_lobby_data_update](matchmaking#steam_matchmaking_set_callback_lobby_data_update).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_lobby_member_data(lobby_id, key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to set our metadata in.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to set the data for. This can not be longer than the maximum lobby key length.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to set. This can not be longer than the maximum chat metadata size.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_member_data

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyMemberData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberData)

This function gets per-user metadata from another player in the specified lobby.

This can only be queried from members in lobbies that you are currently in.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_member_data(lobby_id, member_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby that the other player is in.|
|member_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the player to get the metadata from.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to get the value of.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_send_lobby_chat_msg

> **Steamworks Function**: [ISteamMatchmaking::SendLobbyChatMsg](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SendLobbyChatMsg)

This function broadcasts a chat (text or binary data) message to all of the users in the lobby.

All users in the lobby (including the local user) will receive a [LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t) callback with the message.

If you're sending binary data, you should prefix a header to the message so that you know to treat it as your custom data rather than a plain old text message.

For communication that needs to be arbitrated (for example having a user pick from a set of characters, and making sure only one user has picked a character), you can use the lobby owner as the decision maker. [steam_matchmaking_get_lobby_owner](matchmaking#steam_matchmaking_get_lobby_owner) returns the current lobby owner. There is guaranteed to always be one and only one lobby member who is the owner. So for the choose-a-character scenario, the user who is picking a character would send the binary message 'I want to be Zoe', the lobby owner would see that message, see if it was OK, and broadcast the appropriate result (user X is Zoe).

These messages are sent via the Steam back-end, and so the bandwidth available is limited. For higher-volume traffic like voice or game data, you'll want to use the [Steam Networking API](https://partner.steamgames.com/doc/features/multiplayer/networking) ([Networking](networking)).

Note that the message is delivered to every member of the lobby, including the sender, through the callback set with [steam_matchmaking_set_callback_lobby_chat_msg](matchmaking#steam_matchmaking_set_callback_lobby_chat_msg).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_send_lobby_chat_msg(lobby_id, msg, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to send the chat message to.|
|msg|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer holding the message data to send. This can be text or binary data, up to 4 kilobytes in size.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size in bytes of the message data; if it is a text message then this should include the null terminator. Defaults to the buffer size minus the offset.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_chat_entry

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyChatEntry](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyChatEntry)

This function gets the data from a lobby chat message after receiving a lobby chat message callback.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_chat_entry(lobby_id, chat_id, out_buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to get the chat entry from.|
|chat_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the chat entry in the lobby.|
|out_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Returns the message data by copying it into this buffer. This buffer should be up to 4 kilobytes.|

<br>

**Returns:**

> [SteamMatchmakingLobbyChatEntry](matchmaking#steammatchmakinglobbychatentry)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_add_request_lobby_list_filter_slots_available

> **Steamworks Function**: [ISteamMatchmaking::AddRequestLobbyListFilterSlotsAvailable](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListFilterSlotsAvailable)

This function filters to only return lobbies with the specified number of open slots available.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_add_request_lobby_list_filter_slots_available(slots_available)
> ```

|Argument|Type|Description|
|----|----|----|
|slots_available|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of open slots that must be open.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_request_lobby_data

> **Steamworks Function**: [ISteamMatchmaking::RequestLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyData)

This function refreshes all of the metadata for a lobby that you're not in right now.

You will never do this for lobbies you're a member of, that data will always be up to date. You can use this to refresh lobbies that you have obtained from [steam_matchmaking_request_lobby_list](matchmaking#steam_matchmaking_request_lobby_list) or that are available via friends.

Note that the data is delivered through the callback set with [steam_matchmaking_set_callback_lobby_data_update](matchmaking#steam_matchmaking_set_callback_lobby_data_update).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_request_lobby_data(steam_id_lobby)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_lobby|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to refresh the metadata of.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_lobby_joinable

> **Steamworks Function**: [ISteamMatchmaking::SetLobbyJoinable](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyJoinable)

This function sets whether or not a lobby is joinable by other players. This always defaults to enabled for a new lobby.

If joining is disabled, then no players can join, even if they are a friend or have been invited.

Lobbies with joining disabled will not be returned from a lobby search.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_lobby_joinable(steam_id_lobby, joinable)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_lobby|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby.|
|joinable|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Enable (`true`) or disable (`false`) allowing users to join this lobby.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_lobby_member_limit

> **Steamworks Function**: [ISteamMatchmaking::SetLobbyMemberLimit](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyMemberLimit)

This function sets the maximum number of players that can join a lobby. Only the lobby's owner can set it.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_lobby_member_limit(steam_id_lobby, max_members)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_lobby|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby.|
|max_members|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of players.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`false` if the local user isn't the lobby's owner, or the lobby isn't valid

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_member_limit

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyMemberLimit](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberLimit)

This function gets the maximum number of players that can join a lobby, as set when it was created or with [steam_matchmaking_set_lobby_member_limit](matchmaking#steam_matchmaking_set_lobby_member_limit).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_member_limit(steam_id_lobby)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_lobby|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The limit, or 0 if there's no limit or the lobby's data isn't known

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_lobby_type

> **Steamworks Function**: [ISteamMatchmaking::SetLobbyType](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyType)

This function updates the type of the given lobby.

This is also set when you create the lobby with [steam_matchmaking_create_lobby](matchmaking#steam_matchmaking_create_lobby).
This can only be set by the owner of the lobby.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_lobby_type(steam_id_lobby, lobby_type)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_lobby|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to set the type of.|
|lobby_type|[SteamMatchmakingLobbyType](matchmaking#steammatchmakinglobbytype)|The new lobby type that will be set.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` upon success; otherwise, `false` if you're not the owner of the lobby.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_invite_user_to_lobby

> **Steamworks Function**: [ISteamMatchmaking::InviteUserToLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#InviteUserToLobby)

This function invites another user to the lobby.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_invite_user_to_lobby(steam_id_lobby, steam_id_invitee)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_lobby|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to invite the user to.|
|steam_id_invitee|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the person who will be invited.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_lobby_game_server

> **Steamworks Function**: [ISteamMatchmaking::SetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyGameServer)

This function sets the game server associated with the lobby.

This can only be set by the owner of the lobby.

Either the IP/Port or the Steam ID of the game server must be valid, depending on how you want the clients to be able to connect.

A [LobbyGameCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyGameCreated_t) callback will be sent to all players in the lobby, usually at this point, the users will join the specified game server.

Note that the server details are announced to every member of the lobby through the callback set with [steam_matchmaking_set_callback_lobby_game_created](matchmaking#steam_matchmaking_set_callback_lobby_game_created).

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_lobby_game_server(steam_id_lobby, ip, port, steam_id_gs)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_lobby|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to set the game server information for.|
|ip|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Sets the IP address of the game server, in host order, i.e 127.0.0.1 == 0x7f000001.|
|port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Sets the connection port of the game server, in host order.|
|steam_id_gs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Sets the Steam ID of the game server. Use a nil Steam ID if you're not setting this.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_set_linked_lobby

> **Steamworks Function**: [ISteamMatchmaking::SetLinkedLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLinkedLobby)

This function links two lobbies for the purposes of checking player compatibility using the frenemy system. The connection port of the game server, in host order, if it's set.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_set_linked_lobby(steam_id_lobby, steam_id_lobby_dependent)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_lobby|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the primary lobby.|
|steam_id_lobby_dependent|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID that will be linked to the primary lobby.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_lobby_game_server

> **Steamworks Function**: [ISteamMatchmaking::GetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyGameServer)

This function gets the details of a game server set in a lobby.

Either the IP/Port or the Steam ID of the game server has to be valid, depending on how you want the clients to be able to connect.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_lobby_game_server(steam_id_lobby)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_lobby|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to get the game server information from.|

<br>

**Returns:**

> [SteamMatchmakingLobbyGameServer](matchmaking#steammatchmakinglobbygameserver)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_favorite_game_count

> **Steamworks Function**: [ISteamMatchmaking::GetFavoriteGameCount](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGameCount)

This function returns the number of favourite (and recent) game servers the user has stored locally.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_favorite_game_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_get_favorite_game

> **Steamworks Function**: [ISteamMatchmaking::GetFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGame)

This function gets the details of one of the favourite (or recent) game servers the user has stored locally.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_get_favorite_game(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the favourite game server to retrieve, in the range [0, [steam_matchmaking_get_favorite_game_count](matchmaking#steam_matchmaking_get_favorite_game_count)).|

<br>

**Returns:**

> [SteamMatchmakingFavoriteGame](matchmaking#steammatchmakingfavoritegame)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_add_favorite_game

> **Steamworks Function**: [ISteamMatchmaking::AddFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddFavoriteGame)

This function adds the game server to the local favourites list, or updates its last-played time if it's already in the list.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_add_favorite_game(app_id, ip, conn_port, query_port, flags, last_played_time)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID of the game.|
|ip|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The IP address of the game server, in host order (i.e 127.0.0.1 == 0x7f000001).|
|conn_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection port of the game server, in host order.|
|query_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The query port of the game server, in host order.|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A bitmask of `STEAM_MATCHMAKING_FAVORITE_FLAG_*` values specifying whether to store this as an explicit favourite or as connection history.|
|last_played_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time (as a Unix timestamp) the favourite was last played.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The new number of entries in the favourites list.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_matchmaking_remove_favorite_game

> **Steamworks Function**: [ISteamMatchmaking::RemoveFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RemoveFavoriteGame)

This function removes the game server from the local favourites list.

<br>

**Syntax:**

> ```gml
> steam_matchmaking_remove_favorite_game(app_id, ip, conn_port, query_port, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID of the game.|
|ip|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The IP address of the game server, in host order.|
|conn_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection port of the game server, in host order.|
|query_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The query port of the game server, in host order.|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A bitmask of `STEAM_MATCHMAKING_FAVORITE_FLAG_*` values matching the entry to remove.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether an entry was removed.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyType

> **Steamworks Enum**: [ISteamMatchmaking::ELobbyType](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyType)

This enum specifies the lobby type, this is set from [steam_matchmaking_create_lobby](matchmaking#steam_matchmaking_create_lobby) and [steam_matchmaking_set_lobby_type](matchmaking#steam_matchmaking_set_lobby_type).

These constants are referenced by the following functions:

* [steam_matchmaking_create_lobby](matchmaking#steam_matchmaking_create_lobby)
* [steam_matchmaking_set_lobby_type](matchmaking#steam_matchmaking_set_lobby_type)

<br>

|Member|Description|
|----|----|
|`Private`|The only way to join the lobby is from an invite.|
|`FriendsOnly`|Joinable by friends and invitees, but does not show up in the lobby list.|
|`Public`|Returned by search and visible to friends.|
|`Invisible`|Returned by search, but not visible to other friends. This is useful if you want a user in two lobbies, for example matching groups together. A user can be in only one regular lobby, and up to two invisible lobbies.|
|`PrivateUnique`|Private, unique, and not deleted when empty. Only one of these can exist for each unique set of lobby data keys.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyComparison

> **Steamworks Enum**: [ISteamMatchmaking::ELobbyComparison](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison)

This enum contains the possible lobby search filter options. These can be set with [steam_matchmaking_add_request_lobby_list_string_filter](matchmaking#steam_matchmaking_add_request_lobby_list_string_filter) and [steam_matchmaking_add_request_lobby_list_near_value_filter](matchmaking#steam_matchmaking_add_request_lobby_list_near_value_filter).

These constants are referenced by the following functions:

* [steam_matchmaking_add_request_lobby_list_string_filter](matchmaking#steam_matchmaking_add_request_lobby_list_string_filter)
* [steam_matchmaking_add_request_lobby_list_numerical_filter](matchmaking#steam_matchmaking_add_request_lobby_list_numerical_filter)

<br>

|Member|Description|
|----|----|
|`EqualToOrLessThan`|The lobbies value must be equal to or less than this one.|
|`LessThan`|The lobbies value must be less than this one.|
|`Equal`|The lobbies value must match this this one exactly.|
|`GreaterThan`|The lobbies value must be greater than this one.|
|`EqualToOrGreaterThan`|The lobbies value must be equal to or greater than this one.|
|`NotEqual`|The lobbies value must not match this this.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyDistanceFilter

> **Steamworks Enum**: [ISteamMatchmaking::ELobbyDistanceFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyDistanceFilter)

This enum holds the possible lobby search distance filters when requesting the lobby list. Lobby results are sorted from closest to farthest. This can be set with [steam_matchmaking_add_request_lobby_list_distance_filter](matchmaking#steam_matchmaking_add_request_lobby_list_distance_filter).

These constants are referenced by the following functions:

* [steam_matchmaking_add_request_lobby_list_distance_filter](matchmaking#steam_matchmaking_add_request_lobby_list_distance_filter)

<br>

|Member|Description|
|----|----|
|`Close`|Only lobbies in the same immediate region will be returned.|
|`Default`|Only lobbies in the same region or nearby regions will be returned.|
|`Far`|For games that don't have many latency requirements, will return lobbies about half-way around the globe.|
|`Worldwide`|No filtering, will match lobbies as far as India to NY (not recommended, expect multiple seconds of latency between the clients).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingChatMemberStateChange

> **Steamworks Enum**: [ISteamMatchmaking::EChatMemberStateChange](https://partner.steamgames.com/doc/api/ISteamMatchmaking#EChatMemberStateChange)

This enum holds flags describing how a user's lobby state has changed. This is provided from [LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t).

These constants are referenced by the following structs:

* [SteamMatchmakingLobbyChatUpdate](matchmaking#steammatchmakinglobbychatupdate)

<br>

|Member|Description|
|----|----|
|`Entered`|This user has joined or is joining the lobby.|
|`Left`|This user has left or is leaving the lobby.|
|`Disconnected`|User disconnected without leaving the lobby first.|
|`Kicked`|The user has been kicked.|
|`Banned`|The user has been kicked and banned.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingChatRoomEnterResponse

> **Steamworks Enum**: [EChatRoomEnterResponse](https://partner.steamgames.com/doc/api/steam_api#EChatRoomEnterResponse)

This enum holds chat room enter responses.

These constants are referenced by the following structs:

* [SteamMatchmakingLobbyEnter](matchmaking#steammatchmakinglobbyenter)

<br>

|Member|Description|
|----|----|
|`Success`|Success.|
|`DoesntExist`|Chat doesn't exist (probably closed).|
|`NotAllowed`|General Denied - You don't have the permissions needed to join the chat.|
|`Full`|Chat room has reached its maximum size.|
|`Error`|Unexpected Error.|
|`Banned`|You are banned from this chat room and may not join.|
|`Limited`|Joining this chat is not allowed because you are a limited user (no value on account).|
|`ClanDisabled`|Attempt to join a clan chat when the clan is locked or disabled.|
|`CommunityBan`|Attempt to join a chat when the user has a community lock on their account.|
|`MemberBlockedYou`|Join failed - a user that is in the chat has blocked you from joining.|
|`YouBlockedMember`|Join failed - you have blocked a user that is already in the chat.|
|`RatelimitExceeded`|Join failed - too many join attempts in a very short period of time.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyCreated

> **Steamworks Struct**: [ISteamMatchmaking::LobbyCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyCreated_t)

This struct holds the result of a request to create a Lobby.

This struct is referenced by the following functions:

* [steam_matchmaking_create_lobby](matchmaking#steam_matchmaking_create_lobby)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby that was created, 0 if failed.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyEnter

> **Steamworks Struct**: [ISteamMatchmaking::LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

This struct holds the result received upon attempting to enter a lobby.

This struct is referenced by the following functions:

* [steam_matchmaking_join_lobby](matchmaking#steam_matchmaking_join_lobby)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|`SteamApiResult.Ok` if you entered the lobby; `SteamApiResult.Fail` if the join was refused, in which case `response` says why.|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby you have entered.|
|chat_permissions|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unused - always 0.|
|locked|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, then only invited users may join.|
|response|[SteamMatchmakingChatRoomEnterResponse](matchmaking#steammatchmakingchatroomenterresponse)|A chat room enter response value, indicating whether the user successfully joined the lobby.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyMatchList

> **Steamworks Struct**: [ISteamMatchmaking::LobbyMatchList_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyMatchList_t)

This struct holds the result of a request of the lobby list.

This struct is referenced by the following functions:

* [steam_matchmaking_request_lobby_list](matchmaking#steam_matchmaking_request_lobby_list)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|`SteamApiResult.Ok` when Steam delivered the result.|
|lobbies_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of lobbies that matched the search criteria and are available via [steam_matchmaking_get_lobby_by_index](matchmaking#steam_matchmaking_get_lobby_by_index).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyDataUpdate

> **Steamworks Struct**: [ISteamMatchmaking::LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

This struct holds the result when the lobby metadata has changed.

This struct is referenced by the following functions:

* [steam_matchmaking_set_callback_lobby_data_update](matchmaking#steam_matchmaking_set_callback_lobby_data_update)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the Lobby.|
|member_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam ID of either the member whose data changed, or the room itself.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the lobby data was successfully changed, otherwise `false`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyChatUpdate

> **Steamworks Struct**: [ISteamMatchmaking::LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

This struct holds information passed to a `LobbyChatUpdate_t` callback, which is triggered when a lobby chat room state has changed. This is usually sent when a user has joined or left the lobby.

This struct is referenced by the following functions:

* [steam_matchmaking_set_callback_lobby_chat_update](matchmaking#steam_matchmaking_set_callback_lobby_chat_update)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby.|
|user_changed_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user whose status in the lobby just changed - can be recipient.|
|making_change_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Chat member who made the change. This can be different from `user_changed_id` if kicking, muting, etc. For example, if one user kicks another from the lobby, this will be set to the id of the user who initiated the kick.|
|chat_member_state_change|[SteamMatchmakingChatMemberStateChange](matchmaking#steammatchmakingchatmemberstatechange)|Bitfield of chat member state change values.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyChatMsg

> **Steamworks Struct**: [ISteamMatchmaking::LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

This struct holds the result when chat (text or binary) message for a lobby has been received.

This struct is referenced by the following functions:

* [steam_matchmaking_set_callback_lobby_chat_msg](matchmaking#steam_matchmaking_set_callback_lobby_chat_msg)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby this message was sent in.|
|sender_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam ID of the user who sent this message. Note that it could have been the local user.|
|chat_entry_type|[SteamFriendsChatEntryType](friends#steamfriendschatentrytype)|Type of message received.|
|chat_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the chat entry to use with [steam_matchmaking_get_lobby_chat_entry](matchmaking#steam_matchmaking_get_lobby_chat_entry), this is not valid outside of the scope of the callback and should never be stored.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyGameCreated

> **Steamworks Struct**: [ISteamMatchmaking::LobbyGameCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyGameCreated_t)

This struct holds the result when a game server has been set via [steam_matchmaking_set_lobby_game_server](matchmaking#steam_matchmaking_set_lobby_game_server) for all of the members of the lobby to join.

This struct is referenced by the following functions:

* [steam_matchmaking_set_callback_lobby_game_created](matchmaking#steam_matchmaking_set_callback_lobby_game_created)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby that set the game server.|
|server_ip|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The IP address of the game server in host order, i.e 127.0.0.1 == 0x7f000001, if it's set.|
|server_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection port of the game server, in host order, if it's set.|
|game_server_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the game server, if it's set.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyInvite

> **Steamworks Struct**: [ISteamMatchmaking::LobbyInvite_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyInvite_t)

This struct holds information passed in a `LobbyInvite_t` callback.

This struct is referenced by the following functions:

* [steam_matchmaking_set_callback_lobby_invite](matchmaking#steam_matchmaking_set_callback_lobby_invite)

<br>

|Member|Type|Description|
|----|----|----|
|inviter_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam ID of the person that sent the invite.|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby the user is invited to.|
|game_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The game ID of the lobby the user is invited to.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyChatEntry

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_matchmaking_get_lobby_chat_entry](matchmaking#steam_matchmaking_get_lobby_chat_entry).

This struct is referenced by the following functions:

* [steam_matchmaking_get_lobby_chat_entry](matchmaking#steam_matchmaking_get_lobby_chat_entry)

<br>

|Member|Type|Description|
|----|----|----|
|bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes copied into the buffer.|
|sender_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user who sent this message.|
|entry_type|[SteamFriendsChatEntryType](friends#steamfriendschatentrytype)|This will always be `SteamFriendsChatEntryType.ChatMsg`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyDataEntry

> **Steamworks Struct**: N / A

This struct holds a lobby metadata key/value pair, returned by [steam_matchmaking_get_lobby_data_by_index](matchmaking#steam_matchmaking_get_lobby_data_by_index).

This struct is referenced by the following functions:

* [steam_matchmaking_get_lobby_data_by_index](matchmaking#steam_matchmaking_get_lobby_data_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The metadata key at the requested index.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The metadata value associated with `key`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingLobbyGameServer

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_matchmaking_get_lobby_game_server](matchmaking#steam_matchmaking_get_lobby_game_server).

This struct is referenced by the following functions:

* [steam_matchmaking_get_lobby_game_server](matchmaking#steam_matchmaking_get_lobby_game_server)

<br>

|Member|Type|Description|
|----|----|----|
|ip|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The IP address of the game server, in host order, i.e 127.0.0.1 == 0x7f000001, if it's set.|
|port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection port of the game server, in host order, if it's set.|
|steam_id_gs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the game server, if it's set.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMatchmakingFavoriteGame

> **Steamworks Struct**: N / A

This struct holds information about one entry in the local favourites (or recent connection history) list, as returned by [steam_matchmaking_get_favorite_game](matchmaking#steam_matchmaking_get_favorite_game).

This struct is referenced by the following functions:

* [steam_matchmaking_get_favorite_game](matchmaking#steam_matchmaking_get_favorite_game)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID of the game.|
|ip|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The IP address of the game server, in host order.|
|conn_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection port of the game server, in host order.|
|query_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The query port of the game server, in host order.|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A bitmask of `STEAM_MATCHMAKING_FAVORITE_FLAG_*` values - whether this entry is an explicit favourite or connection history.|
|last_played_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time (as a Unix timestamp) the favourite was last played.|

<br>


---
