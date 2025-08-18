<a id="top"></a>

# **Timeline**

Functions that allow the game to add events to the timeline that is displayed alongside recorded video.

Due to the experimental nature of Steam Timeline (currently), all extension functions return a boolean.
If it's true, it means that the Steam Timeline API is available and the call was made.
If it's false, it means that the Steam Timeline API is not available, the Steam Client is probably too old or not a Beta.

The (A), (B) and (C) marks in the function documentation refer to the parts of the Diagram image below.

Diagrams:
![](assets/steam_timeline_diagram.png)

## Functions

The following functions can be used to access Steam Timeline from within GameMaker:

* [steam_timeline_set_state_description](timeline#steam_timeline_set_state_description)
* [steam_timeline_clear_state_description](timeline#steam_timeline_clear_state_description)
* [steam_timeline_add_event](timeline#steam_timeline_add_event)
* [steam_timeline_start_event](timeline#steam_timeline_start_event)
* [steam_timeline_update_event](timeline#steam_timeline_update_event)
* [steam_timeline_end_event](timeline#steam_timeline_end_event)
* [steam_timeline_remove_event](timeline#steam_timeline_remove_event)
* [steam_timeline_event_recording_exists](timeline#steam_timeline_event_recording_exists)
* [steam_timeline_game_phase_start](timeline#steam_timeline_game_phase_start)
* [steam_timeline_game_phase_end](timeline#steam_timeline_game_phase_end)
* [steam_timeline_game_phase_set_id](timeline#steam_timeline_game_phase_set_id)
* [steam_timeline_game_phase_add_tag](timeline#steam_timeline_game_phase_add_tag)
* [steam_timeline_game_phase_set_attribute](timeline#steam_timeline_game_phase_set_attribute)
* [steam_timeline_game_phase_open_overlay](timeline#steam_timeline_game_phase_open_overlay)
* [steam_timeline_game_phase_recording_exists](timeline#steam_timeline_game_phase_recording_exists)
* [steam_timeline_set_game_mode](timeline#steam_timeline_set_game_mode)

## Constants

This section also provides the following constants to use with the functions:

* [TimelineGameMode](timeline#timelinegamemode)
* [TimelineEventClipPriority](timeline#timelineeventclippriority)
* [TimelineMaxPriority](timeline#timelinemaxpriority)
* [TimelineMaxEventDuration](timeline#timelinemaxeventduration)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_set_state_description

Sets a description (B) for the current game state in the timeline. These help the user to find specific moments in the timeline when saving clips. Setting a new state description replaces any previous description.

Examples could include:
- Where the user is in the world in a single player game
- Which round is happening in a multiplayer game
- The current score for a sports game

<br>

**Syntax:**

> ```gml
> steam_timeline_set_state_description(description, timeDelta)
> ```

|Argument|Type|Description|
|----|----|----|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A localized string in the game language|
|timeDelta|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time offset in seconds to apply to this state change. Negative times indicate an event that happened in the past.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_set_state_description("Earned x10 points as Cirno", -seconds);
```
This sets some description for an event that happened `seconds` seconds ago.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_clear_state_description

Clears the previous set game state in the timeline.

<br>

**Syntax:**

> ```gml
> steam_timeline_clear_state_description(timeDelta)
> ```

|Argument|Type|Description|
|----|----|----|
|timeDelta|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time offset in seconds to apply to this state change. Negative times indicate an event that happened in the past.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_clear_state_description(-seconds);
```
This clears description for an event that happened `seconds` seconds ago.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_add_event

Use this to mark an event (A) on the Timeline. The event can be instantaneous or take some amount of time to complete, depending on the value passed in durationSeconds.

<br>

**Syntax:**

> ```gml
> steam_timeline_add_event(icon, title, description, priority, startOffsetSeconds, durationSeconds, possibleClip)
> ```

|Argument|Type|Description|
|----|----|----|
|icon|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the icon to show at the timeline at this point. This can be one of the icons uploaded through the Steamworks partner Site for your title, or one of the provided icons that start with steam_. The Steam Timelines overview includes a list of available icons.|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxPriority](timeline#timelinemaxpriority)|Provide the priority to use when the UI is deciding which icons to display in crowded parts of the timeline. Events with larger priority values will be displayed more prominently than events with smaller priority values. This value must be between 0 and [TimelineMaxPriority](timeline#timelinemaxpriority).|
|startOffsetSeconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxEventDuration](timeline#timelinemaxeventduration)|The time offset in seconds to apply to the start of the event. Negative times indicate an event that happened in the past. One use of this parameter is to handle events whose significance is not clear until after the fact. For instance if the player starts a damage over time effect on another player, which kills them 3.5 seconds later, the game could pass -3.5 as the start offset and cause the event to appear in the timeline where the effect started.|
|durationSeconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxEventDuration](timeline#timelinemaxeventduration)|The duration of the event, in seconds. Pass 0 for instantaneous events. The final duration of the event cannot be larger than [TimelineMaxEventDuration](timeline#timelinemaxeventduration).|
|possibleClip|[TimelineEventClipPriority](timeline#timelineeventclippriority)|Allows the game to describe events that should be suggested to the user as possible video clips.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_add_event(
    "steam_achievement",                   // default steam_ icon name
    "Rensenware",                          // this should be in the user's preferred language
    "Scored 0.2 bln pts. in LUNATIC mode", // this should be in the user's preferred language
    100,                                   // between 0 and steam_timeline_max_timeline_priority inclusive
    -1.0,                                  // this event happened one second in the past
    10.0,                                  // this event took 10 seconds
    steam_timeline_clip_priority_standard  // you might want to clip this awesome event
);
```
This example demonstrates how to add a timeline event.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_start_event

Use this to mark the start of an event (A) on the Timeline that takes some amount of time to complete. The duration of the event is determined by a matching call to EndRangeTimelineEvent. If the game wants to cancel an event in progress, they can do that with a call to [steam_timeline_remove_event](timeline#steam_timeline_remove_event).

The event in progress can be updated any number of times with [steam_timeline_update_event](timeline#steam_timeline_update_event).

<br>

**Syntax:**

> ```gml
> steam_timeline_start_event(icon, title, description, priority, startOffsetSeconds, possibleClip)
> ```

|Argument|Type|Description|
|----|----|----|
|icon|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the icon to show at the timeline at this point. This can be one of the icons uploaded through the Steamworks partner Site for your title, or one of the provided icons that start with steam_. The Steam Timelines overview includes a list of available icons.|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxPriority](timeline#timelinemaxpriority)|Provide the priority to use when the UI is deciding which icons to display in crowded parts of the timeline. Events with larger priority values will be displayed more prominently than events with smaller priority values. This value must be between 0 and [TimelineMaxPriority](timeline#timelinemaxpriority).|
|startOffsetSeconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxEventDuration](timeline#timelinemaxeventduration)|The time offset in seconds to apply to the start of the event. Negative times indicate an event that happened in the past. One use of this parameter is to handle events whose significance is not clear until after the fact. For instance if the player starts a damage over time effect on another player, which kills them 3.5 seconds later, the game could pass -3.5 as the start offset and cause the event to appear in the timeline where the effect started.|
|possibleClip|[TimelineEventClipPriority](timeline#timelineeventclippriority)|Allows the game to describe events that should be suggested to the user as possible video clips.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
event_handle = steam_timeline_start_event(
    "steam_achievement",                   // default steam_ icon name
    "Rensenware",                          // this should be in the user's preferred language
    "Scored 0.2 bln pts. in LUNATIC mode", // this should be in the user's preferred language
    100,                                   // between 0 and steam_timeline_max_timeline_priority inclusive
    -1.0,                                  // this event started one second in the past
    steam_timeline_clip_priority_standard  // you might want to clip this awesome event
);
```
This example demonstrates how to start a timeline event (where the duration is unknown).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_update_event

Use this to update the details of an event that was started with [steam_timeline_start_event](timeline#steam_timeline_start_event).

<br>

**Syntax:**

> ```gml
> steam_timeline_update_event(handle, icon, title, description, priority, startOffsetSeconds, possibleClip)
> ```

|Argument|Type|Description|
|----|----|----|
|handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle for a previously created event.|
|icon|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the icon to show at the timeline at this point. This can be one of the icons uploaded through the Steamworks partner Site for your title, or one of the provided icons that start with steam_. The Steam Timelines overview includes a list of available icons.|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxPriority](timeline#timelinemaxpriority)|Provide the priority to use when the UI is deciding which icons to display in crowded parts of the timeline. Events with larger priority values will be displayed more prominently than events with smaller priority values. This value must be between 0 and [TimelineMaxPriority](timeline#timelinemaxpriority).|
|startOffsetSeconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxEventDuration](timeline#timelinemaxeventduration)|The time offset in seconds to apply to the start of the event. Negative times indicate an event that happened in the past. One use of this parameter is to handle events whose significance is not clear until after the fact. For instance if the player starts a damage over time effect on another player, which kills them 3.5 seconds later, the game could pass -3.5 as the start offset and cause the event to appear in the timeline where the effect started.|
|possibleClip|[TimelineEventClipPriority](timeline#timelineeventclippriority)|Allows the game to describe events that should be suggested to the user as possible video clips.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_update_event(
    event_handle,                          // handle to a previously created event
    "steam_achievement",                   // default steam_ icon name
    "Rensenware",                          // this should be in the user's preferred language
    "Scored 0.2 bln pts. in LUNATIC mode", // this should be in the user's preferred language
    100,                                   // between 0 and steam_timeline_max_timeline_priority inclusive
    -1.0,                                  // this event happened one second in the past
    steam_timeline_clip_priority_standard  // you might want to clip this awesome event
);
```
This example demonstrates how to add a timeline event.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_end_event

Use this to identify the end of an event that was started with [steam_timeline_start_event](timeline#steam_timeline_start_event).

<br>

**Syntax:**

> ```gml
> steam_timeline_end_event(handle, endOffsetSeconds)
> ```

|Argument|Type|Description|
|----|----|----|
|handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle for a previously created event.|
|endOffsetSeconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxEventDuration](timeline#timelinemaxeventduration)|The time offset in seconds to apply to the start of the event. Negative times indicate an event that happened in the past. One use of this parameter is to handle events whose significance is not clear until after the fact. For instance if the player starts a damage over time effect on another player, which kills them 3.5 seconds later, the game could pass -3.5 as the start offset and cause the event to appear in the timeline where the effect started.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_end_event(
    event_handle,                          // handle to a previously created event
    -2.0,                                  // this event ended 2 seconds ago
);
```
This example demonstrates how to add a timeline event.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_remove_event

Use this to remove a previously created event from the timeline.

<br>

**Syntax:**

> ```gml
> steam_timeline_remove_event(handle)
> ```

|Argument|Type|Description|
|----|----|----|
|handle|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The handle for a previously created event.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_event_recording_exists

Use this to determine if video recordings exist for the specified game phase. This can be useful when the game needs to decide whether or not to show a control that will call [steam_timeline_game_phase_open_overlay](timeline#steam_timeline_game_phase_open_overlay).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_timeline_event_recording_exists(event_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|event_handle|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Handle of the event to check for recordings.|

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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_timeline_event_recording_exists"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the current task succeeded.|
|recording_exists|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This is true if recording exists for the requested event handle.|
|event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the event that was asked about.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_game_phase_start

Use this to start a game phase. Game phases allow the user to navigate their background recordings and clips. Exactly what a game phase means will vary game to game, but the game phase should be a section of gameplay that is usually between 10 minutes and a few hours in length, and should be the main way a user would think to divide up the game. These are presented to the user in a UI that shows the date the game was played, with one row per game slice. Game phases should be used to mark sections of gameplay that the user might be interested in watching.

Game phases are started with `steam_timeline_game_phase_start`, and while a phase is still happening, they can have tags and attributes added to them with [steam_timeline_game_phase_add_tag](timeline#steam_timeline_game_phase_add_tag) or [steam_timeline_game_phase_set_attribute](timeline#steam_timeline_game_phase_set_attribute). Only one game phase can be active at a time.

<br>

**Syntax:**

> ```gml
> steam_timeline_game_phase_start()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_game_phase_start();
```
This call will start a new game phase.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_game_phase_end

Use this to end a game phase that was started with [steam_timeline_game_phase_start](timeline#steam_timeline_game_phase_start).

<br>

**Syntax:**

> ```gml
> steam_timeline_game_phase_end()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_game_phase_end();
```
This call will end a current active phase.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_game_phase_set_id

The phase ID is used to let the game identify which phase it is referring to in calls to [steam_timeline_game_phase_recording_exists](timeline#steam_timeline_game_phase_recording_exists) or [steam_timeline_game_phase_open_overlay](timeline#steam_timeline_game_phase_open_overlay). It may also be used to associated multiple phases with each other.

<br>

**Syntax:**

> ```gml
> steam_timeline_game_phase_set_id(phase_id)
> ```

|Argument|Type|Description|
|----|----|----|
|phase_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A game-provided persistent ID for a game phase. This could be a the match ID in a multiplayer game, a chapter name in a single player game, the ID of a character, etc.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_game_phase_set_id("Chapter I");
```
This call will set the current phase id to "Chapter I".

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_game_phase_recording_exists

Use this to determine if video recordings exist for the specified game phase. This can be useful when the game needs to decide whether or not to show a control that will call [steam_timeline_game_phase_open_overlay](timeline#steam_timeline_game_phase_open_overlay).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_timeline_game_phase_recording_exists(phase_id)
> ```

|Argument|Type|Description|
|----|----|----|
|phase_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A game-provided persistent ID for a game phase.|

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
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_timeline_game_phase_recording_exists"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the current task succeeded.|
|phase_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The phase ID that this result corresponds with.|
|longest_clip_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total length of the longest clip in this phase in milliseconds.|
|recording_ms|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total length of the recordings in this phase in milliseconds.|
|clip_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of clips that include video from this phase.|
|screenshot_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of screenshots the user has from this phase.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_game_phase_add_tag

Use this to add a game phase tag (F). Phase tags represent data with a well defined set of options, which could be data such as match resolution, hero played, game mode, etc. Tags can have an icon in addition to a text name. Multiple tags within the same group may be added per phase and all will be remembered. For example, `steam_timeline_game_phase_add_tag` may be called multiple times for a "Bosses Defeated" group, with different names and icons for each boss defeated during the phase, all of which will be shown to the user.

<br>

**Syntax:**

> ```gml
> steam_timeline_game_phase_add_tag(name, icon, group, priority)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language.|
|icon|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the icon to show at the timeline at this point. This can be one of the icons uploaded through the Steamworks partner Site for your title, or one of the provided icons that start with steam_. The Steam Timelines overview includes a list of available icons.|
|group|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language. Tags within the same group will be shown together in the UI.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxPriority](timeline#timelinemaxpriority)|Provide the priority to use when the UI is deciding which attributes to display. Attributes with larger priority values will be displayed more prominently than attributes with smaller priority values. This value must be between 0 and [TimelineMaxPriority](timeline#timelinemaxpriority).|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_game_phase_set_attribute("My attribute", "0/0/0", 0.3);
```
This call will set an attribute on the currently active game phase.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_game_phase_set_attribute

Use this to add a game phase attribute (E). Phase attributes represent generic text fields that can be updated throughout the duration of the phase.
They are meant to be used for phase metadata that is not part of a well defined set of options. For example, a KDA attribute that starts with the value "0/0/0" and updates as the phase progresses, or something like a played-entered character name. Attributes can be set as many times as the game likes with `steam_timeline_game_phase_set_attribute`, and only the last value will be shown to the user.

<br>

**Syntax:**

> ```gml
> steam_timeline_game_phase_set_attribute(attribute_group, attribute_value, priority)
> ```

|Argument|Type|Description|
|----|----|----|
|attribute_group|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language.|
|attribute_value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title-provided localized string in the game language.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [TimelineMaxPriority](timeline#timelinemaxpriority)|Provide the priority to use when the UI is deciding which attributes to display. Attributes with larger priority values will be displayed more prominently than attributes with smaller priority values. This value must be between 0 and [TimelineMaxPriority](timeline#timelinemaxpriority).|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_game_phase_set_attribute("My attribute", "0/0/0", 0.3);
```
This call will set an attribute on the currently active game phase.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_game_phase_open_overlay

Opens the Steam overlay to the section of the timeline represented by the game phase.

<br>

**Syntax:**

> ```gml
> steam_timeline_game_phase_open_overlay(phase_id)
> ```

|Argument|Type|Description|
|----|----|----|
|phase_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The game phase to show in the overlay.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_game_phase_open_overlay("Chapter I");
```
This call will open the steam overlay showing the requested phase.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_timeline_set_game_mode

Changes the color of the timeline bar (C). See [TimelineGameMode](timeline#timelinegamemode) for how to use each value.

<br>

**Syntax:**

> ```gml
> steam_timeline_set_game_mode(mode)
> ```

|Argument|Type|Description|
|----|----|----|
|mode|[TimelineGameMode](timeline#timelinegamemode)|The mode that the game is in.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_timeline_set_game_mode(steam_timeline_game_mode_playing);
```
This call will change the current game mode to Playing.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# TimelineGameMode

Represents the possible game mode tags a timeline can have (influences the color scheme).

These constants are referenced by the following functions:

* [steam_timeline_set_game_mode](timeline#steam_timeline_set_game_mode)

<br>

|Member|Description|
|----|----|
|`steam_timeline_game_mode_invalid`|Invalid dummy value.|
|`steam_timeline_game_mode_playing`|Used when the player is fully loaded into the game and playing - for example inside the dungeon fighting monsters.|
|`steam_timeline_game_mode_staging`|Used when some loading action is happening ingame - for example player is in a multiplayer lobby or for when a dungeon is loading.|
|`steam_timeline_game_mode_menus`|Used when inside menus - for example the player adjusting settings or in a town buying items|
|`steam_timeline_game_mode_loading_screen`|Used for loading screens.|
|`steam_timeline_game_mode_max`|One past the last valid value.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# TimelineEventClipPriority

Represents the possible priority a timeline event can have. Where 'steam_timeline_clip_priority_featured' is higher than 'steam_timeline_clip_priority_standard'.

These constants are referenced by the following functions:

* [steam_timeline_add_event](timeline#steam_timeline_add_event)
* [steam_timeline_start_event](timeline#steam_timeline_start_event)
* [steam_timeline_update_event](timeline#steam_timeline_update_event)

<br>

|Member|Description|
|----|----|
|`steam_timeline_clip_priority_invalid`|Invalid dummy value.|
|`steam_timeline_clip_priority_none`|This event is not appropriate as a clip.|
|`steam_timeline_clip_priority_standard`|The user may want to make a clip around this event.|
|`steam_timeline_clip_priority_featured`|The player will be likely to want a clip around event, and those clips should be promoted more prominently.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# TimelineMaxPriority

Represents the maximum possible priority a timeline event can have.

These constants are referenced by the following functions:

* [steam_timeline_add_event](timeline#steam_timeline_add_event)
* [steam_timeline_start_event](timeline#steam_timeline_start_event)
* [steam_timeline_update_event](timeline#steam_timeline_update_event)
* [steam_timeline_game_phase_add_tag](timeline#steam_timeline_game_phase_add_tag)
* [steam_timeline_game_phase_set_attribute](timeline#steam_timeline_game_phase_set_attribute)

<br>

|Member|Description|
|----|----|
|`steam_timeline_max_timeline_priority`|Maximum timeline event priority value.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# TimelineMaxEventDuration

Represents the maximum possible duration a timeline event can have.

These constants are referenced by the following functions:

* [steam_timeline_add_event](timeline#steam_timeline_add_event)
* [steam_timeline_start_event](timeline#steam_timeline_start_event)
* [steam_timeline_update_event](timeline#steam_timeline_update_event)
* [steam_timeline_end_event](timeline#steam_timeline_end_event)

<br>

|Member|Description|
|----|----|
|`steam_timeline_max_timeline_event_duration`|Maximum timeline event duration value.|

<br>