<a id="top"></a>

# **Input**

> **Steamworks Interface**: [ISteamInput](https://partner.steamgames.com/doc/api/isteaminput)

This module contains Steam Input functionality. Steam Input API is a flexible action-based API that supports all major controller types - Xbox, PlayStation, Nintendo Switch Pro, and Steam Controllers.

See the [Steam Input](https://partner.steamgames.com/doc/features/steam_controller) documentation for more information.

## Functions

These are the functions of the Input module:

* [steam_input_activate_action_set](input#steam_input_activate_action_set)
* [steam_input_activate_action_set_layer](input#steam_input_activate_action_set_layer)
* [steam_input_deactivate_action_set_layer](input#steam_input_deactivate_action_set_layer)
* [steam_input_deactivate_all_action_set_layers](input#steam_input_deactivate_all_action_set_layers)
* [steam_input_get_active_action_set_layers](input#steam_input_get_active_action_set_layers)
* [steam_input_get_action_set_handle](input#steam_input_get_action_set_handle)
* [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data)
* [steam_input_get_analog_action_handle](input#steam_input_get_analog_action_handle)
* [steam_input_get_analog_action_origins](input#steam_input_get_analog_action_origins)
* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)
* [steam_input_get_glyph_svg_for_action_origin](input#steam_input_get_glyph_svg_for_action_origin)
* [steam_input_get_connected_controllers](input#steam_input_get_connected_controllers)
* [steam_input_get_controller_for_gamepad_index](input#steam_input_get_controller_for_gamepad_index)
* [steam_input_get_current_action_set](input#steam_input_get_current_action_set)
* [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data)
* [steam_input_get_digital_action_handle](input#steam_input_get_digital_action_handle)
* [steam_input_get_digital_action_origins](input#steam_input_get_digital_action_origins)
* [steam_input_get_gamepad_index_for_controller](input#steam_input_get_gamepad_index_for_controller)
* [steam_input_get_input_type_for_handle](input#steam_input_get_input_type_for_handle)
* [steam_input_get_motion_data](input#steam_input_get_motion_data)
* [steam_input_get_string_for_action_origin](input#steam_input_get_string_for_action_origin)
* [steam_input_get_string_for_digital_action_name](input#steam_input_get_string_for_digital_action_name)
* [steam_input_get_string_for_analog_action_name](input#steam_input_get_string_for_analog_action_name)
* [steam_input_get_glyph_for_action_origin_legacy](input#steam_input_get_glyph_for_action_origin_legacy)
* [steam_input_get_string_for_xbox_origin](input#steam_input_get_string_for_xbox_origin)
* [steam_input_get_glyph_for_xbox_origin](input#steam_input_get_glyph_for_xbox_origin)
* [steam_input_set_input_action_manifest_file_path](input#steam_input_set_input_action_manifest_file_path)
* [steam_input_get_session_input_configuration_settings](input#steam_input_get_session_input_configuration_settings)
* [steam_input_wait_for_data](input#steam_input_wait_for_data)
* [steam_input_new_data_available](input#steam_input_new_data_available)
* [steam_input_init](input#steam_input_init)
* [steam_input_run_frame](input#steam_input_run_frame)
* [steam_input_set_dualsense_trigger_effect](input#steam_input_set_dualsense_trigger_effect)
* [steam_input_set_led_color](input#steam_input_set_led_color)
* [steam_input_show_binding_panel](input#steam_input_show_binding_panel)
* [steam_input_shutdown](input#steam_input_shutdown)
* [steam_input_stop_analog_action_momentum](input#steam_input_stop_analog_action_momentum)
* [steam_input_trigger_vibration](input#steam_input_trigger_vibration)
* [steam_input_trigger_vibration_extended](input#steam_input_trigger_vibration_extended)
* [steam_input_trigger_simple_haptic_event](input#steam_input_trigger_simple_haptic_event)
* [steam_input_trigger_haptic_pulse_legacy](input#steam_input_trigger_haptic_pulse_legacy)
* [steam_input_trigger_repeated_haptic_pulse_legacy](input#steam_input_trigger_repeated_haptic_pulse_legacy)
* [steam_input_get_action_origin_from_xbox_origin](input#steam_input_get_action_origin_from_xbox_origin)
* [steam_input_translate_action_origin](input#steam_input_translate_action_origin)
* [steam_input_get_device_binding_revision](input#steam_input_get_device_binding_revision)
* [steam_input_get_remote_play_session_id](input#steam_input_get_remote_play_session_id)
* [steam_input_set_callback_device_connected](input#steam_input_set_callback_device_connected)
* [steam_input_clear_callback_device_connected](input#steam_input_clear_callback_device_connected)
* [steam_input_set_callback_device_disconnected](input#steam_input_set_callback_device_disconnected)
* [steam_input_clear_callback_device_disconnected](input#steam_input_clear_callback_device_disconnected)
* [steam_input_set_callback_configuration_loaded](input#steam_input_set_callback_configuration_loaded)
* [steam_input_clear_callback_configuration_loaded](input#steam_input_clear_callback_configuration_loaded)
* [steam_input_set_callback_gamepad_slot_change](input#steam_input_set_callback_gamepad_slot_change)
* [steam_input_clear_callback_gamepad_slot_change](input#steam_input_clear_callback_gamepad_slot_change)
* [steam_input_set_callback_action_event](input#steam_input_set_callback_action_event)
* [steam_input_clear_callback_action_event](input#steam_input_clear_callback_action_event)

## Constants

These are the constants and enums of the Input module:

* [SteamInputControllerSourceMode](input#steaminputcontrollersourcemode)
* [SteamInputControllerLEDFlag](input#steaminputcontrollerledflag)
* [SteamInputGlyphSize](input#steaminputglyphsize)
* [SteamInputGlyphStyle](input#steaminputglyphstyle)
* [SteamInputConfigurationEnable](input#steaminputconfigurationenable)
* [SteamInputHapticLocation](input#steaminputhapticlocation)
* [SteamInputControllerPad](input#steaminputcontrollerpad)
* [SteamInputActionEventType](input#steaminputactioneventtype)
* [SteamInputType](input#steaminputtype)
* [SteamInputXboxOrigin](input#steaminputxboxorigin)
* [SteamInputActionOrigin](input#steaminputactionorigin)
* [SteamInputTriggerEffectTriggerMask](input#steaminputtriggereffecttriggermask)
* [SteamInputTriggerEffectMode](input#steaminputtriggereffectmode)

## Structs

These are the structs of the Input module:

* [SteamInputAnalogActionData](input#steaminputanalogactiondata)
* [SteamInputDigitalActionData](input#steaminputdigitalactiondata)
* [SteamInputMotionData](input#steaminputmotiondata)
* [SteamInputActionOrigins](input#steaminputactionorigins)
* [SteamInputDeviceBindingRevision](input#steaminputdevicebindingrevision)
* [SteamInputTriggerEffectFeedbackParam](input#steaminputtriggereffectfeedbackparam)
* [SteamInputTriggerEffectWeaponParam](input#steaminputtriggereffectweaponparam)
* [SteamInputTriggerEffectVibrationParam](input#steaminputtriggereffectvibrationparam)
* [SteamInputTriggerEffectMultiplePositionFeedbackParam](input#steaminputtriggereffectmultiplepositionfeedbackparam)
* [SteamInputTriggerEffectSlopeFeedbackParam](input#steaminputtriggereffectslopefeedbackparam)
* [SteamInputTriggerEffectMultiplePositionVibrationParam](input#steaminputtriggereffectmultiplepositionvibrationparam)
* [SteamInputDeviceEvent](input#steaminputdeviceevent)
* [SteamInputConfigurationLoaded](input#steaminputconfigurationloaded)
* [SteamInputGamepadSlotChange](input#steaminputgamepadslotchange)
* [SteamInputActionEvent](input#steaminputactionevent)
* [SteamInputTriggerEffectCommandData](input#steaminputtriggereffectcommanddata)
* [SteamInputTriggerEffectCommand](input#steaminputtriggereffectcommand)
* [SteamInputTriggerEffectParam](input#steaminputtriggereffectparam)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_activate_action_set

> **Steamworks Function**: [ISteamInput::ActivateActionSet](https://partner.steamgames.com/doc/api/ISteamInput#ActivateActionSet)

This function reconfigures the controller to use the specified action set (i.e. "Menu", "Walk", or "Drive").

This is cheap, and can be safely called repeatedly. It's often easier to repeatedly call it in your state loops, instead of trying to place it in all of your state transitions.

<br>

**Syntax:**

> ```gml
> steam_input_activate_action_set(input_handle, action_set_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to activate an action set for.|
|action_set_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the action set you want to activate.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_activate_action_set_layer

> **Steamworks Function**: [ISteamInput::ActivateActionSetLayer](https://partner.steamgames.com/doc/api/ISteamInput#ActivateActionSetLayer)

This function reconfigures the controller to use the specified action set layer.

See the [Action Set Layers](https://partner.steamgames.com/doc/features/steam_controller/action_set_layers) article for full details and an in-depth practical example.

<br>

**Syntax:**

> ```gml
> steam_input_activate_action_set_layer(input_handle, action_set_layer_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to activate an action set layer for.|
|action_set_layer_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the action set layer you want to activate.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_deactivate_action_set_layer

> **Steamworks Function**: [ISteamInput::DeactivateActionSetLayer](https://partner.steamgames.com/doc/api/ISteamInput#DeactivateActionSetLayer)

This function reconfigures the controller to stop using the specified action set layer.

<br>

**Syntax:**

> ```gml
> steam_input_deactivate_action_set_layer(input_handle, action_set_layer_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to deactivate an action set layer for.|
|action_set_layer_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the action set layer you want to deactivate.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_deactivate_all_action_set_layers

> **Steamworks Function**: [ISteamInput::DeactivateAllActionSetLayers](https://partner.steamgames.com/doc/api/ISteamInput#DeactivateAllActionSetLayers)

This function reconfigures the controller to stop using all action set layers.

<br>

**Syntax:**

> ```gml
> steam_input_deactivate_all_action_set_layers(input_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to deactivate all action set layers for.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_active_action_set_layers

> **Steamworks Function**: [ISteamInput::GetActiveActionSetLayers](https://partner.steamgames.com/doc/api/ISteamInput#GetActiveActionSetLayers)

This function fills an array with all of the currently active action set layers for a specified controller handle.

<br>

**Syntax:**

> ```gml
> steam_input_get_active_action_set_layers(input_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to get active action set layers for.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_action_set_handle

> **Steamworks Function**: [ISteamInput::GetActionSetHandle](https://partner.steamgames.com/doc/api/ISteamInput#GetActionSetHandle)

This function looks up the handle for an action set.

<br>

**Syntax:**

> ```gml
> steam_input_get_action_set_handle(action_set_name)
> ```

|Argument|Type|Description|
|----|----|----|
|action_set_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string identifier of an action set defined in the game's VDF file.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_analog_action_data

> **Steamworks Function**: [ISteamInput::GetAnalogActionData](https://partner.steamgames.com/doc/api/ISteamInput#GetAnalogActionData)

This function returns the current state of the supplied analog game action.

<br>

**Syntax:**

> ```gml
> steam_input_get_analog_action_data(input_handle, analog_action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to query.|
|analog_action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the analog action you want to query.|

<br>

**Returns:**

> [SteamInputAnalogActionData](input#steaminputanalogactiondata)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_analog_action_handle

> **Steamworks Function**: [ISteamInput::GetAnalogActionHandle](https://partner.steamgames.com/doc/api/ISteamInput#GetAnalogActionHandle)

This function gets the handle of the specified analog action.

> [!NOTE]
>
>  This function does not take an action set handle parameter. That means that each action in your VDF file must have a unique string identifier. In other words, if you use an action called "up" in two different action sets, this function will only ever return one of them and the other will be ignored.

<br>

**Syntax:**

> ```gml
> steam_input_get_analog_action_handle(action_name)
> ```

|Argument|Type|Description|
|----|----|----|
|action_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string identifier of the analog action defined in the game's VDF file.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_analog_action_origins

> **Steamworks Function**: [ISteamInput::GetAnalogActionOrigins](https://partner.steamgames.com/doc/api/ISteamInput#GetAnalogActionOrigins)

This function gets the origin(s) for an analog action within an action set. Use this to display the appropriate on-screen prompt for the action.

<br>

**Syntax:**

> ```gml
> steam_input_get_analog_action_origins(input_handle, action_set_handle, analog_action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to query.|
|action_set_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the action set you want to query.|
|analog_action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the analog action you want to query.|

<br>

**Returns:**

> [SteamInputActionOrigins](input#steaminputactionorigins)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_png_for_action_origin

> **Steamworks Function**: [ISteamInput::GetGlyphPNGForActionOrigin](https://partner.steamgames.com/doc/api/ISteamInput#GetGlyphPNGForActionOrigin)

This function gets a local path to a PNG file for the on-screen glyph for a particular origin.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_png_for_action_origin(origin, size, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[SteamInputActionOrigin](input#steaminputactionorigin)|The action origin you want to get the glyph image for.|
|size|[SteamInputGlyphSize](input#steaminputglyphsize)|The size of the PNG glyph to retrieve, from the [SteamInputGlyphSize](input#steaminputglyphsize) enum.|
|flags|[SteamInputGlyphStyle](input#steaminputglyphstyle)|A bit-masked combination of glyph style flags ([SteamInputGlyphStyle](input#steaminputglyphstyle)) that control the visual appearance of the returned glyph.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_svg_for_action_origin

> **Steamworks Function**: [ISteamInput::GetGlyphSVGForActionOrigin](https://partner.steamgames.com/doc/api/ISteamInput#GetGlyphSVGForActionOrigin)

This function gets a local path to an SVG file for the on-screen glyph for a particular origin.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_svg_for_action_origin(origin, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[SteamInputActionOrigin](input#steaminputactionorigin)|The action origin you want to get the glyph image for.|
|flags|[SteamInputGlyphStyle](input#steaminputglyphstyle)|A bit-masked combination of glyph style flags ([SteamInputGlyphStyle](input#steaminputglyphstyle)) that control the visual appearance of the returned glyph.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_connected_controllers

> **Steamworks Function**: [ISteamInput::GetConnectedControllers](https://partner.steamgames.com/doc/api/ISteamInput#GetConnectedControllers)

This function enumerates currently connected controllers.

<br>

**Syntax:**

> ```gml
> steam_input_get_connected_controllers()
> ```

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_controller_for_gamepad_index

> **Steamworks Function**: [ISteamInput::GetControllerForGamepadIndex](https://partner.steamgames.com/doc/api/ISteamInput#GetControllerForGamepadIndex)

This function returns the associated controller handle for the specified emulated gamepad. Can be used with [steam_input_get_input_type_for_handle](input#steam_input_get_input_type_for_handle) to determine the type of controller using Steam Input Gamepad Emulation.

<br>

**Syntax:**

> ```gml
> steam_input_get_controller_for_gamepad_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the emulated gamepad you want to get a controller handle for.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_current_action_set

> **Steamworks Function**: [ISteamInput::GetCurrentActionSet](https://partner.steamgames.com/doc/api/ISteamInput#GetCurrentActionSet)

This function gets the currently active action set for the specified controller.

<br>

**Syntax:**

> ```gml
> steam_input_get_current_action_set(input_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to query.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_digital_action_data

> **Steamworks Function**: [ISteamInput::GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamInput#GetDigitalActionData)

This function returns the current state of the supplied digital game action.

<br>

**Syntax:**

> ```gml
> steam_input_get_digital_action_data(input_handle, digital_action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to query.|
|digital_action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the digital action you want to query.|

<br>

**Returns:**

> [SteamInputDigitalActionData](input#steaminputdigitalactiondata)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_digital_action_handle

> **Steamworks Function**: [ISteamInput::GetDigitalActionHandle](https://partner.steamgames.com/doc/api/ISteamInput#GetDigitalActionHandle)

This function gets the handle of the specified digital action.

<br>

**Syntax:**

> ```gml
> steam_input_get_digital_action_handle(action_name)
> ```

|Argument|Type|Description|
|----|----|----|
|action_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string identifier of the digital action defined in the game's VDF file.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_digital_action_origins

> **Steamworks Function**: [ISteamInput::GetDigitalActionOrigins](https://partner.steamgames.com/doc/api/ISteamInput#GetDigitalActionOrigins)

This function gets the origin(s) for a digital action within an action set.

<br>

**Syntax:**

> ```gml
> steam_input_get_digital_action_origins(input_handle, action_set_handle, digital_action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to query.|
|action_set_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the action set you want to query.|
|digital_action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the digital action you want to query.|

<br>

**Returns:**

> [SteamInputActionOrigins](input#steaminputactionorigins)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_gamepad_index_for_controller

> **Steamworks Function**: [ISteamInput::GetGamepadIndexForController](https://partner.steamgames.com/doc/api/ISteamInput#GetGamepadIndexForController)

This function returns the XInput slot Steam Input presents the given controller to the game as, or `-1` when the controller has none. A slot is only assigned while Steam Input is handling the controller and emulating an Xbox controller for it, which is the case when Steam Input is enabled for your game in the user's Steam controller settings (or in your game's Steamworks settings). A controller the game reads directly - Steam Input disabled, or a device Steam Input does not emulate - always returns `-1`, even though its handle is valid for every other Steam Input function. The slot maps to the index the GameMaker `gamepad_*` functions use on Windows.

<br>

**Syntax:**

> ```gml
> steam_input_get_gamepad_index_for_controller(input_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to get a gamepad index for.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The XInput slot of the controller, or `-1` if it has none.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_input_type_for_handle

> **Steamworks Function**: [ISteamInput::GetInputTypeForHandle](https://partner.steamgames.com/doc/api/ISteamInput#GetInputTypeForHandle)

This function returns the input type (device model) for the specified controller. This tells you if a given controller is a Steam controller, Xbox 360 controller, PS4 controller, etc.

<br>

**Syntax:**

> ```gml
> steam_input_get_input_type_for_handle(input_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller whose input type (device model) you want to query.|

<br>

**Returns:**

> [SteamInputType](input#steaminputtype)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_motion_data

> **Steamworks Function**: [ISteamInput::GetMotionData](https://partner.steamgames.com/doc/api/ISteamInput#GetMotionData)

This function returns raw motion data for the specified controller.

<br>

**Syntax:**

> ```gml
> steam_input_get_motion_data(input_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to get motion data for.|

<br>

**Returns:**

> [SteamInputMotionData](input#steaminputmotiondata)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_action_origin

> **Steamworks Function**: [ISteamInput::GetStringForActionOrigin](https://partner.steamgames.com/doc/api/ISteamInput#GetStringForActionOrigin)

This function returns a localised string (from Steam's language setting) for the specified origin.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_action_origin(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[SteamInputActionOrigin](input#steaminputactionorigin)|The action origin you want to get the localised string for.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_digital_action_name

> **Steamworks Function**: [ISteamInput::GetStringForDigitalActionName](https://partner.steamgames.com/doc/api/ISteamInput#GetStringForDigitalActionName)

This function returns the localised name (in Steam's language) of a digital action, as the player sees it in the binding panel. It returns `undefined` if Steam isn't initialised. For a handle Steam doesn't know, it returns an empty string.

> [!NOTE]
>
>  Action handles only resolve once a controller and a configuration for it are loaded. See [steam_input_get_digital_action_handle](input#steam_input_get_digital_action_handle).

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_digital_action_name(digital_action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|digital_action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the digital action, from [steam_input_get_digital_action_handle](input#steam_input_get_digital_action_handle).|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_analog_action_name

> **Steamworks Function**: [ISteamInput::GetStringForAnalogActionName](https://partner.steamgames.com/doc/api/ISteamInput#GetStringForAnalogActionName)

This function returns the localised name (in Steam's language) of an analog action, as the player sees it in the binding panel. It returns `undefined` if Steam isn't initialised. For a handle Steam doesn't know, it returns an empty string.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_analog_action_name(analog_action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|analog_action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the analog action, from [steam_input_get_analog_action_handle](input#steam_input_get_analog_action_handle).|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_for_action_origin_legacy

> **Steamworks Function**: [ISteamInput::GetGlyphForActionOrigin_Legacy](https://partner.steamgames.com/doc/api/ISteamInput#GetGlyphForActionOrigin_Legacy)

This function returns the path to an older, Big Picture Mode-style PNG glyph for an action origin, or `undefined` if there is none. For current glyphs, use [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin) or [steam_input_get_glyph_svg_for_action_origin](input#steam_input_get_glyph_svg_for_action_origin).

The path is a file in the Steam client's install folder. The extension adds it to the runner's file whitelist, read-only, so `sprite_add` and the `file_*` functions can open it. On macOS and Linux it's returned as a plain absolute path.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_for_action_origin_legacy(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[SteamInputActionOrigin](input#steaminputactionorigin)|The action origin to get the glyph for.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _path = steam_input_get_glyph_for_action_origin_legacy(SteamInputActionOrigin.XBoxOne_A);
if (!is_undefined(_path))
{
    glyph_sprite = sprite_add(_path, 1, false, false, 0, 0);
}
```
The above code loads the legacy glyph for the Xbox One A button as a sprite.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_xbox_origin

> **Steamworks Function**: [ISteamInput::GetStringForXboxOrigin](https://partner.steamgames.com/doc/api/ISteamInput#GetStringForXboxOrigin)

This function returns the localised name (in Steam's language) of an Xbox controller origin, such as "A Button", or `undefined` if Steam isn't initialised. It's for games that read Xbox controllers directly rather than through Steam Input actions.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_xbox_origin(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[SteamInputXboxOrigin](input#steaminputxboxorigin)|The Xbox controller origin to get the name of.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_for_xbox_origin

> **Steamworks Function**: [ISteamInput::GetGlyphForXboxOrigin](https://partner.steamgames.com/doc/api/ISteamInput#GetGlyphForXboxOrigin)

This function returns the path to the on-screen glyph for an Xbox controller origin, or `undefined` if there is none. To show glyphs that follow the player's own controller and bindings, translate the origin with [steam_input_get_action_origin_from_xbox_origin](input#steam_input_get_action_origin_from_xbox_origin) and use [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin) instead.

The path is a file in the Steam client's install folder. The extension adds it to the runner's file whitelist, read-only, so `sprite_add` and the `file_*` functions can open it. On macOS and Linux it's returned as a plain absolute path.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_for_xbox_origin(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[SteamInputXboxOrigin](input#steaminputxboxorigin)|The Xbox controller origin to get the glyph for.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _name = steam_input_get_string_for_xbox_origin(SteamInputXboxOrigin.A);
var _path = steam_input_get_glyph_for_xbox_origin(SteamInputXboxOrigin.A);
if (!is_undefined(_path))
{
    a_sprite = sprite_add(_path, 1, false, false, 0, 0);
}
```
The above code shows the A button's name and glyph, for a game that reads Xbox controllers directly.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_input_action_manifest_file_path

> **Steamworks Function**: [ISteamInput::SetInputActionManifestFilePath](https://partner.steamgames.com/doc/api/ISteamInput#SetInputActionManifestFilePath)

This function tells Steam where the game's Input Action Manifest file is: the file that lists the game's in-game actions and the official configurations it bundles. It's for games that have no official configuration published on the Steamworks partner site, or that ship their Steam Input configurations in the game's own files. Call it after [steam_input_init](input#steam_input_init).

The path must be absolute. For a file in the game's included files, use `working_directory + "my_manifest.vdf"`. The function returns `true` if Steam accepted the file. If it returns `false`, [steam_api_last_error](api#steam_api_last_error) says why.

> [!NOTE]
>
>  Steam Input only works with in-game actions: either an official configuration published for the game on the Steamworks partner site, or an action manifest given with this function. Without them, Steam loads a configuration with no actions for each controller, and [steam_input_set_callback_configuration_loaded](input#steam_input_set_callback_configuration_loaded) reports `uses_steam_input_api` as `false`. Action handles then don't resolve, the action-name functions return empty strings, action data never changes, no action events arrive, and DualSense trigger effects set with [steam_input_set_dualsense_trigger_effect](input#steam_input_set_dualsense_trigger_effect) aren't felt. This includes testing with the Spacewar app ID (480) on a desktop, which has no configuration for most controllers. Add the manifest and the configuration files it lists to the game's included files, and call this function once Steam Input is initialised: right after [steam_input_init](input#steam_input_init), or at the start of the game when the **Steam Input** extension option is on `Auto`.

<br>

**Syntax:**

> ```gml
> steam_input_set_input_action_manifest_file_path(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute path of the Input Action Manifest file.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_session_input_configuration_settings

> **Steamworks Function**: [ISteamInput::GetSessionInputConfigurationSettings](https://partner.steamgames.com/doc/api/ISteamInput#GetSessionInputConfigurationSettings)

This function returns which kinds of controller Steam Input is turned on for in this session, as a bitmask of [SteamInputConfigurationEnable](input#steaminputconfigurationenable) values. These come from the game's Steam Input settings on the Steamworks partner site, which the player can override, so they may not match the game's defaults.

Use it to decide whether to read a controller through Steam Input or through GameMaker's `gamepad_*` functions.

<br>

**Syntax:**

> ```gml
> steam_input_get_session_input_configuration_settings()
> ```

<br>

**Returns:**

> [SteamInputConfigurationEnable](input#steaminputconfigurationenable)

<br>

**Example:**

```gml
var _enabled = steam_input_get_session_input_configuration_settings();
use_steam_input_for_playstation = (_enabled & SteamInputConfigurationEnable.Playstation) != 0;
```
The above code checks whether Steam Input is turned on for PlayStation controllers.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_wait_for_data

> **Steamworks Function**: [ISteamInput::BWaitForData](https://partner.steamgames.com/doc/api/ISteamInput#BWaitForData)

This function waits until Steam has new controller data, and returns `true` if it arrived before the timeout or `false` if it didn't. Steam meant it for games that read input on a thread of their own. A GameMaker game reads input in its events, so [steam_input_new_data_available](input#steam_input_new_data_available) is usually the better fit.

> [!WARNING]
>
>  It blocks the game while it waits, so the game freezes for up to `timeout_ms` milliseconds, or until data arrives if `wait_forever` is `true`. Don't call it with `wait_forever` set to `true` from a normal event.

<br>

**Syntax:**

> ```gml
> steam_input_wait_for_data(wait_forever, timeout_ms)
> ```

|Argument|Type|Description|
|----|----|----|
|wait_forever|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to wait with no time limit.|
|timeout_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The longest time to wait, in milliseconds, when `wait_forever` is `false`.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_new_data_available

> **Steamworks Function**: [ISteamInput::BNewDataAvailable](https://partner.steamgames.com/doc/api/ISteamInput#BNewDataAvailable)

This function returns `true` if Steam has received new controller data since the action data was last read with [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data) or [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data). The data is only updated by [steam_input_run_frame](input#steam_input_run_frame) or [steam_api_run_callbacks](api#steam_api_run_callbacks), so call one of those first.

<br>

**Syntax:**

> ```gml
> steam_input_new_data_available()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_init

> **Steamworks Function**: [ISteamInput::Init](https://partner.steamgames.com/doc/api/ISteamInput#Init)

This function must be called when starting use of the [ISteamInput](https://partner.steamgames.com/doc/api/ISteamInput) interface.

With the **Steam Input** extension option on `Auto`, the extension calls `steam_input_init(false)` for you as soon as the Steam API is initialised, so don't call it yourself. Once Steam Input is initialised, a further call does nothing and returns `true`, and its argument is ignored: the mode chosen by the first call stays. To change it, call [steam_input_shutdown](input#steam_input_shutdown) first.

> [!NOTE]
>
>  If the game doesn't have an official configuration published on the Steamworks partner site, Steam has no in-game actions for the player's controller until the game gives it an action manifest. See [steam_input_set_input_action_manifest_file_path](input#steam_input_set_input_action_manifest_file_path).

<br>

**Syntax:**

> ```gml
> steam_input_init(explicitly_call_run_frame)
> ```

|Argument|Type|Description|
|----|----|----|
|explicitly_call_run_frame|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Set to `true` if you intend to call [steam_input_run_frame](input#steam_input_run_frame) manually instead of having it called automatically.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_run_frame

> **Steamworks Function**: [ISteamInput::RunFrame](https://partner.steamgames.com/doc/api/ISteamInput#RunFrame)

This function synchronises API state with the latest Steam Controller inputs available. This is performed automatically by [steam_api_run_callbacks](api#steam_api_run_callbacks), but for the absolute lowest possible latency, you can call this directly before reading controller state.

<br>

**Syntax:**

> ```gml
> steam_input_run_frame()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_dualsense_trigger_effect

> **Steamworks Function**: [ISteamInput::SetDualSenseTriggerEffect](https://partner.steamgames.com/doc/api/ISteamInput#SetDualSenseTriggerEffect)

This function sets the trigger effect for a DualSense controller.

<br>

**Syntax:**

> ```gml
> steam_input_set_dualsense_trigger_effect(input_handle, param)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to affect.|
|param|[SteamInputTriggerEffectParam](input#steaminputtriggereffectparam)|The trigger effect: its mode and the parameters for that mode, as in isteamdualsense.h.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_led_color

> **Steamworks Function**: [ISteamInput::SetLEDColor](https://partner.steamgames.com/doc/api/ISteamInput#SetLEDColor)

This function sets the controller LED colour on supported controllers.

<br>

**Syntax:**

> ```gml
> steam_input_set_led_color(input_handle, color_r, color_g, color_b, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to affect.|
|color_r|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The red component of the colour to set (0-255).|
|color_g|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The green component of the colour to set (0-255).|
|color_b|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The blue component of the colour to set (0-255).|
|flags|[SteamInputControllerLEDFlag](input#steaminputcontrollerledflag)|Bit-masked flags combined from values defined in the [SteamInputControllerLEDFlag](input#steaminputcontrollerledflag) enum.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_show_binding_panel

> **Steamworks Function**: [ISteamInput::ShowBindingPanel](https://partner.steamgames.com/doc/api/ISteamInput#ShowBindingPanel)

This function invokes the Steam overlay and brings up the binding screen.

<br>

**Syntax:**

> ```gml
> steam_input_show_binding_panel(input_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller you want to bring up the binding screen for.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` for success; `false` if overlay is disabled/unavailable. If the player is using Big Picture Mode the configuration will open in the overlay. In desktop mode a popup window version of Big Picture will be created and open the configuration.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_shutdown

> **Steamworks Function**: [ISteamInput::Shutdown](https://partner.steamgames.com/doc/api/ISteamInput#Shutdown)

This function must be called when ending use of the [ISteamInput](https://partner.steamgames.com/doc/api/ISteamInput) interface.

<br>

**Syntax:**

> ```gml
> steam_input_shutdown()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_stop_analog_action_momentum

> **Steamworks Function**: [ISteamInput::StopAnalogActionMomentum](https://partner.steamgames.com/doc/api/ISteamInput#StopAnalogActionMomentum)

This function stops the momentum of an analog action (where applicable, i.e. a touchpad w/ virtual trackball settings).

> [!NOTE]
>
>  This will also stop all associated haptics. This is useful for situations where you want to indicate to the user that the limit of an action has been reached, such as spinning a carousel or scrolling a webpage.

<br>

**Syntax:**

> ```gml
> steam_input_stop_analog_action_momentum(input_handle, analog_action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to affect.|
|analog_action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the analog action to stop momentum for.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_vibration

> **Steamworks Function**: [ISteamInput::TriggerVibration](https://partner.steamgames.com/doc/api/ISteamInput#TriggerVibration)

This function triggers a vibration event on supported controllers.

> [!NOTE]
>
>  This call is ignored for incompatible controller models. It generates the traditional "rumble" vibration effect; the Steam Controller emulates it using its haptics.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_vibration(input_handle, left_speed, right_speed)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to affect.|
|left_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The intensity value for the left rumble motor.|
|right_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The intensity value of the right rumble motor.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_vibration_extended

> **Steamworks Function**: [ISteamInput::TriggerVibrationExtended](https://partner.steamgames.com/doc/api/ISteamInput#TriggerVibrationExtended)

This function triggers a vibration event on supported controllers, including Xbox Impulse Trigger motor values.

> [!NOTE]
>
>  On Windows, support for Xbox Impulse Trigger motor values requires user installation of the Xbox Extended Feature support driver. The Steam Controller and Steam Deck will emulate traditional rumble using their haptics.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_vibration_extended(input_handle, left_speed, right_speed, left_trigger_speed, right_trigger_speed)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to affect.|
|left_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The intensity value for the left rumble motor.|
|right_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The intensity value of the right rumble motor.|
|left_trigger_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The intensity value for the left Xbox Impulse Trigger motor.|
|right_trigger_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The intensity value of the right Xbox Impulse Trigger motor.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_simple_haptic_event

> **Steamworks Function**: [ISteamInput::TriggerSimpleHapticEvent](https://partner.steamgames.com/doc/api/ISteamInput#TriggerSimpleHapticEvent)

This function sends a short haptic pulse to the left, right or both haptic actuators of a controller that has them: the Steam Deck and the Steam Controller. Other controllers ignore it; use [steam_input_trigger_vibration](input#steam_input_trigger_vibration) for rumble on those.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_simple_haptic_event(input_handle, location, intensity, gain_db, other_intensity, other_gain_db)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to affect.|
|location|[SteamInputHapticLocation](input#steaminputhapticlocation)|Which actuator to pulse: `Left`, `Right` or `Both`.|
|intensity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The intensity of the pulse on the chosen side, from 0 to 255.|
|gain_db|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The gain, in decibels, from -128 to 127. 0 leaves the intensity as it is.|
|other_intensity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The intensity on the other side, when `location` is `Both`, from 0 to 255.|
|other_gain_db|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The gain on the other side, in decibels, from -128 to 127.|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_input_trigger_simple_haptic_event(controller, SteamInputHapticLocation.Both, 200, 0, 200, 0);
```
The above code sends a click to both actuators of a Steam Deck or Steam Controller.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_haptic_pulse_legacy

> **Steamworks Function**: [ISteamInput::Legacy_TriggerHapticPulse](https://partner.steamgames.com/doc/api/ISteamInput#Legacy_TriggerHapticPulse)

This function sends a single haptic pulse to one pad of a Steam Controller, using Steam's older haptics call. To approximate rumble, use [steam_input_trigger_vibration](input#steam_input_trigger_vibration) instead.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_haptic_pulse_legacy(input_handle, pad, duration_micro_sec)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to affect.|
|pad|[SteamInputControllerPad](input#steaminputcontrollerpad)|The pad or grip to pulse.|
|duration_micro_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|How long the pulse lasts, in microseconds, up to 65535.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_repeated_haptic_pulse_legacy

> **Steamworks Function**: [ISteamInput::Legacy_TriggerRepeatedHapticPulse](https://partner.steamgames.com/doc/api/ISteamInput#Legacy_TriggerRepeatedHapticPulse)

This function sends a repeated haptic pulse to one pad of a Steam Controller: on for `duration_micro_sec`, off for `off_micro_sec`, `repeat` times.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_repeated_haptic_pulse_legacy(input_handle, pad, duration_micro_sec, off_micro_sec, repeat, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to affect.|
|pad|[SteamInputControllerPad](input#steaminputcontrollerpad)|The pad or grip to pulse.|
|duration_micro_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|How long each pulse lasts, in microseconds, up to 65535.|
|off_micro_sec|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The gap between pulses, in microseconds, up to 65535.|
|repeat|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|How many times to pulse, up to 65535.|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Reserved by Steam; pass 0.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_action_origin_from_xbox_origin

> **Steamworks Function**: [ISteamInput::GetActionOriginFromXboxOrigin](https://partner.steamgames.com/doc/api/ISteamInput#GetActionOriginFromXboxOrigin)

This function gets an action origin that you can use in your glyph look up table or passed into [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin), [steam_input_get_glyph_svg_for_action_origin](input#steam_input_get_glyph_svg_for_action_origin) or [steam_input_get_string_for_action_origin](input#steam_input_get_string_for_action_origin).

<br>

**Syntax:**

> ```gml
> steam_input_get_action_origin_from_xbox_origin(input_handle, origin)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to query. You can use [steam_input_get_controller_for_gamepad_index](input#steam_input_get_controller_for_gamepad_index) to get this handle.|
|origin|[SteamInputXboxOrigin](input#steaminputxboxorigin)|The Xbox button you want to get the image for, e.g. `SteamInputXboxOrigin.A`.|

<br>

**Returns:**

> [SteamInputActionOrigin](input#steaminputactionorigin)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_translate_action_origin

> **Steamworks Function**: [ISteamInput::TranslateActionOrigin](https://partner.steamgames.com/doc/api/ISteamInput#TranslateActionOrigin)

This function gets the equivalent origin for a given controller type.

<br>

**Syntax:**

> ```gml
> steam_input_translate_action_origin(destination_input_type, source_origin)
> ```

|Argument|Type|Description|
|----|----|----|
|destination_input_type|[SteamInputType](input#steaminputtype)|The controller type you want to translate to. Steam will pick the closest type from your SDK version if `SteamInputType.Unknown` is used.|
|source_origin|[SteamInputActionOrigin](input#steaminputactionorigin)|The button you want to translate.|

<br>

**Returns:**

> [SteamInputActionOrigin](input#steaminputactionorigin)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_device_binding_revision

> **Steamworks Function**: [ISteamInput::GetDeviceBindingRevision](https://partner.steamgames.com/doc/api/ISteamInput#GetDeviceBindingRevision)

This function gets the major and minor device binding revisions for Steam Input API configurations.

<br>

**Syntax:**

> ```gml
> steam_input_get_device_binding_revision(input_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to query.|

<br>

**Returns:**

> [SteamInputDeviceBindingRevision](input#steaminputdevicebindingrevision)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_remote_play_session_id

> **Steamworks Function**: [ISteamInput::GetRemotePlaySessionID](https://partner.steamgames.com/doc/api/ISteamInput#GetRemotePlaySessionID)

This function gets the Steam Remote Play session ID associated with a device, or 0 if there is no session associated with it.

<br>

**Syntax:**

> ```gml
> steam_input_get_remote_play_session_id(input_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|input_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller to query.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_callback_device_connected

> **Steamworks Function**: N / A

This function sets the function to be called when a new device connects.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_input_set_callback_device_connected(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when an input device is connected.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: N / A

Called once for every controller that connects, with its input handle, during [steam_api_run_callbacks](api#steam_api_run_callbacks) (or [steam_input_run_frame](input#steam_input_run_frame)). [steam_input_init](input#steam_input_init) turns Steam's device events on, and Steam then queues this for each controller that is already connected. The queued events go to whichever callback is set when they're delivered, so set it before [steam_input_init](input#steam_input_init), or in the same step, to hear about those controllers. You don't need to call [steam_input_run_frame](input#steam_input_run_frame) for it.

|Key|Type|Description|
|----|----|----|
|result|[SteamInputDeviceEvent](input#steaminputdeviceevent)|The details of the connected controller.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_clear_callback_device_connected

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_input_set_callback_device_connected](input#steam_input_set_callback_device_connected).

<br>

**Syntax:**

> ```gml
> steam_input_clear_callback_device_connected()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_callback_device_disconnected

> **Steamworks Function**: N / A

This function sets the function to be called when a device disconnects.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_input_set_callback_device_disconnected(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when an input device is disconnected.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: N / A

Called once for every controller that disconnects, with its input handle.

|Key|Type|Description|
|----|----|----|
|result|[SteamInputDeviceEvent](input#steaminputdeviceevent)|The details of the disconnected controller.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_clear_callback_device_disconnected

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_input_clear_callback_device_disconnected](input#steam_input_clear_callback_device_disconnected).

<br>

**Syntax:**

> ```gml
> steam_input_clear_callback_device_disconnected()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_callback_configuration_loaded

> **Steamworks Callback**: [SteamInputConfigurationLoaded_t](https://partner.steamgames.com/doc/api/ISteamInput#SteamInputConfigurationLoaded_t)

This function sets the function to be called when Steam loads a controller configuration for the game: once for each Steam Input controller, and again each time the game gets focus. It's called during [steam_api_run_callbacks](api#steam_api_run_callbacks) (or [steam_input_run_frame](input#steam_input_run_frame)). Call [steam_input_clear_callback_configuration_loaded](input#steam_input_clear_callback_configuration_loaded) to stop it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_input_set_callback_configuration_loaded(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [SteamInputConfigurationLoaded_t](https://partner.steamgames.com/doc/api/ISteamInput#SteamInputConfigurationLoaded_t)

Called with the controller and the configuration's details, including whether it uses Steam Input actions, gamepad bindings, or both.

|Key|Type|Description|
|----|----|----|
|result|[SteamInputConfigurationLoaded](input#steaminputconfigurationloaded)|The event's details.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_clear_callback_configuration_loaded

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_input_set_callback_configuration_loaded](input#steam_input_set_callback_configuration_loaded).

<br>

**Syntax:**

> ```gml
> steam_input_clear_callback_configuration_loaded()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_callback_gamepad_slot_change

> **Steamworks Callback**: [SteamInputGamepadSlotChange_t](https://partner.steamgames.com/doc/api/ISteamInput#SteamInputGamepadSlotChange_t)

This function sets the function to be called when a controller that emulates a gamepad (XInput or DirectInput) is given a gamepad slot: on its first input, and when the player reorders controllers in the Steam overlay. On macOS and Linux the slots are shared by every running game. It's called during [steam_api_run_callbacks](api#steam_api_run_callbacks) (or [steam_input_run_frame](input#steam_input_run_frame)). Call [steam_input_clear_callback_gamepad_slot_change](input#steam_input_clear_callback_gamepad_slot_change) to stop it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_input_set_callback_gamepad_slot_change(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [SteamInputGamepadSlotChange_t](https://partner.steamgames.com/doc/api/ISteamInput#SteamInputGamepadSlotChange_t)

Called with the controller, its type, and its old and new gamepad slots (-1 when it doesn't use gamepad bindings).

|Key|Type|Description|
|----|----|----|
|result|[SteamInputGamepadSlotChange](input#steaminputgamepadslotchange)|The event's details.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_clear_callback_gamepad_slot_change

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_input_set_callback_gamepad_slot_change](input#steam_input_set_callback_gamepad_slot_change).

<br>

**Syntax:**

> ```gml
> steam_input_clear_callback_gamepad_slot_change()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_callback_action_event

> **Steamworks Function**: [ISteamInput::EnableActionEventCallbacks](https://partner.steamgames.com/doc/api/ISteamInput#EnableActionEventCallbacks)

This function sets the function to be called each time the state of a digital or analog action changes, instead of polling [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data) and [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data). Steam calls it directly during [steam_api_run_callbacks](api#steam_api_run_callbacks) (or [steam_input_run_frame](input#steam_input_run_frame)), for lower latency than its other callbacks. Steam Input must be initialised ([steam_input_init](input#steam_input_init)); a callback set before that takes effect when it is. Call [steam_input_clear_callback_action_event](input#steam_input_clear_callback_action_event) to stop it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_input_set_callback_action_event(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [SteamInputActionEvent_t](https://partner.steamgames.com/doc/api/ISteamInput#SteamInputActionEvent_t)

Called with the controller, the action's handle and its new state. `event_type` says whether it's a digital action (`state`, `active`) or an analog one (`mode`, `x`, `y`, `active`).

|Key|Type|Description|
|----|----|----|
|result|[SteamInputActionEvent](input#steaminputactionevent)|The event's details.|

<br>

**Example:**

```gml
steam_input_set_callback_action_event(function(_e)
{
    if (_e.event_type == SteamInputActionEventType.DigitalAction && _e.action_handle == jump_action && _e.state)
    {
        player_jump(_e.controller_handle);
    }
});
```
The above code makes a player jump as soon as the jump action is pressed, without polling it each step.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_clear_callback_action_event

> **Steamworks Function**: [ISteamInput::EnableActionEventCallbacks](https://partner.steamgames.com/doc/api/ISteamInput#EnableActionEventCallbacks)

This function clears the callback function previously set using [steam_input_set_callback_action_event](input#steam_input_set_callback_action_event), and tells Steam to stop sending action events.

<br>

**Syntax:**

> ```gml
> steam_input_clear_callback_action_event()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputControllerSourceMode

> **Steamworks Enum**: [ISteamInput::EControllerSourceMode](https://partner.steamgames.com/doc/api/isteaminput#EControllerSourceMode)

This enum's members describe the virtual input mode imposed by the configurator upon a controller source. For instance, the configurator can make an analog joystick behave like a Dpad with four digital inputs; the controller source would be `SteamInputControllerSource.Joystick` and the controller source mode would be `SteamInputControllerSourceMode.Dpad`. The mode also changes the input data received by any associated actions.

These constants are referenced by the following structs:

* [SteamInputAnalogActionData](input#steaminputanalogactiondata)
* [SteamInputActionEvent](input#steaminputactionevent)

<br>

|Member|Description|
|----|----|
|`None`|No input mode.|
|`Dpad`|A digital pad -- four digital directional buttons fused together in a cross pattern, such that only one button from each axis can be pressed at any given time.|
|`Buttons`|Buttons.|
|`FourButtons`|Four digital face buttons, any of which can be pressed simultaneously.|
|`AbsoluteMouse`|AbsoluteMouse.|
|`RelativeMouse`|RelativeMouse.|
|`JoystickMove`|JoystickMove.|
|`JoystickMouse`|JoystickMouse.|
|`JoystickCamera`|JoystickCamera.|
|`ScrollWheel`|ScrollWheel.|
|`Trigger`|Trigger.|
|`TouchMenu`|TouchMenu.|
|`MouseJoystick`|MouseJoystick.|
|`MouseRegion`|MouseRegion.|
|`RadialMenu`|RadialMenu.|
|`SingleButton`|SingleButton.|
|`Switches`|Switches.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputControllerLEDFlag

> **Steamworks Enum**: [ISteamInput::ESteamControllerLEDFlag](https://partner.steamgames.com/doc/api/ISteamInput#ESteamControllerLEDFlag)

This enum controls the colour of a Steam Controller Device's LED (if the device indeed has one).

These constants are referenced by the following functions:

* [steam_input_set_led_color](input#steam_input_set_led_color)

<br>

|Member|Description|
|----|----|
|`SetColor`|Set the colour to the specified values.|
|`RestoreUserDefault`|Restore the colour to default (out-of-game) settings.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputGlyphSize

> **Steamworks Enum**: [ESteamInputGlyphSize]()

This enum holds the different glyph sizes.

These constants are referenced by the following functions:

* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)

<br>

|Member|Description|
|----|----|
|`Small`|32x32 pixels.|
|`Medium`|128x128 pixels.|
|`Large`|256x256 pixels.|
|`Count`|Count.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputGlyphStyle

> **Steamworks Enum**: [ESteamInputGlyphStyle]()

This enum holds the different glyph styles that you can use.

These constants are referenced by the following functions:

* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)
* [steam_input_get_glyph_svg_for_action_origin](input#steam_input_get_glyph_svg_for_action_origin)

<br>

|Member|Description|
|----|----|
|`Knockout`|Face buttons will have colored labels/outlines on a knocked out background. Rest of inputs will have white detail/borders on a knocked out background.|
|`Light`|Black detail/borders on a white background.|
|`Dark`|White detail/borders on a black background.|
|`NeutralColorABXY`|ABXY Buttons will match the base style colour instead of their normal associated colour.|
|`SolidABXY`|ABXY Buttons will have a solid fill.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputConfigurationEnable

> **Steamworks Enum**: [ESteamInputConfigurationEnableType](https://partner.steamgames.com/doc/api/ISteamInput#ESteamInputConfigurationEnableType)

This enum holds the kinds of controller that Steam Input can be turned on for. [steam_input_get_session_input_configuration_settings](input#steam_input_get_session_input_configuration_settings) returns a bitmask of these values.

These constants are referenced by the following functions:

* [steam_input_get_session_input_configuration_settings](input#steam_input_get_session_input_configuration_settings)

<br>

|Member|Description|
|----|----|
|`None`|Steam Input isn't turned on for any kind of controller.|
|`Playstation`|PlayStation controllers.|
|`Xbox`|Xbox controllers.|
|`Generic`|Generic controllers.|
|`Switch`|Nintendo Switch controllers.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputHapticLocation

> **Steamworks Enum**: [EControllerHapticLocation](https://partner.steamgames.com/doc/api/ISteamInput#EControllerHapticLocation)

This enum holds the haptic actuators [steam_input_trigger_simple_haptic_event](input#steam_input_trigger_simple_haptic_event) can pulse.

These constants are referenced by the following functions:

* [steam_input_trigger_simple_haptic_event](input#steam_input_trigger_simple_haptic_event)

<br>

|Member|Description|
|----|----|
|`Left`|The left actuator.|
|`Right`|The right actuator.|
|`Both`|Both actuators.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputControllerPad

> **Steamworks Enum**: [ESteamControllerPad](https://partner.steamgames.com/doc/api/ISteamInput#ESteamControllerPad)

This enum holds the pads and grips of a Steam Controller that the legacy haptic pulse functions can target.

These constants are referenced by the following functions:

* [steam_input_trigger_haptic_pulse_legacy](input#steam_input_trigger_haptic_pulse_legacy)
* [steam_input_trigger_repeated_haptic_pulse_legacy](input#steam_input_trigger_repeated_haptic_pulse_legacy)

<br>

|Member|Description|
|----|----|
|`Left`|The left pad.|
|`Right`|The right pad.|
|`Both`|Both pads.|
|`GripLeft`|The left grip.|
|`GripRight`|The right grip.|
|`GripBoth`|Both grips.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputActionEventType

> **Steamworks Enum**: [ESteamInputActionEventType](https://partner.steamgames.com/doc/api/ISteamInput#ESteamInputActionEventType)

This enum holds the kinds of action event [steam_input_set_callback_action_event](input#steam_input_set_callback_action_event) reports.

These constants are referenced by the following structs:

* [SteamInputActionEvent](input#steaminputactionevent)

<br>

|Member|Description|
|----|----|
|`DigitalAction`|A digital action changed state.|
|`AnalogAction`|An analog action changed.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputType

> **Steamworks Enum**: [ISteamInput::ESteamInputType](https://partner.steamgames.com/doc/api/ISteamInput#ESteamInputType)

This enum represents the device model for a given piece of hardware.

These constants are referenced by the following functions:

* [steam_input_get_input_type_for_handle](input#steam_input_get_input_type_for_handle)
* [steam_input_translate_action_origin](input#steam_input_translate_action_origin)

These constants are referenced by the following structs:

* [SteamInputGamepadSlotChange](input#steaminputgamepadslotchange)

<br>

|Member|Description|
|----|----|
|`Unknown`|Catch-all for unrecognized devices.|
|`SteamController`|Valve's Steam Controller.|
|`XBox360Controller`|Microsoft's XBox 360 Controller.|
|`XBoxOneController`|Microsoft's XBox One Controller.|
|`GenericGamepad`|Any generic 3rd-party XInput device.|
|`PS4Controller`|Sony's PlayStation 4 Controller.|
|`AppleMFiController`|Unused.|
|`AndroidController`|Unused.|
|`SwitchJoyConPair`|Unused.|
|`SwitchJoyConSingle`|Unused.|
|`SwitchProController`|Nintendo's Switch Pro Controller.|
|`MobileTouch`|Steam Link App's Mobile Touch Controller.|
|`PS3Controller`|Sony's PlayStation 3 Controller or PS3/PS4 compatible fight stick.|
|`PS5Controller`|Sony's PlayStation 5 Controller.|
|`SteamDeckController`|Steam Deck controller.|
|`Count`|Current number of values returned.|
|`MaximumPossibleValue`|Maximum possible value returned.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputXboxOrigin

> **Steamworks Enum**: [EXboxOrigin]()

This enum holds Xbox action origins.

These constants are referenced by the following functions:

* [steam_input_get_string_for_xbox_origin](input#steam_input_get_string_for_xbox_origin)
* [steam_input_get_glyph_for_xbox_origin](input#steam_input_get_glyph_for_xbox_origin)
* [steam_input_get_action_origin_from_xbox_origin](input#steam_input_get_action_origin_from_xbox_origin)

<br>

|Member|Description|
|----|----|
|`A`|A.|
|`B`|B.|
|`X`|X.|
|`Y`|Y.|
|`LeftBumper`|LeftBumper.|
|`RightBumper`|RightBumper.|
|`Menu`|Menu.|
|`View`|View.|
|`LeftTrigger_Pull`|LeftTrigger_Pull.|
|`LeftTrigger_Click`|LeftTrigger_Click.|
|`RightTrigger_Pull`|RightTrigger_Pull.|
|`RightTrigger_Click`|RightTrigger_Click.|
|`LeftStick_Move`|LeftStick_Move.|
|`LeftStick_Click`|LeftStick_Click.|
|`LeftStick_DPadNorth`|LeftStick_DPadNorth.|
|`LeftStick_DPadSouth`|LeftStick_DPadSouth.|
|`LeftStick_DPadWest`|LeftStick_DPadWest.|
|`LeftStick_DPadEast`|LeftStick_DPadEast.|
|`RightStick_Move`|RightStick_Move.|
|`RightStick_Click`|RightStick_Click.|
|`RightStick_DPadNorth`|RightStick_DPadNorth.|
|`RightStick_DPadSouth`|RightStick_DPadSouth.|
|`RightStick_DPadWest`|RightStick_DPadWest.|
|`RightStick_DPadEast`|RightStick_DPadEast.|
|`DPad_North`|DPad_North.|
|`DPad_South`|DPad_South.|
|`DPad_West`|DPad_West.|
|`DPad_East`|DPad_East.|
|`Count`|Count.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputActionOrigin

> **Steamworks Enum**: [ISteamInput::EInputActionOrigin](https://partner.steamgames.com/doc/api/ISteamInput#EInputActionOrigin)

This enum inputs the player binds to actions in the Steam Input Configurator. The chief purpose of these values is to direct which on-screen button glyphs should appear for a given action, such as "Press [A] to Jump".

These constants are referenced by the following functions:

* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)
* [steam_input_get_glyph_svg_for_action_origin](input#steam_input_get_glyph_svg_for_action_origin)
* [steam_input_get_string_for_action_origin](input#steam_input_get_string_for_action_origin)
* [steam_input_get_glyph_for_action_origin_legacy](input#steam_input_get_glyph_for_action_origin_legacy)
* [steam_input_get_action_origin_from_xbox_origin](input#steam_input_get_action_origin_from_xbox_origin)
* [steam_input_translate_action_origin](input#steam_input_translate_action_origin)

These constants are referenced by the following structs:

* [SteamInputActionOrigins](input#steaminputactionorigins)

<br>

|Member|Description|
|----|----|
|`None`|None.|
|`SteamController_A`|(Valve Steam Controller) digital face button A.|
|`SteamController_B`|(Valve Steam Controller) digital face button B.|
|`SteamController_X`|(Valve Steam Controller) digital face button X.|
|`SteamController_Y`|(Valve Steam Controller) digital face button Y.|
|`SteamController_LeftBumper`|(Valve Steam Controller) digital left shoulder button (aka left bumper).|
|`SteamController_RightBumper`|(Valve Steam Controller) digital right shoulder button (aka right bumper).|
|`SteamController_LeftGrip`|(Valve Steam Controller) digital left grip paddle.|
|`SteamController_RightGrip`|(Valve Steam Controller) digital right grip paddle.|
|`SteamController_Start`|(Valve Steam Controller) digital start button.|
|`SteamController_Back`|(Valve Steam Controller) digital back button.|
|`SteamController_LeftPad_Touch`|(Valve Steam Controller) left haptic touchpad, in simple contact with a finger.|
|`SteamController_LeftPad_Swipe`|(Valve Steam Controller) left haptic touchpad, touch input on any axis.|
|`SteamController_LeftPad_Click`|(Valve Steam Controller) left haptic touchpad, digital click (for the whole thing).|
|`SteamController_LeftPad_DPadNorth`|(Valve Steam Controller) left haptic touchpad, digital click (upper quadrant).|
|`SteamController_LeftPad_DPadSouth`|(Valve Steam Controller) left haptic touchpad, digital click (lower quadrant).|
|`SteamController_LeftPad_DPadWest`|(Valve Steam Controller) left haptic touchpad, digital click (left quadrant).|
|`SteamController_LeftPad_DPadEast`|(Valve Steam Controller) left haptic touchpad, digital click (right quadrant).|
|`SteamController_RightPad_Touch`|(Valve Steam Controller) right haptic touchpad, in simple contact with a finger.|
|`SteamController_RightPad_Swipe`|(Valve Steam Controller) right haptic touchpad, touch input on any axis.|
|`SteamController_RightPad_Click`|(Valve Steam Controller) right haptic touchpad, digital click (for the whole thing).|
|`SteamController_RightPad_DPadNorth`|(Valve Steam Controller) right haptic touchpad, digital click (upper quadrant).|
|`SteamController_RightPad_DPadSouth`|(Valve Steam Controller) right haptic touchpad, digital click (lower quadrant).|
|`SteamController_RightPad_DPadWest`|(Valve Steam Controller) right haptic touchpad, digital click (left quadrant).|
|`SteamController_RightPad_DPadEast`|(Valve Steam Controller) right haptic touchpad, digital click (right quadrant).|
|`SteamController_LeftTrigger_Pull`|(Valve Steam Controller) left analog trigger, pulled by any amount (analog value).|
|`SteamController_LeftTrigger_Click`|(Valve Steam Controller) left analog trigger, pulled in all the way (digital value).|
|`SteamController_RightTrigger_Pull`|(Valve Steam Controller) right analog trigger, pulled by any amount (analog value).|
|`SteamController_RightTrigger_Click`|(Valve Steam Controller) right analog trigger, pulled in all the way (digital value).|
|`SteamController_LeftStick_Move`|(Valve Steam Controller) left joystick, movement on any axis (analog value).|
|`SteamController_LeftStick_Click`|(Valve Steam Controller) left joystick, clicked in (digital value).|
|`SteamController_LeftStick_DPadNorth`|(Valve Steam Controller) left joystick, digital movement (upper quadrant).|
|`SteamController_LeftStick_DPadSouth`|(Valve Steam Controller) left joystick, digital movement (lower quadrant).|
|`SteamController_LeftStick_DPadWest`|(Valve Steam Controller) left joystick, digital movement (left quadrant).|
|`SteamController_LeftStick_DPadEast`|(Valve Steam Controller) left joystick, digital movement (right quadrant).|
|`SteamController_Gyro_Move`|(Valve Steam Controller) gyroscope, analog movement in any axis.|
|`SteamController_Gyro_Pitch`|(Valve Steam Controller) gyroscope, analog movement on the Pitch axis (point head up to ceiling, point head down to floor).|
|`SteamController_Gyro_Yaw`|(Valve Steam Controller) gyroscope, analog movement on the Yaw axis (turn head left to face one wall, turn head right to face other).|
|`SteamController_Gyro_Roll`|(Valve Steam Controller) gyroscope, analog movement on the Roll axis (tilt head left towards shoulder, tilt head right towards other).|
|`SteamController_Reserved0`|Reserved for future use.|
|`SteamController_Reserved1`|Reserved for future use.|
|`SteamController_Reserved2`|Reserved for future use.|
|`SteamController_Reserved3`|Reserved for future use.|
|`SteamController_Reserved4`|Reserved for future use.|
|`SteamController_Reserved5`|Reserved for future use.|
|`SteamController_Reserved6`|Reserved for future use.|
|`SteamController_Reserved7`|Reserved for future use.|
|`SteamController_Reserved8`|Reserved for future use.|
|`SteamController_Reserved9`|Reserved for future use.|
|`SteamController_Reserved10`|Reserved for future use.|
|`PS4_X`|(Sony Dualshock 4) digital face button X.|
|`PS4_Circle`|(Sony Dualshock 4) digital face button Circle.|
|`PS4_Triangle`|(Sony Dualshock 4) digital face button Triangle.|
|`PS4_Square`|(Sony Dualshock 4) digital face button Square.|
|`PS4_LeftBumper`|(Sony Dualshock 4) digital left shoulder button (aka left bumper).|
|`PS4_RightBumper`|(Sony Dualshock 4) digital right shoulder button (aka right bumper).|
|`PS4_Options`|(Sony Dualshock 4) digital options button (aka Start).|
|`PS4_Share`|(Sony Dualshock 4) digital share button (aka Back).|
|`PS4_LeftPad_Touch`|(Sony Dualshock 4) left half of the touchpad, in simple contact with a finger.|
|`PS4_LeftPad_Swipe`|(Sony Dualshock 4) left half of the touchpad, touch input on any axis.|
|`PS4_LeftPad_Click`|(Sony Dualshock 4) left half of the touchpad, digital click (for the whole thing).|
|`PS4_LeftPad_DPadNorth`|(Sony Dualshock 4) left half of the touchpad, digital click (upper quadrant).|
|`PS4_LeftPad_DPadSouth`|(Sony Dualshock 4) left half of the touchpad, digital click (lower quadrant).|
|`PS4_LeftPad_DPadWest`|(Sony Dualshock 4) left half of the touchpad, digital click (left quadrant).|
|`PS4_LeftPad_DPadEast`|(Sony Dualshock 4) left half of the touchpad, digital click (right quadrant).|
|`PS4_RightPad_Touch`|(Sony Dualshock 4) right half of the touchpad, in simple contact with a finger.|
|`PS4_RightPad_Swipe`|(Sony Dualshock 4) right half of the touchpad, touch input on any axis.|
|`PS4_RightPad_Click`|(Sony Dualshock 4) right half of the touchpad, digital click (for the whole thing).|
|`PS4_RightPad_DPadNorth`|(Sony Dualshock 4) right half of the touchpad, digital click (upper quadrant).|
|`PS4_RightPad_DPadSouth`|(Sony Dualshock 4) right half of the touchpad, digital click (lower quadrant).|
|`PS4_RightPad_DPadWest`|(Sony Dualshock 4) right half of the touchpad, digital click (left quadrant).|
|`PS4_RightPad_DPadEast`|(Sony Dualshock 4) right half of the touchpad, digital click (right quadrant).|
|`PS4_CenterPad_Touch`|(Sony Dualshock 4) unified touchpad, in simple contact with a finger.|
|`PS4_CenterPad_Swipe`|(Sony Dualshock 4) unified touchpad, touch input on any axis.|
|`PS4_CenterPad_Click`|(Sony Dualshock 4) unified touchpad, digital click (for the whole thing).|
|`PS4_CenterPad_DPadNorth`|(Sony Dualshock 4) unified touchpad, digital click (upper quadrant).|
|`PS4_CenterPad_DPadSouth`|(Sony Dualshock 4) unified touchpad, digital click (lower quadrant).|
|`PS4_CenterPad_DPadWest`|(Sony Dualshock 4) unified touchpad, digital click (left quadrant).|
|`PS4_CenterPad_DPadEast`|(Sony Dualshock 4) unified touchpad, digital click (right quadrant).|
|`PS4_LeftTrigger_Pull`|(Sony Dualshock 4) left analog trigger, pulled by any amount (analog value).|
|`PS4_LeftTrigger_Click`|(Sony Dualshock 4) left analog trigger, pulled in all the way (digital value).|
|`PS4_RightTrigger_Pull`|(Sony Dualshock 4) right analog trigger, pulled by any amount (analog value).|
|`PS4_RightTrigger_Click`|(Sony Dualshock 4) right analog trigger, pulled in all the way (digital value).|
|`PS4_LeftStick_Move`|(Sony Dualshock 4) left joystick, movement on any axis (analog value).|
|`PS4_LeftStick_Click`|(Sony Dualshock 4) left joystick, clicked in (digital value).|
|`PS4_LeftStick_DPadNorth`|(Sony Dualshock 4) left joystick, digital movement (upper quadrant).|
|`PS4_LeftStick_DPadSouth`|(Sony Dualshock 4) left joystick, digital movement (lower quadrant).|
|`PS4_LeftStick_DPadWest`|(Sony Dualshock 4) left joystick, digital movement (left quadrant).|
|`PS4_LeftStick_DPadEast`|(Sony Dualshock 4) left joystick, digital movement (right quadrant).|
|`PS4_RightStick_Move`|(Sony Dualshock 4) right joystick, movement on any axis (analog value).|
|`PS4_RightStick_Click`|(Sony Dualshock 4) right joystick, clicked in (digital value).|
|`PS4_RightStick_DPadNorth`|(Sony Dualshock 4) right joystick, digital movement (upper quadrant).|
|`PS4_RightStick_DPadSouth`|(Sony Dualshock 4) right joystick, digital movement (lower quadrant).|
|`PS4_RightStick_DPadWest`|(Sony Dualshock 4) right joystick, digital movement (left quadrant).|
|`PS4_RightStick_DPadEast`|(Sony Dualshock 4) right joystick, digital movement (right quadrant).|
|`PS4_DPad_North`|(Sony Dualshock 4) digital pad, pressed (upper quadrant).|
|`PS4_DPad_South`|(Sony Dualshock 4) digital pad, pressed (lower quadrant).|
|`PS4_DPad_West`|(Sony Dualshock 4) digital pad, pressed (left quadrant).|
|`PS4_DPad_East`|(Sony Dualshock 4) digital pad, pressed (right quadrant).|
|`PS4_Gyro_Move`|(Sony Dualshock 4) gyroscope, analog movement in any axis.|
|`PS4_Gyro_Pitch`|(Sony Dualshock 4) gyroscope, analog movement on the Pitch axis (point head up to ceiling, point head down to floor).|
|`PS4_Gyro_Yaw`|(Sony Dualshock 4) gyroscope, analog movement on the Yaw axis (turn head left to face one wall, turn head right to face other).|
|`PS4_Gyro_Roll`|(Sony Dualshock 4) gyroscope, analog movement on the Roll axis (tilt head left towards shoulder, tilt head right towards other shoulder).|
|`PS4_DPad_Move`|Reserved for future use.|
|`PS4_Reserved1`|Reserved for future use.|
|`PS4_Reserved2`|Reserved for future use.|
|`PS4_Reserved3`|Reserved for future use.|
|`PS4_Reserved4`|Reserved for future use.|
|`PS4_Reserved5`|Reserved for future use.|
|`PS4_Reserved6`|Reserved for future use.|
|`PS4_Reserved7`|Reserved for future use.|
|`PS4_Reserved8`|Reserved for future use.|
|`PS4_Reserved9`|Reserved for future use.|
|`PS4_Reserved10`|Reserved for future use.|
|`XBoxOne_A`|(XB1) digital face button A.|
|`XBoxOne_B`|(XB1) digital face button B.|
|`XBoxOne_X`|(XB1) digital face button Cross.|
|`XBoxOne_Y`|(XB1) digital face button Y.|
|`XBoxOne_LeftBumper`|(XB1) digital left shoulder button (aka left bumper).|
|`XBoxOne_RightBumper`|(XB1) digital right shoulder button (aka right bumper).|
|`XBoxOne_Menu`|(XB1) digital menu button (aka start).|
|`XBoxOne_View`|(XB1) digital view button (aka back).|
|`XBoxOne_LeftTrigger_Pull`|(XB1) left analog trigger, pulled by any amount (analog value).|
|`XBoxOne_LeftTrigger_Click`|(XB1) left analog trigger, pulled in all the way (digital value).|
|`XBoxOne_RightTrigger_Pull`|(XB1) right analog trigger, pulled by any amount (analog value).|
|`XBoxOne_RightTrigger_Click`|(XB1) right analog trigger, pulled in all the way (digital value).|
|`XBoxOne_LeftStick_Move`|(XB1) left joystick, movement on any axis (analog value).|
|`XBoxOne_LeftStick_Click`|(XB1) left joystick, clicked in (digital value).|
|`XBoxOne_LeftStick_DPadNorth`|(XB1) left joystick, digital movement (upper quadrant).|
|`XBoxOne_LeftStick_DPadSouth`|(XB1) left joystick, digital movement (lower quadrant).|
|`XBoxOne_LeftStick_DPadWest`|(XB1) left joystick, digital movement (left quadrant).|
|`XBoxOne_LeftStick_DPadEast`|(XB1) left joystick, digital movement (right quadrant).|
|`XBoxOne_RightStick_Move`|(XB1) right joystick, movement on any axis (analog value).|
|`XBoxOne_RightStick_Click`|(XB1) right joystick, clicked in (digital value).|
|`XBoxOne_RightStick_DPadNorth`|(XB1) right joystick, digital movement (upper quadrant).|
|`XBoxOne_RightStick_DPadSouth`|(XB1) right joystick, digital movement (lower quadrant).|
|`XBoxOne_RightStick_DPadWest`|(XB1) right joystick, digital movement (left quadrant).|
|`XBoxOne_RightStick_DPadEast`|(XB1) right joystick, digital movement (right quadrant).|
|`XBoxOne_DPad_North`|(XB1) digital pad, pressed (upper quadrant).|
|`XBoxOne_DPad_South`|(XB1) digital pad, pressed (lower quadrant).|
|`XBoxOne_DPad_West`|(XB1) digital pad, pressed (left quadrant).|
|`XBoxOne_DPad_East`|(XB1) digital pad, pressed (right quadrant).|
|`XBoxOne_DPad_Move`|Reserved for future use.|
|`XBoxOne_LeftGrip_Lower`|Reserved for future use.|
|`XBoxOne_LeftGrip_Upper`|Reserved for future use.|
|`XBoxOne_RightGrip_Lower`|Reserved for future use.|
|`XBoxOne_RightGrip_Upper`|Reserved for future use.|
|`XBoxOne_Share`|Reserved for future use.|
|`XBoxOne_Reserved6`|Reserved for future use.|
|`XBoxOne_Reserved7`|Reserved for future use.|
|`XBoxOne_Reserved8`|Reserved for future use.|
|`XBoxOne_Reserved9`|Reserved for future use.|
|`XBoxOne_Reserved10`|Reserved for future use.|
|`XBox360_A`|(X360) digital face button A.|
|`XBox360_B`|(X360) digital face button B.|
|`XBox360_X`|(X360) digital face button X.|
|`XBox360_Y`|(X360) digital face button Y.|
|`XBox360_LeftBumper`|(X360) digital left shoulder button (aka left bumper).|
|`XBox360_RightBumper`|(X360) digital right shoulder button (aka right bumper).|
|`XBox360_Start`|(X360) digital start button.|
|`XBox360_Back`|(X360) digital back button.|
|`XBox360_LeftTrigger_Pull`|(X360) left analog trigger, pulled by any amount (analog value).|
|`XBox360_LeftTrigger_Click`|(X360) left analog trigger, pulled in all the way (digital value).|
|`XBox360_RightTrigger_Pull`|(X360) right analog trigger, pulled by any amount (analog value).|
|`XBox360_RightTrigger_Click`|(X360) right analog trigger, pulled in all the way (digital value).|
|`XBox360_LeftStick_Move`|(X360) left joystick, movement on any axis (analog value).|
|`XBox360_LeftStick_Click`|(X360) left joystick, clicked in (digital value).|
|`XBox360_LeftStick_DPadNorth`|(X360) left joystick, digital movement (upper quadrant).|
|`XBox360_LeftStick_DPadSouth`|(X360) left joystick, digital movement (lower quadrant).|
|`XBox360_LeftStick_DPadWest`|(X360) left joystick, digital movement (left quadrant).|
|`XBox360_LeftStick_DPadEast`|(X360) left joystick, digital movement (right quadrant).|
|`XBox360_RightStick_Move`|(X360) right joystick, movement on any axis (analog value).|
|`XBox360_RightStick_Click`|(X360) right joystick, clicked in (digital value).|
|`XBox360_RightStick_DPadNorth`|(X360) right joystick, digital movement (upper quadrant).|
|`XBox360_RightStick_DPadSouth`|(X360) right joystick, digital movement (lower quadrant).|
|`XBox360_RightStick_DPadWest`|(X360) right joystick, digital movement (left quadrant).|
|`XBox360_RightStick_DPadEast`|(X360) right joystick, digital movement (right quadrant).|
|`XBox360_DPad_North`|(X360) digital pad, pressed (upper quadrant).|
|`XBox360_DPad_South`|(X360) digital pad, pressed (lower quadrant).|
|`XBox360_DPad_West`|(X360) digital pad, pressed (left quadrant).|
|`XBox360_DPad_East`|(X360) digital pad, pressed (right quadrant).|
|`XBox360_DPad_Move`|Reserved for future use.|
|`XBox360_Reserved1`|Reserved for future use.|
|`XBox360_Reserved2`|Reserved for future use.|
|`XBox360_Reserved3`|Reserved for future use.|
|`XBox360_Reserved4`|Reserved for future use.|
|`XBox360_Reserved5`|Reserved for future use.|
|`XBox360_Reserved6`|Reserved for future use.|
|`XBox360_Reserved7`|Reserved for future use.|
|`XBox360_Reserved8`|Reserved for future use.|
|`XBox360_Reserved9`|Reserved for future use.|
|`XBox360_Reserved10`|Reserved for future use.|
|`Switch_A`|(Nintendo Switch Pro) digital face button A.|
|`Switch_B`|(Nintendo Switch Pro) digital face button B.|
|`Switch_X`|(Nintendo Switch Pro) digital face button X.|
|`Switch_Y`|(Nintendo Switch Pro) digital face button Y.|
|`Switch_LeftBumper`|(Nintendo Switch Pro) digital left shoulder button (aka left bumper).|
|`Switch_RightBumper`|(Nintendo Switch Pro) digital right shoulder button (aka right bumper).|
|`Switch_Plus`|(Nintendo Switch Pro) plus button.|
|`Switch_Minus`|(Nintendo Switch Pro) minus button.|
|`Switch_Capture`|(Nintendo Switch Pro) digital capture button.|
|`Switch_LeftTrigger_Pull`|(Nintendo Switch Pro) left trigger, clicked.|
|`Switch_LeftTrigger_Click`|(Nintendo Switch Pro) left trigger, clicked (same as previous value).|
|`Switch_RightTrigger_Pull`|(Nintendo Switch Pro) right trigger, clicked.|
|`Switch_RightTrigger_Click`|(Nintendo Switch Pro) right trigger, clicked (same as previous value).|
|`Switch_LeftStick_Move`|(Nintendo Switch Pro) left joystick, movement on any axis (analog value).|
|`Switch_LeftStick_Click`|(Nintendo Switch Pro) left joystick, clicked in (digital value).|
|`Switch_LeftStick_DPadNorth`|(Nintendo Switch Pro) left joystick, digital movement (upper quadrant).|
|`Switch_LeftStick_DPadSouth`|(Nintendo Switch Pro) left joystick, digital movement (lower quadrant).|
|`Switch_LeftStick_DPadWest`|(Nintendo Switch Pro) left joystick, digital movement (left quadrant).|
|`Switch_LeftStick_DPadEast`|(Nintendo Switch Pro) left joystick, digital movement (right quadrant).|
|`Switch_RightStick_Move`|(Nintendo Switch Pro) right joystick, movement on any axis (analog value).|
|`Switch_RightStick_Click`|(Nintendo Switch Pro) right joystick, clicked in (digital value).|
|`Switch_RightStick_DPadNorth`|(Nintendo Switch Pro) right joystick, digital movement (upper quadrant).|
|`Switch_RightStick_DPadSouth`|(Nintendo Switch Pro) right joystick, digital movement (lower quadrant).|
|`Switch_RightStick_DPadWest`|(Nintendo Switch Pro) right joystick, digital movement (left quadrant).|
|`Switch_RightStick_DPadEast`|(Nintendo Switch Pro) right joystick, digital movement (right quadrant).|
|`Switch_DPad_North`|(Nintendo Switch Pro) digital pad, pressed (upper quadrant).|
|`Switch_DPad_South`|(Nintendo Switch Pro) digital pad, pressed (lower quadrant).|
|`Switch_DPad_West`|(Nintendo Switch Pro) digital pad, pressed (left quadrant).|
|`Switch_DPad_East`|(Nintendo Switch Pro) digital pad, pressed (right quadrant).|
|`Switch_ProGyro_Move`|(Nintendo Switch Pro) gyroscope, analog movement in any axis.|
|`Switch_ProGyro_Pitch`|(Nintendo Switch Pro) gyroscope, analog movement on the Pitch axis (point head up to ceiling, point head down to floor).|
|`Switch_ProGyro_Yaw`|(Nintendo Switch Pro) gyroscope, analog movement on the Yaw axis (turn head left to face one wall, turn head right to face other).|
|`Switch_ProGyro_Roll`|(Nintendo Switch Pro) gyroscope, analog movement on the Roll axis (tilt head left towards shoulder, tilt head right towards other shoulder).|
|`Switch_DPad_Move`|Reserved for future use.|
|`Switch_Reserved1`|Reserved for future use.|
|`Switch_Reserved2`|Reserved for future use.|
|`Switch_Reserved3`|Reserved for future use.|
|`Switch_Reserved4`|Reserved for future use.|
|`Switch_Reserved5`|Reserved for future use.|
|`Switch_Reserved6`|Reserved for future use.|
|`Switch_Reserved7`|Reserved for future use.|
|`Switch_Reserved8`|Reserved for future use.|
|`Switch_Reserved9`|Reserved for future use.|
|`Switch_Reserved10`|Reserved for future use.|
|`Switch_RightGyro_Move`|Switch_RightGyro_Move.|
|`Switch_RightGyro_Pitch`|Switch_RightGyro_Pitch.|
|`Switch_RightGyro_Yaw`|Switch_RightGyro_Yaw.|
|`Switch_RightGyro_Roll`|Switch_RightGyro_Roll.|
|`Switch_LeftGyro_Move`|Switch_LeftGyro_Move.|
|`Switch_LeftGyro_Pitch`|Switch_LeftGyro_Pitch.|
|`Switch_LeftGyro_Yaw`|Switch_LeftGyro_Yaw.|
|`Switch_LeftGyro_Roll`|Switch_LeftGyro_Roll.|
|`Switch_LeftGrip_Lower`|Switch_LeftGrip_Lower.|
|`Switch_LeftGrip_Upper`|Switch_LeftGrip_Upper.|
|`Switch_RightGrip_Lower`|Switch_RightGrip_Lower.|
|`Switch_RightGrip_Upper`|Switch_RightGrip_Upper.|
|`Switch_JoyConButton_N`|Switch_JoyConButton_N.|
|`Switch_JoyConButton_E`|Switch_JoyConButton_E.|
|`Switch_JoyConButton_S`|Switch_JoyConButton_S.|
|`Switch_JoyConButton_W`|Switch_JoyConButton_W.|
|`Switch_Reserved15`|Switch_Reserved15.|
|`Switch_Reserved16`|Switch_Reserved16.|
|`Switch_Reserved17`|Switch_Reserved17.|
|`Switch_Reserved18`|Switch_Reserved18.|
|`Switch_Reserved19`|Switch_Reserved19.|
|`Switch_Reserved20`|Switch_Reserved20.|
|`PS5_X`|PS5_X.|
|`PS5_Circle`|PS5_Circle.|
|`PS5_Triangle`|PS5_Triangle.|
|`PS5_Square`|PS5_Square.|
|`PS5_LeftBumper`|PS5_LeftBumper.|
|`PS5_RightBumper`|PS5_RightBumper.|
|`PS5_Option`|PS5_Option.|
|`PS5_Create`|PS5_Create.|
|`PS5_Mute`|PS5_Mute.|
|`PS5_LeftPad_Touch`|PS5_LeftPad_Touch.|
|`PS5_LeftPad_Swipe`|PS5_LeftPad_Swipe.|
|`PS5_LeftPad_Click`|PS5_LeftPad_Click.|
|`PS5_LeftPad_DPadNorth`|PS5_LeftPad_DPadNorth.|
|`PS5_LeftPad_DPadSouth`|PS5_LeftPad_DPadSouth.|
|`PS5_LeftPad_DPadWest`|PS5_LeftPad_DPadWest.|
|`PS5_LeftPad_DPadEast`|PS5_LeftPad_DPadEast.|
|`PS5_RightPad_Touch`|PS5_RightPad_Touch.|
|`PS5_RightPad_Swipe`|PS5_RightPad_Swipe.|
|`PS5_RightPad_Click`|PS5_RightPad_Click.|
|`PS5_RightPad_DPadNorth`|PS5_RightPad_DPadNorth.|
|`PS5_RightPad_DPadSouth`|PS5_RightPad_DPadSouth.|
|`PS5_RightPad_DPadWest`|PS5_RightPad_DPadWest.|
|`PS5_RightPad_DPadEast`|PS5_RightPad_DPadEast.|
|`PS5_CenterPad_Touch`|PS5_CenterPad_Touch.|
|`PS5_CenterPad_Swipe`|PS5_CenterPad_Swipe.|
|`PS5_CenterPad_Click`|PS5_CenterPad_Click.|
|`PS5_CenterPad_DPadNorth`|PS5_CenterPad_DPadNorth.|
|`PS5_CenterPad_DPadSouth`|PS5_CenterPad_DPadSouth.|
|`PS5_CenterPad_DPadWest`|PS5_CenterPad_DPadWest.|
|`PS5_CenterPad_DPadEast`|PS5_CenterPad_DPadEast.|
|`PS5_LeftTrigger_Pull`|PS5_LeftTrigger_Pull.|
|`PS5_LeftTrigger_Click`|PS5_LeftTrigger_Click.|
|`PS5_RightTrigger_Pull`|PS5_RightTrigger_Pull.|
|`PS5_RightTrigger_Click`|PS5_RightTrigger_Click.|
|`PS5_LeftStick_Move`|PS5_LeftStick_Move.|
|`PS5_LeftStick_Click`|PS5_LeftStick_Click.|
|`PS5_LeftStick_DPadNorth`|PS5_LeftStick_DPadNorth.|
|`PS5_LeftStick_DPadSouth`|PS5_LeftStick_DPadSouth.|
|`PS5_LeftStick_DPadWest`|PS5_LeftStick_DPadWest.|
|`PS5_LeftStick_DPadEast`|PS5_LeftStick_DPadEast.|
|`PS5_RightStick_Move`|PS5_RightStick_Move.|
|`PS5_RightStick_Click`|PS5_RightStick_Click.|
|`PS5_RightStick_DPadNorth`|PS5_RightStick_DPadNorth.|
|`PS5_RightStick_DPadSouth`|PS5_RightStick_DPadSouth.|
|`PS5_RightStick_DPadWest`|PS5_RightStick_DPadWest.|
|`PS5_RightStick_DPadEast`|PS5_RightStick_DPadEast.|
|`PS5_DPad_North`|PS5_DPad_North.|
|`PS5_DPad_South`|PS5_DPad_South.|
|`PS5_DPad_West`|PS5_DPad_West.|
|`PS5_DPad_East`|PS5_DPad_East.|
|`PS5_Gyro_Move`|PS5_Gyro_Move.|
|`PS5_Gyro_Pitch`|PS5_Gyro_Pitch.|
|`PS5_Gyro_Yaw`|PS5_Gyro_Yaw.|
|`PS5_Gyro_Roll`|PS5_Gyro_Roll.|
|`PS5_DPad_Move`|PS5_DPad_Move.|
|`PS5_LeftGrip`|PS5_LeftGrip.|
|`PS5_RightGrip`|PS5_RightGrip.|
|`PS5_LeftFn`|PS5_LeftFn.|
|`PS5_RightFn`|PS5_RightFn.|
|`PS5_Reserved5`|PS5_Reserved5.|
|`PS5_Reserved6`|PS5_Reserved6.|
|`PS5_Reserved7`|PS5_Reserved7.|
|`PS5_Reserved8`|PS5_Reserved8.|
|`PS5_Reserved9`|PS5_Reserved9.|
|`PS5_Reserved10`|PS5_Reserved10.|
|`PS5_Reserved11`|PS5_Reserved11.|
|`PS5_Reserved12`|PS5_Reserved12.|
|`PS5_Reserved13`|PS5_Reserved13.|
|`PS5_Reserved14`|PS5_Reserved14.|
|`PS5_Reserved15`|PS5_Reserved15.|
|`PS5_Reserved16`|PS5_Reserved16.|
|`PS5_Reserved17`|PS5_Reserved17.|
|`PS5_Reserved18`|PS5_Reserved18.|
|`PS5_Reserved19`|PS5_Reserved19.|
|`PS5_Reserved20`|PS5_Reserved20.|
|`SteamDeck_A`|SteamDeck_A.|
|`SteamDeck_B`|SteamDeck_B.|
|`SteamDeck_X`|SteamDeck_X.|
|`SteamDeck_Y`|SteamDeck_Y.|
|`SteamDeck_L1`|SteamDeck_L1.|
|`SteamDeck_R1`|SteamDeck_R1.|
|`SteamDeck_Menu`|SteamDeck_Menu.|
|`SteamDeck_View`|SteamDeck_View.|
|`SteamDeck_LeftPad_Touch`|SteamDeck_LeftPad_Touch.|
|`SteamDeck_LeftPad_Swipe`|SteamDeck_LeftPad_Swipe.|
|`SteamDeck_LeftPad_Click`|SteamDeck_LeftPad_Click.|
|`SteamDeck_LeftPad_DPadNorth`|SteamDeck_LeftPad_DPadNorth.|
|`SteamDeck_LeftPad_DPadSouth`|SteamDeck_LeftPad_DPadSouth.|
|`SteamDeck_LeftPad_DPadWest`|SteamDeck_LeftPad_DPadWest.|
|`SteamDeck_LeftPad_DPadEast`|SteamDeck_LeftPad_DPadEast.|
|`SteamDeck_RightPad_Touch`|SteamDeck_RightPad_Touch.|
|`SteamDeck_RightPad_Swipe`|SteamDeck_RightPad_Swipe.|
|`SteamDeck_RightPad_Click`|SteamDeck_RightPad_Click.|
|`SteamDeck_RightPad_DPadNorth`|SteamDeck_RightPad_DPadNorth.|
|`SteamDeck_RightPad_DPadSouth`|SteamDeck_RightPad_DPadSouth.|
|`SteamDeck_RightPad_DPadWest`|SteamDeck_RightPad_DPadWest.|
|`SteamDeck_RightPad_DPadEast`|SteamDeck_RightPad_DPadEast.|
|`SteamDeck_L2_SoftPull`|SteamDeck_L2_SoftPull.|
|`SteamDeck_L2`|SteamDeck_L2.|
|`SteamDeck_R2_SoftPull`|SteamDeck_R2_SoftPull.|
|`SteamDeck_R2`|SteamDeck_R2.|
|`SteamDeck_LeftStick_Move`|SteamDeck_LeftStick_Move.|
|`SteamDeck_L3`|SteamDeck_L3.|
|`SteamDeck_LeftStick_DPadNorth`|SteamDeck_LeftStick_DPadNorth.|
|`SteamDeck_LeftStick_DPadSouth`|SteamDeck_LeftStick_DPadSouth.|
|`SteamDeck_LeftStick_DPadWest`|SteamDeck_LeftStick_DPadWest.|
|`SteamDeck_LeftStick_DPadEast`|SteamDeck_LeftStick_DPadEast.|
|`SteamDeck_LeftStick_Touch`|SteamDeck_LeftStick_Touch.|
|`SteamDeck_RightStick_Move`|SteamDeck_RightStick_Move.|
|`SteamDeck_R3`|SteamDeck_R3.|
|`SteamDeck_RightStick_DPadNorth`|SteamDeck_RightStick_DPadNorth.|
|`SteamDeck_RightStick_DPadSouth`|SteamDeck_RightStick_DPadSouth.|
|`SteamDeck_RightStick_DPadWest`|SteamDeck_RightStick_DPadWest.|
|`SteamDeck_RightStick_DPadEast`|SteamDeck_RightStick_DPadEast.|
|`SteamDeck_RightStick_Touch`|SteamDeck_RightStick_Touch.|
|`SteamDeck_L4`|SteamDeck_L4.|
|`SteamDeck_R4`|SteamDeck_R4.|
|`SteamDeck_L5`|SteamDeck_L5.|
|`SteamDeck_R5`|SteamDeck_R5.|
|`SteamDeck_DPad_Move`|SteamDeck_DPad_Move.|
|`SteamDeck_DPad_North`|SteamDeck_DPad_North.|
|`SteamDeck_DPad_South`|SteamDeck_DPad_South.|
|`SteamDeck_DPad_West`|SteamDeck_DPad_West.|
|`SteamDeck_DPad_East`|SteamDeck_DPad_East.|
|`SteamDeck_Gyro_Move`|SteamDeck_Gyro_Move.|
|`SteamDeck_Gyro_Pitch`|SteamDeck_Gyro_Pitch.|
|`SteamDeck_Gyro_Yaw`|SteamDeck_Gyro_Yaw.|
|`SteamDeck_Gyro_Roll`|SteamDeck_Gyro_Roll.|
|`SteamDeck_Reserved1`|SteamDeck_Reserved1.|
|`SteamDeck_Reserved2`|SteamDeck_Reserved2.|
|`SteamDeck_Reserved3`|SteamDeck_Reserved3.|
|`SteamDeck_Reserved4`|SteamDeck_Reserved4.|
|`SteamDeck_Reserved5`|SteamDeck_Reserved5.|
|`SteamDeck_Reserved6`|SteamDeck_Reserved6.|
|`SteamDeck_Reserved7`|SteamDeck_Reserved7.|
|`SteamDeck_Reserved8`|SteamDeck_Reserved8.|
|`SteamDeck_Reserved9`|SteamDeck_Reserved9.|
|`SteamDeck_Reserved10`|SteamDeck_Reserved10.|
|`SteamDeck_Reserved11`|SteamDeck_Reserved11.|
|`SteamDeck_Reserved12`|SteamDeck_Reserved12.|
|`SteamDeck_Reserved13`|SteamDeck_Reserved13.|
|`SteamDeck_Reserved14`|SteamDeck_Reserved14.|
|`SteamDeck_Reserved15`|SteamDeck_Reserved15.|
|`SteamDeck_Reserved16`|SteamDeck_Reserved16.|
|`SteamDeck_Reserved17`|SteamDeck_Reserved17.|
|`SteamDeck_Reserved18`|SteamDeck_Reserved18.|
|`SteamDeck_Reserved19`|SteamDeck_Reserved19.|
|`SteamDeck_Reserved20`|SteamDeck_Reserved20.|
|`Horipad_M1`|Horipad_M1.|
|`Horipad_M2`|Horipad_M2.|
|`Horipad_L4`|Horipad_L4.|
|`Horipad_R4`|Horipad_R4.|
|`LenovoLegionGo_A`|LenovoLegionGo_A.|
|`LenovoLegionGo_B`|LenovoLegionGo_B.|
|`LenovoLegionGo_X`|LenovoLegionGo_X.|
|`LenovoLegionGo_Y`|LenovoLegionGo_Y.|
|`LenovoLegionGo_LB`|LenovoLegionGo_LB.|
|`LenovoLegionGo_RB`|LenovoLegionGo_RB.|
|`LenovoLegionGo_Menu`|LenovoLegionGo_Menu.|
|`LenovoLegionGo_View`|LenovoLegionGo_View.|
|`LenovoLegionGo_LeftPad_Touch`|LenovoLegionGo_LeftPad_Touch.|
|`LenovoLegionGo_LeftPad_Swipe`|LenovoLegionGo_LeftPad_Swipe.|
|`LenovoLegionGo_LeftPad_Click`|LenovoLegionGo_LeftPad_Click.|
|`LenovoLegionGo_LeftPad_DPadNorth`|LenovoLegionGo_LeftPad_DPadNorth.|
|`LenovoLegionGo_LeftPad_DPadSouth`|LenovoLegionGo_LeftPad_DPadSouth.|
|`LenovoLegionGo_LeftPad_DPadWest`|LenovoLegionGo_LeftPad_DPadWest.|
|`LenovoLegionGo_LeftPad_DPadEast`|LenovoLegionGo_LeftPad_DPadEast.|
|`LenovoLegionGo_RightPad_Touch`|LenovoLegionGo_RightPad_Touch.|
|`LenovoLegionGo_RightPad_Swipe`|LenovoLegionGo_RightPad_Swipe.|
|`LenovoLegionGo_RightPad_Click`|LenovoLegionGo_RightPad_Click.|
|`LenovoLegionGo_RightPad_DPadNorth`|LenovoLegionGo_RightPad_DPadNorth.|
|`LenovoLegionGo_RightPad_DPadSouth`|LenovoLegionGo_RightPad_DPadSouth.|
|`LenovoLegionGo_RightPad_DPadWest`|LenovoLegionGo_RightPad_DPadWest.|
|`LenovoLegionGo_RightPad_DPadEast`|LenovoLegionGo_RightPad_DPadEast.|
|`LenovoLegionGo_LT_SoftPull`|LenovoLegionGo_LT_SoftPull.|
|`LenovoLegionGo_LT`|LenovoLegionGo_LT.|
|`LenovoLegionGo_RT_SoftPull`|LenovoLegionGo_RT_SoftPull.|
|`LenovoLegionGo_RT`|LenovoLegionGo_RT.|
|`LenovoLegionGo_LeftStick_Move`|LenovoLegionGo_LeftStick_Move.|
|`LenovoLegionGo_LS`|LenovoLegionGo_LS.|
|`LenovoLegionGo_LeftStick_DPadNorth`|LenovoLegionGo_LeftStick_DPadNorth.|
|`LenovoLegionGo_LeftStick_DPadSouth`|LenovoLegionGo_LeftStick_DPadSouth.|
|`LenovoLegionGo_LeftStick_DPadWest`|LenovoLegionGo_LeftStick_DPadWest.|
|`LenovoLegionGo_LeftStick_DPadEast`|LenovoLegionGo_LeftStick_DPadEast.|
|`LenovoLegionGo_RightStick_Move`|LenovoLegionGo_RightStick_Move.|
|`LenovoLegionGo_RS`|LenovoLegionGo_RS.|
|`LenovoLegionGo_RightStick_DPadNorth`|LenovoLegionGo_RightStick_DPadNorth.|
|`LenovoLegionGo_RightStick_DPadSouth`|LenovoLegionGo_RightStick_DPadSouth.|
|`LenovoLegionGo_RightStick_DPadWest`|LenovoLegionGo_RightStick_DPadWest.|
|`LenovoLegionGo_RightStick_DPadEast`|LenovoLegionGo_RightStick_DPadEast.|
|`LenovoLegionGo_Y1`|LenovoLegionGo_Y1.|
|`LenovoLegionGo_Y2`|LenovoLegionGo_Y2.|
|`LenovoLegionGo_DPad_Move`|LenovoLegionGo_DPad_Move.|
|`LenovoLegionGo_DPad_North`|LenovoLegionGo_DPad_North.|
|`LenovoLegionGo_DPad_South`|LenovoLegionGo_DPad_South.|
|`LenovoLegionGo_DPad_West`|LenovoLegionGo_DPad_West.|
|`LenovoLegionGo_DPad_East`|LenovoLegionGo_DPad_East.|
|`LenovoLegionGo_Gyro_Move`|LenovoLegionGo_Gyro_Move.|
|`LenovoLegionGo_Gyro_Pitch`|LenovoLegionGo_Gyro_Pitch.|
|`LenovoLegionGo_Gyro_Yaw`|LenovoLegionGo_Gyro_Yaw.|
|`LenovoLegionGo_Gyro_Roll`|LenovoLegionGo_Gyro_Roll.|
|`LenovoLegionGo_Reserved1`|LenovoLegionGo_Reserved1.|
|`LenovoLegionGo_Reserved2`|LenovoLegionGo_Reserved2.|
|`LenovoLegionGo_Reserved3`|LenovoLegionGo_Reserved3.|
|`LenovoLegionGo_Reserved4`|LenovoLegionGo_Reserved4.|
|`LenovoLegionGo_Reserved5`|LenovoLegionGo_Reserved5.|
|`LenovoLegionGo_Reserved6`|LenovoLegionGo_Reserved6.|
|`LenovoLegionGo_Reserved7`|LenovoLegionGo_Reserved7.|
|`LenovoLegionGo_Reserved8`|LenovoLegionGo_Reserved8.|
|`LenovoLegionGo_Reserved9`|LenovoLegionGo_Reserved9.|
|`LenovoLegionGo_Reserved10`|LenovoLegionGo_Reserved10.|
|`LenovoLegionGo_Reserved11`|LenovoLegionGo_Reserved11.|
|`LenovoLegionGo_Reserved12`|LenovoLegionGo_Reserved12.|
|`LenovoLegionGo_Reserved13`|LenovoLegionGo_Reserved13.|
|`LenovoLegionGo_Reserved14`|LenovoLegionGo_Reserved14.|
|`LenovoLegionGo_Reserved15`|LenovoLegionGo_Reserved15.|
|`LenovoLegionGo_Reserved16`|LenovoLegionGo_Reserved16.|
|`LenovoLegionGo_Reserved17`|LenovoLegionGo_Reserved17.|
|`LenovoLegionGo_Reserved18`|LenovoLegionGo_Reserved18.|
|`LenovoLegionGo_Reserved19`|LenovoLegionGo_Reserved19.|
|`LenovoLegionGo_Reserved20`|LenovoLegionGo_Reserved20.|
|`Generic_L4`|Generic_L4.|
|`Generic_R4`|Generic_R4.|
|`Generic_L5`|Generic_L5.|
|`Generic_R5`|Generic_R5.|
|`Generic_PL`|Generic_PL.|
|`Generic_PR`|Generic_PR.|
|`Generic_C`|Generic_C.|
|`Generic_Z`|Generic_Z.|
|`Generic_MISC1`|Generic_MISC1.|
|`Generic_MISC2`|Generic_MISC2.|
|`Generic_MISC3`|Generic_MISC3.|
|`Generic_MISC4`|Generic_MISC4.|
|`Generic_MISC5`|Generic_MISC5.|
|`Generic_MISC6`|Generic_MISC6.|
|`Generic_MISC7`|Generic_MISC7.|
|`Generic_MISC8`|Generic_MISC8.|
|`Count`|The number of values in this enum, useful for iterating.|
|`MaximumPossibleValue`|The number of values in this enum, useful for iterating.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectTriggerMask



<br>

|Member|Description|
|----|----|
|`L2`||
|`R2`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectMode



These constants are referenced by the following structs:

* [SteamInputTriggerEffectCommand](input#steaminputtriggereffectcommand)

<br>

|Member|Description|
|----|----|
|`OFF`||
|`FEEDBACK`||
|`WEAPON`||
|`VIBRATION`||
|`MULTIPLE_POSITION_FEEDBACK`||
|`SLOPE_FEEDBACK`||
|`MULTIPLE_POSITION_VIBRATION`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputAnalogActionData

> **Steamworks Struct**: [ISteamInput::InputAnalogActionData_t](https://partner.steamgames.com/doc/api/ISteamInput#InputAnalogActionData_t)

This struct holds the current state of an analog action.

This struct is referenced by the following functions:

* [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data)

<br>

|Member|Type|Description|
|----|----|----|
|mode|[SteamInputControllerSourceMode](input#steaminputcontrollersourcemode)|The type of data coming from this action, this will match what was specified in the action set's VDF definition.|
|x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current state of this action on the horizontal axis.|
|y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current state of this action on the vertical axis.|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not this action is currently available to be bound in the active action set. If it is not available, OR does not belong to the active action set, this will be `false`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputDigitalActionData

> **Steamworks Struct**: [ISteamInput:InputDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamInput#InputDigitalActionData_t)

This struct holds the current state of a digital action.

This struct is referenced by the following functions:

* [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data)

<br>

|Member|Type|Description|
|----|----|----|
|state|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current state of this action; `true` if the action is currently pressed, otherwise `false`.|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not this action is currently available to be bound in the active action set.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputMotionData

> **Steamworks Struct**: [ISteamInput::InputMotionData_t](https://partner.steamgames.com/doc/api/ISteamInput#InputMotionData_t)

This struct holds the current state of a device's motion sensor(s).

This struct is referenced by the following functions:

* [steam_input_get_motion_data](input#steam_input_get_motion_data)

<br>

|Member|Type|Description|
|----|----|----|
|rot_quat_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Sensor-fused absolute rotation (will drift in heading), x axis.|
|rot_quat_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Sensor-fused absolute rotation (will drift in heading), y axis.|
|rot_quat_z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Sensor-fused absolute rotation (will drift in heading), z axis.|
|rot_quat_w|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Sensor-fused absolute rotation (will drift in heading), w axis.|
|pos_accel_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Positional acceleration, x axis.|
|pos_accel_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Positional acceleration, y axis.|
|pos_accel_z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Positional acceleration, z axis.|
|rot_vel_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Angular velocity, x axis.|
|rot_vel_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Angular velocity, y axis.|
|rot_vel_z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Angular velocity, z axis.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputActionOrigins

> **Steamworks Struct**: N / A

This struct holds the information returned by [steam_input_get_analog_action_origins](input#steam_input_get_analog_action_origins) and [steam_input_get_digital_action_origins](input#steam_input_get_digital_action_origins).

This struct is referenced by the following functions:

* [steam_input_get_analog_action_origins](input#steam_input_get_analog_action_origins)
* [steam_input_get_digital_action_origins](input#steam_input_get_digital_action_origins)

<br>

|Member|Type|Description|
|----|----|----|
|origins|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamInputActionOrigin](input#steaminputactionorigin)|An array of action origins.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputDeviceBindingRevision

> **Steamworks Struct**: N / A

This struct holds the information returned by [steam_input_get_device_binding_revision](input#steam_input_get_device_binding_revision).

This struct is referenced by the following functions:

* [steam_input_get_device_binding_revision](input#steam_input_get_device_binding_revision)

<br>

|Member|Type|Description|
|----|----|----|
|major|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Major binding revision.|
|minor|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Minor binding revision.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectFeedbackParam



This struct is referenced by the following structs:

* [SteamInputTriggerEffectCommandData](input#steaminputtriggereffectcommanddata)

<br>

|Member|Type|Description|
|----|----|----|
|position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|strength|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectWeaponParam



This struct is referenced by the following structs:

* [SteamInputTriggerEffectCommandData](input#steaminputtriggereffectcommanddata)

<br>

|Member|Type|Description|
|----|----|----|
|start_position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|end_position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|strength|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectVibrationParam



This struct is referenced by the following structs:

* [SteamInputTriggerEffectCommandData](input#steaminputtriggereffectcommanddata)

<br>

|Member|Type|Description|
|----|----|----|
|position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|amplitude|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|frequency|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectMultiplePositionFeedbackParam



This struct is referenced by the following structs:

* [SteamInputTriggerEffectCommandData](input#steaminputtriggereffectcommanddata)

<br>

|Member|Type|Description|
|----|----|----|
|strength|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectSlopeFeedbackParam



This struct is referenced by the following structs:

* [SteamInputTriggerEffectCommandData](input#steaminputtriggereffectcommanddata)

<br>

|Member|Type|Description|
|----|----|----|
|start_position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|end_position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|start_strength|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|end_strength|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectMultiplePositionVibrationParam



This struct is referenced by the following structs:

* [SteamInputTriggerEffectCommandData](input#steaminputtriggereffectcommanddata)

<br>

|Member|Type|Description|
|----|----|----|
|frequency|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|amplitude|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputDeviceEvent

> **Steamworks Struct**: N / A

This struct holds the handle of the controller that connected (in device connected callback, `SteamInputDeviceConnected_t`) or disconnected (in device disconnected callback, `SteamInputDeviceDisconnected_t`).

See: [steam_input_run_frame](input#steam_input_run_frame), [steam_input_set_callback_device_connected](input#steam_input_set_callback_device_connected), [steam_input_set_callback_device_disconnected](input#steam_input_set_callback_device_disconnected)

This struct is referenced by the following functions:

* [steam_input_set_callback_device_connected](input#steam_input_set_callback_device_connected)
* [steam_input_set_callback_device_disconnected](input#steam_input_set_callback_device_disconnected)

<br>

|Member|Type|Description|
|----|----|----|
|controller_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The controller handle.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputConfigurationLoaded

> **Steamworks Struct**: [SteamInputConfigurationLoaded_t](https://partner.steamgames.com/doc/api/ISteamInput#SteamInputConfigurationLoaded_t)

This struct is passed to the callback set with [steam_input_set_callback_configuration_loaded](input#steam_input_set_callback_configuration_loaded).

This struct is referenced by the following functions:

* [steam_input_set_callback_configuration_loaded](input#steam_input_set_callback_configuration_loaded)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID of the game.|
|controller_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller the configuration is for.|
|mapping_creator|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the configuration's author. It can be someone other than the player, for an unmodified community or official configuration.|
|major_revision|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The binding revision from the game's In-Game Actions file, as [steam_input_get_device_binding_revision](input#steam_input_get_device_binding_revision) returns.|
|minor_revision|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The minor binding revision.|
|uses_steam_input_api|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the configuration has any analog or digital actions.|
|uses_gamepad_api|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the configuration has any XInput bindings.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputGamepadSlotChange

> **Steamworks Struct**: [SteamInputGamepadSlotChange_t](https://partner.steamgames.com/doc/api/ISteamInput#SteamInputGamepadSlotChange_t)

This struct is passed to the callback set with [steam_input_set_callback_gamepad_slot_change](input#steam_input_set_callback_gamepad_slot_change).

This struct is referenced by the following functions:

* [steam_input_set_callback_gamepad_slot_change](input#steam_input_set_callback_gamepad_slot_change)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID of the game.|
|controller_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller.|
|device_type|[SteamInputType](input#steaminputtype)|The type of controller, so the game can change its glyph set without another call.|
|old_gamepad_slot|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The controller's previous gamepad slot, or -1 if it didn't use gamepad bindings.|
|new_gamepad_slot|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The controller's new gamepad slot, or -1 if it doesn't use gamepad bindings.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputActionEvent

> **Steamworks Struct**: [SteamInputActionEvent_t](https://partner.steamgames.com/doc/api/ISteamInput#SteamInputActionEvent_t)

This struct is passed to the callback set with [steam_input_set_callback_action_event](input#steam_input_set_callback_action_event).

This struct is referenced by the following functions:

* [steam_input_set_callback_action_event](input#steam_input_set_callback_action_event)

<br>

|Member|Type|Description|
|----|----|----|
|controller_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the controller.|
|event_type|[SteamInputActionEventType](input#steaminputactioneventtype)|Whether this is a digital or an analog action.|
|action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the digital or analog action.|
|state|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Digital actions: whether the action is pressed.|
|mode|[SteamInputControllerSourceMode](input#steaminputcontrollersourcemode)|Analog actions: the type of data, as set in the action set.|
|x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Analog actions: the x value.|
|y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Analog actions: the y value.|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the action is available in the active action set.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectCommandData



This struct is referenced by the following structs:

* [SteamInputTriggerEffectCommand](input#steaminputtriggereffectcommand)

<br>

|Member|Type|Description|
|----|----|----|
|feedback_param|[SteamInputTriggerEffectFeedbackParam](input#steaminputtriggereffectfeedbackparam)||
|weapon_param|[SteamInputTriggerEffectWeaponParam](input#steaminputtriggereffectweaponparam)||
|vibration_param|[SteamInputTriggerEffectVibrationParam](input#steaminputtriggereffectvibrationparam)||
|multiple_position_feedback_param|[SteamInputTriggerEffectMultiplePositionFeedbackParam](input#steaminputtriggereffectmultiplepositionfeedbackparam)||
|slope_feedback_param|[SteamInputTriggerEffectSlopeFeedbackParam](input#steaminputtriggereffectslopefeedbackparam)||
|multiple_position_vibration_param|[SteamInputTriggerEffectMultiplePositionVibrationParam](input#steaminputtriggereffectmultiplepositionvibrationparam)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectCommand



This struct is referenced by the following structs:

* [SteamInputTriggerEffectParam](input#steaminputtriggereffectparam)

<br>

|Member|Type|Description|
|----|----|----|
|mode|[SteamInputTriggerEffectMode](input#steaminputtriggereffectmode)||
|command_data|[SteamInputTriggerEffectCommandData](input#steaminputtriggereffectcommanddata)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInputTriggerEffectParam



This struct is referenced by the following functions:

* [steam_input_set_dualsense_trigger_effect](input#steam_input_set_dualsense_trigger_effect)

<br>

|Member|Type|Description|
|----|----|----|
|trigger_mask|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|command|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamInputTriggerEffectCommand](input#steaminputtriggereffectcommand)||

<br>


---
