<<<<<<< HEAD
<a id="top"></a>

# **General**

The following set of functions are all for checking the availability of certain aspects of the Steam client or server API. This means that these functions should be used before any other Steam API function call to ensure that the client/server setup is correct and communicating with your game:

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [steam_initialised](general#steam_initialised)
* [steam_stats_ready](general#steam_stats_ready)
* [steam_get_app_id](general#steam_get_app_id)
* [steam_get_user_account_id](general#steam_get_user_account_id)
* [steam_get_user_steam_id](general#steam_get_user_steam_id)
* [steam_get_persona_name](general#steam_get_persona_name)
* [steam_get_user_persona_name](general#steam_get_user_persona_name)
* [steam_get_user_persona_name_sync](general#steam_get_user_persona_name_sync)
* [steam_is_user_logged_on](general#steam_is_user_logged_on)
* [steam_user_get_auth_ticket_for_web_api](general#steam_user_get_auth_ticket_for_web_api)
* [steam_user_get_auth_session_ticket](general#steam_user_get_auth_session_ticket)
* [steam_user_cancel_auth_ticket](general#steam_user_cancel_auth_ticket)
* [steam_current_game_language](general#steam_current_game_language)
* [steam_available_languages](general#steam_available_languages)
* [steam_is_subscribed](general#steam_is_subscribed)
* [steam_set_warning_message_hook](general#steam_set_warning_message_hook)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_initialised

When using the Steam API, this function can be called to check that the Steam client API has been initialised correctly before doing any further calls to Steam-specific functions in your game.

<br>

**Syntax:**

> ```gml
> steam_initialised()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.steam_api = false;
if (steam_initialised())
{
    if (steam_stats_ready() && steam_is_overlay_enabled())
    {
        global.steam_api = true;
    }
}
```
The above code will set a global variable to `true` if the Steam client API is correctly initialised, along with the Steam statistics and overlay functionality, or it will set the variable to `false` otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_stats_ready

When using the Steam API, this function can be called to check that the Steam client API has correctly initialised the statistics for your game.

<br>

**Syntax:**

> ```gml
> steam_stats_ready()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.steam_api = false;
if steam_initialised()
{
    if steam_stats_ready() && steam_is_overlay_enabled()
    {
        global.steam_api = true;
    }
}
```
The above code will set a global variable to `true` if the Steam client API is correctly initialised, along with the Steam statistics and overlay functionality, or it will set the variable to `false` otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_app_id

This function is used retrieve the unique app ID that Steam assigns to your game, which is required for using some of the [UGC](ugc) functions.

<br>

**Syntax:**

> ```gml
> steam_get_app_id()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.app_id = steam_get_app_id();
```
The above code gets the unique app ID for your game on Steam and stores it in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_user_account_id

This function is used to retrieve the unique User ID that Steam assigns to each user, which is required for using some of the [UGC](ugc) functions.

<br>

**Syntax:**

> ```gml
> steam_get_user_account_id()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.user_id = steam_get_user_account_id();
```
The above code gets the unique user ID for the person who owns the game and stores it in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_user_steam_id

You can use this function to return the unique Steam user ID of the user currently logged into the Steam client. If you need to get the user's on screen user name you should refer to the function [steam_get_persona_name](general#steam_get_persona_name).

<br>

**Syntax:**

> ```gml
> steam_get_user_steam_id()
> ```

<br>

 <br>

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if steam_initialised()
{
    global.u_id = steam_get_user_steam_id();
}
```
The above code will set a global variable to the current users unique Steam ID if the Steam client API is correctly initialised.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_persona_name

You can use this function to return the user name of the user currently logged into the Steam client. This is the visible screen name and **not** the unique user ID (this can be found using the function [steam_get_user_steam_id](general#steam_get_user_steam_id)).

<br>

**Syntax:**

> ```gml
> steam_get_persona_name()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
if steam_initialised()
{
    global.p_name = steam_get_persona_name();
}
```
The above code will set a global variable to current users screen name if the Steam client API is correctly initialised.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_user_persona_name

This function can be used to retrieve the user name (screen name) for any specific user ID.
This is an asynchronous function that will return an asynchronous ID and trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_get_user_persona_name(steamID)
> ```

|Argument|Type|Description|
|----|----|----|
|steamID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique Steam ID for a user.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous request ID|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"user_persona_name"`|
|steamid|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique user ID of the user currently logged into the Steam client|
|persona_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The visible screen name of the user currently logged into the Steam client|

<br>

**Example:**

```gml
request = steam_get_user_persona_name(global.UGC_UserID);
```
The above code will request the user name of the user ID stored in the global variable "UGC_UserID", storing the returned value in a variable for parsing in the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_user_persona_name_sync

This function gets the specified user's persona (display) name.

This will only be known to the current user if the other user is in their friends list, on the same game server, in a chat room or lobby, or in a small Steam group with the local user.

<br>

**Syntax:**

> ```gml
> steam_get_user_persona_name_sync(steamID)
> ```

|Argument|Type|Description|
|----|----|----|
|steamID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique Steam ID for a user.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_is_user_logged_on

This function will return `true` if the Steam client currently has a live connection to the Steam servers. If it returns `false`, it means there is no active connection due to either a networking issue on the local machine, or the Steam server being down or busy.

<br>

**Syntax:**

> ```gml
> steam_is_user_logged_on()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_user_logged_on())
{
    global.user_id = steam_get_user_account_id();
}
```
The above code will check to see if the user is logged onto the Steam server and if it stores the user ID in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_auth_ticket_for_web_api

Retrieve an authentication ticket to be sent to the entity that wishes to authenticate you using the ISteamUserAuth/AuthenticateUserTicket Web API. It is best practice to use an identity string for each service that will consume tickets.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_user_get_auth_ticket_for_web_api(identity=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|identity|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|OPTIONAL: The identity of the remote service that will authenticate the ticket. The service should provide a string identifier.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"ticket_for_web_api_response"`|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) code|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether `result` is equal to the value `k_EResultOK`|
|auth_ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the auth ticket, can be passed to `steam_user_cancel_auth_ticket`|
|auth_ticket_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Auth ticket buffer id on success or -1 on failure|

<br>

**Example:**

```gml
/// @desc Create
web_ticket_handle = steam_user_get_auth_ticket_for_web_api("myservice"); // if value is 0 then this failed
/// @desc Async - Steam
if (async_load[? "event_type"] == "ticket_for_web_api_response" &&
    async_load[? "auth_ticket_handle"] == web_ticket_handle) {
    if (async_load[? "success"]) {
        var buffer = async_load[? "auth_ticket_buffer"];
        // convert bytes in buffer into a lowercase hex string and send over HTTP
        // then do steam_user_cancel_auth_ticket(web_ticket_handle); after you're done with your HTTP request flow
    }
}
```
The above code will request a ticket to be used with the Web API and obtain the buffer with the ticket bytes.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_auth_session_ticket

Retrieve an authentication ticket to be sent to the entity who wishes to authenticate you. After calling this you can send the ticket to the entity where they can then call BeginAuthSession/ISteamGameServer::BeginAuthSession to verify this entity's integrity.

> [!NOTE]
>
>  This API can not be used to create a ticket for use by the ISteamUserAuth/AuthenticateUserTicket Web API. Use the steam_user_get_auth_ticket_for_web_api call instead

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_user_get_auth_session_ticket()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"ticket_response"`|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) code|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether `result` is equal to the value `k_EResultOK`|
|auth_ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the auth ticket, can be passed to `steam_user_cancel_auth_ticket`|

<br>

**Example:**

```gml
/// @desc Create
srv_ticket_buffer = steam_user_get_auth_session_ticket();
srv_ticket_handle = 0; // 0 means invalid handle
/// @desc Async - Steam
if (async_load[? "event_type"] == "ticket_response") {
    if (async_load[? "success"]) {
        srv_ticket_handle = async_load[? "auth_ticket_handle"];
        // do your usual game server authentication flow with the ticket buffer & handle
        // then do steam_user_cancel_auth_ticket(srv_ticket_handle); after you're done
    }
}
```
The above code will request a ticket to be used with the Game Server Authentication and obtain the handle to the ticket.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_cancel_auth_ticket

This function cancels an authentication ticket created by steam_user_get_auth_session_ticket or steam_user_get_auth_ticket_for_web_api

<br>

**Syntax:**

> ```gml
> steam_user_cancel_auth_ticket(ticket_handle=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|OPTIONAL The ticket handle to cancel|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_current_game_language

This function retrieves the current language that Steam is using (as a string), for example "english".

<br>

**Syntax:**

> ```gml
> steam_current_game_language()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
language = steam_current_game_language();
```
The above code gets the language used for the current game.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_available_languages

This function can be used to retrieve a list of all available languages for Steam. The returned value is simply a comma-separated list of languages.

<br>

**Syntax:**

> ```gml
> steam_available_languages()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
languages = steam_available_languages();
```
The above gets the available languages for Steam as a string and stores it in a variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_is_subscribed

This function checks if the active user is subscribed to the current App ID.

> [!NOTE]
>
>  This will always return `true` if you're using Steam DRM.

<br>

**Syntax:**

> ```gml
> steam_is_subscribed()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_subscribed())
{
    show_debug_message("is_subscribed");
}
```
The above code will check to see if the user is subscribed and shows a debug message if that is the case.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_set_warning_message_hook

This function sets a warning message hook to receive Steam API warnings and info messages in the console.

<br>

**Syntax:**

> ```gml
> steam_set_warning_message_hook()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_set_warning_message_hook();
```
The above code start Steamworks logging messages in console.

<br>

=======
<a id="top"></a>

# **General**

The following set of functions are all for checking the availability of certain aspects of the Steam client or server API. This means that these functions should be used before any other Steam API function call to ensure that the client/server setup is correct and communicating with your game:

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [steam_initialised](general#steam_initialised)
* [steam_stats_ready](general#steam_stats_ready)
* [steam_get_app_id](general#steam_get_app_id)
* [steam_get_user_account_id](general#steam_get_user_account_id)
* [steam_get_user_steam_id](general#steam_get_user_steam_id)
* [steam_get_persona_name](general#steam_get_persona_name)
* [steam_get_user_persona_name](general#steam_get_user_persona_name)
* [steam_get_user_persona_name_sync](general#steam_get_user_persona_name_sync)
* [steam_is_user_logged_on](general#steam_is_user_logged_on)
* [steam_user_cancel_auth_ticket](general#steam_user_cancel_auth_ticket)
* [steam_current_game_language](general#steam_current_game_language)
* [steam_available_languages](general#steam_available_languages)
* [steam_is_subscribed](general#steam_is_subscribed)
* [steam_set_warning_message_hook](general#steam_set_warning_message_hook)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_initialised

When using the Steam API, this function can be called to check that the Steam client API has been initialised correctly before doing any further calls to Steam-specific functions in your game.

<br>

**Syntax:**

> ```gml
> steam_initialised()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.steam_api = false;
if (steam_initialised())
{
    if (steam_stats_ready() && steam_is_overlay_enabled())
    {
        global.steam_api = true;
    }
}
```
The above code will set a global variable to `true` if the Steam client API is correctly initialised, along with the Steam statistics and overlay functionality, or it will set the variable to `false` otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_stats_ready

When using the Steam API, this function can be called to check that the Steam client API has correctly initialised the statistics for your game.

<br>

**Syntax:**

> ```gml
> steam_stats_ready()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.steam_api = false;
if steam_initialised()
{
    if steam_stats_ready() && steam_is_overlay_enabled()
    {
        global.steam_api = true;
    }
}
```
The above code will set a global variable to `true` if the Steam client API is correctly initialised, along with the Steam statistics and overlay functionality, or it will set the variable to `false` otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_app_id

This function is used retrieve the unique app ID that Steam assigns to your game, which is required for using some of the [UGC](ugc) functions.

<br>

**Syntax:**

> ```gml
> steam_get_app_id()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.app_id = steam_get_app_id();
```
The above code gets the unique app ID for your game on Steam and stores it in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_user_account_id

This function is used to retrieve the unique User ID that Steam assigns to each user, which is required for using some of the [UGC](ugc) functions.

<br>

**Syntax:**

> ```gml
> steam_get_user_account_id()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.user_id = steam_get_user_account_id();
```
The above code gets the unique user ID for the person who owns the game and stores it in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_user_steam_id

You can use this function to return the unique Steam user ID of the user currently logged into the Steam client. If you need to get the user's on screen user name you should refer to the function [steam_get_persona_name](general#steam_get_persona_name).

<br>

**Syntax:**

> ```gml
> steam_get_user_steam_id()
> ```

<br>

 <br>

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if steam_initialised()
{
    global.u_id = steam_get_user_steam_id();
}
```
The above code will set a global variable to the current users unique Steam ID if the Steam client API is correctly initialised.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_persona_name

You can use this function to return the user name of the user currently logged into the Steam client. This is the visible screen name and **not** the unique user ID (this can be found using the function [steam_get_user_steam_id](general#steam_get_user_steam_id)).

<br>

**Syntax:**

> ```gml
> steam_get_persona_name()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
if steam_initialised()
{
    global.p_name = steam_get_persona_name();
}
```
The above code will set a global variable to current users screen name if the Steam client API is correctly initialised.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_user_persona_name

This function can be used to retrieve the user name (screen name) for any specific user ID.
This is an asynchronous function that will return an asynchronous ID and trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_get_user_persona_name(steamID)
> ```

|Argument|Type|Description|
|----|----|----|
|steamID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique Steam ID for a user.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous request ID|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"user_persona_name"`|
|steamid|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique user ID of the user currently logged into the Steam client|
|persona_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The visible screen name of the user currently logged into the Steam client|

<br>

**Example:**

```gml
request = steam_get_user_persona_name(global.UGC_UserID);
```
The above code will request the user name of the user ID stored in the global variable "UGC_UserID", storing the returned value in a variable for parsing in the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_user_persona_name_sync

This function gets the specified user's persona (display) name.

This will only be known to the current user if the other user is in their friends list, on the same game server, in a chat room or lobby, or in a small Steam group with the local user.

<br>

**Syntax:**

> ```gml
> steam_get_user_persona_name_sync(steamID)
> ```

|Argument|Type|Description|
|----|----|----|
|steamID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique Steam ID for a user.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_is_user_logged_on

This function will return `true` if the Steam client currently has a live connection to the Steam servers. If it returns `false`, it means there is no active connection due to either a networking issue on the local machine, or the Steam server being down or busy.

<br>

**Syntax:**

> ```gml
> steam_is_user_logged_on()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_user_logged_on())
{
    global.user_id = steam_get_user_account_id();
}
```
The above code will check to see if the user is logged onto the Steam server and if it stores the user ID in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_cancel_auth_ticket

This function cancels an authentication ticket.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_user_cancel_auth_ticket(ticket_handle=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|OPTIONAL The ticket handle to cancel|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"ticket_response"`|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult) code|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether `result` is equal to the value `k_EResultOK`|
|auth_ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the auth ticket, can be passed to `steam_user_cancel_auth_ticket`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_current_game_language

This function retrieves the current language that Steam is using (as a string), for example "english".

<br>

**Syntax:**

> ```gml
> steam_current_game_language()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
language = steam_current_game_language();
```
The above code gets the language used for the current game.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_available_languages

This function can be used to retrieve a list of all available languages for Steam. The returned value is simply a comma-separated list of languages.

<br>

**Syntax:**

> ```gml
> steam_available_languages()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
languages = steam_available_languages();
```
The above gets the available languages for Steam as a string and stores it in a variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_is_subscribed

This function checks if the active user is subscribed to the current App ID.

> [!NOTE]
>
>  This will always return `true` if you're using Steam DRM.

<br>

**Syntax:**

> ```gml
> steam_is_subscribed()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_subscribed())
{
    show_debug_message("is_subscribed");
}
```
The above code will check to see if the user is subscribed and shows a debug message if that is the case.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_set_warning_message_hook

This function sets a warning message hook to receive Steam API warnings and info messages in the console.

<br>

**Syntax:**

> ```gml
> steam_set_warning_message_hook()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_set_warning_message_hook();
```
The above code start Steamworks logging messages in console.

<br>

>>>>>>> origin/master
<br>