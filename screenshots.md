<a id="top"></a>

# **Screenshots**

> **Steamworks Interface**: [ISteamScreenshots](https://partner.steamgames.com/doc/api/ISteamScreenshots)

This module contains functions for adding screenshots to the user's screenshot library.

See [Steam Screenshots](https://partner.steamgames.com/doc/features/screenshots) for more information.

## Functions

These are the functions of the Screenshots module:

* [steam_screenshots_add_screenshot_to_library](screenshots#steam_screenshots_add_screenshot_to_library)
* [steam_screenshots_add_vr_screenshot_to_library](screenshots#steam_screenshots_add_vr_screenshot_to_library)
* [steam_screenshots_hook_screenshots](screenshots#steam_screenshots_hook_screenshots)
* [steam_screenshots_is_screenshots_hooked](screenshots#steam_screenshots_is_screenshots_hooked)
* [steam_screenshots_set_location](screenshots#steam_screenshots_set_location)
* [steam_screenshots_tag_published_file](screenshots#steam_screenshots_tag_published_file)
* [steam_screenshots_tag_user](screenshots#steam_screenshots_tag_user)
* [steam_screenshots_trigger_screenshot](screenshots#steam_screenshots_trigger_screenshot)
* [steam_screenshots_write_screenshot](screenshots#steam_screenshots_write_screenshot)
* [steam_screenshots_set_callback_screenshot_ready](screenshots#steam_screenshots_set_callback_screenshot_ready)
* [steam_screenshots_set_callback_screenshot_requested](screenshots#steam_screenshots_set_callback_screenshot_requested)
* [steam_screenshots_clear_callback_screenshot_ready](screenshots#steam_screenshots_clear_callback_screenshot_ready)
* [steam_screenshots_clear_callback_screenshot_requested](screenshots#steam_screenshots_clear_callback_screenshot_requested)

## Constants

These are the constants and enums of the Screenshots module:

* [SteamScreenshotsVrScreenshotType](screenshots#steamscreenshotsvrscreenshottype)

## Structs

These are the structs of the Screenshots module:

* [SteamScreenshotsScreenshotReady](screenshots#steamscreenshotsscreenshotready)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_add_screenshot_to_library

> **Steamworks Function**: [ISteamScreenshots::AddScreenshotToLibrary](https://partner.steamgames.com/doc/api/ISteamScreenshots#AddScreenshotToLibrary)

This function adds a screenshot to the user's Steam screenshot library from disk.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_screenshots_add_screenshot_to_library(filename, thumbnail_filename, width, height)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute file path to the JPG, PNG, or TGA screenshot.|
|thumbnail_filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute file path to an optional thumbnail image. This must be 200px wide, as described by [k_ScreenshotThumbWidth](https://partner.steamgames.com/doc/api/ISteamScreenshots#k_ScreenshotThumbWidth) and the same aspect ratio. Pass an empty string `""` if there is no thumbnail, one will be created automatically.|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The width of the screenshot.|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The height of the screenshot.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Screenshot handle, or `STEAM_SCREENSHOTS_INVALID_SCREENSHOT_HANDLE` if the file could not be saved (See: [macros](api#macros))

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamScreenshots::ScreenshotReady_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotReady_t)

This is triggered when a screenshot has been successfully written or otherwise added to the library and can now be tagged.

|Key|Type|Description|
|----|----|----|
|result|[SteamScreenshotsScreenshotReady](screenshots#steamscreenshotsscreenshotready)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_add_vr_screenshot_to_library

> **Steamworks Function**: [ISteamScreenshots::AddVRScreenshotToLibrary](https://partner.steamgames.com/doc/api/ISteamScreenshots#AddVRScreenshotToLibrary)

This function adds a VR screenshot to the user's Steam screenshot library from disk in the supported type.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_screenshots_add_vr_screenshot_to_library(type, filename, vr_filename)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[SteamScreenshotsVrScreenshotType](screenshots#steamscreenshotsvrscreenshottype)|The type of VR screenshot that this is.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute file path to a 2D JPG, PNG, or TGA version of the screenshot for the library view.|
|vr_filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute file path to the VR screenshot, this should be the same type of screenshot specified in `type`.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Screenshot handle, or `STEAM_SCREENSHOTS_INVALID_SCREENSHOT_HANDLE` if the file could not be saved (See: [macros](api#macros))

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamScreenshots::ScreenshotReady_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotReady_t)

This is triggered when a screenshot has been successfully written or otherwise added to the library and can now be tagged.

|Key|Type|Description|
|----|----|----|
|result|[SteamScreenshotsScreenshotReady](screenshots#steamscreenshotsscreenshotready)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_hook_screenshots

> **Steamworks Function**: [ISteamScreenshots::HookScreenshots](https://partner.steamgames.com/doc/api/ISteamScreenshots#HookScreenshots)

This function toggles whether the overlay handles screenshots when the user presses the screenshot hotkey, or if the game handles them.

Hooking is disabled by default, and only ever enabled if you do so with this function.

If the hooking is enabled, then the [ScreenshotRequested_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotRequested_t) callback will be sent if the user presses the hotkey or when [steam_screenshots_trigger_screenshot](screenshots#steam_screenshots_trigger_screenshot) is called, and then the game is expected to call [steam_screenshots_write_screenshot](screenshots#steam_screenshots_write_screenshot) or [steam_screenshots_add_screenshot_to_library](screenshots#steam_screenshots_add_screenshot_to_library) in response.

You can check if hooking is enabled with [steam_screenshots_is_screenshots_hooked](screenshots#steam_screenshots_is_screenshots_hooked).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_screenshots_hook_screenshots(hook)
> ```

|Argument|Type|Description|
|----|----|----|
|hook|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Enable (`true`) or disable (`false`) hooking?|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

**Steamworks Callback**: [ISteamScreenshots::ScreenshotRequested_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotRequested_t)

Triggered when a screenshot has been requested by the user from the Steam screenshot hotkey. This will only be called if [steam_screenshots_hook_screenshots](screenshots#steam_screenshots_hook_screenshots) has been enabled, in which case Steam will not take the screenshot itself.

This callback has no fields.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_is_screenshots_hooked

> **Steamworks Function**: [ISteamScreenshots::IsScreenshotsHooked](https://partner.steamgames.com/doc/api/ISteamScreenshots#IsScreenshotsHooked)

This function checks if the app is hooking screenshots, or if the Steam Overlay is handling them.

This can be toggled with [steam_screenshots_hook_screenshots](screenshots#steam_screenshots_hook_screenshots).

<br>

**Syntax:**

> ```gml
> steam_screenshots_is_screenshots_hooked()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_set_location

> **Steamworks Function**: [ISteamScreenshots::SetLocation](https://partner.steamgames.com/doc/api/ISteamScreenshots#SetLocation)

This function sets optional metadata about a screenshot's location. For example, the name of the map it was taken on.

You can get the handle to tag the screenshot once it has been successfully saved from the [ScreenshotReady_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotReady_t) callback or via the [steam_screenshots_write_screenshot](screenshots#steam_screenshots_write_screenshot), [steam_screenshots_add_screenshot_to_library](screenshots#steam_screenshots_add_screenshot_to_library), [steam_screenshots_add_vr_screenshot_to_library](screenshots#steam_screenshots_add_vr_screenshot_to_library) calls.

<br>

**Syntax:**

> ```gml
> steam_screenshots_set_location(screenshot, location)
> ```

|Argument|Type|Description|
|----|----|----|
|screenshot|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle to the screenshot to tag.|
|location|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The location in the game where this screenshot was taken. This can not be longer than `STEAM_SCREENSHOTS_UFS_TAG_VALUE_MAX`.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the location was successfully added to the screenshot. `false` if the screenshot handle was invalid, or the location is invalid or too long.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_tag_published_file

> **Steamworks Function**: [ISteamScreenshots::TagPublishedFile](https://partner.steamgames.com/doc/api/ISteamScreenshots#TagPublishedFile)

This function tags a published file as being visible in the screenshot.

You can tag up to the value declared by `STEAM_SCREENSHOTS_MAX_TAGGED_USERS` ([k_nScreenshotMaxTaggedPublishedFiles](https://partner.steamgames.com/doc/api/ISteamScreenshots#k_nScreenshotMaxTaggedPublishedFiles)) in a single screenshot. Tagging more items than that will just be discarded.

This function has a built-in delay before saving the tag which allows you to call it repeatedly for each item.

You can get the handle to tag the screenshot once it has been successfully saved from the [ScreenshotReady_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotReady_t) callback or via the [steam_screenshots_write_screenshot](screenshots#steam_screenshots_write_screenshot), [steam_screenshots_add_screenshot_to_library](screenshots#steam_screenshots_add_screenshot_to_library), [steam_screenshots_add_vr_screenshot_to_library](screenshots#steam_screenshots_add_vr_screenshot_to_library) calls.

<br>

**Syntax:**

> ```gml
> steam_screenshots_tag_published_file(screenshot, published_file_id)
> ```

|Argument|Type|Description|
|----|----|----|
|screenshot|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle to the screenshot to tag.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item ID that is in the screenshot.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_tag_user

> **Steamworks Function**: [ISteamScreenshots::TagUser](https://partner.steamgames.com/doc/api/ISteamScreenshots#TagUser)

This function tags a Steam user as being visible in the screenshot.

You can tag up to the value declared by `STEAM_SCREENSHOTS_MAX_TAGGED_USERS` ([k_nScreenshotMaxTaggedUsers](https://partner.steamgames.com/doc/api/ISteamScreenshots#k_nScreenshotMaxTaggedUsers)) in a single screenshot. Tagging more items than that will just be discarded.

This function has a built-in delay before saving the tag which allows you to call it repeatedly for each item.

You can get the handle to tag the screenshot once it has been successfully saved from the [ScreenshotReady_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotReady_t) callback or via the [steam_screenshots_write_screenshot](screenshots#steam_screenshots_write_screenshot), [steam_screenshots_add_screenshot_to_library](screenshots#steam_screenshots_add_screenshot_to_library), [steam_screenshots_add_vr_screenshot_to_library](screenshots#steam_screenshots_add_vr_screenshot_to_library) calls.

<br>

**Syntax:**

> ```gml
> steam_screenshots_tag_user(screenshot, steam_id)
> ```

|Argument|Type|Description|
|----|----|----|
|screenshot|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle to the screenshot to tag.|
|steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of a user that is in the screenshot.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_trigger_screenshot

> **Steamworks Function**: [ISteamScreenshots::TriggerScreenshot](https://partner.steamgames.com/doc/api/ISteamScreenshots#TriggerScreenshot)

This function either causes the Steam Overlay to take a screenshot, or tells your screenshot manager that a screenshot needs to be taken. Depending on the value of [steam_screenshots_is_screenshots_hooked](screenshots#steam_screenshots_is_screenshots_hooked).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_screenshots_trigger_screenshot()
> ```

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamScreenshots::ScreenshotReady_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotReady_t)

This is triggered when a screenshot has been successfully written or otherwise added to the library and can now be tagged.

|Key|Type|Description|
|----|----|----|
|result|[SteamScreenshotsScreenshotReady](screenshots#steamscreenshotsscreenshotready)|The result of the operation.|

<br>

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

**Steamworks Callback**: [ISteamScreenshots::ScreenshotRequested_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotRequested_t)

Triggered when a screenshot has been requested by the user from the Steam screenshot hotkey. This will only be called if [steam_screenshots_hook_screenshots](screenshots#steam_screenshots_hook_screenshots) has been enabled, in which case Steam will not take the screenshot itself.

This callback has no fields.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_write_screenshot

> **Steamworks Function**: [ISteamScreenshots::WriteScreenshot](https://partner.steamgames.com/doc/api/ISteamScreenshots#WriteScreenshot)

This function writes a screenshot to the user's Steam screenshot library given the raw image data, which must be in RGB format.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_screenshots_write_screenshot(buff_rgb, width, height, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|buff_rgb|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer containing the raw RGB data from the screenshot.|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The width of the screenshot in pixels.|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The height of the screenshot in pixels.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to write. Defaults to the buffer size minus the offset.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Screenshot handle, or `STEAM_SCREENSHOTS_INVALID_SCREENSHOT_HANDLE` if the file could not be saved

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamScreenshots::ScreenshotReady_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotReady_t)

This is triggered when a screenshot has been successfully written or otherwise added to the library and can now be tagged.

|Key|Type|Description|
|----|----|----|
|result|[SteamScreenshotsScreenshotReady](screenshots#steamscreenshotsscreenshotready)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_set_callback_screenshot_ready

> **Steamworks Function**: N / A

This function sets the callback function to be triggered after a screenshot has been successfully written or otherwise added to the library and can now be tagged.

See: [ISteamScreenshots::ScreenshotReady_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotReady_t)

See: [SteamScreenshotsScreenshotReady](screenshots#steamscreenshotsscreenshotready)

<br>

**Syntax:**

> ```gml
> steam_screenshots_set_callback_screenshot_ready(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function to use.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_set_callback_screenshot_requested

> **Steamworks Function**: N / A

This function sets the callback function to be triggered after a screenshot has been requested by the user from the Steam screenshot hotkey. This will only be called if [steam_screenshots_hook_screenshots](screenshots#steam_screenshots_hook_screenshots) has been enabled, in which case Steam will not take the screenshot itself.

See: [ISteamScreenshots::ScreenshotRequested_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotRequested_t)

This callback has no fields.

<br>

**Syntax:**

> ```gml
> steam_screenshots_set_callback_screenshot_requested(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function to use.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_clear_callback_screenshot_ready

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_screenshots_set_callback_screenshot_ready](screenshots#steam_screenshots_set_callback_screenshot_ready).

<br>

**Syntax:**

> ```gml
> steam_screenshots_clear_callback_screenshot_ready()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_screenshots_clear_callback_screenshot_requested

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_screenshots_set_callback_screenshot_requested](screenshots#steam_screenshots_set_callback_screenshot_requested).

<br>

**Syntax:**

> ```gml
> steam_screenshots_clear_callback_screenshot_requested()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamScreenshotsVrScreenshotType

> **Steamworks Enum**: [ISteamScreenshots::EVRScreenshotType](https://partner.steamgames.com/doc/api/ISteamScreenshots#EVRScreenshotType)

This enum describes the type of VR screenshots.

These constants are referenced by the following functions:

* [steam_screenshots_add_vr_screenshot_to_library](screenshots#steam_screenshots_add_vr_screenshot_to_library)

<br>

|Member|Description|
|----|----|
|`None`|None.|
|`Mono`|Mono.|
|`Stereo`|Stereo.|
|`MonoCubemap`|MonoCubemap.|
|`MonoPanorama`|MonoPanorama.|
|`StereoPanorama`|StereoPanorama.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamScreenshotsScreenshotReady

> **Steamworks Struct**: [ISteamScreenshots::ScreenshotReady_t](https://partner.steamgames.com/doc/api/ISteamScreenshots#ScreenshotReady_t)

This struct holds information received when a screenshot has been successfully written or otherwise added to the library and can now be tagged.

This struct is referenced by the following functions:

* [steam_screenshots_add_screenshot_to_library](screenshots#steam_screenshots_add_screenshot_to_library)
* [steam_screenshots_add_vr_screenshot_to_library](screenshots#steam_screenshots_add_vr_screenshot_to_library)
* [steam_screenshots_trigger_screenshot](screenshots#steam_screenshots_trigger_screenshot)
* [steam_screenshots_write_screenshot](screenshots#steam_screenshots_write_screenshot)

<br>

|Member|Type|Description|
|----|----|----|
|screenshot_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The screenshot handle that has been written.|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation. Possible values:<br><br>* `SteamApiResult.Ok` - The screenshot was successfully added to the user's library.<br>* `SteamApiResult.Fail` - The screenshot could not be loaded or parsed.<br>* `SteamApiResult.IoFailure` - The screenshot could not be saved to the disk.|

<br>


---
