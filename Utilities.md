<a id="top"></a>

# **Utilities**

The Steam utility functions provide access to gamepad keyboard UI and Steam Deck getters.

> [!TIP]
>
>  If you turn on Big Picture mode on Steam, you can use the text input functions with the Steam virtual keyboard, also when running your game from the IDE.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [steam_show_floating_gamepad_text_input](utilities#steam_show_floating_gamepad_text_input)
* [steam_dismiss_floating_gamepad_text_input](utilities#steam_dismiss_floating_gamepad_text_input)
* [steam_show_gamepad_text_input](utilities#steam_show_gamepad_text_input)
* [steam_get_entered_gamepad_text_input](utilities#steam_get_entered_gamepad_text_input)
* [steam_utils_enable_callbacks](utilities#steam_utils_enable_callbacks)
* [steam_utils_is_steam_running_on_steam_deck](utilities#steam_utils_is_steam_running_on_steam_deck)
* [steam_utils_is_steam_in_big_picture_mode](utilities#steam_utils_is_steam_in_big_picture_mode)
* [steam_utils_set_game_launcher_mode](utilities#steam_utils_set_game_launcher_mode)
* [steam_utils_get_server_real_time](utilities#steam_utils_get_server_real_time)
* [steam_utils_get_steam_ui_language](utilities#steam_utils_get_steam_ui_language)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_show_floating_gamepad_text_input

With this function you can show a floating gamepad keyboard window, all input is emulated as if it is a physical keyboard, so [keyboard_string](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/keyboard_string.htm) or [keyboard_check](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/keyboard_check.htm) can be used to obtain the input. This function only works in Big Picture mode or on the Steam Deck. Returns `true` if the keyboard has been shown successfully, `false` otherwise.

> [!WARNING]
>
>  You must call [steam_utils_enable_callbacks](utilities#steam_utils_enable_callbacks) prior to calling this function if you wish to receive `Async - Steam` gamepad keyboard events.

> [!NOTE]
>
>  Steam needs to be in Big Picture mode for this function to work.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_show_floating_gamepad_text_input(mode, text_field_x, text_field_y, text_field_width, text_field_height)
> ```

|Argument|Type|Description|
|----|----|----|
|mode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_floating_gamepad_text_input_mode_` constant.|
|text_field_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|X position of the keyboard window in display coordinates.|
|text_field_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Y position of the keyboard window in display coordinates.|
|text_field_width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Width of the keyboard window in display coordinates.|
|text_field_height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Height of the keyboard window in display coordinates.|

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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A constant string `"floating_gamepad_text_input_dismissed"`.|

<br>

**Example:**

```gml
steam_utils_enable_callbacks(); // do this somewhere once.
// show the dialog:
steam_show_floating_gamepad_text_input(
	steam_floating_gamepad_text_input_mode_single_line,
	// in Display coordinates: use window_get_ or display_get_ functions to obtain the dimensions
	window_get_x(),
	window_get_y()/2,
	window_get_width(),
	window_get_height()/2
);
```

```gml
/// @description Async - Steam event
if (async_load[? "event_type"] == "floating_gamepad_text_input_dismissed") {
    show_debug_message("Floating gamepad keyboard UI dialog dismissed.");
}
```
The above code shows a floating keyboard window in the bottom half of the window, then print a message to debug output when the dialog is dismissed.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_dismiss_floating_gamepad_text_input

With this function you can dismiss a floating keyboard window if it is being currently shown. Returns `true` if the operation was successful, `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_dismiss_floating_gamepad_text_input()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_dismiss_floating_gamepad_text_input();
```
The above code will dismiss the floating keyboard window if it is being displayed.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_show_gamepad_text_input

With this function you can show a full-screen old-style Big Picture Mode-only keyboard UI. This one does not emulate the physical keyboard so you must use the [steam_get_entered_gamepad_text_input](utilities#steam_get_entered_gamepad_text_input) function inside a corresponding `Async - Steam` event to obtain the input. Returns `true` if the window is being shown successfully, `false` otherwise.

> [!WARNING]
>
>  You must call [steam_utils_enable_callbacks](utilities#steam_utils_enable_callbacks) prior to calling this function if you wish to receive `Async - Steam` gamepad keyboard events.

> [!NOTE]
>
>  Steam needs to be in Big Picture mode for this function to work.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_show_gamepad_text_input(mode, lines_mode, description, chars_max, existing_text)
> ```

|Argument|Type|Description|
|----|----|----|
|mode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_gamepad_text_input_mode_` constant.|
|lines_mode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A `steam_gamepad_text_input_line_mode_` constant.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description of the window.|
|chars_max|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of characters the player can enter.|
|existing_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Some existing text to put into the text field or an empty string.|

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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string `"gamepad_text_input_dismissed"`.|
|submitted|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the dialog was submitted successfully and `false` if it was cancelled.|
|submitted_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The text submitted in the text box.|
|submitted_text_raw_byte_length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Raw length of the text in bytes.|

<br>

**Example:**

```gml
steam_utils_enable_callbacks(); // somewhere once.
// show the dialog:
steam_show_gamepad_text_input(
	steam_gamepad_text_input_mode_normal,
	steam_gamepad_text_input_line_mode_single_line,
	"Some Description",
	100, // up to 100 string characters
	"" // no default text, can be any string, ex: "Player 1" etc
);
```

```gml
/// @description Async - Steam event
if (async_load[? "event_type"] == "gamepad_text_input_dismissed") {
    if (async_load[? "submitted"]) {
		var _input = steam_get_entered_gamepad_text_input();
		show_debug_message("Old-style dialog result: " + _input);
	}
}
```
The above code will show a modal gamepad keyboard input dialog with `"Some Description"` as the description and an empty text field, then print the typed text.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_entered_gamepad_text_input

With this function you can obtain the result of the [steam_show_gamepad_text_input](utilities#steam_show_gamepad_text_input) input dialog. This function must only be called in the corresponding `Async - Steam` event.

> [!WARNING]
>
>  You must call [steam_utils_enable_callbacks](utilities#steam_utils_enable_callbacks) prior to calling this function if you wish to receive `Async - Steam` gamepad keyboard events.

<br>

**Syntax:**

> ```gml
> steam_get_entered_gamepad_text_input()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
/// @description Async - Steam event
if (async_load[? "event_type"] == "gamepad_text_input_dismissed") {
    if (async_load[? "submitted"]) {
		var _input = steam_get_entered_gamepad_text_input();
		show_debug_message("Old-style dialog result: " + _input);
	}
}
```
The above code will activate the use of gamepad keyboard UI async events.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_enable_callbacks

With this function you can activate the dispatch of `Async - Steam` events for gamepad keyboard UI. Returns `true` if the operation was successful and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_utils_enable_callbacks()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_utils_enable_callbacks();
```
The above code will activate the use of gamepad keyboard UI async events.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_is_steam_running_on_steam_deck

With this function you can check if your game is currently running on a Steam Deck, returns `true` if yes and `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_utils_is_steam_running_on_steam_deck()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_utils_is_steam_running_on_steam_deck()) {
    show_debug_message("The game is running on a Steam Deck.");
}
```
The above code will print a message to debug output if the game is running on the Steam Deck.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_is_steam_in_big_picture_mode

This function returns if Steam is running in [Big Picture mode](https://help.steampowered.com/en/faqs/view/3725-76D3-3F31-FB63).

<br>

**Syntax:**

> ```gml
> steam_utils_is_steam_in_big_picture_mode()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_utils_is_steam_in_big_picture_mode()) {
    show_debug_message("The game is running in Big Picture mode");
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_set_game_launcher_mode

This function can be used to set your game to "launcher mode" if your launcher is written with GameMaker.

<br>

**Syntax:**

> ```gml
> steam_utils_set_game_launcher_mode(launcher_mode)
> ```

|Argument|Type|Description|
|----|----|----|
|launcher_mode|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to set the game to 'launcher mode'|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_utils_set_game_launcher_mode(true);
show_debug_message("Game set to launcher mode");
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_server_real_time

This function returns the Steam server time in Unix epoch format. (Number of seconds since Jan 1, 1970 UTC)

<br>

**Syntax:**

> ```gml
> steam_utils_get_server_real_time()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
show_debug_message("Current server time is " + string(steam_utils_get_server_real_time()));
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_utils_get_steam_ui_language

This function returns the Steam language string for the language the Steam Client is running in.

<br>

**Syntax:**

> ```gml
> steam_utils_get_steam_ui_language()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message("Current Steam UI language is " + steam_utils_get_steam_ui_language());
// "english", "russian", "japanese", etc...
```
This example prints the current Steam client UI language into the Debug Output

<br>

<br>