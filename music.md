<<<<<<< HEAD
<a id="top"></a>

# **Music**

The following functions, constants and structures allow you to use the [Steam Music API](https://partner.steamgames.com/doc/api/ISteamMusic).

## Functions

These functions are provided for getting and setting the media player playback:

* [steam_music_is_enabled](music#steam_music_is_enabled)
* [steam_music_is_playing](music#steam_music_is_playing)
* [steam_music_get_status](music#steam_music_get_status)
* [steam_music_play](music#steam_music_play)
* [steam_music_pause](music#steam_music_pause)
* [steam_music_play_next](music#steam_music_play_next)
* [steam_music_play_previous](music#steam_music_play_previous)
* [steam_music_set_volume](music#steam_music_set_volume)

## Constants

These are the constants used by this API:

* [SteamMusicStatus](music#steammusicstatus)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_is_enabled

This function returns whether Steam music is enabled.

<br>

**Syntax:**

> ```gml
> steam_music_is_enabled()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.steam_music_enabled = steam_music_is_enabled();
```
The above code gets if Steam music player is enabled and stores the result in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_is_playing

This function returns whether Steam music is playing.

> [!NOTE]
>
>  This function returns true even if a track is paused.

<br>

**Syntax:**

> ```gml
> steam_music_is_playing()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.steam_music_playing = steam_music_is_playing();
```
The above code gets if the Steam music player is playing and stores the result in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_get_status

This function gets the current status of the media player as [SteamMusicStatus](music#steammusicstatus).

<br>

**Syntax:**

> ```gml
> steam_music_get_status()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_music_get_status == steam_music_playing) {
    steam_music_pause();
}
```
The above code gets if the Steam music player is playing. If it is, it pauses the playback.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_play

This function resumes playback of the current track. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_play()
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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_music_playback_status_has_changed"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_pause

This function pauses the current track. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_pause()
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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_music_playback_status_has_changed"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_play_next

This function plays the next track. If the current track is the last, it loops to the first one. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_play_next()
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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"playback_status_has_changed"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_play_previous

This function plays the previous track. It resets the current track first, and goes to the last one if called again.
If the current track is the first, it DOES NOT loop to the last one. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_play_previous()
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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_music_playback_status_has_changed"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_set_volume

This function sets the volume of Steam music player only (not the system volume).
If a number higher than 1 is entered, it defaults to 1. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_set_volume(volume)
> ```

|Argument|Type|Description|
|----|----|----|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The volume that you want to set as a real.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This callback is triggered whenever the volume is changed via the Steam client UI.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_music_volume_has_changed"`|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current volume of the music player|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMusicStatus

These constants represent the status of the music player.

<br>

|Member|Description|
|----|----|
|`steam_music_playback_undefined`|0|
|`steam_music_playback_playing`|1|
|`steam_music_playback_paused`|2|
|`steam_music_playback_idle`|3|

=======
<a id="top"></a>

# **Music**

The following functions, constants and structures allow you to use the [Steam Music API](https://partner.steamgames.com/doc/api/ISteamMusic).

## Functions

These functions are provided for getting and setting the media player playback:

* [steam_music_is_enabled](music#steam_music_is_enabled)
* [steam_music_is_playing](music#steam_music_is_playing)
* [steam_music_get_status](music#steam_music_get_status)
* [steam_music_play](music#steam_music_play)
* [steam_music_pause](music#steam_music_pause)
* [steam_music_play_next](music#steam_music_play_next)
* [steam_music_play_previous](music#steam_music_play_previous)
* [steam_music_set_volume](music#steam_music_set_volume)

## Constants

These are the constants used by this API:

* [SteamMusicStatus](music#steammusicstatus)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_is_enabled

This function returns whether Steam music is enabled.

<br>

**Syntax:**

> ```gml
> steam_music_is_enabled()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.steam_music_enabled = steam_music_is_enabled();
```
The above code gets if Steam music player is enabled and stores the result in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_is_playing

This function returns whether Steam music is playing.

> [!NOTE]
>
>  This function returns true even if a track is paused.

<br>

**Syntax:**

> ```gml
> steam_music_is_playing()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
global.steam_music_playing = steam_music_is_playing();
```
The above code gets if the Steam music player is playing and stores the result in a global variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_get_status

This function gets the current status of the media player as [SteamMusicStatus](music#steammusicstatus).

<br>

**Syntax:**

> ```gml
> steam_music_get_status()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_music_get_status == steam_music_playing) {
    steam_music_pause();
}
```
The above code gets if the Steam music player is playing. If it is, it pauses the playback.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_play

This function resumes playback of the current track. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_play()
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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_music_playback_status_has_changed"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_pause

This function pauses the current track. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_pause()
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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_music_playback_status_has_changed"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_play_next

This function plays the next track. If the current track is the last, it loops to the first one. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_play_next()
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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"playback_status_has_changed"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_play_previous

This function plays the previous track. It resets the current track first, and goes to the last one if called again.
If the current track is the first, it DOES NOT loop to the last one. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_play_previous()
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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_music_playback_status_has_changed"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_set_volume

This function sets the volume of Steam music player only (not the system volume).
If a number higher than 1 is entered, it defaults to 1. Returns `true` if successful.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_music_set_volume(volume)
> ```

|Argument|Type|Description|
|----|----|----|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The volume that you want to set as a real.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This callback is triggered whenever the volume is changed via the Steam client UI.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value `"steam_music_volume_has_changed"`|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current volume of the music player|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMusicStatus

These constants represent the status of the music player.

<br>

|Member|Description|
|----|----|
|`steam_music_playback_undefined`|0|
|`steam_music_playback_playing`|1|
|`steam_music_playback_paused`|2|
|`steam_music_playback_idle`|3|

>>>>>>> origin/master
<br>