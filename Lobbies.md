<a id="top"></a>

# **Lobbies and Matchmaking**

The following functions and constants allow you to use Steam's Lobbies and Matchmaking functionality.

## Current Lobby

These functions are provided for handling the current lobby:

* [steam_lobby_activate_invite_overlay](lobbies#steam_lobby_activate_invite_overlay)
* [steam_lobby_create](lobbies#steam_lobby_create)
* [steam_lobby_get_data](lobbies#steam_lobby_get_data)
* [steam_lobby_get_lobby_id](lobbies#steam_lobby_get_lobby_id)
* [steam_lobby_get_member_count](lobbies#steam_lobby_get_member_count)
* [steam_lobby_get_member_id](lobbies#steam_lobby_get_member_id)
* [steam_lobby_get_owner_id](lobbies#steam_lobby_get_owner_id)
* [steam_lobby_is_owner](lobbies#steam_lobby_is_owner)
* [steam_lobby_join_id](lobbies#steam_lobby_join_id)
* [steam_lobby_leave](lobbies#steam_lobby_leave)
* [steam_lobby_set_data](lobbies#steam_lobby_set_data)
* [steam_lobby_set_joinable](lobbies#steam_lobby_set_joinable)
* [steam_lobby_set_owner_id](lobbies#steam_lobby_set_owner_id)
* [steam_lobby_set_type](lobbies#steam_lobby_set_type)
* [steam_lobby_send_chat_message](lobbies#steam_lobby_send_chat_message)
* [steam_lobby_get_chat_message_size](lobbies#steam_lobby_get_chat_message_size)
* [steam_lobby_get_chat_message_text](lobbies#steam_lobby_get_chat_message_text)
* [steam_lobby_get_chat_message_data](lobbies#steam_lobby_get_chat_message_data)
* [steam_lobby_send_chat_message](lobbies#steam_lobby_send_chat_message)
* [steam_lobby_send_chat_message_buffer](lobbies#steam_lobby_send_chat_message_buffer)

## Matchmaking

The following functions allow retrieving and handling lists of public lobbies:

* [steam_lobby_list_add_distance_filter](lobbies#steam_lobby_list_add_distance_filter)
* [steam_lobby_list_add_near_filter](lobbies#steam_lobby_list_add_near_filter)
* [steam_lobby_list_add_numerical_filter](lobbies#steam_lobby_list_add_numerical_filter)
* [steam_lobby_list_add_string_filter](lobbies#steam_lobby_list_add_string_filter)
* [steam_lobby_list_request](lobbies#steam_lobby_list_request)
* [steam_lobby_list_get_count](lobbies#steam_lobby_list_get_count)
* [steam_lobby_list_get_data](lobbies#steam_lobby_list_get_data)
* [steam_lobby_get_data_by_id](lobbies#steam_lobby_get_data_by_id)
* [steam_lobby_list_get_lobby_id](lobbies#steam_lobby_list_get_lobby_id)
* [steam_lobby_list_get_lobby_member_count](lobbies#steam_lobby_list_get_lobby_member_count)
* [steam_lobby_list_get_lobby_member_id](lobbies#steam_lobby_list_get_lobby_member_id)
* [steam_lobby_list_get_lobby_owner_id](lobbies#steam_lobby_list_get_lobby_owner_id)
* [steam_lobby_list_is_loading](lobbies#steam_lobby_list_is_loading)
* [steam_lobby_list_join](lobbies#steam_lobby_list_join)
* [steam_lobby_request_data](lobbies#steam_lobby_request_data)

## Constants

These are the constants used by this API:

* [LobbyFilterComparisonType](lobbies#lobbyfiltercomparisontype)
* [LobbyFilterDistanceMode](lobbies#lobbyfilterdistancemode)
* [LobbyType](lobbies#lobbytype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_activate_invite_overlay

This function activates the [Steam-overlay](https://partner.steamgames.com/doc/features/overlay) to open the invite dialog. Invitations sent from this dialog will be for the current lobby.
If you need to open the invite dialog for a specific lobby ID, use [steam_activate_overlay_invite_dialog](overlay#steam_activate_overlay_invite_dialog).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_lobby_activate_invite_overlay()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when the user tries to join a lobby from their friends list or from an invite. The game client should attempt to connect to specified lobby when this is received.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_join_requested"`|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the lobby to connect to.|
|friend_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The friend they joined through. This will be invalid if not directly via a friend.|

<br>

**Example:**

```gml
steam_lobby_activate_invite_overlay();
```
The above code will show the Steam invite overlay.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_create

This function starts creating a lobby. Returns whether or not the task was successfully created.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_lobby_create(type, max_members)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[LobbyType](lobbies#lobbytype)|A constant that indicates the status of the lobby|
|max_members|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Indicates the maximum allowed number of users in the lobby (including the lobby's creator)|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_created"`|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the lobby|
|success|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the request was successful|
|result|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code (descriptions can be found in Steam API documentation)|

<br>

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when someone enters or leaves a lobby.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_chat_update"`|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the lobby|
|change_flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|1 for new connection on lobby, 2 for disconnect, 4 if the user disconnected without leaving the lobby first, 8 if the user has been kicked, 16 if the user has been kicked and banned.|
|user_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the Steam ID of the user that joined or left the lobby|
|change_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the ID that has "changed", the same as user_id|

<br>

**Example:**

```gml
var _type = async_load[? "type"];
if (_type == "lobby_created")
{
    if (async_load[? "success"])
        show_debug_message("Lobby created");
    else
        show_debug_message("Failed to create lobby");
}
```
in the example we are simply outputting the success of the lobby creation task.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_get_chat_message_data

This function returns the data of a message sent using [steam_lobby_send_chat_message_buffer](lobbies#steam_lobby_send_chat_message_buffer). It returns whether or not the buffer was successfully filled with the message data.

<br>

**Syntax:**

> ```gml
> steam_lobby_get_chat_message_data(message_index, buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|message_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The message unique identifier|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer to write the data to|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
chat_message_buf = buffer_create(steam_lobby_max_chat_message_size, buffer_fixed, 1);
steam_lobby_get_chat_message_data(_msg_index, chat_message_buf);
```
The code above will get the current message data and place it into a buffer (resizing if required and allowed, i.e.: **buffer_grow**).

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_get_chat_message_size

This function returns the size of a message.

<br>

**Syntax:**

> ```gml
> steam_lobby_get_chat_message_size(message_index)
> ```

|Argument|Type|Description|
|----|----|----|
|message_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The argument to be passed in|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
///@desc Async Steam Event
switch (async[? "event_type"])
{
    case "lobby_chat_message":
        size = steam_lobby_get_chat_message_size(async_load[?"message_index"]);
        break;
}
```
The code above will get the current message size in bytes.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_get_chat_message_text

This function returns the text of a message.

<br>

**Syntax:**

> ```gml
> steam_lobby_get_chat_message_text(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Message index|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
///@desc Async Steam Event
switch (async[? "event_type"])
{
    case "lobby_chat_message":
        text = steam_lobby_get_chat_message_text(async_load[?"message_index"]);
        break;
}
```
The code above will get the current message text.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_get_data

This function returns a lobby field value, as set by [steam_lobby_set_data](lobbies#steam_lobby_set_data).

<br>

**Syntax:**

> ```gml
> steam_lobby_get_data(key)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|String representation of the data|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _title = steam_lobby_get_data("title");
```
The code above will return the data of the `title` field of the current value.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_request_data

This function requests a metadata refresh for the given lobby ID. This is useful when you have a lobby ID from [steam_get_friends_game_info](social#steam_get_friends_game_info) or a previous lobby list and want to read its latest lobby fields without joining it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_lobby_request_data(lobby_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Identifier of the lobby to refresh metadata for|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_data_update"`|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby unique identifier|
|member_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby ID again for lobby metadata updates, or a member Steam ID for member data updates|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the lobby data refresh was successful|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The code of the result|

<br>

**Example:**

```gml
var _friend_info = steam_get_friends_game_info(_friend_id);
if (_friend_info.lobbyId != 0)
{
    steam_lobby_request_data(_friend_info.lobbyId);
}
```
The code above requests the latest metadata for a friend's lobby. Handle the `"lobby_data_update"` Steam async event before reading the fields with [steam_lobby_get_data_by_id](lobbies#steam_lobby_get_data_by_id).

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_get_data_by_id

This function returns a cached lobby field value for the given lobby ID, as set by [steam_lobby_set_data](lobbies#steam_lobby_set_data). Use [steam_lobby_request_data](lobbies#steam_lobby_request_data) first if you need to refresh metadata for a lobby you are not currently in.

<br>

**Syntax:**

> ```gml
> steam_lobby_get_data_by_id(lobby_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Identifier of the lobby to read cached metadata from|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|String representation of the data|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
if (async_load[? "event_type"] == "lobby_data_update" && async_load[? "success"])
{
    var _lobby_id = async_load[? "lobby_id"];
    var _title = steam_lobby_get_data_by_id(_lobby_id, "title");
}
```
The code above reads the cached `title` field after Steam reports that the lobby metadata was refreshed.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_get_lobby_id

This function returns the Steam ID of the current lobby.

<br>

**Syntax:**

> ```gml
> steam_lobby_get_lobby_id()
> ```

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _lobby_id = steam_lobby_get_lobby_id();
```
The code above will get the current lobby ID and store it in a variable.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_get_member_count

This function returns the number of users in the current lobby (including you).
If the lobby is not valid, it returns 0.

<br>

**Syntax:**

> ```gml
> steam_lobby_get_member_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < steam_lobby_get_member_count() ; i++)
{
    var _user_id = steam_lobby_get_member_id(i);
    //Do something with the user ID
}
```
The code sample above will get the total number of member in the current lobby and iterate over all of them getting their unique ID's, using the [steam_lobby_get_member_id](lobbies#steam_lobby_get_member_id) function.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_get_member_id

This function returns the user ID of the member at the given index in the current lobby.

<br>

**Syntax:**

> ```gml
> steam_lobby_get_member_id(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Position of the member of the lobby to return|

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < steam_lobby_get_member_count() ; i++)
{
    var _user_id = steam_lobby_get_member_id(i);
    //Do something with the user id
}
```
The code sample above will iterate over all of the members inside a lobby and get their unique ID's.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_get_owner_id

This function returns the lobby owner's Steam ID. If the lobby is not valid, returns ID 0.

<br>

**Syntax:**

> ```gml
> steam_lobby_get_owner_id()
> ```

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _lobby_owner = steam_lobby_get_owner_id();
```
The code above will return the unique ID of the owner of the current lobby.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_is_owner

This function returns whether the local player is the lobby's owner.

> [!NOTE]
>
>  If the lobby is not valid, this function returns `false`.

<br>

**Syntax:**

> ```gml
> steam_lobby_is_owner()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for (var i = 0; i < steam_lobby_get_member_count(); i++)
{
    if (!steam_lobby_is_owner())
    {
        var _user_id = steam_lobby_get_member_id(i);
        steam_lobby_set_owner_id(_user_id);
        break;
    }
}
```
The code example will loop through all the members in a lobby and transfer ownership to the first member that is not the owner.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_join_id

This function starts joining the lobby with the given ID. Returns whether or not the API was correctly initialised.

> [!NOTE]
>
>  The lobby ID value returned by Steam in the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) may be different from the one you passed to the function. This is because Steam stores this info in a type `CSteamID`, which internally is an int64 that not only contains the lobby ID but also other fields in the remaining bits. Of these fields, Steam might change the `Instance` field, leading to a different value being returned. The lobby ID part will be unchanged, however.
> You should always make sure to use this modified lobby ID value returned by Steam in subsequent function calls.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_lobby_join_id(lobby_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Identifier of the lobby|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_joined"`|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby unique identifier|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the lobby was entered successfully|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The code of the result|
|enter_response|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam `EChatRoomEnterResponse` value returned for the join attempt|

<br>

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when someone enters or leaves a lobby.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_chat_update"`|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the lobby|
|change_flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|1 for new connection on lobby, 2 for disconnect, 4 if the user disconnected without leaving the lobby first, 8 if the user has been kicked, 16 if the user has been kicked and banned.|
|user_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the Steam ID of the user that joined or left the lobby|
|change_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the ID that has "changed", the same as user_id|

<br>

**Example:**

```gml
steam_lobby_join_id(lobbyID);
```
The code will attempt the join a lobby with a given ID, the task callback can be listened to inside the the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) with the folllowing sample code:
```gml
var _type = async_load[? "type"];
if (_type == "lobby_joined")
{
    var _lobby_id = async_load[? "lobby_id"];
    var _success = async_load[? "success"];

    // Do something with the data
}
```
In the example we are simply caching the data into variables.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_leave

This function leaves the current lobby (if any). It does not raise any errors if currently not in a lobby.

> [!NOTE]
>
>  If you are the lobby owner and leave the lobby, Steam transfers the lobby ownership to any other available user, so you may need to manually handle ownership transfer using [steam_lobby_set_owner_id](lobbies#steam_lobby_set_owner_id) before leaving.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_lobby_leave()
> ```

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when someone enters or leaves a lobby.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_chat_update"`|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the lobby|
|change_flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|1 for new connection on lobby, 2 for disconnect, 4 if the user disconnected without leaving the lobby first, 8 if the user has been kicked, 16 if the user has been kicked and banned.|
|user_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the Steam ID of the user that joined or left the lobby|
|change_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the ID that has "changed", the same as user_id|

<br>

**Example:**

```gml
steam_lobby_leave();
```
The code sample above will make the user leave the current lobby.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_send_chat_message

This function broadcasts a chat text message to all the users in the lobby.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_lobby_send_chat_message(text)
> ```

|Argument|Type|Description|
|----|----|----|
|text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string to be sent (up to 4000 characters)|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_chat_message"`|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The sender unique identifier|
|message_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The message unique identifier|

<br>

**Example:**

```gml
steam_lobby_send_chat_message("Hello World");
```
The code will broadcast a text message to all the members in the current lobby, the message can be read using the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) callback:

```gml
var _type = async_load[? "type"];
if (_type == "lobby_chat_message")
{
    var _user_id = async_load[? "user_id"];
    var _msg_id = async_load[? "message_index"];

    var _user_name = steam_get_user_persona_name_sync(_user_id);
    var _message = steam_lobby_get_chat_message_text(_msg_id);

    // Do something with the data
}
```
In the example we are simply caching the data into variables. Notice that use use the functions [steam_get_user_persona_name_sync](general#steam_get_user_persona_name_sync) and [steam_lobby_get_chat_message_text](lobbies#steam_lobby_get_chat_message_text) to get both the user name and the text inside the message, respectively.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_send_chat_message_buffer

This function broadcasts a chat (text or binary data) message to all the users in the lobby.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_lobby_send_chat_message_buffer(buffer, size)
> ```

|Argument|Type|Description|
|----|----|----|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer to be sent (up to 4 Kilobytes in size)|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to be sent (there is no offset).|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_chat_message"`|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The sender unique identifier|
|entry_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of message received.|
|message_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The message unique identifier|
|message_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the message being broadcasted|

<br>

**Example:**

```gml
var _buff = buffer_create(256, buffer_fixed, 1);
buffer_write(_buff, buffer_string, "This is a buffer!");
steam_lobby_send_chat_message_buffer(_buff);
```
The code will broadcast a message (text or binary data) to all the members in the current lobby, the message can be read using the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) callback:

```gml
var _type = async_load[? "type"];
if (_type == "lobby_chat_message")
{
    var _user_id = async_load[? "user_id"];
    var _msg_id = async_load[? "message_index"];

    var _user_name = steam_get_user_persona_name_sync(_user_id);
    var _data = steam_lobby_get_chat_message_data(global.chat_buffer, _msg_id);

    // Do something with the data
}
```
In the example we are simply caching the data into variables notice that use use the functions [steam_get_user_persona_name_sync](general#steam_get_user_persona_name_sync) and [steam_lobby_get_chat_message_data](lobbies#steam_lobby_get_chat_message_data) to get both the user name and the data inside the message, respectively.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_set_data

This function changes a lobby's field. You must be the lobby owner to do this. The function returns whether or not the data was set.
Fields can then be used to filter lobbies via matchmaking functions.

> [!NOTE]
>
>  If your value is numeric, convert it to string prior to passing it to the function.

<br>

**Syntax:**

> ```gml
> steam_lobby_set_data(key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to set the data for|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to set|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_lobby_set_data("LobbyName", "GreatLobby");
```
The code sample will set the `"LobbyName"` lobby field to the provided value `"GreatLobby"`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_set_joinable

This function sets whether or not a lobby is joinable by other players. This always defaults to enabled for a new lobby. Returns whether or not the property was set.

> [!NOTE]
>
>  If joining is disabled, then no players can join, even if they are a friend or have been invited.

> [!NOTE]
>
>  Lobbies with joining disabled will not be returned from a lobby search.

<br>

**Syntax:**

> ```gml
> steam_lobby_set_joinable(joinable)
> ```

|Argument|Type|Description|
|----|----|----|
|joinable|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Allow ( **true** ) or prevent ( **false** ) users from joining this lobby|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_lobby_set_joinable(false);
```
The code above will prevent user from joining the current lobby.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_set_owner_id

If you are a lobby owner, this function transfers the lobby ownership to the specified player, which must be in this same lobby. Returns whether or not the property was set.

> [!NOTE]
>
>  You need to be the lobby owner in order to use the function.

<br>

**Syntax:**

> ```gml
> steam_lobby_set_owner_id(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user to set as owner of the lobby|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < steam_lobby_get_member_count() ; i++)
{
    if(!steam_lobby_is_owner())
    {
        var _user_id = steam_lobby_get_member_id(i);
        steam_lobby_set_owner_id(_user_id);
        break;
    }
}
```
The code example will loop through all the members in a lobby and transfers ownership to the first member that is not the owner.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_set_type

This function changes the lobby's type. Useful, if you don't allow mid-session joining, you could have the game make lobbies private on session start (or use [steam_lobby_set_joinable](lobbies#steam_lobby_set_joinable)).

> [!NOTE]
>
>  You need to be the lobby owner in order to use the function.

<br>

**Syntax:**

> ```gml
> steam_lobby_set_type(type)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[LobbyType](lobbies#lobbytype)|The lobby visibility|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_lobby_set_type(steam_lobby_type_private);
```
The code above will change the lobby joining policy.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_add_distance_filter

This function restricts results by region and sorts them based on geographical proximity.

<br>

**Syntax:**

> ```gml
> steam_lobby_list_add_distance_filter(mode)
> ```

|Argument|Type|Description|
|----|----|----|
|mode|[LobbyFilterDistanceMode](lobbies#lobbyfilterdistancemode)|The distance filter to be applied|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq);
steam_lobby_list_request();
```
The code above will apply some filters to be lobby list request before requesting the results.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_add_near_filter

This function sorts the results based on how close their field's key's value is to the provided one.

> [!NOTE]
>
>  If multiple near-filters are specified, the earlier set ones take precedence.

<br>

**Syntax:**

> ```gml
> steam_lobby_list_add_near_filter(key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filter key name to match.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value that lobbies will be sorted on.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq);
steam_lobby_list_request();
```
The code above will apply some filters to be lobby list request before requesting the results.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_add_numerical_filter

This function sets up a numeric filter for the next lobby list request. That is, lobbies not matching the condition will be excluded from results.

> [!NOTE]
>
>  Lobbies without the given field (key) will be excluded.

<br>

**Syntax:**

> ```gml
> steam_lobby_list_add_numerical_filter(key, value, comparison_type)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filter key name to match|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number to compare.|
|comparison_type|[LobbyFilterComparisonType](lobbies#lobbyfiltercomparisontype)|The type of comparison to make.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq);
steam_lobby_list_request();
```
The code above will apply some filters to a lobby list request before requesting the results.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_add_string_filter

This function sets up a string filter for the next lobby list request. That is, lobbies not matching the condition will be excluded from results.

> [!NOTE]
>
>  Lobbies without the given field (`key`) will be assumed to have it as `""`.

<br>

**Syntax:**

> ```gml
> steam_lobby_list_add_string_filter(key, value, comparison_type)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filter key name to match|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string to compare|
|comparison_type|[LobbyFilterComparisonType](lobbies#lobbyfiltercomparisontype)|The type of comparison to make (strings only accept equal or not equal comparison)|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq);
steam_lobby_list_request();
```
The code above will apply some filters to be lobby list request before requesting the results.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_get_count

This function returns the count of lobbies, after a successful call to [steam_lobby_list_request](lobbies#steam_lobby_list_request).

<br>

**Syntax:**

> ```gml
> steam_lobby_list_get_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var a = 0 ; a < steam_lobby_list_get_count() ; a++)
{
    ins = instance_create_depth(600, 200+90*a, 0, Obj_Steam_Networking_List_Slot);
    ins.index = a;
    ins.lobby_id = steam_lobby_list_get_lobby_id(a);
    ins.creator = steam_lobby_list_get_data(a, "Creator");
}
```
After a successful [steam_lobby_list_request](lobbies#steam_lobby_list_request) this function will return the number of results in the lobby query.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_get_data

This function gets the metadata associated with the specified key from the specified lobby.

> [!NOTE]
>
>  The argument `lobby_index` is not a lobby ID but instead the position of the lobby (from 0 to [steam_lobby_list_get_count](lobbies#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](lobbies#steam_lobby_list_request) async event is triggered.

<br>

**Syntax:**

> ```gml
> steam_lobby_list_get_data(lobby_index, key)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby list index from the queried result.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to get the value of.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
for(var a = 0 ; a < steam_lobby_list_get_count() ; a++)
{
    ins = instance_create_depth(600,200+90*a,0,Obj_Steam_Networking_List_Slot);
    ins.index = a;
    ins.lobby_id = steam_lobby_list_get_lobby_id(a);
    ins.creator = steam_lobby_list_get_data(a, "Creator");
}
```
The above code shows a code example.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_get_lobby_id

This function gets the lobby ID associated with the index.

> [!NOTE]
>
>  The argument `lobby_index` is not a lobby ID but instead the position of the lobby (from 0 to [steam_lobby_list_get_count](lobbies#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](lobbies#steam_lobby_list_request) async event is triggered.

<br>

**Syntax:**

> ```gml
> steam_lobby_list_get_lobby_id(lobby_index)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby index in the current lobby list|

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var a = 0; a < steam_lobby_list_get_count(); a++)
{
    ins = instance_create_depth(600, 200+90*a, 0, Obj_Steam_Networking_List_Slot);
    ins.index = a;
    ins.lobby_id = steam_lobby_list_get_lobby_id(a);
    ins.creator = steam_lobby_list_get_data(a, "Creator");
}
```
The above code shows a code example.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_get_lobby_member_count

This function gets the number of users in a lobby.

> [!NOTE]
>
>  The argument `lobby_index` is not a lobby ID but instead the position of the lobby (from 0 to [steam_lobby_list_get_count](lobbies#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](lobbies#steam_lobby_list_request) async event is triggered.

<br>

**Syntax:**

> ```gml
> steam_lobby_list_get_lobby_member_count(lobby_index)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby ID of the lobby to get the number of members of.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_lobby_list_get_lobby_member_count(steam_lobby_get_lobby_id());
```
The above code shows a code example.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_get_lobby_member_id

This function gets the Steam ID of the lobby member at the given index.

> [!NOTE]
>
>  The argument `lobby_index` is not a lobby ID but instead the index representation of the lobby (ranging from 0 to [steam_lobby_list_get_count](lobbies#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](lobbies#steam_lobby_list_request) async event is triggered. By the same logic the `member_index` is also not the user ID but the indexed representation of the user within the lobby (this value ranges from 0 to [steam_lobby_list_get_lobby_member_count](lobbies#steam_lobby_list_get_lobby_member_count)).

<br>

**Syntax:**

> ```gml
> steam_lobby_list_get_lobby_member_id(lobby_index, member_index)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This MUST be an index ranging from 0 to [steam_lobby_list_get_count](lobbies#steam_lobby_list_get_count)|
|member_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This MUST be an index ranging from 0 to [steam_lobby_list_get_lobby_member_count](lobbies#steam_lobby_list_get_lobby_member_count) of the lobby index|

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = steam_lobby_list_get_lobby_member_count(steam_lobby_get_lobby_id());
for(var i = 0 ; i < _count ; i++)
{
     var _member = steam_lobby_list_get_lobby_member_id(i);
     //do something with the member id
}
```
The above code will show a code example.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_get_lobby_owner_id

This function returns the current lobby owner.

> [!NOTE]
>
>  The argument `lobby_index` is not a lobby ID but instead the position of the lobby (from 0 to [steam_lobby_list_get_count](lobbies#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](lobbies#steam_lobby_list_request) async event is triggered.

<br>

**Syntax:**

> ```gml
> steam_lobby_list_get_lobby_owner_id(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby index from the lobby list request result|

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_lobby_list_get_lobby_owner_id(steam_lobby_get_lobby_id());
```
The above code will show a code example.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_is_loading

This function returns whether a lobby list request is currently underway.

<br>

**Syntax:**

> ```gml
> steam_lobby_list_is_loading()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_lobby_list_request();

// Later in code

if (steam_lobby_list_is_loading)
    show_message("Loading");

```
The above will code will check to see if the lobby list request is still loading or has finished.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_join

Starts joining a lobby with the given ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_lobby_list_join(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Position of the lobby in the list|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_joined"`|
|lobby_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby unique identifier|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task was successful|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The code of the result|

<br>

**Example:**

```gml
steam_lobby_list_join(0);
```
The code sample above can be used to join a lobby with the given index after a [steam_lobby_list_request](lobbies#steam_lobby_list_request) has been performed.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_lobby_list_request

This function starts loading the list of lobbies matching the current filters.

> [!NOTE]
>
>  Filters are reset afterwards and have to be set again for subsequent request(s).

> [!NOTE]
>
>  Existing results are kept up until the event is dispatched.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_lobby_list_request()
> ```

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"lobby_list"`|
|lobby_count|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of lobbies in retrieved (same as [steam_lobby_list_get_count](lobbies#steam_lobby_list_get_count))|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the task was successful|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The code of the result|

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq);
steam_lobby_list_request();
```
In this extended example we will request the lobby list that matches the requested filter criteria and parse its results in the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm). To start with we need to request the lobbies with the code above. And afterwards proceed to catch the results **after/during** the corresponding asynchronous event:

```gml
var _type = ds_map_find_value(async_load, "event_type");
if (_type == "lobby_list")
{
    var _lb_count = steam_lobby_list_get_count();
    for (var i = 0; i < _lb_count; i++)
    {
        var _lb_ID = steam_lobby_list_get_lobby_id(i);
        var _lb_owner = steam_lobby_list_get_lobby_owner_id(i);
        var _lb_members_count = steam_lobby_list_get_lobby_member_count(i);
        for (var j = 0; j < _lb_members_count; j++)
        {
            var _lb_member_ID = steam_lobby_list_get_lobby_member_id(i, j);
            // Do what even you need with the queried information
        }
    }
}
```
This code will loop through all the loobies and respective members on the query result.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# LobbyFilterComparisonType

These constants specify the comparison type when applying a filter to a lobby list request.

These constants are referenced by the following functions:

* [steam_lobby_list_add_numerical_filter](lobbies#steam_lobby_list_add_numerical_filter)
* [steam_lobby_list_add_string_filter](lobbies#steam_lobby_list_add_string_filter)

<br>

|Member|Description|
|----|----|
|`steam_lobby_list_filter_eq`|Equal (==).|
|`steam_lobby_list_filter_ne`|Not-equal (!=)|
|`steam_lobby_list_filter_lt`|Less-than (<), only applies to [steam_lobby_list_add_numerical_filter](lobbies#steam_lobby_list_add_numerical_filter)|
|`steam_lobby_list_filter_gt`|Greater-than (>), only applies to [steam_lobby_list_add_numerical_filter](lobbies#steam_lobby_list_add_numerical_filter)|
|`steam_lobby_list_filter_le`|Less-than-or-equal (<=), only applies to [steam_lobby_list_add_numerical_filter](lobbies#steam_lobby_list_add_numerical_filter)|
|`steam_lobby_list_filter_ge`|Greater-than-or-equal (>=), only applies to [steam_lobby_list_add_numerical_filter](lobbies#steam_lobby_list_add_numerical_filter)|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# LobbyFilterDistanceMode

These constants specify the distance mode to be used when applying a filter to a lobby list request.

These constants are referenced by the following functions:

* [steam_lobby_list_add_distance_filter](lobbies#steam_lobby_list_add_distance_filter)

<br>

|Member|Description|
|----|----|
|`steam_lobby_list_distance_filter_close`|Only allows lobbies in same immediate region|
|`steam_lobby_list_distance_filter_default`|Allows lobbies in same or nearby regions (same continent)|
|`steam_lobby_list_distance_filter_far`|Allows lobbies from up to half-way around the globe (nearby continents)|
|`steam_lobby_list_distance_filter_worldwide`|Allows any lobbies. May result in very high latencies, so use with care|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# LobbyType

These constants specify the type of lobby should be used creating a new lobby.

These constants are referenced by the following functions:

* [steam_lobby_create](lobbies#steam_lobby_create)
* [steam_lobby_set_type](lobbies#steam_lobby_set_type)

<br>

|Member|Description|
|----|----|
|`steam_lobby_type_private`|The lobby can only be joined by invitation|
|`steam_lobby_type_friends_only`|The lobby can be joined by invitation or via friends-list (by opening the user's menu and picking "Join game")|
|`steam_lobby_type_public`|The lobby can be joined by invitation, via friends-list and shows up in the public list (see matchmaking functions)|
|`steam_lobby_type_invisible`|Returned by search, but not visible to other friends. This is useful if you want a user in two lobbies, for example matching groups together. A user can be in only one regular lobby, and up to two invisible lobbies.|
|`steam_lobby_type_private_unique`|Private, unique and does not delete when empty - only one of these may exist per unique keypair set. can only create from web API|

<br>


---
