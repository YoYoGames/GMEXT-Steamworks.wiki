<a id="top"></a>

# **General**

The following set of functions are all for checking the availability of certain aspects of the Steam client or server API. This means that these functions should be used before any other Steam API function call to ensure that the client/server setup is correct and communicating with your game:

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [steam_initialised](general#steam_initialised)
* [steam_stats_ready](general#steam_stats_ready)
* [steam_get_current_beta_name](general#steam_get_current_beta_name)
* [steam_get_num_betas](general#steam_get_num_betas)
* [steam_get_beta_info](general#steam_get_beta_info)
* [steam_set_active_beta](general#steam_set_active_beta)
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
* [steam_user_begin_auth_session](general#steam_user_begin_auth_session)
* [steam_user_end_auth_session](general#steam_user_end_auth_session)
* [steam_current_game_language](general#steam_current_game_language)
* [steam_available_languages](general#steam_available_languages)
* [steam_is_subscribed](general#steam_is_subscribed)
* [steam_set_warning_message_hook](general#steam_set_warning_message_hook)

## Structs

These are the structs used by the functions in this module:

* [BetaInfo](general#betainfo)
* [BetaNumInfo](general#betanuminfo)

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


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_current_beta_name

This function returns the name of the beta branch the user is currently opted into.

An empty string `""` is returned if:
* Steam is not initialised
* The user is not in a beta
* `SteamApps()->GetCurrentBetaName()` returns `false`

> [!NOTE]
>
>  This returns only the active beta name, not all available betas.

<br>

**Syntax:**

> ```gml
> steam_get_current_beta_name()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The beta name, or an empty string `""`

<br>

**Example:**

```gml
var _beta_num = steam_get_num_betas();
if (_beta_num.available > 0)
{
    var _beta_info = steam_get_beta_info(0);
    var _name = _beta_info.name;
    var _result = steam_set_active_beta(_name);
    show_debug_message($"Active beta set to \"{_name}\": {_result}");
}
show_debug_message($"Current beta: {steam_get_current_beta_name()}");
```
This code first retrieves information on the number of beta branches with a call to [steam_get_num_betas](general#steam_get_num_betas). It then checks if there are any public betas available and, if there are, gets the info of the first beta using [steam_get_beta_info](general#steam_get_beta_info).
After that, an attempt is made to set the active beta to the beta for which the info was retrieved using [steam_set_active_beta](general#steam_set_active_beta) and a debug message is output to show whether this succeeded or not.
Finally, another debug message is output showing the name of the current beta.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_num_betas

This function returns the number of beta branches available for this app.

> [!NOTE]
>
>  If Steam is not initialized, an empty struct is returned.

<br>

**Syntax:**

> ```gml
> steam_get_num_betas()
> ```

<br>

**Returns:**

> [BetaNumInfo](general#betanuminfo)

<br>

**Example:**

```gml
var _beta_num = steam_get_num_betas();
if (_beta_num.available > 0)
{
    var _beta_info = steam_get_beta_info(0);
    var _name = _beta_info.name;
    var _result = steam_set_active_beta(_name);
    show_debug_message($"Active beta set to \"{_name}\": {_result}");
}
show_debug_message($"Current beta: {steam_get_current_beta_name()}");
```
This code first retrieves information on the number of beta branches with a call to [steam_get_num_betas](general#steam_get_num_betas). It then checks if there are any public betas available and, if there are, gets the info of the first beta using [steam_get_beta_info](general#steam_get_beta_info).
After that, an attempt is made to set the active beta to the beta for which the info was retrieved using [steam_set_active_beta](general#steam_set_active_beta) and a debug message is output to show whether this succeeded or not.
Finally, another debug message is output showing the name of the current beta.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_beta_info

This function retrieves information about a beta branch by its index.

> [!NOTE]
>
>  This does not validate the index; invalid indexes return an empty struct.

<br>

**Syntax:**

> ```gml
> steam_get_beta_info(beta_index)
> ```

|Argument|Type|Description|
|----|----|----|
|beta_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index from 0 to (total_betas - 1), or the index values provided by Steam|

<br>

**Returns:**

> [BetaInfo](general#betainfo)

A struct holding information on the beta, or an empty struct if anything went wrong

<br>

**Example:**

```gml
var _beta_num = steam_get_num_betas();
if (_beta_num.available > 0)
{
    var _beta_info = steam_get_beta_info(0);
    var _name = _beta_info.name;
    var _result = steam_set_active_beta(_name);
    show_debug_message($"Active beta set to \"{_name}\": {_result}");
}
show_debug_message($"Current beta: {steam_get_current_beta_name()}");
```
This code first retrieves information on the number of beta branches with a call to [steam_get_num_betas](general#steam_get_num_betas). It then checks if there are any public betas available and, if there are, gets the info of the first beta using [steam_get_beta_info](general#steam_get_beta_info).
After that, an attempt is made to set the active beta to the beta for which the info was retrieved using [steam_set_active_beta](general#steam_set_active_beta) and a debug message is output to show whether this succeeded or not.
Finally, another debug message is output showing the name of the current beta.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_set_active_beta

This function attempts to change the current active beta branch to the one specified.

> [!NOTE]
>
>  Steam must restart for the change to take effect. This matches `SteamApps()->SetActiveBeta()` behavior.

The functions returns `true` when successfully switched to the beta branch, `false` if switching failed (invalid name, private beta requiring password, Steam not initialised).

<br>

**Syntax:**

> ```gml
> steam_set_active_beta(beta_name)
> ```

|Argument|Type|Description|
|----|----|----|
|beta_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The exact name of the beta branch (e.g., `"public"`, `"experimental"`, `"legacy"`)|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _beta_num = steam_get_num_betas();
if (_beta_num.available > 0)
{
    var _beta_info = steam_get_beta_info(0);
    var _name = _beta_info.name;
    var _result = steam_set_active_beta(_name);
    show_debug_message($"Active beta set to \"{_name}\": {_result}");
}
show_debug_message($"Current beta: {steam_get_current_beta_name()}");
```
This code first retrieves information on the number of beta branches with a call to [steam_get_num_betas](general#steam_get_num_betas). It then checks if there are any public betas available and, if there are, gets the info of the first beta using [steam_get_beta_info](general#steam_get_beta_info).
After that, an attempt is made to set the active beta to the beta for which the info was retrieved using [steam_set_active_beta](general#steam_set_active_beta) and a debug message is output to show whether this succeeded or not.
Finally, another debug message is output showing the name of the current beta.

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

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.app_id = steam_get_app_id();
```
The above code gets the unique app ID for your game on Steam and stores it in a global variable.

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

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.user_id = steam_get_user_account_id();
```
The above code gets the unique user ID for the person who owns the game and stores it in a global variable.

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

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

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
If you ever need to convert the byte buffer into a hexadecimal string you can do so by using a conversion function like the one below:

```gml
function convert_byte_buffer_to_hex_string(_buffer, _offset = 0, _length = (buffer_get_size(_buffer) - _offset)) {

    static _nibble_to_hexa = [ ord("0"), ord("1"), ord("2"), ord("3"), ord("4"), ord("5"), ord("6"), ord("7"),
	                              ord("8"), ord("9"), ord("A"), ord("B"), ord("C"), ord("D"), ord("E"), ord("F") ];

	   // Store the tell of the input buffer so we can reset it at the end
    var _tell = buffer_tell(_buffer);

	   // Seek to the offset where we want to start the conversion
    buffer_seek(_buffer, buffer_seek_start, _offset);

	   // Create an output buffer that will be 2 times + 1 (terminate character)
	   var _temp_buffer = buffer_create(_length * 2, buffer_fixed, 1);
	   repeat (_length) {
	       // Read the byte
	       var _byte = buffer_read(_buffer, buffer_u8);
	       // Split the byte into 2 nibbles (higher and lower)
	       var _high = (_byte & $F0) >> 4;
        var _low = _byte & $0F;
	       // Use the convertion table to get the currect character
	       buffer_write(_temp_buffer, buffer_u8, _nibble_to_hexa[_high]);
	       buffer_write(_temp_buffer, buffer_u8, _nibble_to_hexa[_low]);
	   }
	   // Write the end string character '\0'
	   buffer_write(_temp_buffer, buffer_u8, 0);

	   // Seek the original buffer to the original place
	   buffer_seek(_buffer, buffer_seek_start, _tell);

	   // Read the converted string and delete the temp buffer
	   var _hexa_string = buffer_peek(_temp_buffer, 0, buffer_string);
	   buffer_delete(_temp_buffer);

    return _hexa_string;
}
```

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

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_begin_auth_session

> **Steam Function**: [ISteamUser::BeginAuthSession](https://partner.steamgames.com/doc/api/ISteamUser#BeginAuthSession)

This function validates an auth session ticket received from another user. The ticket is created on the other user's side using [steam_user_get_auth_session_ticket](general#steam_user_get_auth_session_ticket) and sent over the network.

This function returns a `STEAMWORKS_BEGIN_AUTH_SESSION_RESULT` value synchronously indicating whether the initial validation passed. The full VAC/authentication check happens asynchronously — listen for the `"validate_auth_ticket_response"` async event to get the final result, including VAC ban status.

You **must** call [steam_user_end_auth_session](general#steam_user_end_auth_session) when done with the session.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_user_begin_auth_session(auth_ticket_buffer, steam_id)
> ```

|Argument|Type|Description|
|----|----|----|
|auth_ticket_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer containing auth ticket bytes from the other player.|
|steam_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user who created the ticket.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A `STEAMWORKS_BEGIN_AUTH_SESSION_RESULT` value (0 = OK, 1 = Invalid Ticket, 2 = Duplicate Request, 3 = Invalid Version, 4 = Game Mismatch, 5 = Expired Ticket)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)



|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"validate_auth_ticket_response"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the auth session response is OK|
|response|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The `STEAMWORKS_AUTH_SESSION_RESPONSE` value (0 = OK, 3 = VAC Banned, 5 = VAC Check Timed Out, 9 = Publisher Issued Ban, etc.)|
|steam_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user being validated|
|owner_steam_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the actual game owner (may differ from steam_id under Family Sharing)|

<br>

**Example:**

```gml
/// @desc After receiving ticket bytes from another player over the network:
var _result = steam_user_begin_auth_session(received_ticket_buffer, sender_steam_id);
if (_result == STEAMWORKS_BEGIN_AUTH_SESSION_RESULT.OK) {
    show_debug_message("Auth session started, waiting for validation...");
} else {
    show_debug_message("Begin auth session failed with code: " + string(_result));
}
/// @desc Async - Steam
if (async_load[? "event_type"] == "validate_auth_ticket_response") {
    var _steam_id = async_load[? "steam_id"];
    var _response = async_load[? "response"];
    if (_response == STEAMWORKS_AUTH_SESSION_RESPONSE.OK) {
        show_debug_message("User validated successfully!");
    } else if (_response == STEAMWORKS_AUTH_SESSION_RESPONSE.VAC_BANNED) {
        show_debug_message("User is VAC banned!");
    }
}
```
The above code begins an auth session with another player's ticket and checks the async result for VAC status.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_end_auth_session

> **Steam Function**: [ISteamUser::EndAuthSession](https://partner.steamgames.com/doc/api/ISteamUser#EndAuthSession)

This function ends an auth session that was started with [steam_user_begin_auth_session](general#steam_user_begin_auth_session). This should be called when the game session with the other user ends.

<br>

**Syntax:**

> ```gml
> steam_user_end_auth_session(steam_id)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user to end the auth session with.|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_user_end_auth_session(other_player_steam_id);
```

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

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
language = steam_current_game_language();
```
The above code gets the language used for the current game.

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

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
languages = steam_available_languages();
```
The above gets the available languages for Steam as a string and stores it in a variable.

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

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_set_warning_message_hook();
```
The above code starts Steamworks logging messages to the console.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# BetaNumInfo

This struct holds info on the number of beta branches.

This struct is referenced by the following functions:

* [steam_get_num_betas](general#steam_get_num_betas)

<br>

|Member|Type|Description|
|----|----|----|
|total|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of betas (including private ones)|
|available|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of public betas available|
|private|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of private betas available|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# BetaInfo

This struct contains information on a beta branch.

This struct is referenced by the following functions:

* [steam_get_beta_info](general#steam_get_beta_info)

<br>

|Member|Type|Description|
|----|----|----|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The beta flags|
|buildID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The build ID|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the beta branch|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description of the beta branch|

<br>


---
