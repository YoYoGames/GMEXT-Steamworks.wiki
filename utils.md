<a id="top"></a>

# **Utils**

> **Steamworks Interface**: [ISteamUtils](https://partner.steamgames.com/doc/api/ISteamUtils)

This module provides access to a range of miscellaneous utility functions.

## Functions

These are the functions of the Utils module:

* [steam_utils_overlay_needs_present](utils#steam_utils_overlay_needs_present)
* [steam_utils_check_file_signature](utils#steam_utils_check_file_signature)
* [steam_utils_get_api_call_failure_reason](utils#steam_utils_get_api_call_failure_reason)
* [steam_utils_get_api_call_result](utils#steam_utils_get_api_call_result)
* [steam_utils_set_callback_ip_country](utils#steam_utils_set_callback_ip_country)
* [steam_utils_clear_callback_ip_country](utils#steam_utils_clear_callback_ip_country)
* [steam_utils_set_callback_low_battery_power](utils#steam_utils_set_callback_low_battery_power)
* [steam_utils_clear_callback_low_battery_power](utils#steam_utils_clear_callback_low_battery_power)
* [steam_utils_set_callback_steam_api_call_completed](utils#steam_utils_set_callback_steam_api_call_completed)
* [steam_utils_clear_callback_steam_api_call_completed](utils#steam_utils_clear_callback_steam_api_call_completed)
* [steam_utils_set_callback_app_resuming_from_suspend](utils#steam_utils_set_callback_app_resuming_from_suspend)
* [steam_utils_clear_callback_app_resuming_from_suspend](utils#steam_utils_clear_callback_app_resuming_from_suspend)
* [steam_utils_set_callback_steam_shutdown](utils#steam_utils_set_callback_steam_shutdown)
* [steam_utils_clear_callback_steam_shutdown](utils#steam_utils_clear_callback_steam_shutdown)
* [steam_utils_get_app_id](utils#steam_utils_get_app_id)
* [steam_utils_get_connected_universe](utils#steam_utils_get_connected_universe)
* [steam_utils_get_current_battery_power](utils#steam_utils_get_current_battery_power)
* [steam_utils_get_entered_gamepad_text_input](utils#steam_utils_get_entered_gamepad_text_input)
* [steam_utils_get_entered_gamepad_text_length](utils#steam_utils_get_entered_gamepad_text_length)
* [steam_utils_get_image_rgba](utils#steam_utils_get_image_rgba)
* [steam_utils_get_image_size](utils#steam_utils_get_image_size)
* [steam_utils_get_ipc_call_count](utils#steam_utils_get_ipc_call_count)
* [steam_utils_get_ip_country](utils#steam_utils_get_ip_country)
* [steam_utils_get_seconds_since_app_active](utils#steam_utils_get_seconds_since_app_active)
* [steam_utils_get_seconds_since_computer_active](utils#steam_utils_get_seconds_since_computer_active)
* [steam_utils_get_server_real_time](utils#steam_utils_get_server_real_time)
* [steam_utils_get_steam_ui_language](utils#steam_utils_get_steam_ui_language)
* [steam_utils_is_overlay_enabled](utils#steam_utils_is_overlay_enabled)
* [steam_utils_is_steam_in_big_picture_mode](utils#steam_utils_is_steam_in_big_picture_mode)
* [steam_utils_is_steam_running_in_vr](utils#steam_utils_is_steam_running_in_vr)
* [steam_utils_is_steam_running_on_steam_deck](utils#steam_utils_is_steam_running_on_steam_deck)
* [steam_utils_is_steam_china_launcher](utils#steam_utils_is_steam_china_launcher)
* [steam_utils_is_api_call_completed](utils#steam_utils_is_api_call_completed)
* [steam_utils_init_filter_text](utils#steam_utils_init_filter_text)
* [steam_utils_filter_text](utils#steam_utils_filter_text)
* [steam_utils_is_vr_headset_streaming_enabled](utils#steam_utils_is_vr_headset_streaming_enabled)
* [steam_utils_set_overlay_notification_inset](utils#steam_utils_set_overlay_notification_inset)
* [steam_utils_set_overlay_notification_position](utils#steam_utils_set_overlay_notification_position)
* [steam_utils_set_vr_headset_streaming_enabled](utils#steam_utils_set_vr_headset_streaming_enabled)
* [steam_utils_show_gamepad_text_input](utils#steam_utils_show_gamepad_text_input)
* [steam_utils_show_floating_gamepad_text_input](utils#steam_utils_show_floating_gamepad_text_input)
* [steam_utils_dismiss_floating_gamepad_text_input](utils#steam_utils_dismiss_floating_gamepad_text_input)
* [steam_utils_dismiss_gamepad_text_input](utils#steam_utils_dismiss_gamepad_text_input)
* [steam_utils_start_vr_dashboard](utils#steam_utils_start_vr_dashboard)
* [steam_utils_set_game_launcher_mode](utils#steam_utils_set_game_launcher_mode)
* [steam_utils_set_callback_gamepad_text_input_dismissed](utils#steam_utils_set_callback_gamepad_text_input_dismissed)
* [steam_utils_clear_callback_gamepad_text_input_dismissed](utils#steam_utils_clear_callback_gamepad_text_input_dismissed)
* [steam_utils_set_callback_floating_gamepad_text_input_dismissed](utils#steam_utils_set_callback_floating_gamepad_text_input_dismissed)
* [steam_utils_clear_callback_floating_gamepad_text_input_dismissed](utils#steam_utils_clear_callback_floating_gamepad_text_input_dismissed)
* [steam_utils_set_callback_warning_message](utils#steam_utils_set_callback_warning_message)
* [steam_utils_clear_callback_warning_message](utils#steam_utils_clear_callback_warning_message)

## Constants

These are the constants and enums of the Utils module:

* [SteamUtilsCheckFileSignature](utils#steamutilscheckfilesignature)
* [SteamUtilsApiCallFailure](utils#steamutilsapicallfailure)
* [SteamUtilsGamepadTextInputMode](utils#steamutilsgamepadtextinputmode)
* [SteamUtilsGamepadTextInputLineMode](utils#steamutilsgamepadtextinputlinemode)
* [SteamUtilsFloatingGamepadTextInputMode](utils#steamutilsfloatinggamepadtextinputmode)
* [SteamUtilsTextFilteringContext](utils#steamutilstextfilteringcontext)

## Structs

These are the structs of the Utils module:

* [SteamUtilsCheckFileSignatureResult](utils#steamutilscheckfilesignatureresult)
* [SteamUtilsLowBatteryPower](utils#steamutilslowbatterypower)
* [SteamUtilsSteamApiCallCompleted](utils#steamutilssteamapicallcompleted)
* [SteamUtilsImageSize](utils#steamutilsimagesize)
* [SteamUtilsFilterTextResult](utils#steamutilsfiltertextresult)
* [SteamUtilsGamepadTextInputDismissed](utils#steamutilsgamepadtextinputdismissed)
* [SteamUtilsWarningMessage](utils#steamutilswarningmessage)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_overlay_needs_present

> **Steamworks Function**: [ISteamUtils::BOverlayNeedsPresent](https://partner.steamgames.com/doc/api/ISteamUtils#BOverlayNeedsPresent)

This function checks if the Overlay needs a present. Only required if using event driven render updates.

<br>

**Syntax:**

> ```gml
> steam_utils_overlay_needs_present()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_check_file_signature

> **Steamworks Function**: [ISteamUtils::CheckFileSignature](https://partner.steamgames.com/doc/api/ISteamUtils#CheckFileSignature)

This function checks if a signed file is valid and matches the signature bundled with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_utils_check_file_signature(file_name, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file to validate the signature of.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUtils::CheckFileSignature_t](https://partner.steamgames.com/doc/api/ISteamUtils#CheckFileSignature_t)

Called when the file signature check completes.

|Key|Type|Description|
|----|----|----|
|result|[SteamUtilsCheckFileSignatureResult](utils#steamutilscheckfilesignatureresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_api_call_failure_reason

> **Steamworks Function**: [ISteamUtils::GetAPICallFailureReason](https://partner.steamgames.com/doc/api/ISteamUtils#GetAPICallFailureReason)

This function is used to get the failure reason of a call result.

The primary usage for this function is debugging. The failure reasons are typically out of your control and tend to not be very important. Just keep retrying your API Call until it works.

<br>

**Syntax:**

> ```gml
> steam_utils_get_api_call_failure_reason(steam_api_call)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_api_call|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam API Call handle to check the failure for.|

<br>

**Returns:**

> [SteamUtilsApiCallFailure](utils#steamutilsapicallfailure)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_api_call_result

> **Steamworks Function**: [ISteamUtils::GetAPICallResult](https://partner.steamgames.com/doc/api/ISteamUtils#GetAPICallResult)

This function gets the content of a completed API Call. Provided for the backend of the CallResult wrapper.

It's generally not recommended that you use this manually.

<br>

**Syntax:**

> ```gml
> steam_utils_get_api_call_result(steam_api_call, callback_expected, out_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_api_call|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle to the API Call.|
|callback_expected|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The k_iCallback number associated with the callback.|
|out_callback|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Returns the callback into the preallocated memory provided.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_callback_ip_country

> **Steamworks Function**: N / A

This function sets the function to be called when the country of the user changed.

The country should be updated with [steam_utils_get_ip_country](utils#steam_utils_get_ip_country).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_utils_set_callback_ip_country(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the user's IP country changes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUtils::IPCountry_t](https://partner.steamgames.com/doc/api/ISteamUtils#IPCountry_t)

Called when the user's country has changed.

This callback receives no arguments.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_clear_callback_ip_country

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_utils_set_callback_ip_country](utils#steam_utils_set_callback_ip_country).

<br>

**Syntax:**

> ```gml
> steam_utils_clear_callback_ip_country()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_callback_low_battery_power

> **Steamworks Function**: N / A

This function sets the function to be called when running on a laptop and less than 10 minutes of battery is left. The callback then fires every minute afterwards.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_utils_set_callback_low_battery_power(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the system reports the device is low on battery power.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUtils::LowBatteryPower_t](https://partner.steamgames.com/doc/api/ISteamUtils#LowBatteryPower_t)

Called when the device is running on battery with less than 10 minutes left, and then once per minute.

|Key|Type|Description|
|----|----|----|
|result|[SteamUtilsLowBatteryPower](utils#steamutilslowbatterypower)|The remaining battery time.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_clear_callback_low_battery_power

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_utils_set_callback_low_battery_power](utils#steam_utils_set_callback_low_battery_power).

<br>

**Syntax:**

> ```gml
> steam_utils_clear_callback_low_battery_power()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_callback_steam_api_call_completed

> **Steamworks Function**: N / A

This function sets the function to be called when a SteamAPICall_t has completed (or failed).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_utils_set_callback_steam_api_call_completed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when an asynchronous Steam API call is completed.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUtils::SteamAPICallCompleted_t](https://partner.steamgames.com/doc/api/ISteamUtils#SteamAPICallCompleted_t)

Called when a Steam API call has completed or failed.

|Key|Type|Description|
|----|----|----|
|result|[SteamUtilsSteamApiCallCompleted](utils#steamutilssteamapicallcompleted)|The details of the completed call.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_clear_callback_steam_api_call_completed

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_utils_set_callback_steam_api_call_completed](utils#steam_utils_set_callback_steam_api_call_completed).

<br>

**Syntax:**

> ```gml
> steam_utils_clear_callback_steam_api_call_completed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_callback_app_resuming_from_suspend

> **Steamworks Function**: N / A

This function sets the function to be called after the device returns from sleep/suspend mode.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_utils_set_callback_app_resuming_from_suspend(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the app is resuming from suspend.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUtils::AppResumingFromSuspend_t](https://partner.steamgames.com/doc/api/ISteamUtils#AppResumingFromSuspend_t)

Called after the device returns from sleep or suspend mode.

This callback receives no arguments.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_clear_callback_app_resuming_from_suspend

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_utils_set_callback_app_resuming_from_suspend](utils#steam_utils_set_callback_app_resuming_from_suspend).

<br>

**Syntax:**

> ```gml
> steam_utils_clear_callback_app_resuming_from_suspend()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_callback_steam_shutdown

> **Steamworks Function**: N / A

This function sets the function to be called when Steam wants to shutdown.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_utils_set_callback_steam_shutdown(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when Steam is about to shut down.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUtils::SteamShutdown_t](https://partner.steamgames.com/doc/api/ISteamUtils#SteamShutdown_t)

Called when Steam wants to shut down.

This callback receives no arguments.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_clear_callback_steam_shutdown

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_utils_set_callback_steam_shutdown](utils#steam_utils_set_callback_steam_shutdown).

<br>

**Syntax:**

> ```gml
> steam_utils_clear_callback_steam_shutdown()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_app_id

> **Steamworks Function**: [ISteamUtils::GetAppID](https://partner.steamgames.com/doc/api/ISteamUtils#GetAppID)

This function gets the App ID of the current process.

<br>

**Syntax:**

> ```gml
> steam_utils_get_app_id()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_connected_universe

> **Steamworks Function**: [ISteamUtils::GetConnectedUniverse](https://partner.steamgames.com/doc/api/ISteamUtils#GetConnectedUniverse)

This function gets the universe that the current client is connecting to. (Valve use only.)

<br>

**Syntax:**

> ```gml
> steam_utils_get_connected_universe()
> ```

<br>

**Returns:**

> [SteamApiUniverse](api#steamapiuniverse)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_current_battery_power

> **Steamworks Function**: [ISteamUtils::GetCurrentBatteryPower](https://partner.steamgames.com/doc/api/ISteamUtils#GetCurrentBatteryPower)

This function gets the current amount of battery power on the computer.

<br>

**Syntax:**

> ```gml
> steam_utils_get_current_battery_power()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The current battery power ranging between [0..100]%. Returns 255 when the user is on AC power.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_entered_gamepad_text_input

> **Steamworks Function**: [ISteamUtils::GetEnteredGamepadTextInput](https://partner.steamgames.com/doc/api/ISteamUtils#GetEnteredGamepadTextInput)

This function gets the gamepad text input from the Big Picture overlay. This must be called within the [GamepadTextInputDismissed_t](https://partner.steamgames.com/doc/api/ISteamUtils#GamepadTextInputDismissed_t) callback, and only if `submitted` is true.

<br>

**Syntax:**

> ```gml
> steam_utils_get_entered_gamepad_text_input()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_entered_gamepad_text_length

> **Steamworks Function**: [ISteamUtils::GetEnteredGamepadTextLength](https://partner.steamgames.com/doc/api/ISteamUtils#GetEnteredGamepadTextLength)

This function gets the length of the gamepad text input from the Big Picture overlay.

<br>

**Syntax:**

> ```gml
> steam_utils_get_entered_gamepad_text_length()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_image_rgba

> **Steamworks Function**: [ISteamUtils::GetImageRGBA](https://partner.steamgames.com/doc/api/ISteamUtils#GetImageRGBA)

This function gets the image bytes from an image handle.

Prior to calling this you must get the size of the image by calling [steam_utils_get_image_size](utils#steam_utils_get_image_size) so that you can create your buffer with an appropriate size. You can then allocate your buffer with the width and height as: width * height * 4. The image is provided in RGBA format. This call can be somewhat expensive as it converts from the compressed type (JPG, PNG, TGA) and provides no internal caching of returned buffer, thus it is highly recommended to only call this once per image handle and cache the result. This function is only used for Steam Avatars and Achievement images and those are not expected to change mid game.

See also: [buffer_set_surface](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_set_surface.htm)

<br>

**Syntax:**

> ```gml
> steam_utils_get_image_rgba(image_handle, dest)
> ```

|Argument|Type|Description|
|----|----|----|
|image_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle to the image that will be obtained.|
|dest|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer that will be filled.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_image_size

> **Steamworks Function**: [ISteamUtils::GetImageSize](https://partner.steamgames.com/doc/api/ISteamUtils#GetImageSize)

This function gets the size of a Steam image handle.

This must be called before calling [steam_utils_get_image_rgba](utils#steam_utils_get_image_rgba) to create an appropriately sized buffer that will be filled with the raw image data.

<br>

**Syntax:**

> ```gml
> steam_utils_get_image_size(image_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|image_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The image handle to get the size for.|

<br>

**Returns:**

> [SteamUtilsImageSize](utils#steamutilsimagesize)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_ipc_call_count

> **Steamworks Function**: [ISteamUtils::GetIPCCallCount](https://partner.steamgames.com/doc/api/ISteamUtils#GetIPCCallCount)

This function returns the number of IPC calls made since the last time this function was called.

Every IPC call is at minimum a thread context switch if not a process one so you want to rate control how often you do them.

<br>

**Syntax:**

> ```gml
> steam_utils_get_ipc_call_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_ip_country

> **Steamworks Function**: [ISteamUtils::GetIPCountry](https://partner.steamgames.com/doc/api/ISteamUtils#GetIPCountry)

This function returns the 2 digit ISO 3166-1-alpha-2 format country code which client is running in.

This is looked up via an IP-to-location database.

<br>

**Syntax:**

> ```gml
> steam_utils_get_ip_country()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_seconds_since_app_active

> **Steamworks Function**: [ISteamUtils::GetSecondsSinceAppActive](https://partner.steamgames.com/doc/api/ISteamUtils#GetSecondsSinceAppActive)

This function returns the number of seconds since the application was active.

<br>

**Syntax:**

> ```gml
> steam_utils_get_seconds_since_app_active()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_seconds_since_computer_active

> **Steamworks Function**: [ISteamUtils::GetSecondsSinceComputerActive](https://partner.steamgames.com/doc/api/ISteamUtils#GetSecondsSinceComputerActive)

This function returns the number of seconds since the user last moved the mouse.

<br>

**Syntax:**

> ```gml
> steam_utils_get_seconds_since_computer_active()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_server_real_time

> **Steamworks Function**: [ISteamUtils::GetServerRealTime](https://partner.steamgames.com/doc/api/ISteamUtils#GetServerRealTime)

This function returns the Steam server time in Unix epoch format. (Number of seconds since Jan 1, 1970 UTC)

<br>

**Syntax:**

> ```gml
> steam_utils_get_server_real_time()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_steam_ui_language

> **Steamworks Function**: [ISteamUtils::GetSteamUILanguage](https://partner.steamgames.com/doc/api/ISteamUtils#GetSteamUILanguage)

This function returns the language the Steam client is running in.

You probably want [steam_apps_get_current_game_language](apps#steam_apps_get_current_game_language) instead, this should only be used in very special cases.

For a full list of languages see [Supported Languages](https://partner.steamgames.com/doc/store/localization/languages).

<br>

**Syntax:**

> ```gml
> steam_utils_get_steam_ui_language()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_is_overlay_enabled

> **Steamworks Function**: [ISteamUtils::IsOverlayEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#IsOverlayEnabled)

This function checks if the [Steam Overlay](https://partner.steamgames.com/doc/features/overlay) is running & the user can access it.

The overlay process could take a few seconds to start & hook the game process, so this function will initially return `false` while the overlay is loading.

<br>

**Syntax:**

> ```gml
> steam_utils_is_overlay_enabled()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_is_steam_in_big_picture_mode

> **Steamworks Function**: [ISteamUtils::IsSteamInBigPictureMode](https://partner.steamgames.com/doc/api/ISteamUtils#IsSteamInBigPictureMode)

This function checks if Steam & the Steam Overlay are running in Big Picture mode.

Games must be launched through the Steam client to enable the Big Picture overlay.
During development, you can add the game as a non-Steam game to your library to test this feature.

<br>

**Syntax:**

> ```gml
> steam_utils_is_steam_in_big_picture_mode()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_is_steam_running_in_vr

> **Steamworks Function**: [ISteamUtils::IsSteamRunningInVR](https://partner.steamgames.com/doc/api/ISteamUtils#IsSteamRunningInVR)

This function checks if Steam is running in VR mode.

<br>

**Syntax:**

> ```gml
> steam_utils_is_steam_running_in_vr()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_is_steam_running_on_steam_deck

> **Steamworks Function**: [ISteamUtils::IsRunningOnSteamHardware](https://partner.steamgames.com/doc/api/ISteamUtils#IsRunningOnSteamHardware)

This function checks if the game is running on a Steam Deck. Other Steam hardware, such as the Steam Machine or the Steam Frame, returns `false`.

<br>

**Syntax:**

> ```gml
> steam_utils_is_steam_running_on_steam_deck()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_is_steam_china_launcher

> **Steamworks Function**: [ISteamUtils::IsSteamChinaLauncher](https://partner.steamgames.com/doc/api/ISteamUtils#IsSteamChinaLauncher)

This function returns whether the current launcher is a Steam China launcher. You can cause the client to behave as the Steam China launcher by adding `-dev -steamchina` to the command line when running Steam.

<br>

**Syntax:**

> ```gml
> steam_utils_is_steam_china_launcher()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_is_api_call_completed

> **Steamworks Function**: [ISteamUtils::IsAPICallCompleted](https://partner.steamgames.com/doc/api/ISteamUtils#IsAPICallCompleted)

This function checks if an API Call is completed. Provides the backend of the CallResult wrapper.

It returns `true` once the call has completed, whether it succeeded or failed ([steam_utils_get_api_call_failure_reason](utils#steam_utils_get_api_call_failure_reason) says why it failed), and `false` while it's still running or if the handle isn't a valid call.

<br>

**Syntax:**

> ```gml
> steam_utils_is_api_call_completed(steam_api_call)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_api_call|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The API Call handle to check.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_init_filter_text

> **Steamworks Function**: [ISteamUtils::InitFilterText](https://partner.steamgames.com/doc/api/ISteamUtils#InitFilterText)

This function initialises text filtering, loading dictionaries for the language the game is running in.

<br>

**Syntax:**

> ```gml
> steam_utils_init_filter_text()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_filter_text

> **Steamworks Function**: [ISteamUtils::FilterText](https://partner.steamgames.com/doc/api/ISteamUtils#FilterText)

This function filters the provided input message.

<br>

**Syntax:**

> ```gml
> steam_utils_filter_text(context, source_steam_id, input_message)
> ```

|Argument|Type|Description|
|----|----|----|
|context|[SteamUtilsTextFilteringContext](utils#steamutilstextfilteringcontext)|The type of content in the input string.|
|source_steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID that is the source of the input string (e.g. the player with the name, or who said the chat text).|
|input_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The input string that should be filtered, which can be ASCII or UTF-8.|

<br>

**Returns:**

> [SteamUtilsFilterTextResult](utils#steamutilsfiltertextresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_is_vr_headset_streaming_enabled

> **Steamworks Function**: [ISteamUtils::IsVRHeadsetStreamingEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#IsVRHeadsetStreamingEnabled)

This function checks if the HMD view is being streamed via Steam Remote Play.

<br>

**Syntax:**

> ```gml
> steam_utils_is_vr_headset_streaming_enabled()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_overlay_notification_inset

> **Steamworks Function**: [ISteamUtils::SetOverlayNotificationInset](https://partner.steamgames.com/doc/api/ISteamUtils#SetOverlayNotificationInset)

This function sets the inset of the overlay notification from the corner specified by [steam_utils_set_overlay_notification_position](utils#steam_utils_set_overlay_notification_position).

A value of (0, 0) resets the position into the corner.

This position is per-game and is reset each launch.

<br>

**Syntax:**

> ```gml
> steam_utils_set_overlay_notification_inset(horizontal_inset, vertical_inset)
> ```

|Argument|Type|Description|
|----|----|----|
|horizontal_inset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The horizontal (left-right) distance in pixels from the corner.|
|vertical_inset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The vertical (up-down) distance in pixels from the corner.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_overlay_notification_position

> **Steamworks Function**: [ISteamUtils::SetOverlayNotificationPosition](https://partner.steamgames.com/doc/api/ISteamUtils#SetOverlayNotificationPosition)

This function sets which corner the Steam overlay notification popup should display itself in.

<br>

**Syntax:**

> ```gml
> steam_utils_set_overlay_notification_position(notification_position)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_position|[SteamApiNotificationPosition](api#steamapinotificationposition)|The position on the screen where the overlay notification popup should be displayed.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_vr_headset_streaming_enabled

> **Steamworks Function**: [ISteamUtils::SetVRHeadsetStreamingEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#SetVRHeadsetStreamingEnabled)

This function sets whether the HMD content will be streamed via Steam Remote Play.

If this is enabled, then the scene in the HMD headset will be streamed, and remote input will not be allowed. Otherwise if this is disabled, then the application window will be streamed instead, and remote input will be allowed. VR games default to enabled unless "VRHeadsetStreaming" "0" is in the extended appinfo for a game.

This is useful for games that have asymmetric multiplayer gameplay.

<br>

**Syntax:**

> ```gml
> steam_utils_set_vr_headset_streaming_enabled(enabled)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Turns VR HMD Streaming on (`true`) or off (`false`).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_show_gamepad_text_input

> **Steamworks Function**: [ISteamUtils::ShowGamepadTextInput](https://partner.steamgames.com/doc/api/ISteamUtils#ShowGamepadTextInput)

This function activates the Big Picture text input dialog which only supports gamepad input.

> [!NOTE]
>
>  Steam needs to be in Big Picture mode for this function to work.

<br>

**Syntax:**

> ```gml
> steam_utils_show_gamepad_text_input(input_mode, line_mode, description, char_max, existing_text)
> ```

|Argument|Type|Description|
|----|----|----|
|input_mode|[SteamUtilsGamepadTextInputMode](utils#steamutilsgamepadtextinputmode)|Selects the input mode to use, either Normal or Password (hidden text).|
|line_mode|[SteamUtilsGamepadTextInputLineMode](utils#steamutilsgamepadtextinputlinemode)|Controls whether to use single or multi line input.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Sets the description that should inform the user what the input dialog is for.|
|char_max|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of characters that the user can input.|
|existing_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Sets the preexisting text which the user can edit.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_show_floating_gamepad_text_input

> **Steamworks Function**: [ISteamUtils::ShowFloatingGamepadTextInput](https://partner.steamgames.com/doc/api/ISteamUtils#ShowFloatingGamepadTextInput)

This function opens a floating keyboard over the game content and sends OS keyboard keys directly to the game.
The text field position is specified in pixels relative to the origin of the game window and is used to position the floating keyboard in a way that doesn't cover the text field.

> [!NOTE]
>
>  Steam needs to be in Big Picture mode for this function to work.

<br>

**Syntax:**

> ```gml
> steam_utils_show_floating_gamepad_text_input(keyboard_mode, text_field_x, text_field_y, text_field_width, text_field_height)
> ```

|Argument|Type|Description|
|----|----|----|
|keyboard_mode|[SteamUtilsFloatingGamepadTextInputMode](utils#steamutilsfloatinggamepadtextinputmode)|Selects the keyboard type to use.|
|text_field_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X coordinate of text field which shouldn't be obscured by the floating keyboard.|
|text_field_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y coordinate of text field which shouldn't be obscured by the floating keyboard.|
|text_field_width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Width of text field which shouldn't be obscured by the floating keyboard.|
|text_field_height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Height of text field which shouldn't be obscured by the floating keyboard.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_dismiss_floating_gamepad_text_input

> **Steamworks Function**: [ISteamUtils::DismissFloatingGamepadTextInput]()

This function dismisses the floating keyboard.

<br>

**Syntax:**

> ```gml
> steam_utils_dismiss_floating_gamepad_text_input()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether a floating keyboard was actually open to dismiss.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_dismiss_gamepad_text_input

> **Steamworks Function**: [ISteamUtils::DismissGamepadTextInput]()

This function dismisses the full-screen modal keyboard, as opposed to the floating keyboard dismissed by [steam_utils_dismiss_floating_gamepad_text_input](utils#steam_utils_dismiss_floating_gamepad_text_input).

<br>

**Syntax:**

> ```gml
> steam_utils_dismiss_gamepad_text_input()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Whether a keyboard was actually open to dismiss.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_start_vr_dashboard

> **Steamworks Function**: [ISteamUtils::StartVRDashboard](https://partner.steamgames.com/doc/api/ISteamUtils#StartVRDashboard)

This function asks Steam to create and render the OpenVR dashboard.

<br>

**Syntax:**

> ```gml
> steam_utils_start_vr_dashboard()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_game_launcher_mode

> **Steamworks Function**: [ISteamUtils::SetGameLauncherMode](https://partner.steamgames.com/doc/api/ISteamUtils#SetGameLauncherMode)

This function sets the game launcher mode, so that Steam Input translates controller input into mouse and keyboard input to navigate the launcher, for launchers that do not have native controller support.

<br>

**Syntax:**

> ```gml
> steam_utils_set_game_launcher_mode(launcher_mode)
> ```

|Argument|Type|Description|
|----|----|----|
|launcher_mode|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a launcher is active or not.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_callback_gamepad_text_input_dismissed

> **Steamworks Function**: N / A

This function sets the function to be called when big picture gamepad text input has been closed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_utils_set_callback_gamepad_text_input_dismissed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the gamepad text input dialog is dismissed.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUtils::GamepadTextInputDismissed_t](https://partner.steamgames.com/doc/api/ISteamUtils#GamepadTextInputDismissed_t)

Called when the Big Picture gamepad text input has been closed.

|Key|Type|Description|
|----|----|----|
|result|[SteamUtilsGamepadTextInputDismissed](utils#steamutilsgamepadtextinputdismissed)|The details of the dismissed input.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_clear_callback_gamepad_text_input_dismissed

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_utils_set_callback_gamepad_text_input_dismissed](utils#steam_utils_set_callback_gamepad_text_input_dismissed).

<br>

**Syntax:**

> ```gml
> steam_utils_clear_callback_gamepad_text_input_dismissed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_callback_floating_gamepad_text_input_dismissed

> **Steamworks Function**: N / A

This function sets the function to be called when the floating keyboard invoked from [steam_utils_show_floating_gamepad_text_input](utils#steam_utils_show_floating_gamepad_text_input) has been closed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_utils_set_callback_floating_gamepad_text_input_dismissed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the floating gamepad text input is dismissed.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUtils::FloatingGamepadTextInputDismissed_t](https://partner.steamgames.com/doc/api/ISteamUtils#FloatingGamepadTextInputDismissed_t)

Called when the floating keyboard opened with [steam_utils_show_floating_gamepad_text_input](utils#steam_utils_show_floating_gamepad_text_input) has been closed.

This callback receives no arguments.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_clear_callback_floating_gamepad_text_input_dismissed

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_utils_set_callback_floating_gamepad_text_input_dismissed](utils#steam_utils_set_callback_floating_gamepad_text_input_dismissed).

<br>

**Syntax:**

> ```gml
> steam_utils_clear_callback_floating_gamepad_text_input_dismissed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_callback_warning_message

> **Steamworks Function**: [ISteamUtils::SetWarningMessageHook](https://partner.steamgames.com/doc/api/ISteamUtils#SetWarningMessageHook)

This function sets the function to be called with every warning and info message the Steam API emits.

The callback is called directly after the API function that generated the message.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_utils_set_callback_warning_message(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a Steam API warning or info message is received.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: N / A

Called once per warning or info message emitted by the Steam API.

|Key|Type|Description|
|----|----|----|
|result|[SteamUtilsWarningMessage](utils#steamutilswarningmessage)|The severity and text of the message.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_clear_callback_warning_message

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_utils_set_callback_warning_message](utils#steam_utils_set_callback_warning_message).

<br>

**Syntax:**

> ```gml
> steam_utils_clear_callback_warning_message()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsCheckFileSignature

> **Steamworks Enum**: [ISteamUtils::ECheckFileSignature](https://partner.steamgames.com/doc/api/ISteamUtils#ECheckFileSignature)

This enum holds the possible results of a file signature check.

These constants are referenced by the following structs:

* [SteamUtilsCheckFileSignatureResult](utils#steamutilscheckfilesignatureresult)

<br>

|Member|Description|
|----|----|
|`InvalidSignature`|Invalid signature.|
|`ValidSignature`|Valid signature.|
|`FileNotFound`|File not found.|
|`NoSignaturesFoundForThisApp`|No signatures found for this app.|
|`NoSignaturesFoundForThisFile`|No signatures found for this file.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsApiCallFailure

> **Steamworks Enum**: [ISteamUtils::ESteamAPICallFailure](https://partner.steamgames.com/doc/api/ISteamUtils#ESteamAPICallFailure)

This enum holds the possible Steam API call failure results returned by [steam_utils_get_api_call_failure_reason](utils#steam_utils_get_api_call_failure_reason).

These constants are referenced by the following functions:

* [steam_utils_get_api_call_failure_reason](utils#steam_utils_get_api_call_failure_reason)

<br>

|Member|Description|
|----|----|
|`None`|No failure.|
|`SteamGone`|The local Steam process has stopped responding, it may have been forcefully closed or is frozen.|
|`NetworkFailure`|The network connection to the Steam servers has been lost, or was already broken. A [SteamServersDisconnected_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServersDisconnected_t) callback will be sent around the same time, and a [SteamServersConnected_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServersConnected_t) callback will be sent when the client is able to talk to the Steam servers again.|
|`InvalidHandle`|The [SteamAPICall_t](https://partner.steamgames.com/doc/api/steam_api#SteamAPICall_t) handle passed in no longer exists.|
|`MismatchedCallback`|[steam_utils_get_api_call_result](utils#steam_utils_get_api_call_result) was called with the wrong callback type for this API call.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsGamepadTextInputMode

> **Steamworks Enum**: [ISteamUtils::EGamepadTextInputMode](https://partner.steamgames.com/doc/api/ISteamUtils#EGamepadTextInputMode)

This enum holds the possible input modes for the Big Picture gamepad text entry.

These constants are referenced by the following functions:

* [steam_utils_show_gamepad_text_input](utils#steam_utils_show_gamepad_text_input)

<br>

|Member|Description|
|----|----|
|`Normal`|Normal.|
|`Password`|Password.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsGamepadTextInputLineMode

> **Steamworks Enum**: [ISteamUtils::EGamepadTextInputLineMode](https://partner.steamgames.com/doc/api/ISteamUtils#EGamepadTextInputLineMode)

This enum controls the number of allowed lines for the Big Picture gamepad text entry.

These constants are referenced by the following functions:

* [steam_utils_show_gamepad_text_input](utils#steam_utils_show_gamepad_text_input)

<br>

|Member|Description|
|----|----|
|`SingleLine`|Single line.|
|`MultipleLines`|Multiple lines.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsFloatingGamepadTextInputMode

> **Steamworks Enum**: [ISteamUtils::EFloatingGamepadTextInputMode](https://partner.steamgames.com/doc/api/ISteamUtils#EFloatingGamepadTextInputMode)

This enum controls the mode for the floating keyboard.

These constants are referenced by the following functions:

* [steam_utils_show_floating_gamepad_text_input](utils#steam_utils_show_floating_gamepad_text_input)

<br>

|Member|Description|
|----|----|
|`SingleLine`|Enter dismisses the keyboard.|
|`MultipleLines`|User needs to explicitly dismiss the keyboard.|
|`Email`|Keyboard is displayed in a special mode that makes it easier to enter emails.|
|`Numeric`|Numeric keypad is shown.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsTextFilteringContext

> **Steamworks Enum**: [ETextFilteringContext](https://partner.steamgames.com/doc/api/steam_api#ETextFilteringContext)

This enum holds the possible values for the parameter to [steam_utils_filter_text](utils#steam_utils_filter_text).

These constants are referenced by the following functions:

* [steam_utils_filter_text](utils#steam_utils_filter_text)

<br>

|Member|Description|
|----|----|
|`Unknown`|Unknown context.|
|`GameContent`|Game content, only legally required filtering is performed.|
|`Chat`|Chat from another player.|
|`Name`|Character or item name.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsCheckFileSignatureResult

> **Steamworks Struct**: [ISteamUtils::CheckFileSignature_t](https://partner.steamgames.com/doc/api/ISteamUtils#CheckFileSignature_t)

This struct holds information returned by [steam_utils_check_file_signature](utils#steam_utils_check_file_signature).

This struct is referenced by the following functions:

* [steam_utils_check_file_signature](utils#steam_utils_check_file_signature)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamUtilsCheckFileSignature](utils#steamutilscheckfilesignature)|The result of the file signature check.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsLowBatteryPower

> **Steamworks Struct**: [ISteamUtils::LowBatteryPower_t](https://partner.steamgames.com/doc/api/ISteamUtils#LowBatteryPower_t)

This struct holds information about the battery power left.

This struct is referenced by the following functions:

* [steam_utils_set_callback_low_battery_power](utils#steam_utils_set_callback_low_battery_power)

<br>

|Member|Type|Description|
|----|----|----|
|minutes_battery_left|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The estimated amount of battery life left in minutes.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsSteamApiCallCompleted

> **Steamworks Struct**: [ISteamUtils::SteamAPICallCompleted_t](https://partner.steamgames.com/doc/api/ISteamUtils#SteamAPICallCompleted_t)

This struct holds information passed in a `ISteamUtils::SteamAPICallCompleted_t` callback.

This struct is referenced by the following functions:

* [steam_utils_set_callback_steam_api_call_completed](utils#steam_utils_set_callback_steam_api_call_completed)

<br>

|Member|Type|Description|
|----|----|----|
|async_call|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the Steam API Call that completed.|
|callback_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The k_iCallback constant which uniquely identifies the completed callback.|
|param_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size in bytes of the completed callback.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsImageSize

> **Steamworks Struct**: N / A

This struct holds the information returned by [steam_utils_get_image_size](utils#steam_utils_get_image_size).

This struct is referenced by the following functions:

* [steam_utils_get_image_size](utils#steam_utils_get_image_size)

<br>

|Member|Type|Description|
|----|----|----|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The width of the image.|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The height of the image.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsFilterTextResult

> **Steamworks Struct**: N / A

This struct holds the information returned by [steam_utils_filter_text](utils#steam_utils_filter_text).

This struct is referenced by the following functions:

* [steam_utils_filter_text](utils#steam_utils_filter_text)

<br>

|Member|Type|Description|
|----|----|----|
|characters_filtered|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of characters (not bytes) filtered.|
|filtered_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filtered result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsGamepadTextInputDismissed

> **Steamworks Struct**: [ISteamUtils::GamepadTextInputDismissed_t](https://partner.steamgames.com/doc/api/ISteamUtils#GamepadTextInputDismissed_t)

This struct holds information returned in a `ISteamUtils::GamepadTextInputDismissed_t` callback, which is called when the Big Picture gamepad text input has been closed.

This struct is referenced by the following functions:

* [steam_utils_set_callback_gamepad_text_input_dismissed](utils#steam_utils_set_callback_gamepad_text_input_dismissed)

<br>

|Member|Type|Description|
|----|----|----|
|submitted|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the user entered and accepted text (call [steam_utils_get_entered_gamepad_text_input](utils#steam_utils_get_entered_gamepad_text_input) to receive it), otherwise `false`.|
|submitted_text_length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The length in bytes if there was text submitted.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUtilsWarningMessage

> **Steamworks Struct**: N / A

This struct holds information passed in a warning message callback.

This struct is referenced by the following functions:

* [steam_utils_set_callback_warning_message](utils#steam_utils_set_callback_warning_message)

<br>

|Member|Type|Description|
|----|----|----|
|severity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the severity; 0 for message, 1 for warning. If you are running in through a debugger only warnings will be sent. If you add `-debug_steamapi` to the command-line then informational messages will also be sent.|
|text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The text of the message.|

<br>


---
