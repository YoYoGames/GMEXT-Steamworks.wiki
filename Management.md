<<<<<<< HEAD
<a id="top"></a>

# **Management**

These are functions to manage the Steamworks API.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [steam_init](management#steam_init)
* [steam_update](management#steam_update)
* [steam_shutdown](management#steam_shutdown)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_init

This function initialises the Steam APIs.

> [!NOTE]
>
>  This function is already configured to be called at Game Start by the extension, and should not be called from your game code.

<br>

**Syntax:**

> ```gml
> steam_init()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_init();
```
The above code initialises the Steam API.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_update

This function updates the Steam APIs.

> [!WARNING]
>
>  This function is required to be called in order for the Steamworks extension to work. Certain async events are only triggered when you call this function. We recommend you place this function in a persistent controller object that calls it inside its [Step Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_update()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when Steam Deck has resumed from suspend.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"app_resuming_from_suspend"`|

<br>

This event is triggered when a local file changes. You can use the functions [steam_get_local_file_change_count](cloud#steam_get_local_file_change_count) and [steam_get_local_file_change](cloud#steam_get_local_file_change) to get the actual change data.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"remote_storage_local_file_change"`|

<br>

**Example:**

```gml
steam_update();
```
The above code will update the Steam APIs.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_shutdown

This function shuts down the Steamworks API, releases pointers and frees memory.

> [!WARNING]
>
>  This function is required to be called in order for the Steamworks extension to work. We recommend you place this function in the [Game End Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Other_Events.htm) of a controller object. You need to check if this is not a [game_restart](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/General_Game_Control/game_restart.htm).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_shutdown()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when the Steam client is about to shutdown, usually you have a few seconds to finish things.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_shutdown"`|

<br>

**Example:**

```gml
global.is_game_restarting = true;
game_restart();
```
The code above should be used when you want to restart your game. We set the `is_game_restarting` global variable to `true` announcing the game being restarted to true (this global variable should already be declared at the begining of your game and be set to `false` by default).
Now inside our [Game End Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Other_Events.htm) we can use the following code:

```gml
if (global.is_game_restarting == false) {
    steam_shutdown();
}
global.is_game_restarting = false;
```
First we check if the game is not restarting and in that case we know we are actually ending so we call the `steam_shutdown` method.

<br>

=======
<a id="top"></a>

# **Management**

These are functions to manage the Steamworks API.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [steam_init](management#steam_init)
* [steam_update](management#steam_update)
* [steam_shutdown](management#steam_shutdown)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_init

This function initialises the Steam APIs.

> [!NOTE]
>
>  This function is already configured to be called at Game Start by the extension, and should not be called from your game code.

<br>

**Syntax:**

> ```gml
> steam_init()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
steam_init();
```
The above code initialises the Steam API.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_update

This function updates the Steam APIs.

> [!WARNING]
>
>  This function is required to be called in order for the Steamworks extension to work. Certain async events are only triggered when you call this function. We recommend you place this function in a persistent controller object that calls it inside its [Step Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_update()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when Steam Deck has resumed from suspend.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"app_resuming_from_suspend"`|

<br>

This event is triggered when a local file changes. You can use the functions [steam_get_local_file_change_count](cloud#steam_get_local_file_change_count) and [steam_get_local_file_change](cloud#steam_get_local_file_change) to get the actual change data.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"remote_storage_local_file_change"`|

<br>

**Example:**

```gml
steam_update();
```
The above code will update the Steam APIs.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_shutdown

This function shuts down the Steamworks API, releases pointers and frees memory.

> [!WARNING]
>
>  This function is required to be called in order for the Steamworks extension to work. We recommend you place this function in the [Game End Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Other_Events.htm) of a controller object. You need to check if this is not a [game_restart](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/General_Game_Control/game_restart.htm).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_shutdown()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when the Steam client is about to shutdown, usually you have a few seconds to finish things.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_shutdown"`|

<br>

**Example:**

```gml
global.is_game_restarting = true;
game_restart();
```
The code above should be used when you want to restart your game. We set the `is_game_restarting` global variable to `true` announcing the game being restarted to true (this global variable should already be declared at the begining of your game and be set to `false` by default).
Now inside our [Game End Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Other_Events.htm) we can use the following code:

```gml
if (global.is_game_restarting == false) {
    steam_shutdown();
}
global.is_game_restarting = false;
```
First we check if the game is not restarting and in that case we know we are actually ending so we call the `steam_shutdown` method.

<br>

>>>>>>> origin/master
<br>