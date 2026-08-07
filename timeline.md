<a id="top"></a>

# **Timeline**

> **Steamworks Interface**: [ISteamTimeline](https://partner.steamgames.com/doc/api/ISteamTimeline)

This module contains functions that allow the game to add events to the timeline that is displayed alongside recorded video.

See [Steam Timelines](https://partner.steamgames.com/doc/features/timeline) and diagram at the bottom of page for more information.

## Functions

These are the functions of the Timeline module:

* [steam_timeline_set_timeline_tooltip](timeline#steam_timeline_set_timeline_tooltip)
* [steam_timeline_clear_timeline_tooltip](timeline#steam_timeline_clear_timeline_tooltip)
* [steam_timeline_add_instantaneous_timeline_event](timeline#steam_timeline_add_instantaneous_timeline_event)
* [steam_timeline_add_range_timeline_event](timeline#steam_timeline_add_range_timeline_event)
* [steam_timeline_start_range_timeline_event](timeline#steam_timeline_start_range_timeline_event)
* [steam_timeline_update_range_timeline_event](timeline#steam_timeline_update_range_timeline_event)
* [steam_timeline_end_range_timeline_event](timeline#steam_timeline_end_range_timeline_event)
* [steam_timeline_remove_timeline_event](timeline#steam_timeline_remove_timeline_event)
* [steam_timeline_does_event_recording_exist](timeline#steam_timeline_does_event_recording_exist)
* [steam_timeline_start_game_phase](timeline#steam_timeline_start_game_phase)
* [steam_timeline_end_game_phase](timeline#steam_timeline_end_game_phase)
* [steam_timeline_set_game_phase_id](timeline#steam_timeline_set_game_phase_id)
* [steam_timeline_does_game_phase_recording_exist](timeline#steam_timeline_does_game_phase_recording_exist)
* [steam_timeline_add_game_phase_tag](timeline#steam_timeline_add_game_phase_tag)
* [steam_timeline_set_game_phase_attribute](timeline#steam_timeline_set_game_phase_attribute)
* [steam_timeline_set_timeline_game_mode](timeline#steam_timeline_set_timeline_game_mode)
* [steam_timeline_open_overlay_to_game_phase](timeline#steam_timeline_open_overlay_to_game_phase)
* [steam_timeline_open_overlay_to_timeline_event](timeline#steam_timeline_open_overlay_to_timeline_event)
* [steam_timeline_set_callback_game_phase_recording_exists](timeline#steam_timeline_set_callback_game_phase_recording_exists)
* [steam_timeline_clear_callback_game_phase_recording_exists](timeline#steam_timeline_clear_callback_game_phase_recording_exists)
* [steam_timeline_set_callback_event_recording_exists](timeline#steam_timeline_set_callback_event_recording_exists)
* [steam_timeline_clear_callback_event_recording_exists](timeline#steam_timeline_clear_callback_event_recording_exists)

## Constants

These are the constants and enums of the Timeline module:

* [SteamTimelineGameMode](timeline#steamtimelinegamemode)
* [SteamTimelineEventClipPriority](timeline#steamtimelineeventclippriority)

## Structs

These are the structs of the Timeline module:

* [SteamTimelineGamePhaseRecordingExists](timeline#steamtimelinegamephaserecordingexists)
* [SteamTimelineEventRecordingExists](timeline#steamtimelineeventrecordingexists)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_set_timeline_tooltip

> **Steamworks Function**: [ISteamTimeline::SetTimelineTooltip](https://partner.steamgames.com/doc/api/ISteamTimeline#SetTimelineTooltip)

This function sets a description for the current game state in the timeline. These help the user to find specific moments in the timeline when saving clips. Setting a new state description replaces any previous description.

<br>

**Syntax:**

> ```gml
> steam_timeline_set_timeline_tooltip(description, time_delta_seconds)
> ```

|Argument|Type|Description|
|----|----|----|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A localised string in the language returned by the [steam_utils_get_steam_ui_language](utils#steam_utils_get_steam_ui_language) call.|
|time_delta_seconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of seconds ago that this state change occurred; negative values mark events in the past.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_clear_timeline_tooltip

> **Steamworks Function**: [ISteamTimeline::ClearTimelineTooltip](https://partner.steamgames.com/doc/api/ISteamTimeline#ClearTimelineTooltip)

This function clears the previously set game state in the timeline.

<br>

**Syntax:**

> ```gml
> steam_timeline_clear_timeline_tooltip(time_delta_seconds)
> ```

|Argument|Type|Description|
|----|----|----|
|time_delta_seconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of seconds ago that this state change occurred; negative values mark events in the past.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_add_instantaneous_timeline_event

> **Steamworks Function**: [ISteamTimeline::AddInstantaneousTimelineEvent](https://partner.steamgames.com/doc/api/ISteamTimeline#AddInstantaneousTimelineEvent)

This function is used to mark an event on the Timeline. This event will be instantaneous. (See [steam_timeline_add_range_timeline_event](timeline#steam_timeline_add_range_timeline_event) to add events that happened over time.)

<br>

**Syntax:**

> ```gml
> steam_timeline_add_instantaneous_timeline_event(title, description, icon, priority, start_offset_seconds, possible_clip)
> ```

|Argument|Type|Description|
|----|----|----|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the UI language.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the UI language.|
|icon|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the icon to display; this can be a title-uploaded icon or one of the provided icons whose name begins with `"steam_"`.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The priority used to decide which icons to show in crowded areas; higher priority events are shown more prominently, and the value must be between 0 and `STEAM_TIMELINE_MAX_TIMELINE_PRIORITY`.|
|start_offset_seconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of seconds before the current time that the event started; negative values indicate the past, which is useful for events whose significance only becomes apparent later.|
|possible_clip|[SteamTimelineEventClipPriority](timeline#steamtimelineeventclippriority)|Lets the game flag the event as a suggested video clip.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Timeline event handle that can be used with [steam_timeline_remove_timeline_event](timeline#steam_timeline_remove_timeline_event) or the overlay functions [steam_timeline_does_event_recording_exist](timeline#steam_timeline_does_event_recording_exist) and [steam_timeline_open_overlay_to_timeline_event](timeline#steam_timeline_open_overlay_to_timeline_event).

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_add_range_timeline_event

> **Steamworks Function**: [ISteamTimeline::AddRangeTimelineEvent](https://partner.steamgames.com/doc/api/ISteamTimeline#AddRangeTimelineEvent)

This function is used to mark an event on the Timeline that takes some amount of time to complete.

<br>

**Syntax:**

> ```gml
> steam_timeline_add_range_timeline_event(title, description, icon, priority, start_offset_seconds, duration_seconds, possible_clip)
> ```

|Argument|Type|Description|
|----|----|----|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the UI language.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the UI language.|
|icon|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the icon to display; this can be a title-uploaded icon or one of the provided icons whose name begins with `"steam_"`.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The priority used to decide which icons to show in crowded areas; higher priority events are shown more prominently, and the value must be between 0 and `STEAM_TIMELINE_MAX_TIMELINE_PRIORITY`.|
|start_offset_seconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of seconds before the current time that the event started; negative values indicate the past, which is useful for retroactively significant events.|
|duration_seconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The length of the event in seconds; use 0 for instantaneous events.|
|possible_clip|[SteamTimelineEventClipPriority](timeline#steamtimelineeventclippriority)|Lets the game flag the event as a suggested video clip.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_start_range_timeline_event

> **Steamworks Function**: [ISteamTimeline::StartRangeTimelineEvent](https://partner.steamgames.com/doc/api/ISteamTimeline#StartRangeTimelineEvent)

This function is used to mark the start of an event on the Timeline that takes some amount of time to complete. The duration of the event is determined by a matching call to [steam_timeline_end_range_timeline_event](timeline#steam_timeline_end_range_timeline_event). If the game wants to cancel an event in progress, they can do that with a call to [steam_timeline_remove_timeline_event](timeline#steam_timeline_remove_timeline_event).

The event in progress can be updated any number of times with [steam_timeline_update_range_timeline_event](timeline#steam_timeline_update_range_timeline_event).

<br>

**Syntax:**

> ```gml
> steam_timeline_start_range_timeline_event(title, description, icon, priority, start_offset_seconds, possible_clip)
> ```

|Argument|Type|Description|
|----|----|----|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the UI language.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the UI language.|
|icon|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the icon to display; this can be a title-uploaded icon or one of the provided icons whose name begins with `"steam_"`.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The priority used to decide which icons to show in crowded areas; higher priority events are shown more prominently, and the value must be between 0 and `STEAM_TIMELINE_MAX_TIMELINE_PRIORITY`.|
|start_offset_seconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of seconds before the current time that the event started; negative values indicate the past, which is useful for retroactively significant events.|
|possible_clip|[SteamTimelineEventClipPriority](timeline#steamtimelineeventclippriority)|Lets the game flag the event as a suggested video clip.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_update_range_timeline_event

> **Steamworks Function**: [ISteamTimeline::UpdateRangeTimelineEvent](https://partner.steamgames.com/doc/api/ISteamTimeline#UpdateRangeTimelineEvent)

This function is used to update the details of an event that was started with [steam_timeline_start_range_timeline_event](timeline#steam_timeline_start_range_timeline_event).

<br>

**Syntax:**

> ```gml
> steam_timeline_update_range_timeline_event(event_handle, title, description, icon, priority, possible_clip)
> ```

|Argument|Type|Description|
|----|----|----|
|event_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the event to update.|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the UI language.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the UI language.|
|icon|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the icon to display; this can be a title-uploaded icon or one of the provided icons whose name begins with `"steam_"`.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The priority used to decide which icons to show in crowded areas; higher priority events are shown more prominently, and the value must be between 0 and `STEAM_TIMELINE_MAX_TIMELINE_PRIORITY`.|
|possible_clip|[SteamTimelineEventClipPriority](timeline#steamtimelineeventclippriority)|Lets the game flag the event as a suggested video clip.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_end_range_timeline_event

> **Steamworks Function**: [ISteamTimeline::EndRangeTimelineEvent](https://partner.steamgames.com/doc/api/ISteamTimeline#EndRangeTimelineEvent)

This function is used to end an event that was started with [steam_timeline_start_range_timeline_event](timeline#steam_timeline_start_range_timeline_event).

<br>

**Syntax:**

> ```gml
> steam_timeline_end_range_timeline_event(event_handle, end_offset_seconds)
> ```

|Argument|Type|Description|
|----|----|----|
|event_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the event to end.|
|end_offset_seconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of seconds before the current time that the event ended; negative values indicate the past.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_remove_timeline_event

> **Steamworks Function**: [ISteamTimeline::RemoveTimelineEvent](https://partner.steamgames.com/doc/api/ISteamTimeline#RemoveTimelineEvent)

This function is used to remove an event that was added with [steam_timeline_add_instantaneous_timeline_event](timeline#steam_timeline_add_instantaneous_timeline_event) or [steam_timeline_add_range_timeline_event](timeline#steam_timeline_add_range_timeline_event).

<br>

**Syntax:**

> ```gml
> steam_timeline_remove_timeline_event(event_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|event_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the event to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_does_event_recording_exist

> **Steamworks Function**: [ISteamTimeline::DoesEventRecordingExist](https://partner.steamgames.com/doc/api/ISteamTimeline#DoesEventRecordingExist)

This function is used to determine if video recordings exist for the specified event. Steam will sent a [SteamTimelineEventRecordingExists_t](https://partner.steamgames.com/doc/api/ISteamTimeline#SteamTimelineEventRecordingExists_t) callback with the result. This can be useful when the game needs to decide whether or not to show a control that will call [steam_timeline_open_overlay_to_timeline_event](timeline#steam_timeline_open_overlay_to_timeline_event).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_timeline_does_event_recording_exist(event_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|event_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the event to check for recordings.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamTimeline::SteamTimelineEventRecordingExists_t](https://partner.steamgames.com/doc/api/ISteamTimeline#SteamTimelineEventRecordingExists_t)

Called when asking if recordings exist for an event handle.

|Key|Type|Description|
|----|----|----|
|result|[SteamTimelineEventRecordingExists](timeline#steamtimelineeventrecordingexists)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_start_game_phase

> **Steamworks Function**: [ISteamTimeline::StartGamePhase](https://partner.steamgames.com/doc/api/ISteamTimeline#StartGamePhase)

This function is used to start a game phase.

Game phases allow the user to navigate their background recordings and clips. Exactly what a game phase means will vary game to game, but the game phase should be a section of gameplay that is usually between 10 minutes and a few hours in length, and should be the main way a user would think to divide up the game.

Game phases are started with [steam_timeline_start_game_phase](timeline#steam_timeline_start_game_phase), and while a phase is still happening, they can have tags and attributes added to them with [steam_timeline_add_game_phase_tag](timeline#steam_timeline_add_game_phase_tag) or [steam_timeline_set_game_phase_attribute](timeline#steam_timeline_set_game_phase_attribute). Only one game phase can be active at a time.

<br>

**Syntax:**

> ```gml
> steam_timeline_start_game_phase()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_end_game_phase

> **Steamworks Function**: [ISteamTimeline::EndGamePhase](https://partner.steamgames.com/doc/api/ISteamTimeline#EndGamePhase)

This function is used to end a game phase that was started with [steam_timeline_start_game_phase](timeline#steam_timeline_start_game_phase).

<br>

**Syntax:**

> ```gml
> steam_timeline_end_game_phase()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_set_game_phase_id

> **Steamworks Function**: [ISteamTimeline::SetGamePhaseID](https://partner.steamgames.com/doc/api/ISteamTimeline#SetGamePhaseID)

This function sets a phase ID that is used to let the game identify which phase it is referring to in calls to [steam_timeline_does_game_phase_recording_exist](timeline#steam_timeline_does_game_phase_recording_exist) or [steam_timeline_open_overlay_to_game_phase](timeline#steam_timeline_open_overlay_to_game_phase). It may also be used to associate multiple phases with each other.

<br>

**Syntax:**

> ```gml
> steam_timeline_set_game_phase_id(phase_id)
> ```

|Argument|Type|Description|
|----|----|----|
|phase_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A game-provided persistent ID for a game phase, such as the match ID in a multiplayer game, a chapter name in a single player game, the ID of a character, etc.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_does_game_phase_recording_exist

> **Steamworks Function**: [ISteamTimeline::DoesGamePhaseRecordingExist](https://partner.steamgames.com/doc/api/ISteamTimeline#DoesGamePhaseRecordingExist)

This function is used to determine if video recordings exist for the specified game phase. Steam will sent a [SteamTimelineGamePhaseRecordingExists_t](https://partner.steamgames.com/doc/api/ISteamTimeline#SteamTimelineGamePhaseRecordingExists_t) callback with the result. This can be useful when the game needs to decide whether or not to show a control that will call [steam_timeline_open_overlay_to_game_phase](timeline#steam_timeline_open_overlay_to_game_phase).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_timeline_does_game_phase_recording_exist(phase_id)
> ```

|Argument|Type|Description|
|----|----|----|
|phase_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A game-provided persistent ID for a game phase.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamTimeline::SteamTimelineGamePhaseRecordingExists_t](https://partner.steamgames.com/doc/api/ISteamTimeline#SteamTimelineGamePhaseRecordingExists_t)

Called when asking if recordings exist for an event handle.

|Key|Type|Description|
|----|----|----|
|result|[SteamTimelineGamePhaseRecordingExists](timeline#steamtimelinegamephaserecordingexists)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_add_game_phase_tag

> **Steamworks Function**: [ISteamTimeline::AddGamePhaseTag](https://partner.steamgames.com/doc/api/ISteamTimeline#AddGamePhaseTag)

This function is used to add a game phase tag.

<br>

**Syntax:**

> ```gml
> steam_timeline_add_game_phase_tag(tag_name, tag_icon, tag_group, priority)
> ```

|Argument|Type|Description|
|----|----|----|
|tag_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localized string in the language returned by [steam_utils_get_steam_ui_language](utils#steam_utils_get_steam_ui_language).|
|tag_icon|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the icon to show when the tag is displayed in the UI; this can be a title-uploaded icon or one of the provided icons whose name begins with `"steam_"`.|
|tag_group|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localized string; tags within the same group will be shown together in the UI.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The priority used to decide which icons to show; tags with larger priority values are displayed more prominently, and the value must be between 0 and `STEAM_TIMELINE_MAX_TIMELINE_PRIORITY`.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_set_game_phase_attribute

> **Steamworks Function**: [ISteamTimeline::SetGamePhaseAttribute](https://partner.steamgames.com/doc/api/ISteamTimeline#SetGamePhaseAttribute)

This function is used to add a game phase attribute. Phase tags represent data with a well defined set of options, which could be data such as match resolution, hero played, game mode, etc. Tags can have an icon in addition to a text name. Multiple tags within the same group may be added per phase and all will be remembered.

<br>

**Syntax:**

> ```gml
> steam_timeline_set_game_phase_attribute(attribute_group, attribute_value, priority)
> ```

|Argument|Type|Description|
|----|----|----|
|attribute_group|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the language returned by [steam_utils_get_steam_ui_language](utils#steam_utils_get_steam_ui_language).|
|attribute_value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A title-provided localised string in the language returned by [steam_utils_get_steam_ui_language](utils#steam_utils_get_steam_ui_language).|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The priority used to decide which attributes to show; attributes with larger priority values are displayed more prominently, and the value must be between 0 and `STEAM_TIMELINE_MAX_TIMELINE_PRIORITY`.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_set_timeline_game_mode

> **Steamworks Function**: [ISteamTimeline::SetTimelineGameMode](https://partner.steamgames.com/doc/api/ISteamTimeline#SetTimelineGameMode)

This function changes the color of the timeline bar.

<br>

**Syntax:**

> ```gml
> steam_timeline_set_timeline_game_mode(mode)
> ```

|Argument|Type|Description|
|----|----|----|
|mode|[SteamTimelineGameMode](timeline#steamtimelinegamemode)|The mode that the game is in.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_open_overlay_to_game_phase

> **Steamworks Function**: [ISteamTimeline::OpenOverlayToGamePhase](https://partner.steamgames.com/doc/api/ISteamTimeline#OpenOverlayToGamePhase)

This function opens the Steam overlay to the section of the timeline represented by the game phase.

<br>

**Syntax:**

> ```gml
> steam_timeline_open_overlay_to_game_phase(phase_id)
> ```

|Argument|Type|Description|
|----|----|----|
|phase_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The game phase to show in the overlay.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_open_overlay_to_timeline_event

> **Steamworks Function**: [ISteamTimeline::OpenOverlayToTimelineEvent](https://partner.steamgames.com/doc/api/ISteamTimeline#OpenOverlayToTimelineEvent)

This function opens the Steam overlay to the section of the timeline represented by the timeline event. This event must be in the current game session, since [TimelineEventHandle_t](https://partner.steamgames.com/doc/api/ISteamTimeline#TimelineEventHandle_t) values are not valid for future runs of the game.

<br>

**Syntax:**

> ```gml
> steam_timeline_open_overlay_to_timeline_event(event_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|event_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the event to show in the overlay.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_set_callback_game_phase_recording_exists

> **Steamworks Function**: N / A

This function sets the function to be called when asking if recordings exist for a game phase ID.

See: [ISteamTimeline::SteamTimelineGamePhaseRecordingExists_t](https://partner.steamgames.com/doc/api/ISteamTimeline#SteamTimelineGamePhaseRecordingExists_t)

See: [SteamTimelineGamePhaseRecordingExists](timeline#steamtimelinegamephaserecordingexists)

<br>

**Syntax:**

> ```gml
> steam_timeline_set_callback_game_phase_recording_exists(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a game phase recording exists event occurs.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_clear_callback_game_phase_recording_exists

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_timeline_set_callback_game_phase_recording_exists](timeline#steam_timeline_set_callback_game_phase_recording_exists).

<br>

**Syntax:**

> ```gml
> steam_timeline_clear_callback_game_phase_recording_exists()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_set_callback_event_recording_exists

> **Steamworks Function**: N / A

This function sets the function to be called when asking if recordings exist for an event handle.

See: [ISteamTimeline::SteamTimelineEventRecordingExists_t](https://partner.steamgames.com/doc/api/ISteamTimeline#SteamTimelineEventRecordingExists_t)

See: [SteamTimelineEventRecordingExists](timeline#steamtimelineeventrecordingexists)

<br>

**Syntax:**

> ```gml
> steam_timeline_set_callback_event_recording_exists(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when an event recording exists event occurs.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_clear_callback_event_recording_exists

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_timeline_set_callback_event_recording_exists](timeline#steam_timeline_set_callback_event_recording_exists).

<br>

**Syntax:**

> ```gml
> steam_timeline_clear_callback_event_recording_exists()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamTimelineGameMode

> **Steamworks Enum**: [ISteamTimeline::ETimelineGameMode](https://partner.steamgames.com/doc/api/ISteamTimeline#ETimelineGameMode)

This enum controls the color of the timeline bar segments.

These constants are referenced by the following functions:

* [steam_timeline_set_timeline_game_mode](timeline#steam_timeline_set_timeline_game_mode)

<br>

|Member|Description|
|----|----|
|`Invalid`||
|`Playing`|The player is fully loaded into the game and playing.|
|`Staging`|The player is in a multiplayer lobby.|
|`Menus`|The player is in the game's main menu or a pause menu.|
|`LoadingScreen`|The player is waiting for a loading screen.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamTimelineEventClipPriority

> **Steamworks Enum**: [ISteamTimeline::ETimelineEventClipPriority](https://partner.steamgames.com/doc/api/ISteamTimeline#ETimelineEventClipPriority)

This enum is used in [steam_timeline_add_instantaneous_timeline_event](timeline#steam_timeline_add_instantaneous_timeline_event) and [steam_timeline_add_range_timeline_event](timeline#steam_timeline_add_range_timeline_event), where Featured events will be offered before Standard events.

These constants are referenced by the following functions:

* [steam_timeline_add_instantaneous_timeline_event](timeline#steam_timeline_add_instantaneous_timeline_event)
* [steam_timeline_add_range_timeline_event](timeline#steam_timeline_add_range_timeline_event)
* [steam_timeline_start_range_timeline_event](timeline#steam_timeline_start_range_timeline_event)
* [steam_timeline_update_range_timeline_event](timeline#steam_timeline_update_range_timeline_event)

<br>

|Member|Description|
|----|----|
|`Invalid`||
|`None`|This event is not appropriate as a clip.|
|`Standard`|The user may want to make a clip around this event.|
|`Featured`|The player will be likely to want a clip around event, and those clips should be promoted more prominently than clips with the `SteamTimelineEventClipPriority.Standard` priority.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamTimelineGamePhaseRecordingExists

> **Steamworks Struct**: [ISteamTimeline::SteamTimelineGamePhaseRecordingExists_t](https://partner.steamgames.com/doc/api/ISteamTimeline#SteamTimelineGamePhaseRecordingExists_t)

This struct holds the result when asking if recordings exist for an event handle.

This struct is referenced by the following functions:

* [steam_timeline_does_game_phase_recording_exist](timeline#steam_timeline_does_game_phase_recording_exist)

<br>

|Member|Type|Description|
|----|----|----|
|phase_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The phase ID that this result corresponds with.|
|recording_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total length of the recordings in this phase in milliseconds.|
|longest_clip_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total length of the longest clip in this phase in milliseconds.|
|clip_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of clips that include video from this phase.|
|screenshot_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of screenshots the user has from this phase.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamTimelineEventRecordingExists

> **Steamworks Struct**: [ISteamTimeline::SteamTimelineEventRecordingExists_t](https://partner.steamgames.com/doc/api/ISteamTimeline#SteamTimelineEventRecordingExists_t)

This struct holds the result when asking if recordings exist for an event handle.

This struct is referenced by the following functions:

* [steam_timeline_does_event_recording_exist](timeline#steam_timeline_does_event_recording_exist)

<br>

|Member|Type|Description|
|----|----|----|
|event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the event that was asked about.|
|recording_exists|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This is `true` if a recording exists for the requested event handle.|

<br>


---
