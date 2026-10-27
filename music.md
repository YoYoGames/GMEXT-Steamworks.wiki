<a id="top"></a>

# **Music**

> **Steamworks Interface**: [ISteamMusic](https://partner.steamgames.com/doc/api/ISteamMusic)

This module contains functions to control music playback in the Steam client.

This gives games the opportunity to do things like pause the music or lower the volume, when an important cut scene is shown, and start playing afterwards.

See [features/music_player](https://partner.steamgames.com/doc/features/music_player) for more information.

## Functions

These are the functions of the Music module:

* [steam_music_is_enabled](music#steam_music_is_enabled)
* [steam_music_is_playing](music#steam_music_is_playing)
* [steam_music_get_playback_status](music#steam_music_get_playback_status)
* [steam_music_play](music#steam_music_play)
* [steam_music_pause](music#steam_music_pause)
* [steam_music_play_previous](music#steam_music_play_previous)
* [steam_music_play_next](music#steam_music_play_next)
* [steam_music_set_volume](music#steam_music_set_volume)
* [steam_music_get_volume](music#steam_music_get_volume)
* [steam_music_set_callback_playback_status_has_changed](music#steam_music_set_callback_playback_status_has_changed)
* [steam_music_clear_callback_playback_status_has_changed](music#steam_music_clear_callback_playback_status_has_changed)
* [steam_music_set_callback_volume_has_changed](music#steam_music_set_callback_volume_has_changed)
* [steam_music_clear_callback_volume_has_changed](music#steam_music_clear_callback_volume_has_changed)

## Constants

These are the constants and enums of the Music module:

* [SteamMusicPlaybackStatus](music#steammusicplaybackstatus)

## Structs

These are the structs of the Music module:

* [SteamMusicPlaybackStatusHasChanged](music#steammusicplaybackstatushaschanged)
* [SteamMusicVolumeHasChanged](music#steammusicvolumehaschanged)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_is_enabled

> **Steamworks Function**: [ISteamMusic::BIsEnabled](https://partner.steamgames.com/doc/api/ISteamMusic#BIsEnabled)

This function checks if Steam Music is enabled.

<br>

**Syntax:**

> ```gml
> steam_music_is_enabled()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_is_playing

> **Steamworks Function**: [ISteamMusic::BIsPlaying](https://partner.steamgames.com/doc/api/ISteamMusic#BIsPlaying)

This function checks if Steam Music is active. This does not necessarily mean a song is currently playing, it may be paused.

For finer grain control use [steam_music_get_playback_status](music#steam_music_get_playback_status).

<br>

**Syntax:**

> ```gml
> steam_music_is_playing()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if a song is currently playing, paused, or queued up to play; otherwise `false`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_get_playback_status

> **Steamworks Function**: [ISteamMusic::GetPlaybackStatus](https://partner.steamgames.com/doc/api/ISteamMusic#GetPlaybackStatus)

This function gets the current status of the Steam Music player.

<br>

**Syntax:**

> ```gml
> steam_music_get_playback_status()
> ```

<br>

**Returns:**

> [SteamMusicPlaybackStatus](music#steammusicplaybackstatus)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_play

> **Steamworks Function**: [ISteamMusic::Play](https://partner.steamgames.com/doc/api/ISteamMusic#Play)

This function has the Steam Music player resume playing.

<br>

**Syntax:**

> ```gml
> steam_music_play()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_pause

> **Steamworks Function**: [ISteamMusic::Pause](https://partner.steamgames.com/doc/api/ISteamMusic#Pause)

This function pauses the Steam Music player.

<br>

**Syntax:**

> ```gml
> steam_music_pause()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_play_previous

> **Steamworks Function**: [ISteamMusic::PlayPrevious](https://partner.steamgames.com/doc/api/ISteamMusic#PlayPrevious)

This function has the Steam Music player play the previous song.

<br>

**Syntax:**

> ```gml
> steam_music_play_previous()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_play_next

> **Steamworks Function**: [ISteamMusic::PlayNext](https://partner.steamgames.com/doc/api/ISteamMusic#PlayNext)

This function has the Steam Music player skip to the next song.

<br>

**Syntax:**

> ```gml
> steam_music_play_next()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_set_volume

> **Steamworks Function**: [ISteamMusic::SetVolume](https://partner.steamgames.com/doc/api/ISteamMusic#SetVolume)

This function sets the volume of the Steam Music player.

<br>

**Syntax:**

> ```gml
> steam_music_set_volume(volume)
> ```

|Argument|Type|Description|
|----|----|----|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The volume to set, as a value ranging from 0.0 (silent) to 1.0 (maximum).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_get_volume

> **Steamworks Function**: [ISteamMusic::GetVolume](https://partner.steamgames.com/doc/api/ISteamMusic#GetVolume)

This function gets the current volume of the Steam Music player.

<br>

**Syntax:**

> ```gml
> steam_music_get_volume()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_set_callback_playback_status_has_changed

> **Steamworks Function**: N / A

This function sets the function to call when the playback status has changed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_music_set_callback_playback_status_has_changed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the music playback status changes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMusic::PlaybackStatusHasChanged_t](https://partner.steamgames.com/doc/api/ISteamMusic#PlaybackStatusHasChanged_t)

Called when the playback status of the Steam music player changes.

|Key|Type|Description|
|----|----|----|
|result|[SteamMusicPlaybackStatusHasChanged](music#steammusicplaybackstatushaschanged)|The details of the status change.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_clear_callback_playback_status_has_changed

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_music_set_callback_playback_status_has_changed](music#steam_music_set_callback_playback_status_has_changed).

<br>

**Syntax:**

> ```gml
> steam_music_clear_callback_playback_status_has_changed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_set_callback_volume_has_changed

> **Steamworks Function**: N / A

This function sets the function to call when the volume has changed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_music_set_callback_volume_has_changed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the music volume changes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamMusic::VolumeHasChanged_t](https://partner.steamgames.com/doc/api/ISteamMusic#VolumeHasChanged_t)

Called when the volume of the Steam music player changes.

|Key|Type|Description|
|----|----|----|
|result|[SteamMusicVolumeHasChanged](music#steammusicvolumehaschanged)|The new volume.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_music_clear_callback_volume_has_changed

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_music_set_callback_volume_has_changed](music#steam_music_set_callback_volume_has_changed).

<br>

**Syntax:**

> ```gml
> steam_music_clear_callback_volume_has_changed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMusicPlaybackStatus

> **Steamworks Enum**: [ISteamMusic::AudioPlayback_Status](https://partner.steamgames.com/doc/api/ISteamMusic#AudioPlayback_Status)

This enum specificies the current playback status.

These constants are referenced by the following functions:

* [steam_music_get_playback_status](music#steam_music_get_playback_status)

These constants are referenced by the following structs:

* [SteamMusicPlaybackStatusHasChanged](music#steammusicplaybackstatushaschanged)

<br>

|Member|Description|
|----|----|
|`Undefined`|The Steam music interface probably isn't enabled.|
|`Playing`|Steam Music is currently playing.|
|`Paused`|Steam Music is currently paused.|
|`Idle`|Steam Music is currently stopped.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMusicPlaybackStatusHasChanged

> **Steamworks Struct**: [ISteamMusic::PlaybackStatusHasChanged_t](https://partner.steamgames.com/doc/api/ISteamMusic#PlaybackStatusHasChanged_t)

This struct holds information about a `ISteamMusic::PlaybackStatusHasChanged_t` callback.

This struct is referenced by the following functions:

* [steam_music_set_callback_playback_status_has_changed](music#steam_music_set_callback_playback_status_has_changed)

<br>

|Member|Type|Description|
|----|----|----|
|playback_status|[SteamMusicPlaybackStatus](music#steammusicplaybackstatus)|The new playback status.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMusicVolumeHasChanged

> **Steamworks Struct**: [ISteamMusic::VolumeHasChanged_t](https://partner.steamgames.com/doc/api/ISteamMusic#VolumeHasChanged_t)

This struct holds information about a `ISteamMusic::VolumeHasChanged_t` callback.

This struct is referenced by the following functions:

* [steam_music_set_callback_volume_has_changed](music#steam_music_set_callback_volume_has_changed)

<br>

|Member|Type|Description|
|----|----|----|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new volume.|

<br>


---
