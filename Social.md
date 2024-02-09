<a id="top"></a>

# **Social**

The following set of functions are used for setting or getting social information.

## Rich Presence

The following functions are provided to work with rich presence:

* [steam_set_rich_presence](social.md#steam_set_rich_presence)
* [steam_clear_rich_presence](social.md#steam_clear_rich_presence)

## User & Friends

The following functions are provided to work with user and friends data:

* [steam_user_set_played_with](social.md#steam_user_set_played_with)
* [steam_get_friends_game_info](social.md#steam_get_friends_game_info)
* [steam_get_user_avatar](social.md#steam_get_user_avatar)
* [steam_image_get_size](social.md#steam_image_get_size)
* [steam_image_get_rgba](social.md#steam_image_get_rgba)
* [steam_image_get_bgra](social.md#steam_image_get_bgra)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [FriendsGameInfo](social.md#friendsgameinfo)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [AvatarSize](social.md#avatarsize)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_set_rich_presence

This function sets a Rich Presence key/value for the current user that is automatically shared to all friends playing the same game.

<br>

**Syntax:**

> ```gml
> steam_set_rich_presence(key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The rich presence 'key' to set|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The rich presence 'value' to associate|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_set_rich_presence("game", "MyAwesomeGame");
steam_set_rich_presence("level", "Last");
steam_set_rich_presence("mood", "Happy");

steam_clear_rich_presence();
```
The code sample above uses sets a couple of values for the local user rich presence. After that, it clears these values (using a call to the [steam_clear_rich_presence](social.md#steam_clear_rich_presence) function) so that they will no longer show.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_clear_rich_presence

Clears all of the current user's Rich Presence key/values.

<br>

**Syntax:**

> ```gml
> steam_clear_rich_presence()
> ```

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_set_rich_presence("game", "MyAwesomeGame");
steam_set_rich_presence("level", "Last");
steam_set_rich_presence("Mood","Happy");

steam_clear_rich_presence();
```
The code sample above uses [steam_set_rich_presence](social.md#steam_set_rich_presence) to set a couple values for the local user rich presence and after that clears these values meaning those will no longer show.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_played_with

This function adds the given user to the "recently played with" list (accessed via "Players" - "Recent games") menu in Steam overlay.
This is usually something to do on session start for all remote users.

<br>

**Syntax:**

> ```gml
> steam_user_set_played_with(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Other player user ID|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_user_set_played_with(anyFriendUserID);
```
This code will add the specified user ID to the "recently played with" list, of the local user.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_friends_game_info

Returns an array of information about what the current user's Steam friends are playing.
Equivalent to what can be seen in Steam Friends UI.

<br>

**Syntax:**

> ```gml
> steam_get_friends_game_info()
> ```

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [FriendsGameInfo](social.md#friendsgameinfo)

<br>

**Example:**

```gml
var _info_arr = steam_get_friends_game_info();
var _info_num = array_length(_info_arr);
var _steam_app_id = steam_get_app_id();
for (var i = 0; i < _info_num; i++)
{
    var _info = _info_arr[i];
    // same game!
    if (_info.gameId == _steam_app_id)
    {
        var _lobby_id = _info.lobbyId;
        // has an open lobby!
        if (_lobby_id != 0)
        {
            var _user_id = _info.friendId;
            var _name = _info.name;
            // Use steam_lobby_join_id(_lobby_id); to join the lobby when asked
        }
    }
}
```
The above code will check all your friends to see if anyone of them is playing the same game as you ([steam_get_app_id](general.md#steam_get_app_id)) and check if they have any open lobbies. If so, we can request to join the lobby they're in using [steam_lobby_join_id](lobbies.md#steam_lobby_join_id).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_user_avatar

This function fetches an avatar for the specified user ID.
It returns `0` if no avatar is set for the user;
      it returns `-1` if the request is pending, in which case a [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) will be triggered.
Returns positive ID's if the avatar is ready, this ID is to be used with the following functions:

* [steam_image_get_bgra](social.md#steam_image_get_bgra)
* [steam_image_get_rgba](social.md#steam_image_get_rgba)
* [steam_image_get_size](social.md#steam_image_get_size)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_get_user_avatar(userID, avatar_size)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user Steam unique identifier|
|avatar_size|[AvatarSize](social.md#avatarsize)|The size of the avatar to be requested|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"avatar_image_loaded"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the async action succeeded|
|user_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The associated user's ID|
|image|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The image ID that would otherwise be returned by the function|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The image width, in pixels|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The image height, in pixels|

<br>

**Example:**

```gml
var _l_img = steam_get_user_avatar(steam_get_user_steam_id(), steam_user_avatar_size_large);

// Check if avatar is ready
if (_l_img > 0)
{
    var _l_dims = steam_image_get_size(_l_img);
    var _buff_size = _l_dims[0] * _l_dims[1] * 4;

    var _l_cols = buffer_create(_buff_size, buffer_fixed, 1);

    var _l_ok = steam_image_get_rgba(_l_img, _l_cols, _buff_size);

    if(!_l_ok)
    {
        buffer_delete(_l_cols);
        exit;
    }

    var _l_surf = surface_create(_l_dims[0], _l_dims[1]);
    buffer_set_surface(_l_cols, _l_surf, 0);

    l_sprite = sprite_create_from_surface(_l_surf, 0, 0, _l_dims[0], _l_dims[1], false, false, 0, 0);

    surface_free(_l_surf);
    buffer_delete(_l_cols);
}
```
In the code above we query for the current user's [steam_get_user_steam_id](general.md#steam_get_user_steam_id) avatar, this function will either return:

* the handle to the function (return value greater than zero): in this case we follow by getting size information ([steam_image_get_size](social.md#steam_image_get_size)), creating a buffer and getting the avatar image RBGA data into the buffer ([steam_image_get_rgba](social.md#steam_image_get_rgba)) and lastly creating a sprite from said buffer.
* no handle at all (return value equal to zero): in this case there is no avatar image for the specified user.
* a value of -1: in this last case it means that the request is pending and you can catch the output with a [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm), using the following code:

```gml
// Early exit if event type doesn't match
if (async_load[?"event_type"] != "avatar_image_loaded") exit;

// Validate status
var _success = async_load[?"success"];
if (_success == 1) {

    // Do what you want with the provided image handle
}
else {
    // Failure
    show_debug_message("Failed to get user avatar");
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_image_get_size

This function fetches the dimensions of the said Steam image ID.
If the call succeeds, the return value is a two-element array containing the width and height in pixels.

<br>

**Syntax:**

> ```gml
> steam_image_get_size(steam_image_id)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_image_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam identifier of the image|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)

<br>

**Example:**

```gml
var _l_img = steam_get_user_avatar(steam_get_user_steam_id(), steam_user_avatar_size_large);
var _l_dims = steam_image_get_size(_l_img);
var _buff_size = _l_dims[0] * _l_dims[1] * 4;
var _l_cols = buffer_create(_buff_size, buffer_fixed, 1);
var _l_ok = steam_image_get_rgba(_l_img, _l_cols, _buff_size);
if(!_l_ok)
{
    buffer_delete(_l_cols);
    exit;
}
var _l_surf = surface_create(_l_dims[0], _l_dims[1]);
buffer_set_surface(_l_cols, _l_surf, 0);
l_sprite = sprite_create_from_surface(_l_surf, 0, 0, _l_dims[0], _l_dims[1], false, false, 0, 0);
surface_free(_l_surf);
buffer_delete(_l_cols);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_image_get_rgba

This function grabs the RGBA data of the specified Steam image ID into a GameMaker buffer.
Returns whether successful.

> [!NOTE]
>
>  The buffer should be appropriately sized in accordance with [steam_image_get_size](social.md#steam_image_get_size) (width * height * 4).

<br>

**Syntax:**

> ```gml
> steam_image_get_rgba(steam_image_id, buffer, size)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_image_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam image identifier|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer where data will be written|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the buffer supplied|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _l_img = steam_get_user_avatar(steam_get_user_steam_id(), steam_user_avatar_size_large);

// Check if avatar is ready
if (_l_img > 0)
{
    var _l_dims = steam_image_get_size(_l_img);
    var _buff_size = _l_dims[0] * _l_dims[1] * 4;

    var _l_cols = buffer_create(_buff_size, buffer_fixed, 1);

    var _l_ok = steam_image_get_rgba(_l_img, l_cols, buff_size);

    if(!_l_ok)
    {
        buffer_delete(_l_cols);
        exit;
    }

    var _l_surf = surface_create(_l_dims[0], _l_dims[1]);
    buffer_set_surface(_l_cols, _l_surf, 0);

    l_sprite = sprite_create_from_surface(_l_surf, 0, 0, _l_dims[0], _l_dims[1], false, false, 0, 0);

    surface_free(_l_surf);
    buffer_delete(_l_cols);
}
```
In the code above we query the current user's [steam_get_user_steam_id](general.md#steam_get_user_steam_id) avatar data and place it inside a buffer (with the RGBA color format).
For a more extensive example refer to the [steam_get_user_avatar](social.md#steam_get_user_avatar) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_image_get_bgra

This function grabs the BGRA data of the specified Steam image ID into a GameMaker buffer.
Returns whether successful.

> [!NOTE]
>
>  The buffer should be appropriately sized in accordance with [steam_image_get_size](social.md#steam_image_get_size) (width * height * 4).

<br>

**Syntax:**

> ```gml
> steam_image_get_bgra(steam_image_id, buffer, size)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_image_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam image identifier|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer where data will be written|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the buffer supplied|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _l_img = steam_get_user_avatar(steam_get_user_steam_id(), steam_user_avatar_size_large);

// Check if avatar is ready
if (_l_img > 0)
{
    var _l_dims = steam_image_get_size(_l_img);
    var _buff_size = _l_dims[0] * _l_dims[1] * 4;

    var _l_cols = buffer_create(_buff_size, buffer_fixed, 1);

    var _l_ok = steam_image_get_bgra(_l_img, _l_cols, _buff_size);

    if(!_l_ok)
    {
        buffer_delete(_l_cols);
        exit;
    }

    var _l_surf = surface_create(_l_dims[0], _l_dims[1]);
    buffer_set_surface(_l_cols, _l_surf, 0);

    l_sprite = sprite_create_from_surface(_l_surf, 0, 0, _l_dims[0], _l_dims[1], false, false, 0, 0);

    surface_free(_l_surf);
    buffer_delete(_l_cols);
}
```
In the code above we query the current user's [steam_get_user_steam_id](general.md#steam_get_user_steam_id) avatar data and place it inside a buffer (with the BGRA color format).
For a more extensive example refer to the [steam_get_user_avatar](social.md#steam_get_user_avatar) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AvatarSize

These constants are referenced by the following functions:

* [steam_get_user_avatar](social.md#steam_get_user_avatar)

<br>

|Member|Description|
|----|----|
|`steam_user_avatar_size_small`|Small avatar size|
|`steam_user_avatar_size_medium`|Medium avatar size|
|`steam_user_avatar_size_large`|Large avatar size|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FriendsGameInfo

This struct is referenced by the following functions:

* [steam_get_friends_game_info](social.md#steam_get_friends_game_info)

<br>

|Member|Type|Description|
|----|----|----|
|friendId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam user ID|
|gameId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam game ID|
|lobbyId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam lobby ID (if hosting a lobby that is open for friends to join - otherwise `0`)|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The friend's user name|

<br>