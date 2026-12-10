<a id="top"></a>

# **Apps**

> **Steamworks Interface**: [ISteamApps](https://partner.steamgames.com/doc/api/ISteamApps)

This module exposes a wide range of information and actions for applications and [Downloadable Content (DLC)](https://partner.steamgames.com/doc/store/application/dlc).

## Functions

These are the functions of the Apps module:

* [steam_apps_get_dlc_data_by_index](apps#steam_apps_get_dlc_data_by_index)
* [steam_apps_is_app_installed](apps#steam_apps_is_app_installed)
* [steam_apps_is_dlc_installed](apps#steam_apps_is_dlc_installed)
* [steam_apps_is_low_violence](apps#steam_apps_is_low_violence)
* [steam_apps_is_subscribed](apps#steam_apps_is_subscribed)
* [steam_apps_is_subscribed_app](apps#steam_apps_is_subscribed_app)
* [steam_apps_is_subscribed_from_family_sharing](apps#steam_apps_is_subscribed_from_family_sharing)
* [steam_apps_is_subscribed_from_free_weekend](apps#steam_apps_is_subscribed_from_free_weekend)
* [steam_apps_is_timed_trial](apps#steam_apps_is_timed_trial)
* [steam_apps_is_vac_banned](apps#steam_apps_is_vac_banned)
* [steam_apps_get_app_build_id](apps#steam_apps_get_app_build_id)
* [steam_apps_get_app_install_dir](apps#steam_apps_get_app_install_dir)
* [steam_apps_get_app_owner](apps#steam_apps_get_app_owner)
* [steam_apps_get_available_game_languages](apps#steam_apps_get_available_game_languages)
* [steam_apps_get_current_beta_name](apps#steam_apps_get_current_beta_name)
* [steam_apps_get_num_betas](apps#steam_apps_get_num_betas)
* [steam_apps_get_beta_info](apps#steam_apps_get_beta_info)
* [steam_apps_set_active_beta](apps#steam_apps_set_active_beta)
* [steam_apps_get_current_game_language](apps#steam_apps_get_current_game_language)
* [steam_apps_get_dlc_count](apps#steam_apps_get_dlc_count)
* [steam_apps_get_dlc_download_progress](apps#steam_apps_get_dlc_download_progress)
* [steam_apps_get_app_ownership_ticket_data](apps#steam_apps_get_app_ownership_ticket_data)
* [steam_apps_get_app_ownership_ticket](apps#steam_apps_get_app_ownership_ticket)
* [steam_apps_get_earliest_purchase_unix_time](apps#steam_apps_get_earliest_purchase_unix_time)
* [steam_apps_get_file_details](apps#steam_apps_get_file_details)
* [steam_apps_get_installed_depots](apps#steam_apps_get_installed_depots)
* [steam_apps_get_launch_command_line](apps#steam_apps_get_launch_command_line)
* [steam_apps_get_launch_query_param](apps#steam_apps_get_launch_query_param)
* [steam_apps_install_dlc](apps#steam_apps_install_dlc)
* [steam_apps_mark_content_corrupt](apps#steam_apps_mark_content_corrupt)
* [steam_apps_uninstall_dlc](apps#steam_apps_uninstall_dlc)
* [steam_apps_set_callback_dlc_installed](apps#steam_apps_set_callback_dlc_installed)
* [steam_apps_clear_callback_dlc_installed](apps#steam_apps_clear_callback_dlc_installed)

## Constants

These are the constants and enums of the Apps module:

* [SteamAppsBetaBranchFlags](apps#steamappsbetabranchflags)

## Structs

These are the structs of the Apps module:

* [SteamAppsOwnershipTicket](apps#steamappsownershipticket)
* [SteamAppsFileDetailsResult](apps#steamappsfiledetailsresult)
* [SteamAppsDlcData](apps#steamappsdlcdata)
* [SteamAppsIsTimedTrialResult](apps#steamappsistimedtrialresult)
* [SteamAppsNumBetas](apps#steamappsnumbetas)
* [SteamAppsBetaInfo](apps#steamappsbetainfo)
* [SteamAppsDlcDownloadProgress](apps#steamappsdlcdownloadprogress)
* [SteamAppsDlcInstalled](apps#steamappsdlcinstalled)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_dlc_data_by_index

> **Steamworks Function**: [ISteamApps#BGetDLCDataByIndex](https://partner.steamgames.com/doc/api/ISteamApps#BGetDLCDataByIndex)

This function returns metadata for a DLC by index.

<br>

**Syntax:**

> ```gml
> steam_apps_get_dlc_data_by_index(dlc)
> ```

|Argument|Type|Description|
|----|----|----|
|dlc|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the DLC to get between 0 and [steam_apps_get_dlc_count](apps#steam_apps_get_dlc_count).|

<br>

**Returns:**

> [SteamAppsDlcData](apps#steamappsdlcdata)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_is_app_installed

> **Steamworks Function**: [ISteamApps::BIsAppInstalled](https://partner.steamgames.com/doc/api/ISteamApps#BIsAppInstalled)

This function checks if a specific app is installed.

> [!NOTE]
>
>  Should only be used for simple client side checks - not intended for granting in-game items.

<br>

**Syntax:**

> ```gml
> steam_apps_is_app_installed(app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID of the DLC to check.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the user owns the DLC and it's currently installed, otherwise `false`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_is_dlc_installed

> **Steamworks Function**: [ISteamApps::BIsDlcInstalled](https://partner.steamgames.com/doc/api/ISteamApps#BIsDlcInstalled)

This function checks if the user owns a specific DLC and if the DLC is installed.

> [!NOTE]
>
>  Should only be used for simple client side checks - not intended for granting in-game items.

<br>

**Syntax:**

> ```gml
> steam_apps_is_dlc_installed(app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID of the DLC to check.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the user owns the DLC and it's currently installed, otherwise `false`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_is_low_violence

> **Steamworks Function**: [ISteamApps::BIsLowViolence](https://partner.steamgames.com/doc/api/ISteamApps#BIsLowViolence)

This function checks if the licence owned by the user provides low violence depots.

Low violence depots are useful for copies sold in countries that have content restrictions.

See also: [Depot Mounting Rules](https://partner.steamgames.com/doc/store/application/depots#depot_mounting_rules)

<br>

**Syntax:**

> ```gml
> steam_apps_is_low_violence()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the licence owned by the user provides low violence depots; otherwise, `false`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_is_subscribed

> **Steamworks Function**: [ISteamApps::BIsSubscribed](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribed)

This function checks if the active user is subscribed to the current App ID.

> [!NOTE]
>
>  This will always return `true` if you're using Steam DRM or calling [steam_api_restart_app_if_necessary](api#steam_api_restart_app_if_necessary).

<br>

**Syntax:**

> ```gml
> steam_apps_is_subscribed()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_is_subscribed_app

> **Steamworks Function**: [ISteamApps::BIsSubscribedApp](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedApp)

This function checks if the active user is subscribed to a specified App ID.

Only use this if you need to check ownership of another game related to yours, a demo for example.

<br>

**Syntax:**

> ```gml
> steam_apps_is_subscribed_app(app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID to check.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_is_subscribed_from_family_sharing

> **Steamworks Function**: [ISteamApps::BIsSubscribedFromFamilySharing](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedFromFamilySharing)

This function checks if the active user is accessing the current app ID via a temporary Family Shared licence owned by another user.

If you need to determine the Steam ID of the permanent owner of the licence, use [steam_apps_get_app_owner](apps#steam_apps_get_app_owner).

<br>

**Syntax:**

> ```gml
> steam_apps_is_subscribed_from_family_sharing()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_is_subscribed_from_free_weekend

> **Steamworks Function**: [ISteamApps::BIsSubscribedFromFreeWeekend](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedFromFreeWeekend)

This function checks if the user is subscribed to the current app ID through a free weekend.

Before using this please contact a Valve technical account manager via the [Steamworks Discussion Board](http://steamcommunity.com/groups/steamworks/discussions) to properly package and secure your free weekend.

<br>

**Syntax:**

> ```gml
> steam_apps_is_subscribed_from_free_weekend()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_is_timed_trial

> **Steamworks Function**: [ISteamApps::BIsTimedTrial](https://partner.steamgames.com/doc/api/ISteamApps#BIsTimedTrial)

This function checks if the user is subscribed to the current app ID through a timed trial. If so, returns a valid struct containing the total time the timed trial is allowed to play, along with the current amount of time the user has played.

See also: [TimedTrialStatus_t](https://partner.steamgames.com/doc/api/ISteamApps#TimedTrialStatus_t)

<br>

**Syntax:**

> ```gml
> steam_apps_is_timed_trial()
> ```

<br>

**Returns:**

> [SteamAppsIsTimedTrialResult](apps#steamappsistimedtrialresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_is_vac_banned

> **Steamworks Function**: [ISteamApps::BIsVACBanned](https://partner.steamgames.com/doc/api/ISteamApps#BIsVACBanned)

This function checks if the user has a VAC ban on their account.

<br>

**Syntax:**

> ```gml
> steam_apps_is_vac_banned()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_app_build_id

> **Steamworks Function**: [ISteamApps::GetAppBuildId](https://partner.steamgames.com/doc/api/ISteamApps#GetAppBuildId)

This function gets the buildid of this app, may change at any time based on backend updates to the game.

<br>

**Syntax:**

> ```gml
> steam_apps_get_app_build_id()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The current Build Id of this App. Defaults to 0 if you're not running a build downloaded from Steam.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_app_install_dir

> **Steamworks Function**: [ISteamApps::GetAppInstallDir](https://partner.steamgames.com/doc/api/ISteamApps#GetAppInstallDir)

This function gets the install folder for a specific App ID.

This works even if the application is not installed, based on where the game would be installed with the default Steam library location.

<br>

**Syntax:**

> ```gml
> steam_apps_get_app_install_dir(app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID to get the install dir for.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_app_owner

> **Steamworks Function**: [ISteamApps::GetAppOwner](https://partner.steamgames.com/doc/api/ISteamApps#GetAppOwner)

This function gets the Steam ID of the true owner of the current app. This is different from the current user if they are accessing this app via Family Sharing.

<br>

**Syntax:**

> ```gml
> steam_apps_get_app_owner()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_available_game_languages

> **Steamworks Function**: [ISteamApps::GetAvailableGameLanguages](https://partner.steamgames.com/doc/api/ISteamApps#GetAvailableGameLanguages)

This function gets a comma separated list of the languages the current app supports.

For the full list of languages that may be returned see [Localization and Languages](https://partner.steamgames.com/doc/store/localization).

See also: [steam_apps_get_current_game_language](apps#steam_apps_get_current_game_language), [steam_utils_get_steam_ui_language](utils#steam_utils_get_steam_ui_language)

<br>

**Syntax:**

> ```gml
> steam_apps_get_available_game_languages()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_current_beta_name

> **Steamworks Function**: [ISteamApps::GetCurrentBetaName](https://partner.steamgames.com/doc/api/ISteamApps#GetCurrentBetaName)

This function checks if the user is running from a beta branch, and gets the name of the branch if they are.

<br>

**Syntax:**

> ```gml
> steam_apps_get_current_beta_name()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_num_betas

> **Steamworks Function**: [ISteamApps::GetNumBetas](https://partner.steamgames.com/doc/api/ISteamApps#GetNumBetas)

This function returns the total number of known app branches (including default "public" branch) which can be iterated with [steam_apps_get_beta_info](apps#steam_apps_get_beta_info).

<br>

**Syntax:**

> ```gml
> steam_apps_get_num_betas()
> ```

<br>

**Returns:**

> [SteamAppsNumBetas](apps#steamappsnumbetas)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_beta_info

> **Steamworks Function**: [ISteamApps::GetBetaInfo](https://partner.steamgames.com/doc/api/ISteamApps#GetBetaInfo)

This function gets details about an app beta branch like name, description and state.

<br>

**Syntax:**

> ```gml
> steam_apps_get_beta_info(beta_index)
> ```

|Argument|Type|Description|
|----|----|----|
|beta_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Branch index starting at 0 which is always the default branch.|

<br>

**Returns:**

> [SteamAppsBetaInfo](apps#steamappsbetainfo)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_set_active_beta

> **Steamworks Function**: [ISteamApps::SetActiveBeta](https://partner.steamgames.com/doc/api/ISteamApps#SetActiveBeta)

This function selects a beta branch for this app as active, might need the game to restart so Steam can update its content to that branch.

<br>

**Syntax:**

> ```gml
> steam_apps_set_active_beta(beta_name)
> ```

|Argument|Type|Description|
|----|----|----|
|beta_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Beta name the game wants to switch to.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_current_game_language

> **Steamworks Function**: [ISteamApps::GetCurrentGameLanguage](https://partner.steamgames.com/doc/api/ISteamApps#GetCurrentGameLanguage)

This function gets the current language that the user has set.

This falls back to the Steam UI language if the user hasn't explicitly picked a language for the title.

For the full list of languages see [Supported Languages](https://partner.steamgames.com/doc/store/localization/languages).

See also: [steam_apps_get_available_game_languages](apps#steam_apps_get_available_game_languages), [steam_utils_get_steam_ui_language](utils#steam_utils_get_steam_ui_language)

<br>

**Syntax:**

> ```gml
> steam_apps_get_current_game_language()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_dlc_count

> **Steamworks Function**: [ISteamApps::GetDLCCount](https://partner.steamgames.com/doc/api/ISteamApps#GetDLCCount)

This function gets the number of DLC pieces for the current app.

This is typically used to loop through each piece of DLC and get the info about each one with [steam_apps_get_dlc_data_by_index](apps#steam_apps_get_dlc_data_by_index).

<br>

**Syntax:**

> ```gml
> steam_apps_get_dlc_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The number of DLC pieces for the current app. Note that this value may max out at 64, depending on how much unowned DLC the user has. If your app has a large number of DLC, you should set your own internal list of known DLC to check against.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_dlc_download_progress

> **Steamworks Function**: [ISteamApps::GetDlcDownloadProgress](https://partner.steamgames.com/doc/api/ISteamApps#GetDlcDownloadProgress)

This function gets the download progress for optional DLC.

<br>

**Syntax:**

> ```gml
> steam_apps_get_dlc_download_progress(app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID of the DLC to monitor.|

<br>

**Returns:**

> [SteamAppsDlcDownloadProgress](apps#steamappsdlcdownloadprogress)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_app_ownership_ticket_data

> **Steamworks Function**: [ISteamAppTicket::GetAppOwnershipTicketData](https://partner.steamgames.com/doc/api/ISteamAppTicket)

This function gets the app ownership ticket data for the given app ID.

<br>

**Syntax:**

> ```gml
> steam_apps_get_app_ownership_ticket_data(app_id, ticket_buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID to get the ownership ticket data for.|
|ticket_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer to write the ownership ticket data into.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The size of the ticket in bytes, or 0 if there's no ticket or the buffer is too small

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_app_ownership_ticket

> **Steamworks Function**: [ISteamAppTicket::GetAppOwnershipTicketData](https://partner.steamgames.com/doc/api/ISteamAppTicket)

This function writes the app ownership ticket for the given app ID to the start of a buffer, like [steam_apps_get_app_ownership_ticket_data](apps#steam_apps_get_app_ownership_ticket_data), and also returns where the ticket's fields are, so you can read them or send the ticket to your server to check its signature.

It returns `undefined` if Steam gives no ticket (your app must be allowed to read ownership tickets) or the buffer is too small; [steam_api_last_error](api#steam_api_last_error) says which.

<br>

**Syntax:**

> ```gml
> steam_apps_get_app_ownership_ticket(app_id, ticket_buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID to get the ownership ticket for.|
|ticket_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer to write the ticket into, from offset 0. 4096 bytes is more than enough.|

<br>

**Returns:**

> [SteamAppsOwnershipTicket](apps#steamappsownershipticket)

<br>

**Example:**

```gml
var _buffer = buffer_create(4096, buffer_fixed, 1);
var _ticket = steam_apps_get_app_ownership_ticket(steam_utils_get_app_id(), _buffer);
if (_ticket != undefined)
{
    var _app_id = buffer_peek(_buffer, _ticket.app_id_offset, buffer_u32);
    show_debug_message($"Ticket of {_ticket.size} bytes for app {_app_id}");
}
```
The above code gets the game's ownership ticket and reads the app ID from it.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_earliest_purchase_unix_time

> **Steamworks Function**: [ISteamApps::GetEarliestPurchaseUnixTime](https://partner.steamgames.com/doc/api/ISteamApps#GetEarliestPurchaseUnixTime)

This function gets the time of purchase of the specified app in Unix epoch format (time since Jan 1st, 1970).

This is useful for rewarding users based on their initial purchase date.

<br>

**Syntax:**

> ```gml
> steam_apps_get_earliest_purchase_unix_time(app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID to get the purchase time for.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_file_details

> **Steamworks Function**: [ISteamApps::GetFileDetails](https://partner.steamgames.com/doc/api/ISteamApps#GetFileDetails)

This function asynchronously retrieves metadata details about a specific file in the depot manifest.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_apps_get_file_details(file_name, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute path and name to the file.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamApps::FileDetailsResult_t](https://partner.steamgames.com/doc/api/ISteamApps#FileDetailsResult_t)

|Key|Type|Description|
|----|----|----|
|result|[SteamAppsFileDetailsResult](apps#steamappsfiledetailsresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_installed_depots

> **Steamworks Function**: [ISteamApps::GetInstalledDepots](https://partner.steamgames.com/doc/api/ISteamApps#GetInstalledDepots)

This function gets a list of all installed depots for a given App ID in mount order.

<br>

**Syntax:**

> ```gml
> steam_apps_get_installed_depots(app_id, max_depots)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App to list the depots for.|
|max_depots|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of depots to obtain.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

An array holding the unique identifiers of the depots.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_launch_command_line

> **Steamworks Function**: [ISteamApps::GetLaunchCommandLine](https://partner.steamgames.com/doc/api/ISteamApps#GetLaunchCommandLine)

This function gets the command line if the game was launched via Steam URL, e.g. `"steam://run/<appid>//<command line>/"`. This method is preferable to launching with a command line via the operating system, which can be a security risk. In order for rich presence joins to go through this and not be placed on the OS command line, you must enable "Use launch command line" from the Installation > General page on your app.

<br>

**Syntax:**

> ```gml
> steam_apps_get_launch_command_line()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_get_launch_query_param

> **Steamworks Function**: [ISteamApps::GetLaunchQueryParam](https://partner.steamgames.com/doc/api/ISteamApps#GetLaunchQueryParam)

This function gets the associated launch parameter if the game is run via `"steam://run/<appid>/?param1=value1;param2=value2;param3=value3"`, etc.

Parameter names starting with the character `"@"` are reserved for internal use and will always return an empty string `""`.
Parameter names starting with an underscore `"_"` are reserved for Steam features -- they can be queried by the game, but it is advised that you do not use param names beginning with an underscore for your own features.

<br>

**Syntax:**

> ```gml
> steam_apps_get_launch_query_param(key)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The launch key to test for, e.g. `"param1"`.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The value associated with the key provided, or an empty string (`""`) if the specified key does not exist.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_install_dlc

> **Steamworks Function**: [ISteamApps::InstallDLC](https://partner.steamgames.com/doc/api/ISteamApps#InstallDLC)

This function allows you to install an optional DLC.

Note that the result is delivered through the callback set with [steam_apps_set_callback_dlc_installed](apps#steam_apps_set_callback_dlc_installed).

<br>

**Syntax:**

> ```gml
> steam_apps_install_dlc(app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The DLC you want to install.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_mark_content_corrupt

> **Steamworks Function**: [ISteamApps::MarkContentCorrupt](https://partner.steamgames.com/doc/api/ISteamApps#MarkContentCorrupt)

This function allows you to force verify game content on next launch.

If you detect the game is out-of-date (for example, by having the client detect a version mismatch with a server), you can call [steam_apps_mark_content_corrupt](apps#steam_apps_mark_content_corrupt) to force a verify, show a message to the user, and then quit.

<br>

**Syntax:**

> ```gml
> steam_apps_mark_content_corrupt(missing_files_only)
> ```

|Argument|Type|Description|
|----|----|----|
|missing_files_only|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Only scan for missing files, don't verify the checksum of each file.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_uninstall_dlc

> **Steamworks Function**: [ISteamApps::UninstallDLC](https://partner.steamgames.com/doc/api/ISteamApps#UninstallDLC)

This function allows you to uninstall an optional DLC.

<br>

**Syntax:**

> ```gml
> steam_apps_uninstall_dlc(app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The DLC you want to uninstall.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_set_callback_dlc_installed

> **Steamworks Function**: N / A

This function sets the callback function to be triggered after the current user gains ownership of DLC and that DLC is installed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_apps_set_callback_dlc_installed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be used as the callback function.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamApps::DlcInstalled_t](https://partner.steamgames.com/doc/api/ISteamApps#DlcInstalled_t)

Called after the current user gains ownership of a DLC and that DLC is installed.

|Key|Type|Description|
|----|----|----|
|result|[SteamAppsDlcInstalled](apps#steamappsdlcinstalled)|The details of the installed DLC.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_apps_clear_callback_dlc_installed

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_apps_set_callback_dlc_installed](apps#steam_apps_set_callback_dlc_installed).

<br>

**Syntax:**

> ```gml
> steam_apps_clear_callback_dlc_installed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAppsBetaBranchFlags

> **Steamworks Enum**: [EBetaBranchFlags](https://github.com/ValveSoftware/GameNetworkingSockets/blob/master/include/steam/steamclientpublic.h#L464)

This enum holds the possible flags describing current branch state.

These constants are referenced by the following structs:

* [SteamAppsBetaInfo](apps#steamappsbetainfo)

<br>

|Member|Description|
|----|----|
|`None`|None.|
|`Default`|The default branch ("public").|
|`Available`|This branch can be selected (available).|
|`Private`|This is a private branch (password protected).|
|`Selected`|This is the currently selected branch (active).|
|`Installed`|This is the currently installed branch (mounted).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAppsOwnershipTicket

This struct says where the fields of an app ownership ticket are, in the buffer passed to [steam_apps_get_app_ownership_ticket](apps#steam_apps_get_app_ownership_ticket).

This struct is referenced by the following functions:

* [steam_apps_get_app_ownership_ticket](apps#steam_apps_get_app_ownership_ticket)

<br>

|Member|Type|Description|
|----|----|----|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the ticket in bytes, from the start of the buffer.|
|app_id_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the app ID, a `buffer_u32`.|
|account_id_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the owner's account ID, a `buffer_u32` (the lower 32 bits of their Steam ID).|
|signature_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the ticket's signature.|
|signature_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the signature in bytes.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAppsFileDetailsResult

> **Steamworks Struct**: [ISteamApps::FileDetailsResult_t](https://partner.steamgames.com/doc/api/ISteamApps#FileDetailsResult_t)

This struct holds information received after requesting the details of a specific file.

This struct is referenced by the following functions:

* [steam_apps_get_file_details](apps#steam_apps_get_file_details)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|Was the call successful? `SteamApiResult.Ok` if it was; otherwise, `SteamApiResult.FileNotFound` if the file was not found. None of the other fields are filled out if the call was not successful.|
|file_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The original file size in bytes.|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The file's flags.|
|sha1|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The original file SHA-1 hash.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAppsDlcData

> **Steamworks Struct**: N / A

This struct holds metadata about a DLC.

This struct is referenced by the following functions:

* [steam_apps_get_dlc_data_by_index](apps#steam_apps_get_dlc_data_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID of the DLC.|
|available|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the DLC is currently available on the Steam store. Will be `false` if the DLC does not have a visible store page.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the DLC.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAppsIsTimedTrialResult

> **Steamworks Struct**: N / A

This struct holds information about a timed trial.

This struct is referenced by the following functions:

* [steam_apps_is_timed_trial](apps#steam_apps_is_timed_trial)

<br>

|Member|Type|Description|
|----|----|----|
|seconds_allowed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of seconds the timed trial will last.|
|seconds_played|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of seconds that the user has played so far.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAppsNumBetas

> **Steamworks Struct**: N / A

This struct holds information on app and beta branches, as returned by [steam_apps_get_num_betas](apps#steam_apps_get_num_betas).

This struct is referenced by the following functions:

* [steam_apps_get_num_betas](apps#steam_apps_get_num_betas)

<br>

|Member|Type|Description|
|----|----|----|
|total|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of known app branches.|
|available|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of beta branches available to the current user.|
|private_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|How many of these are private betas.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAppsBetaInfo

> **Steamworks Struct**: N / A

This struct holds details about an app beta branch.

This struct is referenced by the following functions:

* [steam_apps_get_beta_info](apps#steam_apps_get_beta_info)

<br>

|Member|Type|Description|
|----|----|----|
|flags|[SteamAppsBetaBranchFlags](apps#steamappsbetabranchflags)|Set of flags describing current branch state.|
|build_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Content BuildID set live on this branch.|
|beta_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Beta branch name.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Beta branch description.|
|last_updated|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Unix time (in seconds) at which the branch was last updated.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAppsDlcDownloadProgress

> **Steamworks Struct**: N / A

This struct holds the download progress for optional DLC.

This struct is referenced by the following functions:

* [steam_apps_get_dlc_download_progress](apps#steam_apps_get_dlc_download_progress)

<br>

|Member|Type|Description|
|----|----|----|
|bytes_downloaded|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes downloaded.|
|bytes_total|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total size of the download in bytes.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAppsDlcInstalled

> **Steamworks Struct**: [ISteamApps::DlcInstalled_t](https://partner.steamgames.com/doc/api/ISteamApps#DlcInstalled_t)

This struct holds information received after the current user gains ownership of DLC and that DLC is installed.

This struct is referenced by the following functions:

* [steam_apps_set_callback_dlc_installed](apps#steam_apps_set_callback_dlc_installed)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|App ID of the DLC that was installed.|

<br>


---
