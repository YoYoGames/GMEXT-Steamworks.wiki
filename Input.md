<<<<<<< HEAD
<a id="top"></a>

# **Input**

The Steam Input API is designed to allow you to easily enable *full support* for Steam Input devices in your game. This means things such as:
  - Ability to use proper controller-specific glyphs for input hints.
  - Allow the user to easily rebind controls however they like via the Steam Input Configurator.
  - Share input mappings with others via the Steam Workshop.
  - and many more!

Before proceeding, please read [this page](https://partner.steamgames.com/doc/features/steam_controller/getting_started_for_devs) about the Steam Input API for developers before reading this page to have a good understanding of what are Input Handles, Action Sets, Action Set Layers, Digital Actions, Analog Actions, Action Origins, the Steam Input Configurator, and bindings.

> [!NOTE]
>
>  This API is designed for **advanced users only**, if you don't know why you need it, please use the native GML `gamepad_` functions instead.

## Functions

The following functions can be used to access the Steam Input from within GameMaker:

* [steam_input_init](input#steam_input_init)
* [steam_input_shutdown](input#steam_input_shutdown)
* [steam_input_set_input_action_manifest_file_path](input#steam_input_set_input_action_manifest_file_path)
* [steam_input_run_frame](input#steam_input_run_frame)
* [steam_input_wait_for_data](input#steam_input_wait_for_data)
* [steam_input_new_data_available](input#steam_input_new_data_available)
* [steam_input_get_connected_controllers](input#steam_input_get_connected_controllers)
* [steam_input_enable_device_callbacks](input#steam_input_enable_device_callbacks)
* [steam_input_enable_action_event_callbacks](input#steam_input_enable_action_event_callbacks)
* [steam_input_get_action_set_handle](input#steam_input_get_action_set_handle)
* [steam_input_activate_action_set](input#steam_input_activate_action_set)
* [steam_input_get_current_action_set](input#steam_input_get_current_action_set)
* [steam_input_activate_action_set_layer](input#steam_input_activate_action_set_layer)
* [steam_input_deactivate_action_set_layer](input#steam_input_deactivate_action_set_layer)
* [steam_input_deactivate_all_action_set_layers](input#steam_input_deactivate_all_action_set_layers)
* [steam_input_get_active_action_set_layers](input#steam_input_get_active_action_set_layers)
* [steam_input_get_digital_action_handle](input#steam_input_get_digital_action_handle)
* [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data)
* [steam_input_get_digital_action_origins](input#steam_input_get_digital_action_origins)
* [steam_input_get_string_for_digital_action_name](input#steam_input_get_string_for_digital_action_name)
* [steam_input_get_analog_action_handle](input#steam_input_get_analog_action_handle)
* [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data)
* [steam_input_get_analog_action_origins](input#steam_input_get_analog_action_origins)
* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)
* [steam_input_get_glyph_svg_for_action_origin](input#steam_input_get_glyph_svg_for_action_origin)
* [steam_input_get_glyph_for_action_origin_legacy](input#steam_input_get_glyph_for_action_origin_legacy)
* [steam_input_get_string_for_action_origin](input#steam_input_get_string_for_action_origin)
* [steam_input_get_string_for_analog_action_name](input#steam_input_get_string_for_analog_action_name)
* [steam_input_stop_analog_action_momentum](input#steam_input_stop_analog_action_momentum)
* [steam_input_get_motion_data](input#steam_input_get_motion_data)
* [steam_input_trigger_vibration](input#steam_input_trigger_vibration)
* [steam_input_trigger_vibration_extended](input#steam_input_trigger_vibration_extended)
* [steam_input_trigger_simple_haptic_event](input#steam_input_trigger_simple_haptic_event)
* [steam_input_set_led_color](input#steam_input_set_led_color)
* [steam_input_trigger_haptic_pulse_legacy](input#steam_input_trigger_haptic_pulse_legacy)
* [steam_input_trigger_repeated_haptic_pulse_legacy](input#steam_input_trigger_repeated_haptic_pulse_legacy)
* [steam_input_show_binding_panel](input#steam_input_show_binding_panel)
* [steam_input_get_input_type_for_handle](input#steam_input_get_input_type_for_handle)
* [steam_input_get_controller_for_gamepad_index](input#steam_input_get_controller_for_gamepad_index)
* [steam_input_get_gamepad_index_for_controller](input#steam_input_get_gamepad_index_for_controller)
* [steam_input_get_string_for_xbox_origin](input#steam_input_get_string_for_xbox_origin)
* [steam_input_get_glyph_for_xbox_origin](input#steam_input_get_glyph_for_xbox_origin)
* [steam_input_get_action_origin_from_xbox_origin](input#steam_input_get_action_origin_from_xbox_origin)
* [steam_input_translate_action_origin](input#steam_input_translate_action_origin)
* [steam_input_get_device_binding_revision](input#steam_input_get_device_binding_revision)
* [steam_input_get_remote_play_session_id](input#steam_input_get_remote_play_session_id)
* [steam_input_get_session_input_configuration_settings](input#steam_input_get_session_input_configuration_settings)
* [steam_input_set_dualsense_trigger_effect](input#steam_input_set_dualsense_trigger_effect)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [MotionData](input#motiondata)
* [ActionData](input#actiondata)
* [AnalogActionData](input#analogactiondata)
* [BindingRevision](input#bindingrevision)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [steam_input_glyph_size](input#steam_input_glyph_size)
* [steam_input_glyph_style](input#steam_input_glyph_style)
* [steam_input_steam_controller_pad](input#steam_input_steam_controller_pad)
* [steam_input_xbox_origin](input#steam_input_xbox_origin)
* [steam_input_type](input#steam_input_type)
* [steam_input_configuration_enable_type](input#steam_input_configuration_enable_type)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_init

With this function you can initialize the Steam Input API. It will return `true` if initialization was successful and `false` otherwise. If argument `explicitly_call_run_frame` is `true`, then you must manually call [steam_input_run_frame](input#steam_input_run_frame) to poll for input data and async events, otherwise that will be performed by the [steam_update](management#steam_update) function. After you initialize the Steam Input API, configuration events will be dispatched for any controllers connected while your game is running, they can be used to detect gamepad connection and when bindings have been updated so you need to refresh the sprites, input hints, etc.

> [!WARNING]
>
>  This function must be called ONLY if you **REALLY wish to use** the Steam Input API, or some other extensions in your project rely on Steam Input, otherwise calling it _may_ make native GameMaker `gamepad_` functions not see any controllers plugged in!

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_input_init(explicitly_call_run_frame)
> ```

|Argument|Type|Description|
|----|----|----|
|explicitly_call_run_frame|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Are you going to call [steam_input_run_frame](input#steam_input_run_frame) manually or not?|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A constant string `"steam_input_configuration_loaded"`.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Your game's app ID.|
|device_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the device this event refers to.|
|mapping_creator|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam ID of the user that created the loaded input mapping or `0` if none.|
|major_revision|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Major version digit of the mapping.|
|minor_revision|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Minor version digit of the mapping.|
|uses_steam_input_api|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this device is using the Action Set and Actions API.|
|uses_steam_gamepad_api|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this device is using the XInput emulation API.|

<br>

**Example:**

```gml
if (!steam_input_init(false))
{
    throw "Failed to initialize the Steam Input API";
}
```

```gml
/// @description Async - Steam event
if (async_load[? "event_type"] == "steam_input_configuration_loaded") {
    // bindings refreshed, update any sprites we've fetched in some handler script
    scr_refresh_input_hints(async_load[? "device_handle"]);
}
```
The above code checks to see if the Steam Input API was initialized, and throws an exception if it wasn't, then handles "configuration loaded" async events.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_shutdown

With this function you can tell Steam that you are done using the Steam Input API. It will return `true` if the operation was successful and `false` otherwise. Usually you do not need to call this, as when your game ends Steam will automatically release Steam Input for you. After this function had returned, no other Steam Input functions must be called.

<br>

**Syntax:**

> ```gml
> steam_input_shutdown()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_shutdown();
```
The above code shuts down the Steam Input API.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_input_action_manifest_file_path

This function can be used to set the absolute path to the input action manifest, in case you do not wish to use the Steam Workshop for this. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_set_input_action_manifest_file_path(absolute_path)
> ```

|Argument|Type|Description|
|----|----|----|
|absolute_path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Absolute path to the input action manifest file|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_set_input_action_manifest_file_path(working_directory + "manifest.vdf");
```
The above code sets the full path to the input action manifest file the game wants to use.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_run_frame

With this function you can poll for new input data from Steam Input if it is available, you do not need to call it manually unless you explicitly specified this when calling [steam_input_init](input#steam_input_init).

<br>

**Syntax:**

> ```gml
> steam_input_run_frame()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_run_frame();
```
The above code asks Steam Input to poll for new data if available.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_wait_for_data

With this function you can freeze the game until new input data had arrived, returns `true` if new data did arrive, or `false` if the timeout had expired or an error had occurred. This function is only useful for lockstep multiplayer games.

<br>

**Syntax:**

> ```gml
> steam_input_wait_for_data(wait_forever, timeout)
> ```

|Argument|Type|Description|
|----|----|----|
|wait_forever|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to wait for data to arrive forever.|
|timeout|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Data arrival timeout.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_wait_for_data(true, 0);
```
The above code will freeze the entire game until new input data is received from Steam Input.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_new_data_available

With this function you can check if there is new input data available since last read. Returns `true` if there is, `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_new_data_available()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_input_new_data_available())
{
    global.data_check_flag = true;
}
```
The above code checks if new data has been received since last poll, and sets a flag to `true` if there is.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_connected_controllers

With this function you can get an array of currently connected controller handles. This function returns an array of controller handles on success, and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_connected_controllers()
> ```

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
controllers = steam_input_get_connected_controllers();
if (is_undefined(controllers))
{
    throw "Unable to poll for controllers!";
}
```
The above code will poll the current connected controllers array, and throw an exception if there was an error.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_enable_device_callbacks

This function enables `Async - Steam` device connection and disconnection events, similar to `Async - System` type `gamepad connected` and `gamepad lost` events. The contents of [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) are described below. Returns `true` if the operation was successful, and `false` otherwise. This can be used as an alternative to [steam_input_get_connected_controllers](input#steam_input_get_connected_controllers) since in that case you don't need to iterate through the entire array, which may be faster depending on how your game is coded. Both methods can be used simultaneously without issues. This function needs to be called only once and cannot be undone.

> [!WARNING]
>
>  Depending on the type of the controller, multiple connection or disconnection events may be sent for one handle, be sure to handle that in your code, e.g. don't show a disconnection pop-up if the controller was already lost, and don't show a connection pop-up if this controller was already connected (and is not lost).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_input_enable_device_callbacks()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"steam_input_device_connected"` or `"steam_input_device_disconnected"`|
|disconnected_device_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Only present if `event_type` is `"steam_input_device_disconnected"`|
|connected_device_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Only present if `event_type` is `"steam_input_device_connected"`|

<br>

**Example:**

```gml
/// @description Create event
steam_input_enable_device_callbacks(); // enable connection events
```

```gml
/// @description Async - Steam event
if (async_load[? "event_type"] == "steam_input_device_connected") {
    scr_game_add_device(async_load[? "connected_device_handle"]); // register an input_handle
    show_debug_message("Discovered a new input_handle!");
}
else if (async_load[? "event_type"] == "steam_input_device_disconnected") {
    scr_game_remove_device(async_load[? "disconnected_device_handle"]); // de-register an input_handle
    show_debug_message("Lost an input_handle!");
}
```
The above code will enable device connection and disconnection events, then it will react to them by calling some handler function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_enable_action_event_callbacks

This function enables `Async - Steam` action events, this event will be called only when some digital or analog action will change its state, in case of digital actions that means a button is held or released, in case of analog actions that means the analog stick had moved, or the stick type had changed. The contents of [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) are described below. This is similar to [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data) and [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data), only here you don't have to poll for the actions manually, but you still need to obtain the handles via [steam_input_get_digital_action_handle](input#steam_input_get_digital_action_handle) and [steam_input_get_analog_action_handle](input#steam_input_get_analog_action_handle) respectively, otherwise Steam will think you don't care about these actions. This function needs to be called only once and cannot be undone.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_input_enable_action_event_callbacks()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"steam_input_action_event"`|
|controller_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller this event is for.|
|action_event_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_input_action_event_type_` constant|
|action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the digital or analog action, depending on the type|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not this action is currently available to be bound in the active action set. If it is not available, OR does not belong to the active action set, this will be false.|
|state|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|**DIGITAL ACTIONS ONLY:** state of the digital action, `true` or `false`.|
|mode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|**ANALOG ACTIONS ONLY:** A `steam_input_source_mode_` constant.|
|x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|**ANALOG ACTIONS ONLY:** X axis of the input|
|y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|**ANALOG ACTIONS ONLY:** Y axis of the input|

<br>

**Example:**

```gml
/// @description Create event
steam_input_enable_action_event_callbacks(); // enable action input events
```

```gml
/// @description Async - System event
if (async_load[? "event_type"] == "steam_input_action_event") {
    var _controller_handle = async_load[? "controller_handle"];
    var _action_handle = async_load[? "action_handle"];
    var _is_action_active = async_load[? "active"];
    if (_is_action_active) { // it's useless to try and handle an inactive action
        if (async_load[? "action_event_type"] == steam_input_action_event_type_digital_action) {
            var _digital_state = async_load[? "state"]; // true or false only, held or not held
            scr_register_digital_input(_controller_handle, _action_handle, _digital_state); // some handler
        }
        else if (async_load[? "action_event_type"] == steam_input_action_event_type_digital_action) {
            var _analog_mode = async_load[? "mode"]; // the user may be using a stick, or a mouse, or a touchpad...
            var _analog_x = async_load[? "x"];
            var _analog_y = async_load[? "y"];
            scr_register_analog_input(_controller_handle, _action_handle, _analog_mode, _analog_x, _analog_y); // some handler
        }
    }
    else {
        show_debug_message("Action " + string(_action_handle) + " not active for con " + string(_controller_handle)); // not bound?
    }
}
```
The above code will activate action input async events, and handle them correctly.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_action_set_handle

This function will try to resolve an action set by name, returning the handle of that action set.

> [!WARNING]
>
>  Due to a bug in the Steam Input API, if the game was launched without any controllers connected, all action set and action handle resolver functions will return 0, an invalid handle, as such it is required that you try to obtain handles every frame until at least one controller gets connected and you succeed.

<br>

**Syntax:**

> ```gml
> steam_input_get_action_set_handle(action_set_name)
> ```

|Argument|Type|Description|
|----|----|----|
|action_set_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the action set.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
/// @description Create event
main_action_set = 0; // '0' is an invalid handle.
menu_action_set = 0;
```

```gml
/// @description Step event
// due to a bug in the Steam Input API, we have to try and obtain these every frame until we succeed.
// check if any handle is invalid:
if (main_action_set == 0 || menu_action_set == 0) {
    // try to resolve:
    main_action_set = steam_input_get_action_set_handle("Set_Main");
    menu_action_set = steam_input_get_action_set_handle("Set_Menu");
    // if we failed and the functions return 0, we will try again, on the next frame.
}
```
The above code checks if any handle is 0, and if it is, it tries to obtain all handles again, until it eventually completes and all handles are valid.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_activate_action_set

With this function you can activate an action set on a specific controller, or all controllers by specifying the `steam_input_handle_all_controllers` constant as the controller handle. Returns `true` if the operation was successful, and `false` otherwise. This function is cheap to call and can be safely called every frame without hitting performance issues.

<br>

**Syntax:**

> ```gml
> steam_input_activate_action_set(controller, action_set)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The input handle of the controller.|
|action_set|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set, cannot be zero.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
switch (state) {
    case game_state.menu: {
        steam_input_activate_action_set(steam_input_handle_all_controllers, menu_action_set);
        scr_do_menu_input();
        break;
    }

    case game_state.play: {
        steam_input_activate_action_set(player_controller_handle, main_action_set);
        scr_do_gameplay_input(player_controller_handle);
        break;
    }
}
```
The above code will activate the appropriate action set based on which state the game is currently in.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_current_action_set

This function will return the handle of the currently activated action set on a given controller handle, or `0` if there is no action set currently active.

<br>

**Syntax:**

> ```gml
> steam_input_get_current_action_set(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_input_get_current_action_set(player_handle) == 0) {
    steam_input_activate_action_set(player_handle, menu_action_set);
}
```
The above code will check to see if there is no action set activated for a controller, and if there isn't, it will activate a menu action set.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_activate_action_set_layer

This function will activate an action set layer on top of the current action set on a specified controller. It returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_activate_action_set_layer(controller, action_set_layer)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller.|
|action_set_layer|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set layer.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_activate_action_set_layer(player_handle, action_set_layer_sniper);
```
The above code will activate a "sniper" action set layer on top of any currently activated action sets. Returns `true` if the operation was successful and `false` otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_deactivate_action_set_layer

This function will deactivate a specific action set layer from the specified controller. It returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_deactivate_action_set_layer(controller, action_set_layer)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller.|
|action_set_layer|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set layer.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_deactivate_action_set_layer(player_handle, action_set_layer_sniper);
```
The above code will deactivate the "sniper" action set layer from the `player_handle` controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_deactivate_all_action_set_layers

This function will deactivate all action set layers on a specified controller. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_deactivate_all_action_set_layers(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_deactivate_all_action_set_layers(player_handle);
```
The above code will deactivate all action set layers on the `player_handle` controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_active_action_set_layers

This function will return an array of currently active action set layer handles on a specified controller. Returns an array of action set layer handles on success, and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_active_action_set_layers(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _layers = steam_input_get_active_action_set_layers(player_handle);
if (array_length(_layers) > 0) {
    steam_input_deactivate_all_action_set_layers(player_handle);
}
```
The above code will retrieve all currently active action set layers for `player_handle`, and if there are some active, it will deactivate all action set layers.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_digital_action_handle

This function will resolve a digital action by name, and return that action's handle. Keep in mind that no two actions can have the same name, even if they are defined in different action sets, since Steam does not differentiate action names for each set.

> [!WARNING]
>
>  Due to a bug in the Steam Input API, if the game was launched without any controllers connected, all action set and action handle resolver functions will return 0, an invalid handle, as such it is required that you try to obtain handles every frame until at least one controller gets connected and you succeed.

<br>

**Syntax:**

> ```gml
> steam_input_get_digital_action_handle(digital_action_name)
> ```

|Argument|Type|Description|
|----|----|----|
|digital_action_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the digital action.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
/// @description Create event
action_shoot = 0; // '0' is an invalid handle.
action_roll = 0;
```

```gml
/// @description Step event
if (action_shoot == 0 || action_roll == 0) {
    action_shoot = steam_input_get_digital_action_handle("DAction_Shoot");
    action_roll = steam_input_get_digital_action_handle("DAction_Roll");
}
```
The above code will try to obtain handles of digital actions `shoot` and `roll`, if it failed, it will try again on the next frame.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_digital_action_data

This function will return current input data for a given digital action on a given controller. It returns the `digital_action_data` struct on success and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_digital_action_data(controller, action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller to use.|
|action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the digital action to poll for.|

<br>

 <br>

<br>

**Returns:**

> [ActionData](input#actiondata) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _data = steam_input_get_digital_action_data(player_handle, action_shoot);
with (objPlayer) {
    isShooting = _data.active && _data.state;
}
```
The above code will set the `isShooting` variable in the player object to `true` if the action is active and is currently held, or `false` otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_digital_action_origins

This function will retrieve an array of input origins for a specified action and controller handles. This is the function you should use when trying to obtain input hint prompts, keep in mind that it returns an array because multiple buttons can be bound to one action in the Steam Input Configurator. Also keep in mind that input hints may change mid-game as the Steam Input Configurator is accessible inside the Steam Overlay, this is why it's recommended that you update all input sprites when you get a Configuration `Async - Steam` event for the controller(s) you are interested in.

<br>

**Syntax:**

> ```gml
> steam_input_get_digital_action_origins(controller, action_set, digital_action)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller to use.|
|action_set|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set.|
|digital_action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the digital action inside the action set.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// this example function returns a horizontal strip of input hints as a single sprite frame
// do not forget to use sprite_delete() when you no longer need the returned sprite.
function scr_sprite_for_action(player_handle, action_set_handle, action_handle, is_digital_action) {
    var _origins = is_digital_action
        ? steam_input_get_digital_action_origins(player_handle, action_set_handle, action_handle)
        : steam_input_get_analog_action_origins(player_handle, action_set_handle, action_handle);
    if (is_undefined(_origins) || array_length(_origins) == 0) {
        // something is wrong or no buttons are bound
        return -1;
    }
    var _hint_count = array_length(_origins),
        _hint_width = 32,
        _hint_height = 32,
        _hint_size = steam_input_glyph_size_small, // _small is 32x32 pixels
        _hint_style = steam_input_glyph_style_dark; // prefer dark glyphs for the sake of this example
    var _surf = surface_create(_hint_count * _hint_width, _hint_height);
    surface_set_target(_surf);
    draw_clear_alpha(c_black, 0);
    for (var _h = 0; _h < _hint_count; ++_h) {
        var _origin = _origins[_h];
        var _path = steam_input_get_glyph_png_for_action_origin(_origin, _hint_size, _hint_style);
        var _tempspr = sprite_add(_path, 1, false, false, 0, 0);
        draw_sprite(_tempspr, 0, _hint_width * _h, 0);
        sprite_delete(_tempspr);
    }
    surface_reset_target();
    var _sprstrip = sprite_create_from_surface(_surf, 0, 0, surface_get_width(_surf), surface_get_height(_surf), false, false, 0, 0);
    // you can add a call to sprite_set_offset() if you wish to auto-set the sprite origin to middle centre.
    surface_free(_surf);
    return _sprstrip;
}

global.shoot_sprite = scr_sprite_for_action(player_handle, main_action_set, action_shoot, true);
draw_sprite(global.shoot_sprite, 0, 64, 64);
```
The above code defines an example of how to turn action origins into a sprite that you can draw in-game, for example on the GUI Layer.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_digital_action_name

This function will return the localized name of a digital action as specified by Steam localization settings. Keep in mind that the Steam language may be different than the OS language, and this function will always use the language settings of the Steam client, not the OS.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_digital_action_name(digital_action)
> ```

|Argument|Type|Description|
|----|----|----|
|digital_action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the digital action.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
shoot_name_loc = steam_input_get_string_for_digital_action_name(action_shoot);
```
The above code will get the localized name for the shoot action, and store it in the variable `shoot_name_loc`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_analog_action_handle

This function will resolve an analog action by name, and return that action's handle. Keep in mind that no two actions can have the same name, even if they are defined in different action sets, since Steam does not differentiate action names for each set.

> [!WARNING]
>
>  Due to a bug in the Steam Input API, if the game was launched without any controllers connected, all action set and action handle resolver functions will return 0, an invalid handle, as such it is required that you try to obtain handles every frame until at least one controller gets connected and you succeed.

<br>

**Syntax:**

> ```gml
> steam_input_get_analog_action_handle(analog_action_name)
> ```

|Argument|Type|Description|
|----|----|----|
|analog_action_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the analog action.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
/// @description Create event
action_move = 0; // '0' is an invalid handle.
action_aim = 0;
```

```gml
/// @description Step event
if (action_move == 0 || action_aim == 0) {
    action_move = steam_input_get_analog_action_handle("AAction_Move");
    action_aim = steam_input_get_analog_action_handle("AAction_Aim");
}
```
The above code will try to obtain handles of analog actions `move` and `aim`, if it failed, it will try again on the next frame.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_analog_action_data

This function will return the current input data for a given analog action on a given controller. It returns the [AnalogActionData](input#analogactiondata) struct on success and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_analog_action_data(controller, action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller to use.|
|action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the analog action to poll for.|

<br>

 <br>

<br>

**Returns:**

> [AnalogActionData](input#analogactiondata)

<br>

**Example:**

```gml
var _data = steam_input_get_analog_action_data(player_handle, action_move);
if (_data.active) {
    with (objPlayer) {
        x += _data.x * move_speed;
        // in Steam Input the Y axis is in a different direction than GameMaker, so we need to invert it.
        y += -_data.y * move_speed;
        // you might want to use different crosshairs if the movement came from a touchpad or an analog stick.
        last_input_mode = _data.mode;
    }
}
```
The above code will move the player object accordingly to the input data for the `move` analog action.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_analog_action_origins

This function will retrieve an array of input origins for a specified action and controller handles. This is the function you should use when trying to obtain input hint prompts, keep in mind that it returns an array because multiple buttons can be bound to one action in the Steam Input Configurator. Also keep in mind that input hints may change mid-game as the Steam Input Configurator is accessible inside the Steam Overlay, this is why it's recommended that you update all input sprites when you get a Configuration `Async - Steam` event for the controller(s) you are interested in.

<br>

**Syntax:**

> ```gml
> steam_input_get_analog_action_origins(controller, action_set, action)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller to use.|
|action_set|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set.|
|action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the analog action inside the action set.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// this example function returns a horizontal strip of input hints as a single sprite frame
// do not forget to use sprite_delete() when you no longer need the returned sprite.
function scr_sprite_for_action(player_handle, action_set_handle, action_handle, is_digital_action) {
    var _origins = is_digital_action
        ? steam_input_get_digital_action_origins(player_handle, action_set_handle, action_handle)
        : steam_input_get_analog_action_origins(player_handle, action_set_handle, action_handle);
    if (is_undefined(_origins) || array_length(_origins) == 0) {
        // something is wrong or no buttons are bound
        return -1;
    }
    var _hint_count = array_length(_origins),
        _hint_width = 32,
        _hint_height = 32,
        _hint_size = steam_input_glyph_size_small, // _small is 32x32 pixels
        _hint_style = steam_input_glyph_style_dark; // prefer dark glyphs for the sake of this example
    var _surf = surface_create(_hint_count * _hint_width, _hint_height);
    surface_set_target(_surf);
    draw_clear_alpha(c_black, 0);
    for (var _h = 0; _h < _hint_count; ++_h) {
        var _origin = _origins[_h];
        var _path = steam_input_get_glyph_png_for_action_origin(_origin, _hint_size, _hint_style);
        var _tempspr = sprite_add(_path, 1, false, false, 0, 0);
        draw_sprite(_tempspr, 0, _hint_width * _h, 0);
        sprite_delete(_tempspr);
    }
    surface_reset_target();
    var _sprstrip = sprite_create_from_surface(_surf, 0, 0, surface_get_width(_surf), surface_get_height(_surf), false, false, 0, 0);
    // you can add a call to sprite_set_offset() if you wish to auto-set the sprite origin to middle centre.
    surface_free(_surf);
    return _sprstrip;
}

global.move_sprite = scr_sprite_for_action(player_handle, main_action_set, action_move, false); // not digital this time!
draw_sprite(global.move_sprite, 0, 64, 64);
```
The above code defines an example of how to turn action origins into a sprite that you can draw in-game, for example on the GUI Layer.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_png_for_action_origin

This function will return a full path to a PNG file of the glyph image of an action origin. The path is automatically added into the GameMaker's filesystem sandbox list, so that you can use the returned path in [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) or [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) no matter if you have the sandbox enabled or disabled.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_png_for_action_origin(origin, size, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Action origin to get the PNG of.|
|size|[steam_input_glyph_size](input#steam_input_glyph_size)|A `steam_input_glyph_size_` constant.|
|flags|[steam_input_glyph_style](input#steam_input_glyph_style)|A `steam_input_glyph_style_` bit flags constant.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _path = steam_input_get_glyph_png_for_action_origin(global.shoot_origin, steam_input_glyph_size_small, steam_input_glyph_style_dark);
global.shoot_sprite = sprite_add(_path, 1, false, false, 0, 0);
```
The above code will get a PNG representing an action origin and load it as a sprite. For an extended example please see the example code from [steam_input_get_digital_action_origins](input#steam_input_get_digital_action_origins).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_svg_for_action_origin

This function will return a full path to an SVG file of the glyph image of an action origin. The path is automatically added into the GameMaker's filesystem sandbox list, so that you can use the returned path in [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) no matter if you have the sandbox enabled or disabled. As for now GameMaker has no native capabilities to draw SVG files, but such ability may be added in the future. If you have your own SVG renderer then this function might be useful for you. Since SVGs do not have a fixed size and can be freely scaled, there is no `size` argument like in [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin).

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_svg_for_action_origin(origin, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Action origin to get the SVG of.|
|flags|[steam_input_glyph_style](input#steam_input_glyph_style)|A `steam_input_glyph_style_` bit flags constant.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _svg_path = steam_input_get_glyph_svg_for_action_origin(global.shoot_origin, steam_input_glyph_style_dark);
```

The above code will get the path to an SVG representing an action origin and store it in a local variable `_svg_path`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_for_action_origin_legacy

This function will return a full path to a PNG file of the glyph image of an action origin. The path is automatically added into the GameMaker's filesystem sandbox list, so that you can use the returned path in [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) or [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) no matter if you have the sandbox enabled or disabled. The image will be in legacy Steam Big Picture design style, if you wish to use the new Steam Deck styled glyphs (also called Knockout glyphs in Valve's documentation), please use the function [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin) instead.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_for_action_origin_legacy(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Action origin to get the PNG of.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _path = steam_input_get_glyph_for_action_origin_legacy(global.shoot_origin);
global.shoot_sprite = sprite_add(_path, 1, false, false, 0, 0);
```
The above code will get a PNG representing an action origin and load it as a sprite.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_action_origin

This function will return a localized name of an action origin, for example `"Y Button"` if the Steam language is set to English, or `"Кнопка Y"` if it is set to Russian. Keep in mind that the OS language may be different from the Steam client language, and the Steam language will be used instead.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_action_origin(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Action origin to get the localized name of.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
global.shoot_name = steam_input_get_string_for_action_origin(global.shoot_origin);
```
The above code will get a localized name of the shoot origin and store it in a global variable `shoot_name`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_analog_action_name

This function will return the localized name of an analog action as specified by Steam localization settings. Keep in mind that the Steam language may be different than the OS language, and this function will always use the language settings of the Steam client, not the OS.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_analog_action_name(action)
> ```

|Argument|Type|Description|
|----|----|----|
|action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the analog action.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
move_name_loc = steam_input_get_string_for_analog_action_name(action_move);
```
The above code will get the localized name for the move action, and store it in the variable `move_name_loc`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_stop_analog_action_momentum

This function will stop the momentum of an analog action if the input device is, for example, a trackball. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_stop_analog_action_momentum(controller, action)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the analog action.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_stop_analog_action_momentum(player_handle, action_move);
```
The above code will stop the analog momentum of the move action.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_motion_data

This function will obtain raw gyroscope and accelerometer data in the controller's native format. Returns the  `motion_data` struct on success and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_motion_data(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [MotionData](input#motiondata) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _data = steam_input_get_motion_data(player_handle);
if (is_undefined(_data)) {
    exit;
}
var _dt = delta_time / 1000000;
// this math will only work for the DualShock 4 controller
x += _dt * room_width * (_data.rot_vel_y / -32767);
y += _dt * room_height * (_data.rot_vel_x / -32767);
image_angle = radtodeg(_dt * (_data.rot_vel_z / 32767));
```
The above code will rotate and move the object based on the angular velocity data of the controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_vibration

This function will trigger a vibration effect on the target controller. Keep in mind that due to physical differences of each controller, the motors may not be the exact same, for example on the DualShock 4 controller the left motor is bigger and faster than the right one. Returns `true` on success and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_vibration(controller, left_speed, right_speed)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|left_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the left motor from 0 to 65535.|
|right_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the right motor from 0 to 65535.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_vibration(player_handle, 65535 / 2, 65535 / 2);
```
The above code will trigger a vibration effect at half the maximum power on both motors.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_vibration_extended

This function will trigger an extended vibration effect on the target controller. Keep in mind that due to physical differences of each controller, the motors may not be the exact same, for example on the DualShock 4 controller the left motor is bigger and faster than the right one. Also keep in mind that not all controllers may support the extended vibration effects. Returns `true` on success and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_vibration_extended(controller, left_speed, right_speed, left_trigger_speed, right_trigger_speed)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|left_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the left motor from 0 to 65535.|
|right_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the right motor from 0 to 65535.|
|left_trigger_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the left trigger from 0 to 65535.|
|right_trigger_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the right trigger from 0 to 65535.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_vibration_extended(player_handle, 65535 / 2, 65535 / 2, 65535 / 4, 65535 / 4);
```
The above code will trigger a vibration effect at half the maximum power on vibration motors, and set the trigger speed for both triggers to a quarter.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_simple_haptic_event

This function will trigger a simple haptic event if the target controller supports them. Returns `true` on success and `false` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_simple_haptic_event(controller, location, intensity, gain_db, other_intensity, other_gain_db)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|location|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_input_controller_haptic_location_` constant.|
|intensity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Intensity of the first motor from 0 to 255.|
|gain_db|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Gain in dB units, can be negative, from -127 to 128.|
|other_intensity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Intensity of the second motor from 0 to 255.|
|other_gain_db|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Gain of the second motor in dB units, can be negative, from -127 to 128.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_simple_haptic_event(controller, steam_input_controller_haptic_location_both, 255 / 2, 0, 255 / 2, 0);
```
The above code will trigger a simple haptic event with half intensity and neutral dB gain on both motors of the controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_led_color

This function will set or reset the color of the LED on the controller. Keep in mind that not all controllers have LEDs in them, and that the default user color of the controller differs between manufacturers, but your custom ones should always look almost the same.

<br>

**Syntax:**

> ```gml
> steam_input_set_led_color(controller, color, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|color|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Color value to use.|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_input_led_flag_` constant.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// to set your own color:
var _rainbow = make_color_hsv((get_timer() / 100000) mod (255 + 1), 255, 255); // cycle through the Hue.
steam_input_set_led_color(controller, _rainbow, steam_input_led_flag_set_color);
// to reset to the default color:
steam_input_set_led_color(controller, c_black, steam_input_led_flag_restore_user_default);
```
The above code first sets the LED color to a custom one, then resets the color to the default one.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_haptic_pulse_legacy

This function runs a haptic pulse through the legacy API, this is only useful if the target controller is a Steam Controller. Returns `true` on success and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_haptic_pulse_legacy(controller, pad, duration_in_ms)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|pad|[steam_input_steam_controller_pad](input#steam_input_steam_controller_pad)|A `steam_input_steam_controller_pad_` constant.|
|duration_in_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Duration of the pulse in milliseconds.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_haptic_pulse_legacy(player_handle, steam_input_steam_controller_pad_left, 2 * 1000);
```
The above code runs a haptic pulse on the left motor for two seconds (2000 milliseconds).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_repeated_haptic_pulse_legacy

This function runs a repeated haptic pulse through the legacy API, this is only useful if the target controller is a Steam Controller. It returns `true` on success and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_repeated_haptic_pulse_legacy(controller, pad, duration_in_ms, offset_in_ms, repeat_times, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|pad|[steam_input_steam_controller_pad](input#steam_input_steam_controller_pad)|A `steam_input_steam_controller_pad_` constant.|
|duration_in_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Duration of the pulse in milliseconds.|
|offset_in_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset from which to start looping in milliseconds.|
|repeat_times|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of times to repeat the loop|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Repeated haptic pulse flags|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_repeated_haptic_pulse_legacy(player_handle, steam_input_steam_controller_pad_left, 2 * 1000, 100, 2, 0);
```
The above code runs a repeated haptic pulse on the left motor for two seconds (2000 milliseconds), the next iterations will start at 100 milliseconds and this will repeat two times.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_show_binding_panel

This function opens the Steam Input Configurator for the target controller which allows the player to rebind controls in-game. If Steam is not running in Big Picture, a new window will be opened, otherwise the configurator will be invoked as a part of the Steam Overlay. Keep in mind that the player can open the Configurator without this function too, by pressing the "Controller Layout" button in the Steam Overlay. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_show_binding_panel(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_show_binding_panel(player_handle);
```
The above code opens the Steam Input Configurator for the controller handle stored in `player_handle`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_input_type_for_handle

This function returns the type of the target controller. Useful if you want to know which features are most likely supported by the target controller.

<br>

**Syntax:**

> ```gml
> steam_input_get_input_type_for_handle(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _input_type = steam_input_get_input_type_for_handle(player_handle);
var _msg = "The controller type is ";
var _typestr = "Unknown";
switch (_input_type) {
    case steam_input_type_steam_controller: _typestr = "Steam Controller"; break;
    case steam_input_type_xbox_360_controller: _typestr = "Xbox 360"; break;
    case steam_input_type_xbox_one_controller: _typestr = "Xbox One"; break;
    case steam_input_type_generic_gamepad: _typestr = "Generic Gamepad"; break;
    case steam_input_type_ps4_controller: _typestr = "DualShock 4"; break;
    case steam_input_type_apple_mfi_controller: _typestr = "Apple MFi"; break;
    case steam_input_type_android_controller: _typestr = "Android"; break;
    case steam_input_type_switch_joycon_pair: _typestr = "Joy-Con Pair"; break;
    case steam_input_type_switch_joycon_single: _typestr = "Single Joy-Con"; break;
    case steam_input_type_switch_pro_controller: _typestr = "Pro Controller"; break;
    case steam_input_type_mobile_touch: _typestr = "Mobile Touch"; break;
    case steam_input_type_ps3_controller: _typestr = "DualShock 3"; break;
    case steam_input_type_ps5_controller: _typestr = "DualSense"; break;
    case steam_input_type_steam_deck_controller: _typestr = "Steam Deck"; break;
}
show_debug_message(_msg + _typestr);
```
The above code prints the type of the controller as a string to debug output.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_controller_for_gamepad_index

This function returns the input handle for an XInput gamepad slot, or 0 if that slot is not powered by Steam Input. That can be used to match between native GameMaker `gamepad_` slots and Steam Input controllers on Windows. Since on Windows the GameMaker pad slots from 0 to 3 are XInput controllers, and from 4 to 12 are DirectInput controllers. This function only works with emulated XInput controllers.

<br>

**Syntax:**

> ```gml
> steam_input_get_controller_for_gamepad_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|XInput slot from 0 to 3 included.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _slot0h = steam_input_get_controller_for_gamepad_index(0);
if (_slot0h != 0) {
    show_debug_message("GM slot 0 handle = " + string(_slot0h));
}
```
The above code prints the controller handle for the first XInput gamepad slot if it is valid.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_gamepad_index_for_controller

This function is the reverse of [steam_input_get_controller_for_gamepad_index](input#steam_input_get_controller_for_gamepad_index), except it allows you to determine whether a Steam Input handle is being emulated as XInput as well or not. See the definition of the reverse function for more information about slots.

<br>

**Syntax:**

> ```gml
> steam_input_get_gamepad_index_for_controller(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _slot0i = steam_input_get_gamepad_index_for_controller(player_handle);
if (_slot0i >= 0) {
    show_debug_message("GM slot for player is = " + string(_slot0i));
}
```
The above code prints the XInput slot for the player controller if it's valid.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_xbox_origin

This function turns a [steam_input_xbox_origin](input#steam_input_xbox_origin) constant into a localized string, the language will be taken from Steam client settings. For example `"A Button"` if it's English or `"Кнопка A"` if it's Russian.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_xbox_origin(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[steam_input_xbox_origin](input#steam_input_xbox_origin)|A `steam_input_xbox_origin_` constant.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message("A Button is " + steam_input_get_string_for_xbox_origin(steam_input_xbox_origin_a));
```
The above code prints the localized name of the Xbox 360 A button origin.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_for_xbox_origin

This returns a path to a PNG associated with a [steam_input_xbox_origin](input#steam_input_xbox_origin) constant. The returned path will be automatically added into the GameMaker filesystem sandbox list so it can be used with [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) or [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) no matter whether you have sandbox enabled or not.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_for_xbox_origin(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[steam_input_xbox_origin](input#steam_input_xbox_origin)|A `steam_input_xbox_origin_` constant.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _path = steam_input_get_glyph_for_xbox_origin(steam_input_xbox_origin_a);
var _sprite = sprite_add(_path, 1, false, false, 0, 0);
// ...
// do not forget to free the sprite when you're done:
sprite_delete(_sprite);
```
The above code loads a PNG file associated with `steam_input_xbox_origin_a` as a sprite.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_action_origin_from_xbox_origin

This function returns the closest origin that maps to the [steam_input_xbox_origin](input#steam_input_xbox_origin) constant for the target controller. So for a DualShock 4 controller handle `steam_input_xbox_origin_a` will return the "cross" button origin. Useful for transposing Xbox 360 button hints into the target controller button hints without using the Actions and Action Sets.

<br>

**Syntax:**

> ```gml
> steam_input_get_action_origin_from_xbox_origin(controller, origin)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Target controller handle to use.|
|origin|[steam_input_xbox_origin](input#steam_input_xbox_origin)|A `steam_input_xbox_origin_` constant.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// original origin:
var _xbox_origin = steam_input_xbox_origin_y;
// transposed origin: (ex: (Y) -> (TRIANGLE) on DS4)
var _transposed_origin = steam_input_get_action_origin_from_xbox_origin(player_handle, _xbox_origin);
var _path = steam_input_get_glyph_png_for_action_origin(_transposed_origin, steam_input_glyph_size_small, steam_input_glyph_style_dark);
var _sprite = sprite_add(_path, 1, false, false, 0, 0);
// do something with the sprite
// ...
// free the sprite:
sprite_delete(_sprite);
```
The above code loads an input sprite of the Xbox 360 button "Y" in the target controller's style.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_translate_action_origin

This function allows to translate an action origin for a new unknown controller type into an origin that this extension will understand. This is useful if a new controller is released, its support is added into Steam Input, the Steam client is updated, the Steam Input Configurator is updated, but your game is not, and it doesn't know about this controller. With this function you can try to obtain the closest origin that maps to that unknown-for-your-game controller origin.

<br>

**Syntax:**

> ```gml
> steam_input_translate_action_origin(type, origin)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[steam_input_type](input#steam_input_type)|`steam_input_type_` you would like to map to, or `steam_input_type_unknown` to let Steam do a best guess.|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An unknown input action origin you would like to translate.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// do a best guess here, let's pretend we have absolutely no idea how to handle this new controller
var _transposed_origin = steam_input_translate_action_origin(steam_input_type_unknown, global.shoot_origin);
var _path = steam_input_get_glyph_png_for_action_origin(_transposed_origin, steam_input_glyph_size_small, steam_input_glyph_style_dark);
var _sprite = sprite_add(_path, 1, false, false, 0, 0);
// do something with the sprite
// ...
// free the sprite:
sprite_delete(_sprite);
```
The above code tries to map an unknown action origin into something that this extension understands, and then loads a sprite representing that origin.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_device_binding_revision

This function returns the current action bindings revision as a struct, or `undefined` if there was an error.

<br>

**Syntax:**

> ```gml
> steam_input_get_device_binding_revision(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input controller handle to use.|

<br>

 <br>

<br>

**Returns:**

> [BindingRevision](input#bindingrevision) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _bindvers = steam_input_get_device_binding_revision(player_handle);
show_debug_message("Major = " + string(_bindvers.major) + ", minor = " + string(_bindvers.minor));
```
The above code prints the current device bindings revision into debug output.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_remote_play_session_id

This function returns the current Steam Remote Play session ID associated with the controller, or 0 if no session is associated.

<br>

**Syntax:**

> ```gml
> steam_input_get_remote_play_session_id(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The input controller handle to use.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _sessid = steam_input_get_remote_play_session_id(player_handle);
show_debug_message("Session ID = " + string(_sessid));
```
The above code prints the current Steam Remote Play session ID associated with the player controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_session_input_configuration_settings

This function returns the Steam Remote Play session opted-in gamepad types bitmask. Specifically the `steam_input_configuration_enable_type_` constants.

<br>

**Syntax:**

> ```gml
> steam_input_get_session_input_configuration_settings()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _setmask = steam_input_get_session_input_configuration_settings();
// how to detect for opt-in:
var _opted_into_ps = (_setmask & steam_input_configuration_enable_type_playstation) != 0;
var _opted_into_switch = (_setmask & steam_input_configuration_enable_type_switch) != 0;
// just print the bitmask:
show_debug_message("Settings bit mask = " + string(_setmask));
```
The above code prints the current Steam Remote Play session input bitmask into the debug output.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_dualsense_trigger_effect

This function is for input handles of DualSense controllers only, allows to apply an adaptive trigger effect to a DualSense input handle. The format of the struct is described in the example code. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_set_dualsense_trigger_effect(controller, param)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input controller handle to use.|
|param|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|Trigger effect parameter struct, see the example.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// please PLEASE PLEASE read the comments for each field here,
// your struct MUST follow this format, otherwise the extension will throw an exception.
// field comments taken from isteamdualsense.h header file from the Steamworks SDK.
var _param = {
	// which triggers to modify, L2, R2, or both
	trigger_mask: steam_input_sce_pad_trigger_effect_trigger_mask_l2 | steam_input_sce_pad_trigger_effect_trigger_mask_r2,
	// must be a valid array of 2 elements, always
	command: [
		// L2 data:
		{
			mode: steam_input_sce_pad_trigger_effect_mode_multiple_position_vibration,
			// command_data must be a valid struct, never undefined
			command_data: {
				// if mode_off then no fields from command_data will be read, otherwise:
				feedback_param: {
					// if mode_feedback
					position: 0, // position where the strength of target trigger start changing(0~9).
					strength: 0  // strength that the motor arm pushes back target trigger(0~8 (0: Same as Off mode)).
				},
				weapon_param: {
					// if mode_weapon
					start_position: 0, // position where the stiffness of trigger start changing(2~7).
					end_position: 0,   // position where the stiffness of trigger finish changing(start_position+1~8).
					strength: 0        // strength of gun trigger(0~8 (0: Same as Off mode)).
				},
				vibration_param: {
					// if mode_vibration
					position: 0,  // position where the motor arm start vibrating(0~9).
					amplitude: 0, // vibration amplitude(0~8 (0: Same as Off mode)).
					frequency: 0, // vibration frequency(0~255[Hz] (0: Same as Off mode)).
				},
				multiple_position_feedback_param: {
					// if mode_multiple_position_feedback
					// strength that the motor arm pushes back target trigger at position(0~8 (0: Same as Off mode)).
						*  strength[0] means strength of motor arm at position0.
						*  strength[1] means strength of motor arm at position1.
						*  ...
						*
					strength: [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ]
				},
				slope_feedback_param: {
					// if mode_slope_feedback
					start_position: 0, // position where the strength of target trigger start changing(0~end_position).
					end_position: 0,   // position where the strength of target trigger finish changing(start_position+1~9).
					start_strength: 0, // strength when trigger's position is start_position(1~8)
					end_strength: 0    // strength when trigger's position is end_position(1~8)
				},
				multiple_position_vibration_param: {
					// if mode_multiple_position_vibration
					frequency: 0, // vibration frequency(0~255 (0: Same as Off mode))
					// vibration amplitude at position(0~8 (0: Same as Off mode)).
						*  amplitude[0] means amplitude of vibration at position0.
						*  amplitude[1] means amplitude of vibration at position1.
						*  ...
						*
					amplitude: [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ]
				}
			}
		},
		// R2 data: even if your mask tells "only l2", you MUST still include the dummy r2 field:
		{
			mode: steam_input_sce_pad_trigger_effect_mode_off,
			command_data: {
				// MUST be present even when mode_off!!
			}
		}
	]
};
// apply the parameters to the dualsense controller:
steam_input_set_dualsense_trigger_effect(player_handle, _param);
```

The above code demonstrates the use of DualSense adaptive trigger effects in Steam Input, along with documenting every field in the struct.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_glyph_size

These constants are referenced by the following functions:

* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)

<br>

|Member|Description|
|----|----|
|`steam_input_glyph_size_small`|Small glyph|
|`steam_input_glyph_size_medium`|Medium glyph|
|`steam_input_glyph_size_large`|Large glyph|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_glyph_style

These constants are referenced by the following functions:

* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)
* [steam_input_get_glyph_svg_for_action_origin](input#steam_input_get_glyph_svg_for_action_origin)

<br>

|Member|Description|
|----|----|
|`steam_input_glyph_style_knockout`||
|`steam_input_glyph_style_light`||
|`steam_input_glyph_style_dark`||
|`steam_input_glyph_style_neutral_color_abxy`||
|`steam_input_glyph_style_solid_abxy`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_steam_controller_pad

These constants are referenced by the following functions:

* [steam_input_trigger_haptic_pulse_legacy](input#steam_input_trigger_haptic_pulse_legacy)
* [steam_input_trigger_repeated_haptic_pulse_legacy](input#steam_input_trigger_repeated_haptic_pulse_legacy)

<br>

|Member|Description|
|----|----|
|`steam_input_steam_controller_pad_left`|Left controller pad|
|`steam_input_steam_controller_pad_right`|Right controller pad|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_xbox_origin

These constants are referenced by the following functions:

* [steam_input_get_string_for_xbox_origin](input#steam_input_get_string_for_xbox_origin)
* [steam_input_get_glyph_for_xbox_origin](input#steam_input_get_glyph_for_xbox_origin)
* [steam_input_get_action_origin_from_xbox_origin](input#steam_input_get_action_origin_from_xbox_origin)

<br>

|Member|Description|
|----|----|
|`steam_input_xbox_origin_a`||
|`steam_input_xbox_origin_b`||
|`steam_input_xbox_origin_x`||
|`steam_input_xbox_origin_y`||
|`steam_input_xbox_origin_left_bumper`||
|`steam_input_xbox_origin_right_bumper`||
|`steam_input_xbox_origin_menu`||
|`steam_input_xbox_origin_view`||
|`steam_input_xbox_origin_left_trigger_pull`||
|`steam_input_xbox_origin_left_trigger_click`||
|`steam_input_xbox_origin_right_trigger_pull`||
|`steam_input_xbox_origin_right_trigger_click`||
|`steam_input_xbox_origin_left_stick_move`||
|`steam_input_xbox_origin_left_stick_click`||
|`steam_input_xbox_origin_left_stick_dpad_north`||
|`steam_input_xbox_origin_left_stick_dpad_south`||
|`steam_input_xbox_origin_left_stick_dpad_west`||
|`steam_input_xbox_origin_left_stick_dpad_east`||
|`steam_input_xbox_origin_right_stick_move`||
|`steam_input_xbox_origin_right_stick_click`||
|`steam_input_xbox_origin_right_stick_dpad_north`||
|`steam_input_xbox_origin_right_stick_dpad_south`||
|`steam_input_xbox_origin_right_stick_dpad_west`||
|`steam_input_xbox_origin_right_stick_dpad_east`||
|`steam_input_xbox_origin_dpad_north`||
|`steam_input_xbox_origin_dpad_south`||
|`steam_input_xbox_origin_dpad_west`||
|`steam_input_xbox_origin_dpad_east`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_type

These constants are referenced by the following functions:

* [steam_input_translate_action_origin](input#steam_input_translate_action_origin)

<br>

|Member|Description|
|----|----|
|`steam_input_type_unknown`||
|`steam_input_type_steam_controller`||
|`steam_input_type_xbox_360_controller`||
|`steam_input_type_xbox_one_controller`||
|`steam_input_type_generic_gamepad`||
|`steam_input_type_ps4_controller`||
|`steam_input_type_apple_mfi_controller`||
|`steam_input_type_android_controller`||
|`steam_input_type_switch_joycon_pair`||
|`steam_input_type_switch_joycon_single`||
|`steam_input_type_switch_pro_controller`||
|`steam_input_type_mobile_touch`||
|`steam_input_type_ps3_controller`||
|`steam_input_type_ps5_controller`||
|`steam_input_type_steam_deck_controller`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_configuration_enable_type

<br>

|Member|Description|
|----|----|
|`steam_input_configuration_enable_type_none`||
|`steam_input_configuration_enable_type_playstation`||
|`steam_input_configuration_enable_type_xbox`||
|`steam_input_configuration_enable_type_generic`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MotionData

This struct is referenced by the following functions:

* [steam_input_get_motion_data](input#steam_input_get_motion_data)

<br>

|Member|Type|Description|
|----|----|----|
|rot_quat_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X component of the orientation quaternion.|
|rot_quat_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y component of the orientation quaternion.|
|rot_quat_z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Z component of the orientation quaternion.|
|rot_quat_w|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|W component of the orientation quaternion.|
|pos_accel_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X component of the acceleration.|
|pos_accel_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y component of the acceleration.|
|pos_accel_z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Z component of the acceleration.|
|rot_vel_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X component of the angular velocity.|
|rot_vel_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y component of the angular velocity.|
|rot_vel_z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Z component of the angular velocity.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ActionData

This struct is referenced by the following functions:

* [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data)

<br>

|Member|Type|Description|
|----|----|----|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the action is bound to any button|
|state|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the action is currently held or not|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AnalogActionData

This struct is referenced by the following functions:

* [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data)

<br>

|Member|Type|Description|
|----|----|----|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this action is bound to any input element.|
|mode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_input_source_mode_` constant.|
|x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X axis of the input.|
|y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y axis of the input, **inverted by default**. See example code.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# BindingRevision

This struct is referenced by the following functions:

* [steam_input_get_device_binding_revision](input#steam_input_get_device_binding_revision)

<br>

|Member|Type|Description|
|----|----|----|
|major|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Major version digit.|
|minor|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Minor version digit.|

=======
<a id="top"></a>

# **Input**

The Steam Input API is designed to allow you to easily enable *full support* for Steam Input devices in your game. This means things such as:
  - Ability to use proper controller-specific glyphs for input hints.
  - Allow the user to easily rebind controls however they like via the Steam Input Configurator.
  - Share input mappings with others via the Steam Workshop.
  - and many more!

Before proceeding, please read [this page](https://partner.steamgames.com/doc/features/steam_controller/getting_started_for_devs) about the Steam Input API for developers before reading this page to have a good understanding of what are Input Handles, Action Sets, Action Set Layers, Digital Actions, Analog Actions, Action Origins, the Steam Input Configurator, and bindings.

> [!NOTE]
>
>  This API is designed for **advanced users only**, if you don't know why you need it, please use the native GML `gamepad_` functions instead.

## Functions

The following functions can be used to access the Steam Input from within GameMaker:

* [steam_input_init](input#steam_input_init)
* [steam_input_shutdown](input#steam_input_shutdown)
* [steam_input_set_input_action_manifest_file_path](input#steam_input_set_input_action_manifest_file_path)
* [steam_input_run_frame](input#steam_input_run_frame)
* [steam_input_wait_for_data](input#steam_input_wait_for_data)
* [steam_input_new_data_available](input#steam_input_new_data_available)
* [steam_input_get_connected_controllers](input#steam_input_get_connected_controllers)
* [steam_input_enable_device_callbacks](input#steam_input_enable_device_callbacks)
* [steam_input_enable_action_event_callbacks](input#steam_input_enable_action_event_callbacks)
* [steam_input_get_action_set_handle](input#steam_input_get_action_set_handle)
* [steam_input_activate_action_set](input#steam_input_activate_action_set)
* [steam_input_get_current_action_set](input#steam_input_get_current_action_set)
* [steam_input_activate_action_set_layer](input#steam_input_activate_action_set_layer)
* [steam_input_deactivate_action_set_layer](input#steam_input_deactivate_action_set_layer)
* [steam_input_deactivate_all_action_set_layers](input#steam_input_deactivate_all_action_set_layers)
* [steam_input_get_active_action_set_layers](input#steam_input_get_active_action_set_layers)
* [steam_input_get_digital_action_handle](input#steam_input_get_digital_action_handle)
* [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data)
* [steam_input_get_digital_action_origins](input#steam_input_get_digital_action_origins)
* [steam_input_get_string_for_digital_action_name](input#steam_input_get_string_for_digital_action_name)
* [steam_input_get_analog_action_handle](input#steam_input_get_analog_action_handle)
* [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data)
* [steam_input_get_analog_action_origins](input#steam_input_get_analog_action_origins)
* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)
* [steam_input_get_glyph_svg_for_action_origin](input#steam_input_get_glyph_svg_for_action_origin)
* [steam_input_get_glyph_for_action_origin_legacy](input#steam_input_get_glyph_for_action_origin_legacy)
* [steam_input_get_string_for_action_origin](input#steam_input_get_string_for_action_origin)
* [steam_input_get_string_for_analog_action_name](input#steam_input_get_string_for_analog_action_name)
* [steam_input_stop_analog_action_momentum](input#steam_input_stop_analog_action_momentum)
* [steam_input_get_motion_data](input#steam_input_get_motion_data)
* [steam_input_trigger_vibration](input#steam_input_trigger_vibration)
* [steam_input_trigger_vibration_extended](input#steam_input_trigger_vibration_extended)
* [steam_input_trigger_simple_haptic_event](input#steam_input_trigger_simple_haptic_event)
* [steam_input_set_led_color](input#steam_input_set_led_color)
* [steam_input_trigger_haptic_pulse_legacy](input#steam_input_trigger_haptic_pulse_legacy)
* [steam_input_trigger_repeated_haptic_pulse_legacy](input#steam_input_trigger_repeated_haptic_pulse_legacy)
* [steam_input_show_binding_panel](input#steam_input_show_binding_panel)
* [steam_input_get_input_type_for_handle](input#steam_input_get_input_type_for_handle)
* [steam_input_get_controller_for_gamepad_index](input#steam_input_get_controller_for_gamepad_index)
* [steam_input_get_gamepad_index_for_controller](input#steam_input_get_gamepad_index_for_controller)
* [steam_input_get_string_for_xbox_origin](input#steam_input_get_string_for_xbox_origin)
* [steam_input_get_glyph_for_xbox_origin](input#steam_input_get_glyph_for_xbox_origin)
* [steam_input_get_action_origin_from_xbox_origin](input#steam_input_get_action_origin_from_xbox_origin)
* [steam_input_translate_action_origin](input#steam_input_translate_action_origin)
* [steam_input_get_device_binding_revision](input#steam_input_get_device_binding_revision)
* [steam_input_get_remote_play_session_id](input#steam_input_get_remote_play_session_id)
* [steam_input_get_session_input_configuration_settings](input#steam_input_get_session_input_configuration_settings)
* [steam_input_set_dualsense_trigger_effect](input#steam_input_set_dualsense_trigger_effect)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [MotionData](input#motiondata)
* [ActionData](input#actiondata)
* [AnalogActionData](input#analogactiondata)
* [BindingRevision](input#bindingrevision)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [steam_input_glyph_size](input#steam_input_glyph_size)
* [steam_input_glyph_style](input#steam_input_glyph_style)
* [steam_input_steam_controller_pad](input#steam_input_steam_controller_pad)
* [steam_input_xbox_origin](input#steam_input_xbox_origin)
* [steam_input_type](input#steam_input_type)
* [steam_input_configuration_enable_type](input#steam_input_configuration_enable_type)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_init

With this function you can initialize the Steam Input API. It will return `true` if initialization was successful and `false` otherwise. If argument `explicitly_call_run_frame` is `true`, then you must manually call [steam_input_run_frame](input#steam_input_run_frame) to poll for input data and async events, otherwise that will be performed by the [steam_update](management#steam_update) function. After you initialize the Steam Input API, configuration events will be dispatched for any controllers connected while your game is running, they can be used to detect gamepad connection and when bindings have been updated so you need to refresh the sprites, input hints, etc.

> [!WARNING]
>
>  This function must be called ONLY if you **REALLY wish to use** the Steam Input API, or some other extensions in your project rely on Steam Input, otherwise calling it _may_ make native GameMaker `gamepad_` functions not see any controllers plugged in!

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_input_init(explicitly_call_run_frame)
> ```

|Argument|Type|Description|
|----|----|----|
|explicitly_call_run_frame|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Are you going to call [steam_input_run_frame](input#steam_input_run_frame) manually or not?|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A constant string `"steam_input_configuration_loaded"`.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Your game's app ID.|
|device_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the device this event refers to.|
|mapping_creator|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam ID of the user that created the loaded input mapping or `0` if none.|
|major_revision|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Major version digit of the mapping.|
|minor_revision|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Minor version digit of the mapping.|
|uses_steam_input_api|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this device is using the Action Set and Actions API.|
|uses_steam_gamepad_api|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this device is using the XInput emulation API.|

<br>

**Example:**

```gml
if (!steam_input_init(false))
{
    throw "Failed to initialize the Steam Input API";
}
```

```gml
/// @description Async - Steam event
if (async_load[? "event_type"] == "steam_input_configuration_loaded") {
    // bindings refreshed, update any sprites we've fetched in some handler script
    scr_refresh_input_hints(async_load[? "device_handle"]);
}
```
The above code checks to see if the Steam Input API was initialized, and throws an exception if it wasn't, then handles "configuration loaded" async events.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_shutdown

With this function you can tell Steam that you are done using the Steam Input API. It will return `true` if the operation was successful and `false` otherwise. Usually you do not need to call this, as when your game ends Steam will automatically release Steam Input for you. After this function had returned, no other Steam Input functions must be called.

<br>

**Syntax:**

> ```gml
> steam_input_shutdown()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_shutdown();
```
The above code shuts down the Steam Input API.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_input_action_manifest_file_path

This function can be used to set the absolute path to the input action manifest, in case you do not wish to use the Steam Workshop for this. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_set_input_action_manifest_file_path(absolute_path)
> ```

|Argument|Type|Description|
|----|----|----|
|absolute_path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Absolute path to the input action manifest file|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_set_input_action_manifest_file_path(working_directory + "manifest.vdf");
```
The above code sets the full path to the input action manifest file the game wants to use.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_run_frame

With this function you can poll for new input data from Steam Input if it is available, you do not need to call it manually unless you explicitly specified this when calling [steam_input_init](input#steam_input_init).

<br>

**Syntax:**

> ```gml
> steam_input_run_frame()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_run_frame();
```
The above code asks Steam Input to poll for new data if available.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_wait_for_data

With this function you can freeze the game until new input data had arrived, returns `true` if new data did arrive, or `false` if the timeout had expired or an error had occurred. This function is only useful for lockstep multiplayer games.

<br>

**Syntax:**

> ```gml
> steam_input_wait_for_data(wait_forever, timeout)
> ```

|Argument|Type|Description|
|----|----|----|
|wait_forever|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to wait for data to arrive forever.|
|timeout|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Data arrival timeout.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_wait_for_data(true, 0);
```
The above code will freeze the entire game until new input data is received from Steam Input.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_new_data_available

With this function you can check if there is new input data available since last read. Returns `true` if there is, `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_new_data_available()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_input_new_data_available())
{
    global.data_check_flag = true;
}
```
The above code checks if new data has been received since last poll, and sets a flag to `true` if there is.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_connected_controllers

With this function you can get an array of currently connected controller handles. This function returns an array of controller handles on success, and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_connected_controllers()
> ```

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
controllers = steam_input_get_connected_controllers();
if (is_undefined(controllers))
{
    throw "Unable to poll for controllers!";
}
```
The above code will poll the current connected controllers array, and throw an exception if there was an error.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_enable_device_callbacks

This function enables `Async - Steam` device connection and disconnection events, similar to `Async - System` type `gamepad connected` and `gamepad lost` events. The contents of [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) are described below. Returns `true` if the operation was successful, and `false` otherwise. This can be used as an alternative to [steam_input_get_connected_controllers](input#steam_input_get_connected_controllers) since in that case you don't need to iterate through the entire array, which may be faster depending on how your game is coded. Both methods can be used simultaneously without issues. This function needs to be called only once and cannot be undone.

> [!WARNING]
>
>  Depending on the type of the controller, multiple connection or disconnection events may be sent for one handle, be sure to handle that in your code, e.g. don't show a disconnection pop-up if the controller was already lost, and don't show a connection pop-up if this controller was already connected (and is not lost).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_input_enable_device_callbacks()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"steam_input_device_connected"` or `"steam_input_device_disconnected"`|
|disconnected_device_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Only present if `event_type` is `"steam_input_device_disconnected"`|
|connected_device_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Only present if `event_type` is `"steam_input_device_connected"`|

<br>

**Example:**

```gml
/// @description Create event
steam_input_enable_device_callbacks(); // enable connection events
```

```gml
/// @description Async - Steam event
if (async_load[? "event_type"] == "steam_input_device_connected") {
    scr_game_add_device(async_load[? "connected_device_handle"]); // register an input_handle
    show_debug_message("Discovered a new input_handle!");
}
else if (async_load[? "event_type"] == "steam_input_device_disconnected") {
    scr_game_remove_device(async_load[? "disconnected_device_handle"]); // de-register an input_handle
    show_debug_message("Lost an input_handle!");
}
```
The above code will enable device connection and disconnection events, then it will react to them by calling some handler function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_enable_action_event_callbacks

This function enables `Async - Steam` action events, this event will be called only when some digital or analog action will change its state, in case of digital actions that means a button is held or released, in case of analog actions that means the analog stick had moved, or the stick type had changed. The contents of [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) are described below. This is similar to [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data) and [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data), only here you don't have to poll for the actions manually, but you still need to obtain the handles via [steam_input_get_digital_action_handle](input#steam_input_get_digital_action_handle) and [steam_input_get_analog_action_handle](input#steam_input_get_analog_action_handle) respectively, otherwise Steam will think you don't care about these actions. This function needs to be called only once and cannot be undone.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_input_enable_action_event_callbacks()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"steam_input_action_event"`|
|controller_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller this event is for.|
|action_event_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_input_action_event_type_` constant|
|action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the digital or analog action, depending on the type|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not this action is currently available to be bound in the active action set. If it is not available, OR does not belong to the active action set, this will be false.|
|state|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|**DIGITAL ACTIONS ONLY:** state of the digital action, `true` or `false`.|
|mode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|**ANALOG ACTIONS ONLY:** A `steam_input_source_mode_` constant.|
|x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|**ANALOG ACTIONS ONLY:** X axis of the input|
|y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|**ANALOG ACTIONS ONLY:** Y axis of the input|

<br>

**Example:**

```gml
/// @description Create event
steam_input_enable_action_event_callbacks(); // enable action input events
```

```gml
/// @description Async - System event
if (async_load[? "event_type"] == "steam_input_action_event") {
    var _controller_handle = async_load[? "controller_handle"];
    var _action_handle = async_load[? "action_handle"];
    var _is_action_active = async_load[? "active"];
    if (_is_action_active) { // it's useless to try and handle an inactive action
        if (async_load[? "action_event_type"] == steam_input_action_event_type_digital_action) {
            var _digital_state = async_load[? "state"]; // true or false only, held or not held
            scr_register_digital_input(_controller_handle, _action_handle, _digital_state); // some handler
        }
        else if (async_load[? "action_event_type"] == steam_input_action_event_type_digital_action) {
            var _analog_mode = async_load[? "mode"]; // the user may be using a stick, or a mouse, or a touchpad...
            var _analog_x = async_load[? "x"];
            var _analog_y = async_load[? "y"];
            scr_register_analog_input(_controller_handle, _action_handle, _analog_mode, _analog_x, _analog_y); // some handler
        }
    }
    else {
        show_debug_message("Action " + string(_action_handle) + " not active for con " + string(_controller_handle)); // not bound?
    }
}
```
The above code will activate action input async events, and handle them correctly.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_action_set_handle

This function will try to resolve an action set by name, returning the handle of that action set.

> [!WARNING]
>
>  Due to a bug in the Steam Input API, if the game was launched without any controllers connected, all action set and action handle resolver functions will return 0, an invalid handle, as such it is required that you try to obtain handles every frame until at least one controller gets connected and you succeed.

<br>

**Syntax:**

> ```gml
> steam_input_get_action_set_handle(action_set_name)
> ```

|Argument|Type|Description|
|----|----|----|
|action_set_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the action set.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
/// @description Create event
main_action_set = 0; // '0' is an invalid handle.
menu_action_set = 0;
```

```gml
/// @description Step event
// due to a bug in the Steam Input API, we have to try and obtain these every frame until we succeed.
// check if any handle is invalid:
if (main_action_set == 0 || menu_action_set == 0) {
    // try to resolve:
    main_action_set = steam_input_get_action_set_handle("Set_Main");
    menu_action_set = steam_input_get_action_set_handle("Set_Menu");
    // if we failed and the functions return 0, we will try again, on the next frame.
}
```
The above code checks if any handle is 0, and if it is, it tries to obtain all handles again, until it eventually completes and all handles are valid.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_activate_action_set

With this function you can activate an action set on a specific controller, or all controllers by specifying the `steam_input_handle_all_controllers` constant as the controller handle. Returns `true` if the operation was successful, and `false` otherwise. This function is cheap to call and can be safely called every frame without hitting performance issues.

<br>

**Syntax:**

> ```gml
> steam_input_activate_action_set(controller, action_set)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The input handle of the controller.|
|action_set|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set, cannot be zero.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
switch (state) {
    case game_state.menu: {
        steam_input_activate_action_set(steam_input_handle_all_controllers, menu_action_set);
        scr_do_menu_input();
        break;
    }

    case game_state.play: {
        steam_input_activate_action_set(player_controller_handle, main_action_set);
        scr_do_gameplay_input(player_controller_handle);
        break;
    }
}
```
The above code will activate the appropriate action set based on which state the game is currently in.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_current_action_set

This function will return the handle of the currently activated action set on a given controller handle, or `0` if there is no action set currently active.

<br>

**Syntax:**

> ```gml
> steam_input_get_current_action_set(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_input_get_current_action_set(player_handle) == 0) {
    steam_input_activate_action_set(player_handle, menu_action_set);
}
```
The above code will check to see if there is no action set activated for a controller, and if there isn't, it will activate a menu action set.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_activate_action_set_layer

This function will activate an action set layer on top of the current action set on a specified controller. It returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_activate_action_set_layer(controller, action_set_layer)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller.|
|action_set_layer|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set layer.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_activate_action_set_layer(player_handle, action_set_layer_sniper);
```
The above code will activate a "sniper" action set layer on top of any currently activated action sets. Returns `true` if the operation was successful and `false` otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_deactivate_action_set_layer

This function will deactivate a specific action set layer from the specified controller. It returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_deactivate_action_set_layer(controller, action_set_layer)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller.|
|action_set_layer|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set layer.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_deactivate_action_set_layer(player_handle, action_set_layer_sniper);
```
The above code will deactivate the "sniper" action set layer from the `player_handle` controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_deactivate_all_action_set_layers

This function will deactivate all action set layers on a specified controller. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_deactivate_all_action_set_layers(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_deactivate_all_action_set_layers(player_handle);
```
The above code will deactivate all action set layers on the `player_handle` controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_active_action_set_layers

This function will return an array of currently active action set layer handles on a specified controller. Returns an array of action set layer handles on success, and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_active_action_set_layers(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _layers = steam_input_get_active_action_set_layers(player_handle);
if (array_length(_layers) > 0) {
    steam_input_deactivate_all_action_set_layers(player_handle);
}
```
The above code will retrieve all currently active action set layers for `player_handle`, and if there are some active, it will deactivate all action set layers.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_digital_action_handle

This function will resolve a digital action by name, and return that action's handle. Keep in mind that no two actions can have the same name, even if they are defined in different action sets, since Steam does not differentiate action names for each set.

> [!WARNING]
>
>  Due to a bug in the Steam Input API, if the game was launched without any controllers connected, all action set and action handle resolver functions will return 0, an invalid handle, as such it is required that you try to obtain handles every frame until at least one controller gets connected and you succeed.

<br>

**Syntax:**

> ```gml
> steam_input_get_digital_action_handle(digital_action_name)
> ```

|Argument|Type|Description|
|----|----|----|
|digital_action_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the digital action.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
/// @description Create event
action_shoot = 0; // '0' is an invalid handle.
action_roll = 0;
```

```gml
/// @description Step event
if (action_shoot == 0 || action_roll == 0) {
    action_shoot = steam_input_get_digital_action_handle("DAction_Shoot");
    action_roll = steam_input_get_digital_action_handle("DAction_Roll");
}
```
The above code will try to obtain handles of digital actions `shoot` and `roll`, if it failed, it will try again on the next frame.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_digital_action_data

This function will return current input data for a given digital action on a given controller. It returns the `digital_action_data` struct on success and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_digital_action_data(controller, action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller to use.|
|action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the digital action to poll for.|

<br>

 <br>

<br>

**Returns:**

> [ActionData](input#actiondata) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _data = steam_input_get_digital_action_data(player_handle, action_shoot);
with (objPlayer) {
    isShooting = _data.active && _data.state;
}
```
The above code will set the `isShooting` variable in the player object to `true` if the action is active and is currently held, or `false` otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_digital_action_origins

This function will retrieve an array of input origins for a specified action and controller handles. This is the function you should use when trying to obtain input hint prompts, keep in mind that it returns an array because multiple buttons can be bound to one action in the Steam Input Configurator. Also keep in mind that input hints may change mid-game as the Steam Input Configurator is accessible inside the Steam Overlay, this is why it's recommended that you update all input sprites when you get a Configuration `Async - Steam` event for the controller(s) you are interested in.

<br>

**Syntax:**

> ```gml
> steam_input_get_digital_action_origins(controller, action_set, digital_action)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller to use.|
|action_set|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set.|
|digital_action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the digital action inside the action set.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// this example function returns a horizontal strip of input hints as a single sprite frame
// do not forget to use sprite_delete() when you no longer need the returned sprite.
function scr_sprite_for_action(player_handle, action_set_handle, action_handle, is_digital_action) {
    var _origins = is_digital_action
        ? steam_input_get_digital_action_origins(player_handle, action_set_handle, action_handle)
        : steam_input_get_analog_action_origins(player_handle, action_set_handle, action_handle);
    if (is_undefined(_origins) || array_length(_origins) == 0) {
        // something is wrong or no buttons are bound
        return -1;
    }
    var _hint_count = array_length(_origins),
        _hint_width = 32,
        _hint_height = 32,
        _hint_size = steam_input_glyph_size_small, // _small is 32x32 pixels
        _hint_style = steam_input_glyph_style_dark; // prefer dark glyphs for the sake of this example
    var _surf = surface_create(_hint_count * _hint_width, _hint_height);
    surface_set_target(_surf);
    draw_clear_alpha(c_black, 0);
    for (var _h = 0; _h < _hint_count; ++_h) {
        var _origin = _origins[_h];
        var _path = steam_input_get_glyph_png_for_action_origin(_origin, _hint_size, _hint_style);
        var _tempspr = sprite_add(_path, 1, false, false, 0, 0);
        draw_sprite(_tempspr, 0, _hint_width * _h, 0);
        sprite_delete(_tempspr);
    }
    surface_reset_target();
    var _sprstrip = sprite_create_from_surface(_surf, 0, 0, surface_get_width(_surf), surface_get_height(_surf), false, false, 0, 0);
    // you can add a call to sprite_set_offset() if you wish to auto-set the sprite origin to middle centre.
    surface_free(_surf);
    return _sprstrip;
}

global.shoot_sprite = scr_sprite_for_action(player_handle, main_action_set, action_shoot, true);
draw_sprite(global.shoot_sprite, 0, 64, 64);
```
The above code defines an example of how to turn action origins into a sprite that you can draw in-game, for example on the GUI Layer.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_digital_action_name

This function will return the localized name of a digital action as specified by Steam localization settings. Keep in mind that the Steam language may be different than the OS language, and this function will always use the language settings of the Steam client, not the OS.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_digital_action_name(digital_action)
> ```

|Argument|Type|Description|
|----|----|----|
|digital_action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the digital action.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
shoot_name_loc = steam_input_get_string_for_digital_action_name(action_shoot);
```
The above code will get the localized name for the shoot action, and store it in the variable `shoot_name_loc`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_analog_action_handle

This function will resolve an analog action by name, and return that action's handle. Keep in mind that no two actions can have the same name, even if they are defined in different action sets, since Steam does not differentiate action names for each set.

> [!WARNING]
>
>  Due to a bug in the Steam Input API, if the game was launched without any controllers connected, all action set and action handle resolver functions will return 0, an invalid handle, as such it is required that you try to obtain handles every frame until at least one controller gets connected and you succeed.

<br>

**Syntax:**

> ```gml
> steam_input_get_analog_action_handle(analog_action_name)
> ```

|Argument|Type|Description|
|----|----|----|
|analog_action_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the analog action.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
/// @description Create event
action_move = 0; // '0' is an invalid handle.
action_aim = 0;
```

```gml
/// @description Step event
if (action_move == 0 || action_aim == 0) {
    action_move = steam_input_get_analog_action_handle("AAction_Move");
    action_aim = steam_input_get_analog_action_handle("AAction_Aim");
}
```
The above code will try to obtain handles of analog actions `move` and `aim`, if it failed, it will try again on the next frame.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_analog_action_data

This function will return the current input data for a given analog action on a given controller. It returns the [AnalogActionData](input#analogactiondata) struct on success and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_analog_action_data(controller, action_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller to use.|
|action_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the analog action to poll for.|

<br>

 <br>

<br>

**Returns:**

> [AnalogActionData](input#analogactiondata)

<br>

**Example:**

```gml
var _data = steam_input_get_analog_action_data(player_handle, action_move);
if (_data.active) {
    with (objPlayer) {
        x += _data.x * move_speed;
        // in Steam Input the Y axis is in a different direction than GameMaker, so we need to invert it.
        y += -_data.y * move_speed;
        // you might want to use different crosshairs if the movement came from a touchpad or an analog stick.
        last_input_mode = _data.mode;
    }
}
```
The above code will move the player object accordingly to the input data for the `move` analog action.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_analog_action_origins

This function will retrieve an array of input origins for a specified action and controller handles. This is the function you should use when trying to obtain input hint prompts, keep in mind that it returns an array because multiple buttons can be bound to one action in the Steam Input Configurator. Also keep in mind that input hints may change mid-game as the Steam Input Configurator is accessible inside the Steam Overlay, this is why it's recommended that you update all input sprites when you get a Configuration `Async - Steam` event for the controller(s) you are interested in.

<br>

**Syntax:**

> ```gml
> steam_input_get_analog_action_origins(controller, action_set, action)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the controller to use.|
|action_set|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the action set.|
|action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the analog action inside the action set.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// this example function returns a horizontal strip of input hints as a single sprite frame
// do not forget to use sprite_delete() when you no longer need the returned sprite.
function scr_sprite_for_action(player_handle, action_set_handle, action_handle, is_digital_action) {
    var _origins = is_digital_action
        ? steam_input_get_digital_action_origins(player_handle, action_set_handle, action_handle)
        : steam_input_get_analog_action_origins(player_handle, action_set_handle, action_handle);
    if (is_undefined(_origins) || array_length(_origins) == 0) {
        // something is wrong or no buttons are bound
        return -1;
    }
    var _hint_count = array_length(_origins),
        _hint_width = 32,
        _hint_height = 32,
        _hint_size = steam_input_glyph_size_small, // _small is 32x32 pixels
        _hint_style = steam_input_glyph_style_dark; // prefer dark glyphs for the sake of this example
    var _surf = surface_create(_hint_count * _hint_width, _hint_height);
    surface_set_target(_surf);
    draw_clear_alpha(c_black, 0);
    for (var _h = 0; _h < _hint_count; ++_h) {
        var _origin = _origins[_h];
        var _path = steam_input_get_glyph_png_for_action_origin(_origin, _hint_size, _hint_style);
        var _tempspr = sprite_add(_path, 1, false, false, 0, 0);
        draw_sprite(_tempspr, 0, _hint_width * _h, 0);
        sprite_delete(_tempspr);
    }
    surface_reset_target();
    var _sprstrip = sprite_create_from_surface(_surf, 0, 0, surface_get_width(_surf), surface_get_height(_surf), false, false, 0, 0);
    // you can add a call to sprite_set_offset() if you wish to auto-set the sprite origin to middle centre.
    surface_free(_surf);
    return _sprstrip;
}

global.move_sprite = scr_sprite_for_action(player_handle, main_action_set, action_move, false); // not digital this time!
draw_sprite(global.move_sprite, 0, 64, 64);
```
The above code defines an example of how to turn action origins into a sprite that you can draw in-game, for example on the GUI Layer.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_png_for_action_origin

This function will return a full path to a PNG file of the glyph image of an action origin. The path is automatically added into the GameMaker's filesystem sandbox list, so that you can use the returned path in [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) or [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) no matter if you have the sandbox enabled or disabled.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_png_for_action_origin(origin, size, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Action origin to get the PNG of.|
|size|[steam_input_glyph_size](input#steam_input_glyph_size)|A `steam_input_glyph_size_` constant.|
|flags|[steam_input_glyph_style](input#steam_input_glyph_style)|A `steam_input_glyph_style_` bit flags constant.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _path = steam_input_get_glyph_png_for_action_origin(global.shoot_origin, steam_input_glyph_size_small, steam_input_glyph_style_dark);
global.shoot_sprite = sprite_add(_path, 1, false, false, 0, 0);
```
The above code will get a PNG representing an action origin and load it as a sprite. For an extended example please see the example code from [steam_input_get_digital_action_origins](input#steam_input_get_digital_action_origins).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_svg_for_action_origin

This function will return a full path to an SVG file of the glyph image of an action origin. The path is automatically added into the GameMaker's filesystem sandbox list, so that you can use the returned path in [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) no matter if you have the sandbox enabled or disabled. As for now GameMaker has no native capabilities to draw SVG files, but such ability may be added in the future. If you have your own SVG renderer then this function might be useful for you. Since SVGs do not have a fixed size and can be freely scaled, there is no `size` argument like in [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin).

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_svg_for_action_origin(origin, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Action origin to get the SVG of.|
|flags|[steam_input_glyph_style](input#steam_input_glyph_style)|A `steam_input_glyph_style_` bit flags constant.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _svg_path = steam_input_get_glyph_svg_for_action_origin(global.shoot_origin, steam_input_glyph_style_dark);
```

The above code will get the path to an SVG representing an action origin and store it in a local variable `_svg_path`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_for_action_origin_legacy

This function will return a full path to a PNG file of the glyph image of an action origin. The path is automatically added into the GameMaker's filesystem sandbox list, so that you can use the returned path in [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) or [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) no matter if you have the sandbox enabled or disabled. The image will be in legacy Steam Big Picture design style, if you wish to use the new Steam Deck styled glyphs (also called Knockout glyphs in Valve's documentation), please use the function [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin) instead.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_for_action_origin_legacy(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Action origin to get the PNG of.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _path = steam_input_get_glyph_for_action_origin_legacy(global.shoot_origin);
global.shoot_sprite = sprite_add(_path, 1, false, false, 0, 0);
```
The above code will get a PNG representing an action origin and load it as a sprite.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_action_origin

This function will return a localized name of an action origin, for example `"Y Button"` if the Steam language is set to English, or `"Кнопка Y"` if it is set to Russian. Keep in mind that the OS language may be different from the Steam client language, and the Steam language will be used instead.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_action_origin(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Action origin to get the localized name of.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
global.shoot_name = steam_input_get_string_for_action_origin(global.shoot_origin);
```
The above code will get a localized name of the shoot origin and store it in a global variable `shoot_name`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_analog_action_name

This function will return the localized name of an analog action as specified by Steam localization settings. Keep in mind that the Steam language may be different than the OS language, and this function will always use the language settings of the Steam client, not the OS.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_analog_action_name(action)
> ```

|Argument|Type|Description|
|----|----|----|
|action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the analog action.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
move_name_loc = steam_input_get_string_for_analog_action_name(action_move);
```
The above code will get the localized name for the move action, and store it in the variable `move_name_loc`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_stop_analog_action_momentum

This function will stop the momentum of an analog action if the input device is, for example, a trackball. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_stop_analog_action_momentum(controller, action)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the analog action.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_stop_analog_action_momentum(player_handle, action_move);
```
The above code will stop the analog momentum of the move action.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_motion_data

This function will obtain raw gyroscope and accelerometer data in the controller's native format. Returns the  `motion_data` struct on success and `undefined` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_get_motion_data(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [MotionData](input#motiondata) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _data = steam_input_get_motion_data(player_handle);
if (is_undefined(_data)) {
    exit;
}
var _dt = delta_time / 1000000;
// this math will only work for the DualShock 4 controller
x += _dt * room_width * (_data.rot_vel_y / -32767);
y += _dt * room_height * (_data.rot_vel_x / -32767);
image_angle = radtodeg(_dt * (_data.rot_vel_z / 32767));
```
The above code will rotate and move the object based on the angular velocity data of the controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_vibration

This function will trigger a vibration effect on the target controller. Keep in mind that due to physical differences of each controller, the motors may not be the exact same, for example on the DualShock 4 controller the left motor is bigger and faster than the right one. Returns `true` on success and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_vibration(controller, left_speed, right_speed)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|left_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the left motor from 0 to 65535.|
|right_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the right motor from 0 to 65535.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_vibration(player_handle, 65535 / 2, 65535 / 2);
```
The above code will trigger a vibration effect at half the maximum power on both motors.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_vibration_extended

This function will trigger an extended vibration effect on the target controller. Keep in mind that due to physical differences of each controller, the motors may not be the exact same, for example on the DualShock 4 controller the left motor is bigger and faster than the right one. Also keep in mind that not all controllers may support the extended vibration effects. Returns `true` on success and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_vibration_extended(controller, left_speed, right_speed, left_trigger_speed, right_trigger_speed)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|left_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the left motor from 0 to 65535.|
|right_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the right motor from 0 to 65535.|
|left_trigger_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the left trigger from 0 to 65535.|
|right_trigger_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Speed of the right trigger from 0 to 65535.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_vibration_extended(player_handle, 65535 / 2, 65535 / 2, 65535 / 4, 65535 / 4);
```
The above code will trigger a vibration effect at half the maximum power on vibration motors, and set the trigger speed for both triggers to a quarter.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_simple_haptic_event

This function will trigger a simple haptic event if the target controller supports them. Returns `true` on success and `false` on failure.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_simple_haptic_event(controller, location, intensity, gain_db, other_intensity, other_gain_db)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|location|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_input_controller_haptic_location_` constant.|
|intensity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Intensity of the first motor from 0 to 255.|
|gain_db|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Gain in dB units, can be negative, from -127 to 128.|
|other_intensity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Intensity of the second motor from 0 to 255.|
|other_gain_db|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Gain of the second motor in dB units, can be negative, from -127 to 128.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_simple_haptic_event(controller, steam_input_controller_haptic_location_both, 255 / 2, 0, 255 / 2, 0);
```
The above code will trigger a simple haptic event with half intensity and neutral dB gain on both motors of the controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_led_color

This function will set or reset the color of the LED on the controller. Keep in mind that not all controllers have LEDs in them, and that the default user color of the controller differs between manufacturers, but your custom ones should always look almost the same.

<br>

**Syntax:**

> ```gml
> steam_input_set_led_color(controller, color, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|color|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Color value to use.|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_input_led_flag_` constant.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// to set your own color:
var _rainbow = make_color_hsv((get_timer() / 100000) mod (255 + 1), 255, 255); // cycle through the Hue.
steam_input_set_led_color(controller, _rainbow, steam_input_led_flag_set_color);
// to reset to the default color:
steam_input_set_led_color(controller, c_black, steam_input_led_flag_restore_user_default);
```
The above code first sets the LED color to a custom one, then resets the color to the default one.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_haptic_pulse_legacy

This function runs a haptic pulse through the legacy API, this is only useful if the target controller is a Steam Controller. Returns `true` on success and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_haptic_pulse_legacy(controller, pad, duration_in_ms)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|pad|[steam_input_steam_controller_pad](input#steam_input_steam_controller_pad)|A `steam_input_steam_controller_pad_` constant.|
|duration_in_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Duration of the pulse in milliseconds.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_haptic_pulse_legacy(player_handle, steam_input_steam_controller_pad_left, 2 * 1000);
```
The above code runs a haptic pulse on the left motor for two seconds (2000 milliseconds).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_trigger_repeated_haptic_pulse_legacy

This function runs a repeated haptic pulse through the legacy API, this is only useful if the target controller is a Steam Controller. It returns `true` on success and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_trigger_repeated_haptic_pulse_legacy(controller, pad, duration_in_ms, offset_in_ms, repeat_times, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|
|pad|[steam_input_steam_controller_pad](input#steam_input_steam_controller_pad)|A `steam_input_steam_controller_pad_` constant.|
|duration_in_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Duration of the pulse in milliseconds.|
|offset_in_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset from which to start looping in milliseconds.|
|repeat_times|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of times to repeat the loop|
|flags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Repeated haptic pulse flags|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_trigger_repeated_haptic_pulse_legacy(player_handle, steam_input_steam_controller_pad_left, 2 * 1000, 100, 2, 0);
```
The above code runs a repeated haptic pulse on the left motor for two seconds (2000 milliseconds), the next iterations will start at 100 milliseconds and this will repeat two times.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_show_binding_panel

This function opens the Steam Input Configurator for the target controller which allows the player to rebind controls in-game. If Steam is not running in Big Picture, a new window will be opened, otherwise the configurator will be invoked as a part of the Steam Overlay. Keep in mind that the player can open the Configurator without this function too, by pressing the "Controller Layout" button in the Steam Overlay. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_show_binding_panel(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_input_show_binding_panel(player_handle);
```
The above code opens the Steam Input Configurator for the controller handle stored in `player_handle`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_input_type_for_handle

This function returns the type of the target controller. Useful if you want to know which features are most likely supported by the target controller.

<br>

**Syntax:**

> ```gml
> steam_input_get_input_type_for_handle(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _input_type = steam_input_get_input_type_for_handle(player_handle);
var _msg = "The controller type is ";
var _typestr = "Unknown";
switch (_input_type) {
    case steam_input_type_steam_controller: _typestr = "Steam Controller"; break;
    case steam_input_type_xbox_360_controller: _typestr = "Xbox 360"; break;
    case steam_input_type_xbox_one_controller: _typestr = "Xbox One"; break;
    case steam_input_type_generic_gamepad: _typestr = "Generic Gamepad"; break;
    case steam_input_type_ps4_controller: _typestr = "DualShock 4"; break;
    case steam_input_type_apple_mfi_controller: _typestr = "Apple MFi"; break;
    case steam_input_type_android_controller: _typestr = "Android"; break;
    case steam_input_type_switch_joycon_pair: _typestr = "Joy-Con Pair"; break;
    case steam_input_type_switch_joycon_single: _typestr = "Single Joy-Con"; break;
    case steam_input_type_switch_pro_controller: _typestr = "Pro Controller"; break;
    case steam_input_type_mobile_touch: _typestr = "Mobile Touch"; break;
    case steam_input_type_ps3_controller: _typestr = "DualShock 3"; break;
    case steam_input_type_ps5_controller: _typestr = "DualSense"; break;
    case steam_input_type_steam_deck_controller: _typestr = "Steam Deck"; break;
}
show_debug_message(_msg + _typestr);
```
The above code prints the type of the controller as a string to debug output.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_controller_for_gamepad_index

This function returns the input handle for an XInput gamepad slot, or 0 if that slot is not powered by Steam Input. That can be used to match between native GameMaker `gamepad_` slots and Steam Input controllers on Windows. Since on Windows the GameMaker pad slots from 0 to 3 are XInput controllers, and from 4 to 12 are DirectInput controllers. This function only works with emulated XInput controllers.

<br>

**Syntax:**

> ```gml
> steam_input_get_controller_for_gamepad_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|XInput slot from 0 to 3 included.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _slot0h = steam_input_get_controller_for_gamepad_index(0);
if (_slot0h != 0) {
    show_debug_message("GM slot 0 handle = " + string(_slot0h));
}
```
The above code prints the controller handle for the first XInput gamepad slot if it is valid.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_gamepad_index_for_controller

This function is the reverse of [steam_input_get_controller_for_gamepad_index](input#steam_input_get_controller_for_gamepad_index), except it allows you to determine whether a Steam Input handle is being emulated as XInput as well or not. See the definition of the reverse function for more information about slots.

<br>

**Syntax:**

> ```gml
> steam_input_get_gamepad_index_for_controller(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input handle of the controller.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _slot0i = steam_input_get_gamepad_index_for_controller(player_handle);
if (_slot0i >= 0) {
    show_debug_message("GM slot for player is = " + string(_slot0i));
}
```
The above code prints the XInput slot for the player controller if it's valid.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_string_for_xbox_origin

This function turns a [steam_input_xbox_origin](input#steam_input_xbox_origin) constant into a localized string, the language will be taken from Steam client settings. For example `"A Button"` if it's English or `"Кнопка A"` if it's Russian.

<br>

**Syntax:**

> ```gml
> steam_input_get_string_for_xbox_origin(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[steam_input_xbox_origin](input#steam_input_xbox_origin)|A `steam_input_xbox_origin_` constant.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message("A Button is " + steam_input_get_string_for_xbox_origin(steam_input_xbox_origin_a));
```
The above code prints the localized name of the Xbox 360 A button origin.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_glyph_for_xbox_origin

This returns a path to a PNG associated with a [steam_input_xbox_origin](input#steam_input_xbox_origin) constant. The returned path will be automatically added into the GameMaker filesystem sandbox list so it can be used with [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) or [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) no matter whether you have sandbox enabled or not.

<br>

**Syntax:**

> ```gml
> steam_input_get_glyph_for_xbox_origin(origin)
> ```

|Argument|Type|Description|
|----|----|----|
|origin|[steam_input_xbox_origin](input#steam_input_xbox_origin)|A `steam_input_xbox_origin_` constant.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _path = steam_input_get_glyph_for_xbox_origin(steam_input_xbox_origin_a);
var _sprite = sprite_add(_path, 1, false, false, 0, 0);
// ...
// do not forget to free the sprite when you're done:
sprite_delete(_sprite);
```
The above code loads a PNG file associated with `steam_input_xbox_origin_a` as a sprite.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_action_origin_from_xbox_origin

This function returns the closest origin that maps to the [steam_input_xbox_origin](input#steam_input_xbox_origin) constant for the target controller. So for a DualShock 4 controller handle `steam_input_xbox_origin_a` will return the "cross" button origin. Useful for transposing Xbox 360 button hints into the target controller button hints without using the Actions and Action Sets.

<br>

**Syntax:**

> ```gml
> steam_input_get_action_origin_from_xbox_origin(controller, origin)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Target controller handle to use.|
|origin|[steam_input_xbox_origin](input#steam_input_xbox_origin)|A `steam_input_xbox_origin_` constant.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// original origin:
var _xbox_origin = steam_input_xbox_origin_y;
// transposed origin: (ex: (Y) -> (TRIANGLE) on DS4)
var _transposed_origin = steam_input_get_action_origin_from_xbox_origin(player_handle, _xbox_origin);
var _path = steam_input_get_glyph_png_for_action_origin(_transposed_origin, steam_input_glyph_size_small, steam_input_glyph_style_dark);
var _sprite = sprite_add(_path, 1, false, false, 0, 0);
// do something with the sprite
// ...
// free the sprite:
sprite_delete(_sprite);
```
The above code loads an input sprite of the Xbox 360 button "Y" in the target controller's style.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_translate_action_origin

This function allows to translate an action origin for a new unknown controller type into an origin that this extension will understand. This is useful if a new controller is released, its support is added into Steam Input, the Steam client is updated, the Steam Input Configurator is updated, but your game is not, and it doesn't know about this controller. With this function you can try to obtain the closest origin that maps to that unknown-for-your-game controller origin.

<br>

**Syntax:**

> ```gml
> steam_input_translate_action_origin(type, origin)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[steam_input_type](input#steam_input_type)|`steam_input_type_` you would like to map to, or `steam_input_type_unknown` to let Steam do a best guess.|
|origin|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An unknown input action origin you would like to translate.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// do a best guess here, let's pretend we have absolutely no idea how to handle this new controller
var _transposed_origin = steam_input_translate_action_origin(steam_input_type_unknown, global.shoot_origin);
var _path = steam_input_get_glyph_png_for_action_origin(_transposed_origin, steam_input_glyph_size_small, steam_input_glyph_style_dark);
var _sprite = sprite_add(_path, 1, false, false, 0, 0);
// do something with the sprite
// ...
// free the sprite:
sprite_delete(_sprite);
```
The above code tries to map an unknown action origin into something that this extension understands, and then loads a sprite representing that origin.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_device_binding_revision

This function returns the current action bindings revision as a struct, or `undefined` if there was an error.

<br>

**Syntax:**

> ```gml
> steam_input_get_device_binding_revision(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input controller handle to use.|

<br>

 <br>

<br>

**Returns:**

> [BindingRevision](input#bindingrevision) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _bindvers = steam_input_get_device_binding_revision(player_handle);
show_debug_message("Major = " + string(_bindvers.major) + ", minor = " + string(_bindvers.minor));
```
The above code prints the current device bindings revision into debug output.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_remote_play_session_id

This function returns the current Steam Remote Play session ID associated with the controller, or 0 if no session is associated.

<br>

**Syntax:**

> ```gml
> steam_input_get_remote_play_session_id(controller)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The input controller handle to use.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _sessid = steam_input_get_remote_play_session_id(player_handle);
show_debug_message("Session ID = " + string(_sessid));
```
The above code prints the current Steam Remote Play session ID associated with the player controller.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_get_session_input_configuration_settings

This function returns the Steam Remote Play session opted-in gamepad types bitmask. Specifically the `steam_input_configuration_enable_type_` constants.

<br>

**Syntax:**

> ```gml
> steam_input_get_session_input_configuration_settings()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _setmask = steam_input_get_session_input_configuration_settings();
// how to detect for opt-in:
var _opted_into_ps = (_setmask & steam_input_configuration_enable_type_playstation) != 0;
var _opted_into_switch = (_setmask & steam_input_configuration_enable_type_switch) != 0;
// just print the bitmask:
show_debug_message("Settings bit mask = " + string(_setmask));
```
The above code prints the current Steam Remote Play session input bitmask into the debug output.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_set_dualsense_trigger_effect

This function is for input handles of DualSense controllers only, allows to apply an adaptive trigger effect to a DualSense input handle. The format of the struct is described in the example code. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_input_set_dualsense_trigger_effect(controller, param)
> ```

|Argument|Type|Description|
|----|----|----|
|controller|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Input controller handle to use.|
|param|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|Trigger effect parameter struct, see the example.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
// please PLEASE PLEASE read the comments for each field here,
// your struct MUST follow this format, otherwise the extension will throw an exception.
// field comments taken from isteamdualsense.h header file from the Steamworks SDK.
var _param = {
	// which triggers to modify, L2, R2, or both
	trigger_mask: steam_input_sce_pad_trigger_effect_trigger_mask_l2 | steam_input_sce_pad_trigger_effect_trigger_mask_r2,
	// must be a valid array of 2 elements, always
	command: [
		// L2 data:
		{
			mode: steam_input_sce_pad_trigger_effect_mode_multiple_position_vibration,
			// command_data must be a valid struct, never undefined
			command_data: {
				// if mode_off then no fields from command_data will be read, otherwise:
				feedback_param: {
					// if mode_feedback
					position: 0, // position where the strength of target trigger start changing(0~9).
					strength: 0  // strength that the motor arm pushes back target trigger(0~8 (0: Same as Off mode)).
				},
				weapon_param: {
					// if mode_weapon
					start_position: 0, // position where the stiffness of trigger start changing(2~7).
					end_position: 0,   // position where the stiffness of trigger finish changing(start_position+1~8).
					strength: 0        // strength of gun trigger(0~8 (0: Same as Off mode)).
				},
				vibration_param: {
					// if mode_vibration
					position: 0,  // position where the motor arm start vibrating(0~9).
					amplitude: 0, // vibration amplitude(0~8 (0: Same as Off mode)).
					frequency: 0, // vibration frequency(0~255[Hz] (0: Same as Off mode)).
				},
				multiple_position_feedback_param: {
					// if mode_multiple_position_feedback
					// strength that the motor arm pushes back target trigger at position(0~8 (0: Same as Off mode)).
						*  strength[0] means strength of motor arm at position0.
						*  strength[1] means strength of motor arm at position1.
						*  ...
						*
					strength: [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ]
				},
				slope_feedback_param: {
					// if mode_slope_feedback
					start_position: 0, // position where the strength of target trigger start changing(0~end_position).
					end_position: 0,   // position where the strength of target trigger finish changing(start_position+1~9).
					start_strength: 0, // strength when trigger's position is start_position(1~8)
					end_strength: 0    // strength when trigger's position is end_position(1~8)
				},
				multiple_position_vibration_param: {
					// if mode_multiple_position_vibration
					frequency: 0, // vibration frequency(0~255 (0: Same as Off mode))
					// vibration amplitude at position(0~8 (0: Same as Off mode)).
						*  amplitude[0] means amplitude of vibration at position0.
						*  amplitude[1] means amplitude of vibration at position1.
						*  ...
						*
					amplitude: [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ]
				}
			}
		},
		// R2 data: even if your mask tells "only l2", you MUST still include the dummy r2 field:
		{
			mode: steam_input_sce_pad_trigger_effect_mode_off,
			command_data: {
				// MUST be present even when mode_off!!
			}
		}
	]
};
// apply the parameters to the dualsense controller:
steam_input_set_dualsense_trigger_effect(player_handle, _param);
```

The above code demonstrates the use of DualSense adaptive trigger effects in Steam Input, along with documenting every field in the struct.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_glyph_size

These constants are referenced by the following functions:

* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)

<br>

|Member|Description|
|----|----|
|`steam_input_glyph_size_small`|Small glyph|
|`steam_input_glyph_size_medium`|Medium glyph|
|`steam_input_glyph_size_large`|Large glyph|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_glyph_style

These constants are referenced by the following functions:

* [steam_input_get_glyph_png_for_action_origin](input#steam_input_get_glyph_png_for_action_origin)
* [steam_input_get_glyph_svg_for_action_origin](input#steam_input_get_glyph_svg_for_action_origin)

<br>

|Member|Description|
|----|----|
|`steam_input_glyph_style_knockout`||
|`steam_input_glyph_style_light`||
|`steam_input_glyph_style_dark`||
|`steam_input_glyph_style_neutral_color_abxy`||
|`steam_input_glyph_style_solid_abxy`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_steam_controller_pad

These constants are referenced by the following functions:

* [steam_input_trigger_haptic_pulse_legacy](input#steam_input_trigger_haptic_pulse_legacy)
* [steam_input_trigger_repeated_haptic_pulse_legacy](input#steam_input_trigger_repeated_haptic_pulse_legacy)

<br>

|Member|Description|
|----|----|
|`steam_input_steam_controller_pad_left`|Left controller pad|
|`steam_input_steam_controller_pad_right`|Right controller pad|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_xbox_origin

These constants are referenced by the following functions:

* [steam_input_get_string_for_xbox_origin](input#steam_input_get_string_for_xbox_origin)
* [steam_input_get_glyph_for_xbox_origin](input#steam_input_get_glyph_for_xbox_origin)
* [steam_input_get_action_origin_from_xbox_origin](input#steam_input_get_action_origin_from_xbox_origin)

<br>

|Member|Description|
|----|----|
|`steam_input_xbox_origin_a`||
|`steam_input_xbox_origin_b`||
|`steam_input_xbox_origin_x`||
|`steam_input_xbox_origin_y`||
|`steam_input_xbox_origin_left_bumper`||
|`steam_input_xbox_origin_right_bumper`||
|`steam_input_xbox_origin_menu`||
|`steam_input_xbox_origin_view`||
|`steam_input_xbox_origin_left_trigger_pull`||
|`steam_input_xbox_origin_left_trigger_click`||
|`steam_input_xbox_origin_right_trigger_pull`||
|`steam_input_xbox_origin_right_trigger_click`||
|`steam_input_xbox_origin_left_stick_move`||
|`steam_input_xbox_origin_left_stick_click`||
|`steam_input_xbox_origin_left_stick_dpad_north`||
|`steam_input_xbox_origin_left_stick_dpad_south`||
|`steam_input_xbox_origin_left_stick_dpad_west`||
|`steam_input_xbox_origin_left_stick_dpad_east`||
|`steam_input_xbox_origin_right_stick_move`||
|`steam_input_xbox_origin_right_stick_click`||
|`steam_input_xbox_origin_right_stick_dpad_north`||
|`steam_input_xbox_origin_right_stick_dpad_south`||
|`steam_input_xbox_origin_right_stick_dpad_west`||
|`steam_input_xbox_origin_right_stick_dpad_east`||
|`steam_input_xbox_origin_dpad_north`||
|`steam_input_xbox_origin_dpad_south`||
|`steam_input_xbox_origin_dpad_west`||
|`steam_input_xbox_origin_dpad_east`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_type

These constants are referenced by the following functions:

* [steam_input_translate_action_origin](input#steam_input_translate_action_origin)

<br>

|Member|Description|
|----|----|
|`steam_input_type_unknown`||
|`steam_input_type_steam_controller`||
|`steam_input_type_xbox_360_controller`||
|`steam_input_type_xbox_one_controller`||
|`steam_input_type_generic_gamepad`||
|`steam_input_type_ps4_controller`||
|`steam_input_type_apple_mfi_controller`||
|`steam_input_type_android_controller`||
|`steam_input_type_switch_joycon_pair`||
|`steam_input_type_switch_joycon_single`||
|`steam_input_type_switch_pro_controller`||
|`steam_input_type_mobile_touch`||
|`steam_input_type_ps3_controller`||
|`steam_input_type_ps5_controller`||
|`steam_input_type_steam_deck_controller`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_input_configuration_enable_type

<br>

|Member|Description|
|----|----|
|`steam_input_configuration_enable_type_none`||
|`steam_input_configuration_enable_type_playstation`||
|`steam_input_configuration_enable_type_xbox`||
|`steam_input_configuration_enable_type_generic`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MotionData

This struct is referenced by the following functions:

* [steam_input_get_motion_data](input#steam_input_get_motion_data)

<br>

|Member|Type|Description|
|----|----|----|
|rot_quat_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X component of the orientation quaternion.|
|rot_quat_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y component of the orientation quaternion.|
|rot_quat_z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Z component of the orientation quaternion.|
|rot_quat_w|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|W component of the orientation quaternion.|
|pos_accel_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X component of the acceleration.|
|pos_accel_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y component of the acceleration.|
|pos_accel_z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Z component of the acceleration.|
|rot_vel_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X component of the angular velocity.|
|rot_vel_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y component of the angular velocity.|
|rot_vel_z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Z component of the angular velocity.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ActionData

This struct is referenced by the following functions:

* [steam_input_get_digital_action_data](input#steam_input_get_digital_action_data)

<br>

|Member|Type|Description|
|----|----|----|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the action is bound to any button|
|state|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the action is currently held or not|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AnalogActionData

This struct is referenced by the following functions:

* [steam_input_get_analog_action_data](input#steam_input_get_analog_action_data)

<br>

|Member|Type|Description|
|----|----|----|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this action is bound to any input element.|
|mode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_input_source_mode_` constant.|
|x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X axis of the input.|
|y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y axis of the input, **inverted by default**. See example code.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# BindingRevision

This struct is referenced by the following functions:

* [steam_input_get_device_binding_revision](input#steam_input_get_device_binding_revision)

<br>

|Member|Type|Description|
|----|----|----|
|major|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Major version digit.|
|minor|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Minor version digit.|

>>>>>>> origin/master
<br>