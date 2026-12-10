<a id="top"></a>

# **UserStats**

> **Steamworks Interface**: [ISteamUserStats](https://partner.steamgames.com/doc/api/ISteamUserStats)

This module contains functions for accessing and submitting stats, achievements, and leaderboards.

## Functions

These are the functions of the UserStats module:

* [steam_userstats_get_stat_int](userstats#steam_userstats_get_stat_int)
* [steam_userstats_get_stat_float](userstats#steam_userstats_get_stat_float)
* [steam_userstats_set_stat_int](userstats#steam_userstats_set_stat_int)
* [steam_userstats_set_stat_float](userstats#steam_userstats_set_stat_float)
* [steam_userstats_update_avg_rate_stat](userstats#steam_userstats_update_avg_rate_stat)
* [steam_userstats_get_achievement](userstats#steam_userstats_get_achievement)
* [steam_userstats_set_achievement](userstats#steam_userstats_set_achievement)
* [steam_userstats_clear_achievement](userstats#steam_userstats_clear_achievement)
* [steam_userstats_achievement_and_unlock_time](userstats#steam_userstats_achievement_and_unlock_time)
* [steam_userstats_store_stats](userstats#steam_userstats_store_stats)
* [steam_userstats_achievement_icon](userstats#steam_userstats_achievement_icon)
* [steam_userstats_achievement_display_attribute](userstats#steam_userstats_achievement_display_attribute)
* [steam_userstats_indicate_achievement_progress](userstats#steam_userstats_indicate_achievement_progress)
* [steam_userstats_num_achievements](userstats#steam_userstats_num_achievements)
* [steam_userstats_achievement_name](userstats#steam_userstats_achievement_name)
* [steam_userstats_request_user_stats](userstats#steam_userstats_request_user_stats)
* [steam_userstats_user_stat_int](userstats#steam_userstats_user_stat_int)
* [steam_userstats_user_stat_float](userstats#steam_userstats_user_stat_float)
* [steam_userstats_user_achievement](userstats#steam_userstats_user_achievement)
* [steam_userstats_user_achievement_and_unlock_time](userstats#steam_userstats_user_achievement_and_unlock_time)
* [steam_userstats_reset_all_stats](userstats#steam_userstats_reset_all_stats)
* [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard)
* [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard)
* [steam_userstats_leaderboard_name](userstats#steam_userstats_leaderboard_name)
* [steam_userstats_leaderboard_entry_count](userstats#steam_userstats_leaderboard_entry_count)
* [steam_userstats_leaderboard_sort_method](userstats#steam_userstats_leaderboard_sort_method)
* [steam_userstats_leaderboard_display_type](userstats#steam_userstats_leaderboard_display_type)
* [steam_userstats_download_leaderboard_entries](userstats#steam_userstats_download_leaderboard_entries)
* [steam_userstats_download_leaderboard_entries_for_users](userstats#steam_userstats_download_leaderboard_entries_for_users)
* [steam_userstats_downloaded_leaderboard_entry](userstats#steam_userstats_downloaded_leaderboard_entry)
* [steam_userstats_upload_leaderboard_score](userstats#steam_userstats_upload_leaderboard_score)
* [steam_userstats_attach_leaderboard_ugc](userstats#steam_userstats_attach_leaderboard_ugc)
* [steam_userstats_number_of_current_players](userstats#steam_userstats_number_of_current_players)
* [steam_userstats_request_global_achievement_percentages](userstats#steam_userstats_request_global_achievement_percentages)
* [steam_userstats_most_achieved_achievement_info](userstats#steam_userstats_most_achieved_achievement_info)
* [steam_userstats_next_most_achieved_achievement_info](userstats#steam_userstats_next_most_achieved_achievement_info)
* [steam_userstats_achievement_achieved_percent](userstats#steam_userstats_achievement_achieved_percent)
* [steam_userstats_request_global_stats](userstats#steam_userstats_request_global_stats)
* [steam_userstats_global_stat_int64](userstats#steam_userstats_global_stat_int64)
* [steam_userstats_global_stat_double](userstats#steam_userstats_global_stat_double)
* [steam_userstats_global_stat_history_int64](userstats#steam_userstats_global_stat_history_int64)
* [steam_userstats_global_stat_history_double](userstats#steam_userstats_global_stat_history_double)
* [steam_userstats_achievement_progress_int](userstats#steam_userstats_achievement_progress_int)
* [steam_userstats_achievement_progress_float](userstats#steam_userstats_achievement_progress_float)
* [steam_userstats_set_callback_user_stats_received](userstats#steam_userstats_set_callback_user_stats_received)
* [steam_userstats_clear_callback_user_stats_received](userstats#steam_userstats_clear_callback_user_stats_received)
* [steam_userstats_set_callback_user_stats_stored](userstats#steam_userstats_set_callback_user_stats_stored)
* [steam_userstats_clear_callback_user_stats_stored](userstats#steam_userstats_clear_callback_user_stats_stored)
* [steam_userstats_set_callback_user_achievement_stored](userstats#steam_userstats_set_callback_user_achievement_stored)
* [steam_userstats_clear_callback_user_achievement_stored](userstats#steam_userstats_clear_callback_user_achievement_stored)
* [steam_userstats_set_callback_user_achievement_icon_fetched](userstats#steam_userstats_set_callback_user_achievement_icon_fetched)
* [steam_userstats_clear_callback_user_achievement_icon_fetched](userstats#steam_userstats_clear_callback_user_achievement_icon_fetched)
* [steam_userstats_set_callback_user_stats_unloaded](userstats#steam_userstats_set_callback_user_stats_unloaded)
* [steam_userstats_clear_callback_user_stats_unloaded](userstats#steam_userstats_clear_callback_user_stats_unloaded)

## Constants

These are the constants and enums of the UserStats module:

* [SteamLeaderboardDataRequest](userstats#steamleaderboarddatarequest)
* [SteamLeaderboardSortMethod](userstats#steamleaderboardsortmethod)
* [SteamLeaderboardDisplayType](userstats#steamleaderboarddisplaytype)
* [SteamLeaderboardUploadScoreMethod](userstats#steamleaderboarduploadscoremethod)

## Structs

These are the structs of the UserStats module:

* [SteamUserStatsAchievementAndUnlockTime](userstats#steamuserstatsachievementandunlocktime)
* [SteamUserStatsMostAchievedAchievementInfo](userstats#steamuserstatsmostachievedachievementinfo)
* [SteamUserStatsDownloadedLeaderboardEntry](userstats#steamuserstatsdownloadedleaderboardentry)
* [SteamUserStatsLeaderboardFindResult](userstats#steamuserstatsleaderboardfindresult)
* [SteamUserStatsScoresDownloadedResult](userstats#steamuserstatsscoresdownloadedresult)
* [SteamUserStatsScoreUploadedResult](userstats#steamuserstatsscoreuploadedresult)
* [SteamUserStatsNumberOfCurrentPlayersResult](userstats#steamuserstatsnumberofcurrentplayersresult)
* [SteamUserStatsGlobalAchievementPercentagesReadyResult](userstats#steamuserstatsglobalachievementpercentagesreadyresult)
* [SteamUserStatsGlobalStatsReceivedResult](userstats#steamuserstatsglobalstatsreceivedresult)
* [SteamUserStatsAttachLeaderboardUgcResult](userstats#steamuserstatsattachleaderboardugcresult)
* [SteamUserStatsAchievementIconFetched](userstats#steamuserstatsachievementiconfetched)
* [SteamUserStatsUnloaded](userstats#steamuserstatsunloaded)
* [SteamUserStatsUserStatsReceived](userstats#steamuserstatsuserstatsreceived)
* [SteamUserStatsUserStatsStored](userstats#steamuserstatsuserstatsstored)
* [SteamUserStatsUserAchievementStored](userstats#steamuserstatsuserachievementstored)
* [SteamUserStatsIntMinMax](userstats#steamuserstatsintminmax)
* [SteamUserStatsFloatMinMax](userstats#steamuserstatsfloatminmax)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_get_stat_int

> **Steamworks Function**: [ISteamUserStats::GetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetStat)

This function gets the current value of the given integer stat for the current user.

To receive stats for other users use [steam_userstats_user_stat_int](userstats#steam_userstats_user_stat_int).

<br>

**Syntax:**

> ```gml
> steam_userstats_get_stat_int(stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_get_stat_float

> **Steamworks Function**: [ISteamUserStats::GetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetStat)

This function gets the current value of the given floating point stat for the current user.

To receive stats for other users use [steam_userstats_user_stat_float](userstats#steam_userstats_user_stat_float).

<br>

**Syntax:**

> ```gml
> steam_userstats_get_stat_float(stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_set_stat_int

> **Steamworks Function**: [ISteamUserStats::SetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#SetStat)

This function sets / updates the value of a given integer stat for the current user.

This call only modifies Steam's in-memory state and is very cheap. Doing so allows Steam to persist the changes even in the event of a game crash or unexpected shutdown.

To submit the stats to the server you must call [steam_userstats_store_stats](userstats#steam_userstats_store_stats).

If this is returning `false` and everything appears correct, then check to ensure that your changes in the App Admin panel of the Steamworks website are published.

<br>

**Syntax:**

> ```gml
> steam_userstats_set_stat_int(stat_name, data)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new value of the stat. This must be an absolute value; it will not increment or decrement for you.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_set_stat_float

> **Steamworks Function**: [ISteamUserStats::SetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#SetStat)

This function sets / updates the value of a given floating point stat for the current user.

This call only modifies Steam's in-memory state and is very cheap. Doing so allows Steam to persist the changes even in the event of a game crash or unexpected shutdown.

To submit the stats to the server you must call [steam_userstats_store_stats](userstats#steam_userstats_store_stats).

If this is returning `false` and everything appears correct, then check to ensure that your changes in the App Admin panel of the Steamworks website are published.

<br>

**Syntax:**

> ```gml
> steam_userstats_set_stat_float(stat_name, data)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new value of the stat. This must be an absolute value; it will not increment or decrement for you.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_update_avg_rate_stat

> **Steamworks Function**: [ISteamUserStats::UpdateAvgRateStat](https://partner.steamgames.com/doc/api/ISteamUserStats#UpdateAvgRateStat)

This function updates an AVGRATE stat with new values.

This call only modifies Steam's in-memory state and is very cheap. Doing so allows Steam to persist the changes even in the event of a game crash or unexpected shutdown.

To submit the stats to the server you must call [steam_userstats_store_stats](userstats#steam_userstats_store_stats).

If this is returning `false` and everything appears correct, then check to ensure that your changes in the App Admin panel of the Steamworks website are published.

<br>

**Syntax:**

> ```gml
> steam_userstats_update_avg_rate_stat(stat_name, count_this_session, session_length)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|
|count_this_session|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value accumulation since the last call to this function.|
|session_length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The amount of time in seconds since the last call to this function.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_get_achievement

> **Steamworks Function**: [ISteamUserStats::GetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievement)

This function gets the unlock status of the Achievement.

The equivalent function for other users is [steam_userstats_user_achievement](userstats#steam_userstats_user_achievement).

<br>

**Syntax:**

> ```gml
> steam_userstats_get_achievement(achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_set_achievement

> **Steamworks Function**: [ISteamUserStats::SetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#SetAchievement)

This function unlocks an achievement.

You can unlock an achievement multiple times so you don't need to worry about only setting achievements that aren't already set. This call only modifies Steam's in-memory state so it is quite cheap. To send the unlock status to the server and to trigger the Steam overlay notification you must call [steam_userstats_store_stats](userstats#steam_userstats_store_stats).

<br>

**Syntax:**

> ```gml
> steam_userstats_set_achievement(achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement to unlock.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_clear_achievement

> **Steamworks Function**: [ISteamUserStats::ClearAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#ClearAchievement)

This function resets the unlock status of an achievement.

This is primarily only ever used for testing.

This call only modifies Steam's in-memory state so it is quite cheap. To send the unlock status to the server and to trigger the Steam overlay notification you must call [steam_userstats_store_stats](userstats#steam_userstats_store_stats).

<br>

**Syntax:**

> ```gml
> steam_userstats_clear_achievement(achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement to reset.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_achievement_and_unlock_time

> **Steamworks Function**: [ISteamUserStats::GetAchievementAndUnlockTime](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementAndUnlockTime)

This function gets the achievement status, and the time it was unlocked if unlocked.

If the return value is `true`, but the unlock time is zero, that means it was unlocked before Steam began tracking achievement unlock times (December 2009). The time is provided in Unix epoch format, seconds since January 1, 1970 UTC.

The equivalent function for other users is [steam_userstats_user_achievement_and_unlock_time](userstats#steam_userstats_user_achievement_and_unlock_time).

<br>

**Syntax:**

> ```gml
> steam_userstats_achievement_and_unlock_time(achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|

<br>

**Returns:**

> [SteamUserStatsAchievementAndUnlockTime](userstats#steamuserstatsachievementandunlocktime)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_store_stats

> **Steamworks Function**: [ISteamUserStats::StoreStats](https://partner.steamgames.com/doc/api/ISteamUserStats#StoreStats)

This function sends the changed stats and achievements data to the server for permanent storage.

If this fails then nothing is sent to the server. You may keep trying until the call is successful. Also note, however, that Steam will make another attempt to store the stats on game exit, if there are any changes.

This call can be rate limited. Call frequency should be on the order of minutes, rather than seconds. You should only be calling this during major state changes such as the end of a round, the map changing, or the user leaving a server. This call is required to display the achievement unlock notification dialog though, so if you have called [steam_userstats_set_achievement](userstats#steam_userstats_set_achievement) then it's advisable to call this soon after that.

If you have stats or achievements that you have saved locally but haven't uploaded with this function when your application process ends then this function will automatically be called.

<br>

**Syntax:**

> ```gml
> steam_userstats_store_stats()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_achievement_icon

> **Steamworks Function**: [ISteamUserStats::GetAchievementIcon](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementIcon)

This function gets the icon for an achievement.

Note that when the icon is not yet available, it is delivered through the callback set with [steam_userstats_set_callback_user_achievement_icon_fetched](userstats#steam_userstats_set_callback_user_achievement_icon_fetched) once fetched.

<br>

**Syntax:**

> ```gml
> steam_userstats_achievement_icon(achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_achievement_display_attribute

> **Steamworks Function**: [ISteamUserStats::GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

This function gets general attributes for an achievement. Currently provides: Name, Description, and Hidden status.

This receives the value from a dictionary/map keyvalue store, so you must provide one of the following keys.
`"name"` to retrieve the localised achievement name in UTF-8
`"desc"` to retrieve the localised achievement description in UTF-8
`"hidden"` for retrieving if an achievement is hidden. Returns "0" when not hidden, "1" when hidden.

This localisation is provided based on the game's language if it's set, otherwise it checks if a localisation is avilable for the users Steam UI Language. If that fails too, then it falls back to English.

<br>

**Syntax:**

> ```gml
> steam_userstats_achievement_display_attribute(achievement_name, key)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "key" to get a value for.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_indicate_achievement_progress

> **Steamworks Function**: [ISteamUserStats::IndicateAchievementProgress](https://partner.steamgames.com/doc/api/ISteamUserStats#IndicateAchievementProgress)

This function shows the user a pop-up notification with the current progress of an achievement.

Note that calling this function does not set the progress or unlock the achievement; the game must do that itself by calling [steam_userstats_set_stat_float](userstats#steam_userstats_set_stat_float) or [steam_userstats_set_stat_int](userstats#steam_userstats_set_stat_int).

Note that the outcome is delivered through the callbacks set with [steam_userstats_set_callback_user_stats_stored](userstats#steam_userstats_set_callback_user_stats_stored) and [steam_userstats_set_callback_user_achievement_stored](userstats#steam_userstats_set_callback_user_achievement_stored).

<br>

**Syntax:**

> ```gml
> steam_userstats_indicate_achievement_progress(achievement_name, cur_progress, max_progress)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|
|cur_progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current progress.|
|max_progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The progress required to unlock the achievement.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_num_achievements

> **Steamworks Function**: [ISteamUserStats::GetNumAchievements](https://partner.steamgames.com/doc/api/ISteamUserStats#GetNumAchievements)

This function gets the number of achievements defined in the App Admin panel of the Steamworks website.

This is used for iterating through all of the achievements with [steam_userstats_achievement_name](userstats#steam_userstats_achievement_name).

In general games should not need these functions because they should have a list of existing achievements compiled into them.

<br>

**Syntax:**

> ```gml
> steam_userstats_num_achievements()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_achievement_name

> **Steamworks Function**: [ISteamUserStats::GetAchievementName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementName)

This function gets the "API name" for an achievement index between 0 and [steam_userstats_num_achievements](userstats#steam_userstats_num_achievements).

<br>

**Syntax:**

> ```gml
> steam_userstats_achievement_name(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the achievement, between 0 and the total number of achievements.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_request_user_stats

> **Steamworks Function**: [ISteamUserStats::RequestUserStats](https://partner.steamgames.com/doc/api/ISteamUserStats#RequestUserStats)

This function asynchronously downloads stats and achievements for the specified user from the server.

These stats are not automatically updated; you'll need to call this function again to refresh any data that may have changed.

To keep from using too much memory, a least recently used cache (LRU) is maintained and other users' stats will occasionally be unloaded. When this happens the callback set with [steam_userstats_set_callback_user_stats_unloaded](userstats#steam_userstats_set_callback_user_stats_unloaded) is called, and the user's stats are unavailable until this function is called again.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_request_user_stats(steam_id_user, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_user|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user to request stats for.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::UserStatsReceived_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserStatsReceived_t)

Called when the latest stats and achievements for a user have been received from the server.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsUserStatsReceived](userstats#steamuserstatsuserstatsreceived)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_user_stat_int

> **Steamworks Function**: [ISteamUserStats::GetUserStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetUserStat)

This function gets the current value of the given integer stat for the specified user.

You must have called [steam_userstats_request_user_stats](userstats#steam_userstats_request_user_stats) and it needs to return successfully via its callback prior to calling this.

The equivalent function for the local user is [steam_userstats_get_stat_int](userstats#steam_userstats_get_stat_int), the equivalent function for game servers is [ISteamGameServerStats::GetUserStat](https://partner.steamgames.com/doc/api/ISteamGameServerStats#GetUserStat).

<br>

**Syntax:**

> ```gml
> steam_userstats_user_stat_int(steam_id_user, stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_user|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user to get the stat for.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_user_stat_float

> **Steamworks Function**: [ISteamUserStats::GetUserStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetUserStat)

This function gets the current value of the given floating point stat for the specified user.

You must have called [steam_userstats_request_user_stats](userstats#steam_userstats_request_user_stats) and it needs to return successfully via its callback prior to calling this.

The equivalent function for the local user is [steam_userstats_get_stat_float](userstats#steam_userstats_get_stat_float), the equivalent function for game servers is [ISteamGameServerStats::GetUserStat](https://partner.steamgames.com/doc/api/ISteamGameServerStats#GetUserStat).

<br>

**Syntax:**

> ```gml
> steam_userstats_user_stat_float(steam_id_user, stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_user|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user to get the stat for.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_user_achievement

> **Steamworks Function**: [ISteamUserStats::GetUserAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#GetUserAchievement)

This function gets the unlock status of the Achievement.

The equivalent function for the local user is [steam_userstats_user_achievement](userstats#steam_userstats_user_achievement), the equivalent function for game servers is [ISteamGameServerStats::GetUserAchievement](https://partner.steamgames.com/doc/api/ISteamGameServerStats#GetUserAchievement).

<br>

**Syntax:**

> ```gml
> steam_userstats_user_achievement(steam_id_user, achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_user|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user to get the achievement for.|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_user_achievement_and_unlock_time

> **Steamworks Function**: [ISteamUserStats::GetUserAchievementAndUnlockTime](https://partner.steamgames.com/doc/api/ISteamUserStats#GetUserAchievementAndUnlockTime)

This function gets the achievement status, and the time it was unlocked if unlocked.

If the return value is `true`, but the unlock time is zero, that means it was unlocked before Steam began tracking achievement unlock times (December 2009). The time is provided in Unix epoch format, seconds since January 1, 1970 UTC.

The equivalent function for the local user is [steam_userstats_user_achievement_and_unlock_time](userstats#steam_userstats_user_achievement_and_unlock_time).

<br>

**Syntax:**

> ```gml
> steam_userstats_user_achievement_and_unlock_time(steam_id_user, achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_user|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user to get the achievement for.|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|

<br>

**Returns:**

> [SteamUserStatsAchievementAndUnlockTime](userstats#steamuserstatsachievementandunlocktime)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_reset_all_stats

> **Steamworks Function**: [ISteamUserStats::ResetAllStats](https://partner.steamgames.com/doc/api/ISteamUserStats#ResetAllStats)

This function resets the current user's stats and, optionally, achievements.

This automatically calls [steam_userstats_store_stats](userstats#steam_userstats_store_stats) to persist the changes to the server. This should typically only be used for testing purposes during development.

<br>

**Syntax:**

> ```gml
> steam_userstats_reset_all_stats(achievements_too)
> ```

|Argument|Type|Description|
|----|----|----|
|achievements_too|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the user's achievements should also be reset.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_find_or_create_leaderboard

> **Steamworks Function**: [ISteamUserStats::FindOrCreateLeaderboard](https://partner.steamgames.com/doc/api/ISteamUserStats#FindOrCreateLeaderboard)

This function gets a leaderboard by name, it will create it if it's not yet created.

You must call either this or [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) to obtain the leaderboard handle which is valid for the game session for each leaderboard you wish to access prior to calling any other Leaderboard functions.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_find_or_create_leaderboard(leaderboard_name, sort_method, display_type, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard to find or create.|
|sort_method|[SteamLeaderboardSortMethod](userstats#steamleaderboardsortmethod)|The sort order of the new leaderboard if it is created.|
|display_type|[SteamLeaderboardDisplayType](userstats#steamleaderboarddisplaytype)|The display type (used by the Steam Community web site) of the new leaderboard if it is created.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::LeaderboardFindResult_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardFindResult_t)

Called when a leaderboard has been found, or failed to be found.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsLeaderboardFindResult](userstats#steamuserstatsleaderboardfindresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_find_leaderboard

> **Steamworks Function**: [ISteamUserStats::FindLeaderboard](https://partner.steamgames.com/doc/api/ISteamUserStats#FindLeaderboard)

This function gets a leaderboard by name.

You must call either this or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard) to obtain the leaderboard handle which is valid for the game session for each leaderboard you wish to access prior to calling any other Leaderboard functions.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_find_leaderboard(leaderboard_name, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard to find.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::LeaderboardFindResult_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardFindResult_t)

Called when a leaderboard has been found, or failed to be found.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsLeaderboardFindResult](userstats#steamuserstatsleaderboardfindresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_leaderboard_name

> **Steamworks Function**: [ISteamUserStats::GetLeaderboardName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardName)

This function returns the name of a leaderboard handle.

<br>

**Syntax:**

> ```gml
> steam_userstats_leaderboard_name(leaderboard_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A leaderboard handle obtained from [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard).|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The name of the leaderboard, or an empty string if the leaderboard handle is invalid.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_leaderboard_entry_count

> **Steamworks Function**: [ISteamUserStats::GetLeaderboardEntryCount](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardEntryCount)

This function returns the total number of entries in a leaderboard.

This is cached on a per leaderboard basis upon the first call to [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard) and is refreshed on each successful call to [steam_userstats_download_leaderboard_entries](userstats#steam_userstats_download_leaderboard_entries), [steam_userstats_download_leaderboard_entries_for_users](userstats#steam_userstats_download_leaderboard_entries_for_users), and [steam_userstats_upload_leaderboard_score](userstats#steam_userstats_upload_leaderboard_score).

<br>

**Syntax:**

> ```gml
> steam_userstats_leaderboard_entry_count(leaderboard_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A leaderboard handle obtained from [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard).|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_leaderboard_sort_method

> **Steamworks Function**: [ISteamUserStats::GetLeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardSortMethod)

This function returns the sort order of a leaderboard handle.

<br>

**Syntax:**

> ```gml
> steam_userstats_leaderboard_sort_method(leaderboard_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A leaderboard handle obtained from [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard).|

<br>

**Returns:**

> [SteamLeaderboardSortMethod](userstats#steamleaderboardsortmethod)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_leaderboard_display_type

> **Steamworks Function**: [ISteamUserStats::GetLeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardDisplayType)

This function returns the display type of a leaderboard handle.

<br>

**Syntax:**

> ```gml
> steam_userstats_leaderboard_display_type(leaderboard_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A leaderboard handle obtained from [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard).|

<br>

**Returns:**

> [SteamLeaderboardDisplayType](userstats#steamleaderboarddisplaytype)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_download_leaderboard_entries

> **Steamworks Function**: [ISteamUserStats::DownloadLeaderboardEntries](https://partner.steamgames.com/doc/api/ISteamUserStats#DownloadLeaderboardEntries)

This function fetches a series of leaderboard entries for a specified leaderboard.

You can ask for more entries than exist, then this will return as many as do exist.

If you want to download entries for an arbitrary set of users, such as all of the users on a server then you can use [steam_userstats_download_leaderboard_entries_for_users](userstats#steam_userstats_download_leaderboard_entries_for_users) which takes an array of Steam IDs.

You must call [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard) to get a [SteamLeaderboard_t](https://partner.steamgames.com/doc/api/ISteamUserStats#SteamLeaderboard_t) prior to calling this function.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_download_leaderboard_entries(leaderboard_handle, request, range_start, range_end, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A leaderboard handle obtained from [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard).|
|request|[SteamLeaderboardDataRequest](userstats#steamleaderboarddatarequest)|The type of data request to make.|
|range_start|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index to start downloading entries relative to the data request type.|
|range_end|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The last index to retrieve entries for relative to the data request type.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::LeaderboardScoresDownloaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoresDownloaded_t)

Called when scores for a leaderboard have been downloaded and are ready to be retrieved.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsScoresDownloadedResult](userstats#steamuserstatsscoresdownloadedresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_download_leaderboard_entries_for_users

> **Steamworks Function**: [ISteamUserStats::DownloadLeaderboardEntriesForUsers](https://partner.steamgames.com/doc/api/ISteamUserStats#DownloadLeaderboardEntriesForUsers)

This function fetches leaderboard entries for an arbitrary set of users on a specified leaderboard.

A maximum of 100 users can be downloaded at a time, with only one outstanding call at a time. If a user doesn't have an entry on the specified leaderboard, they won't be included in the result.

If you want to download entries based on their ranking or friends of the current user then you should use [steam_userstats_download_leaderboard_entries](userstats#steam_userstats_download_leaderboard_entries).

You must call [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard) to get a [SteamLeaderboard_t](https://partner.steamgames.com/doc/api/ISteamUserStats#SteamLeaderboard_t) prior to calling this function.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_download_leaderboard_entries_for_users(leaderboard_handle, users, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A leaderboard handle obtained from [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard).|
|users|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array of Steam IDs to get the leaderboard entries for.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::LeaderboardScoresDownloaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoresDownloaded_t)

Called when scores for a leaderboard have been downloaded and are ready to be retrieved.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsScoresDownloadedResult](userstats#steamuserstatsscoresdownloadedresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_downloaded_leaderboard_entry

> **Steamworks Function**: [ISteamUserStats::GetDownloadedLeaderboardEntry](https://partner.steamgames.com/doc/api/ISteamUserStats#GetDownloadedLeaderboardEntry)

This function retrieves the data for a single leaderboard entry.

<br>

**Syntax:**

> ```gml
> steam_userstats_downloaded_leaderboard_entry(leaderboard_entries_handle, entry_index)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_entries_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A leaderboard entries handle obtained from the most recently received [LeaderboardScoresDownloaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoresDownloaded_t) call result.|
|entry_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the entry to retrieve, between 0 and the number of entries that were downloaded.|

<br>

**Returns:**

> [SteamUserStatsDownloadedLeaderboardEntry](userstats#steamuserstatsdownloadedleaderboardentry)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_upload_leaderboard_score

> **Steamworks Function**: [ISteamUserStats::UploadLeaderboardScore](https://partner.steamgames.com/doc/api/ISteamUserStats#UploadLeaderboardScore)

This function uploads a user score to a specified leaderboard.

Details are optional game-defined information which outlines how the user got that score. For example if it's a racing style time based leaderboard you could store the timestamps when the player hits each checkpoint. If you have collectibles along the way you could use bit fields as booleans to store the items the player picked up in the playthrough.

Uploading scores to Steam is rate limited to 10 uploads per 10 minutes and you may only have one outstanding call to this function at a time.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_upload_leaderboard_score(leaderboard_handle, method, score, score_details, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A leaderboard handle obtained from [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard).|
|method|[SteamLeaderboardUploadScoreMethod](userstats#steamleaderboarduploadscoremethod)|Whether the score change should be forced, or only kept if it is better than the user's existing score.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score to upload.|
|score_details|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array containing optional detail values surrounding the unlocking of this score. Note that these values are passed to Steamworks SDK as int32.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::LeaderboardScoreUploaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoreUploaded_t)

Result indicating that a leaderboard score has been uploaded.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsScoreUploadedResult](userstats#steamuserstatsscoreuploadedresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_attach_leaderboard_ugc

> **Steamworks Function**: [ISteamUserStats::AttachLeaderboardUGC](https://partner.steamgames.com/doc/api/ISteamUserStats#AttachLeaderboardUGC)

This function attaches a piece of user generated content to the current user's entry on a leaderboard.

This content could be a replay of the user achieving the score or a ghost to race against. The attached handle will be available when the entry is retrieved and can be accessed by other users using [steam_userstats_downloaded_leaderboard_entry](userstats#steam_userstats_downloaded_leaderboard_entry).
To create and download user generated content see the documentation for the Steam Workshop.

Once attached, the content will be available even if the underlying Cloud file is changed or deleted by the user.

You must call [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard) to get a [SteamLeaderboard_t](https://partner.steamgames.com/doc/api/ISteamUserStats#SteamLeaderboard_t) prior to calling this function.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_attach_leaderboard_ugc(leaderboard_handle, ugc_handle, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A leaderboard handle obtained from [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard) or [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard).|
|ugc_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle to the user generated content that was shared using [steam_remote_storage_file_share](remote_storage#steam_remote_storage_file_share).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::LeaderboardUGCSet_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardUGCSet_t)

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsAttachLeaderboardUgcResult](userstats#steamuserstatsattachleaderboardugcresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_number_of_current_players

> **Steamworks Function**: [ISteamUserStats::GetNumberOfCurrentPlayers](https://partner.steamgames.com/doc/api/ISteamUserStats#GetNumberOfCurrentPlayers)

This function asynchronously retrieves the total number of players currently playing the current game. Both online and in offline mode.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_number_of_current_players(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::NumberOfCurrentPlayers_t](https://partner.steamgames.com/doc/api/ISteamUserStats#NumberOfCurrentPlayers_t)

Called when the current number of players for the current app has been received.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsNumberOfCurrentPlayersResult](userstats#steamuserstatsnumberofcurrentplayersresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_request_global_achievement_percentages

> **Steamworks Function**: [ISteamUserStats::RequestGlobalAchievementPercentages](https://partner.steamgames.com/doc/api/ISteamUserStats#RequestGlobalAchievementPercentages)

This function asynchronously fetches the data for the percentage of players who have received each achievement for the current game globally.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_request_global_achievement_percentages(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::GlobalAchievementPercentagesReady_t](https://partner.steamgames.com/doc/api/ISteamUserStats#GlobalAchievementPercentagesReady_t)

Called when the global achievement unlock percentages have been received from the server.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsGlobalAchievementPercentagesReadyResult](userstats#steamuserstatsglobalachievementpercentagesreadyresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_most_achieved_achievement_info

> **Steamworks Function**: [ISteamUserStats::GetMostAchievedAchievementInfo](https://partner.steamgames.com/doc/api/ISteamUserStats#GetMostAchievedAchievementInfo)

This function gets the info on the most achieved achievement for the game.

You must have called [steam_userstats_request_global_achievement_percentages](userstats#steam_userstats_request_global_achievement_percentages) and it needs to return successfully via its callback prior to calling this.

<br>

**Syntax:**

> ```gml
> steam_userstats_most_achieved_achievement_info()
> ```

<br>

**Returns:**

> [SteamUserStatsMostAchievedAchievementInfo](userstats#steamuserstatsmostachievedachievementinfo)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_next_most_achieved_achievement_info

> **Steamworks Function**: [ISteamUserStats::GetNextMostAchievedAchievementInfo](https://partner.steamgames.com/doc/api/ISteamUserStats#GetNextMostAchievedAchievementInfo)

This function gets the info on the next most achieved achievement for the game.

You must have called [steam_userstats_request_global_achievement_percentages](userstats#steam_userstats_request_global_achievement_percentages) and it needs to return successfully via its callback prior to calling this.

<br>

**Syntax:**

> ```gml
> steam_userstats_next_most_achieved_achievement_info(iterator_prev)
> ```

|Argument|Type|Description|
|----|----|----|
|iterator_prev|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The iterator returned from the previous call to this function, or from [steam_userstats_most_achieved_achievement_info](userstats#steam_userstats_most_achieved_achievement_info).|

<br>

**Returns:**

> [SteamUserStatsMostAchievedAchievementInfo](userstats#steamuserstatsmostachievedachievementinfo)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_achievement_achieved_percent

> **Steamworks Function**: [ISteamUserStats::GetAchievementAchievedPercent](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementAchievedPercent)

This function returns the percentage of users who have unlocked the specified achievement.

You must have called [steam_userstats_request_global_achievement_percentages](userstats#steam_userstats_request_global_achievement_percentages) and it needs to return successfully via its callback prior to calling this.

<br>

**Syntax:**

> ```gml
> steam_userstats_achievement_achieved_percent(achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_request_global_stats

> **Steamworks Function**: [ISteamUserStats::RequestGlobalStats](https://partner.steamgames.com/doc/api/ISteamUserStats#RequestGlobalStats)

This function asynchronously fetches global stats data, which is available for stats marked as "aggregated" in the App Admin panel of the Steamworks website.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_request_global_stats(history_days, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|history_days|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of days of day-by-day history to retrieve in addition to the overall totals. The limit is 60.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::GlobalStatsReceived_t](https://partner.steamgames.com/doc/api/ISteamUserStats#GlobalStatsReceived_t)

Called when the global stats have been received from the server.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsGlobalStatsReceivedResult](userstats#steamuserstatsglobalstatsreceivedresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_global_stat_int64

> **Steamworks Function**: [ISteamUserStats::GetGlobalStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetGlobalStat)

This function gets the lifetime totals for an aggregated integer (int64) stat.

You must have called [steam_userstats_request_global_stats](userstats#steam_userstats_request_global_stats) and it needs to return successfully via its callback prior to calling this.

<br>

**Syntax:**

> ```gml
> steam_userstats_global_stat_int64(stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_global_stat_double

> **Steamworks Function**: [ISteamUserStats::GetGlobalStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetGlobalStat)

This function gets the lifetime totals for an aggregated floating point (double) stat.

You must have called [steam_userstats_request_global_stats](userstats#steam_userstats_request_global_stats) and it needs to return successfully via its callback prior to calling this.

<br>

**Syntax:**

> ```gml
> steam_userstats_global_stat_double(stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_global_stat_history_int64

> **Steamworks Function**: [ISteamUserStats::GetGlobalStatHistory](https://partner.steamgames.com/doc/api/ISteamUserStats#GetGlobalStatHistory)

This function gets the daily history for an aggregated integer (int64) stat.

You must have called [steam_userstats_request_global_stats](userstats#steam_userstats_request_global_stats) and it needs to return successfully via its callback prior to calling this.

<br>

**Syntax:**

> ```gml
> steam_userstats_global_stat_history_int64(stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_global_stat_history_double

> **Steamworks Function**: [ISteamUserStats::GetGlobalStatHistory](https://partner.steamgames.com/doc/api/ISteamUserStats#GetGlobalStatHistory)

This function gets the daily history for an aggregated floating point (double) stat.

You must have called [steam_userstats_request_global_stats](userstats#steam_userstats_request_global_stats) and it needs to return successfully via its callback prior to calling this.

<br>

**Syntax:**

> ```gml
> steam_userstats_global_stat_history_double(stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the stat.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_achievement_progress_int

> **Steamworks Function**: [ISteamUserStats::GetAchievementProgressLimits](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementProgressLimits)

This function returns the integer progress limits (the minimum and maximum) used to compute the progress bar for a given achievement.

<br>

**Syntax:**

> ```gml
> steam_userstats_achievement_progress_int(achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|

<br>

**Returns:**

> [SteamUserStatsIntMinMax](userstats#steamuserstatsintminmax)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_achievement_progress_float

> **Steamworks Function**: [ISteamUserStats::GetAchievementProgressLimits](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementProgressLimits)

This function returns the floating point progress limits (the minimum and maximum) used to compute the progress bar for a given achievement.

<br>

**Syntax:**

> ```gml
> steam_userstats_achievement_progress_float(achievement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The "API Name" of the achievement.|

<br>

**Returns:**

> [SteamUserStatsFloatMinMax](userstats#steamuserstatsfloatminmax)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_set_callback_user_stats_received

> **Steamworks Function**: N / A

This function sets the function call when the latest stats and achievements for a specific user (including the local user) have been received from the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_set_callback_user_stats_received(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when user stats are received.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::UserStatsReceived_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserStatsReceived_t)

Called when the latest stats and achievements for a user have been received from the server.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsUserStatsReceived](userstats#steamuserstatsuserstatsreceived)|The details of the received stats.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_clear_callback_user_stats_received

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_userstats_set_callback_user_stats_received](userstats#steam_userstats_set_callback_user_stats_received).

<br>

**Syntax:**

> ```gml
> steam_userstats_clear_callback_user_stats_received()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_set_callback_user_stats_stored

> **Steamworks Function**: N / A

This function sets the function to call as a result of a request to store the user stats.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_set_callback_user_stats_stored(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when user stats are stored.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::UserStatsStored_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserStatsStored_t)

Called when a request to store the user stats has completed.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsUserStatsStored](userstats#steamuserstatsuserstatsstored)|The details of the store operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_clear_callback_user_stats_stored

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_userstats_set_callback_user_stats_stored](userstats#steam_userstats_set_callback_user_stats_stored).

<br>

**Syntax:**

> ```gml
> steam_userstats_clear_callback_user_stats_stored()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_set_callback_user_achievement_stored

> **Steamworks Function**: N / A

This function sets the function to call as a result of a request to store the achievements on the server, or an "indicate progress" call.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_set_callback_user_achievement_stored(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a user achievement is stored.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::UserAchievementStored_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserAchievementStored_t)

Called when a request to store achievements on the server, or an "indicate progress" call, has completed.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsUserAchievementStored](userstats#steamuserstatsuserachievementstored)|The details of the stored achievement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_clear_callback_user_achievement_stored

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_userstats_set_callback_user_achievement_stored](userstats#steam_userstats_set_callback_user_achievement_stored).

<br>

**Syntax:**

> ```gml
> steam_userstats_clear_callback_user_achievement_stored()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_set_callback_user_achievement_icon_fetched

> **Steamworks Function**: N / A

This function sets the function to call when an achievement icon has been fetched.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_set_callback_user_achievement_icon_fetched(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a user achievement icon has been fetched.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::UserAchievementIconFetched_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserAchievementIconFetched_t)

Called when an achievement icon requested with [steam_userstats_achievement_icon](userstats#steam_userstats_achievement_icon) has been fetched.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsAchievementIconFetched](userstats#steamuserstatsachievementiconfetched)|The details of the fetched icon.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_clear_callback_user_achievement_icon_fetched

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_userstats_set_callback_user_achievement_icon_fetched](userstats#steam_userstats_set_callback_user_achievement_icon_fetched).

<br>

**Syntax:**

> ```gml
> steam_userstats_clear_callback_user_achievement_icon_fetched()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_set_callback_user_stats_unloaded

> **Steamworks Function**: N / A

This function sets the function to call to indicate that a user's stats have been unloaded.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_userstats_set_callback_user_stats_unloaded(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called to indicate that a user's stats have been unloaded.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUserStats::UserStatsUnloaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserStatsUnloaded_t)

Called when a user's stats have been unloaded.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStatsUnloaded](userstats#steamuserstatsunloaded)|The user whose stats were unloaded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_userstats_clear_callback_user_stats_unloaded

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_userstats_set_callback_user_stats_unloaded](userstats#steam_userstats_set_callback_user_stats_unloaded).

<br>

**Syntax:**

> ```gml
> steam_userstats_clear_callback_user_stats_unloaded()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamLeaderboardDataRequest

> **Steamworks Enum**: [ISteamUserStats::ELeaderboardDataRequest](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDataRequest)

This enum holds the types of data request, used when downloading leaderboard entries with [steam_userstats_download_leaderboard_entries](userstats#steam_userstats_download_leaderboard_entries).

These constants are referenced by the following functions:

* [steam_userstats_download_leaderboard_entries](userstats#steam_userstats_download_leaderboard_entries)

<br>

|Member|Description|
|----|----|
|`Global`|Used to query for a sequential range of leaderboard entries by leaderboard rank. The start and end parameters control the requested range. For example, you can display the top 10 on a leaderboard for your game by setting start to 1 and end to 10.|
|`GlobalAroundUser`|Used to retrieve leaderboard entries relative a user's entry. The start parameter is the number of entries to retrieve before the current user's entry, and the end parameter is the number of entries after the current user's entry. The current user's entry is always included. For example, if the current user is #5 on the leaderboard, setting start to -2 and end to 2 will return 5 entries: ranks #3 through #7. If there are not enough entries in the leaderboard before or after the user's entry, Steam will adjust the range to try to return the number of entries requested. For example, if the user is #1 on the leaderboard and start is set to -2, end is set to 2, Steam will return the first 5 entries in the leaderboard.|
|`Friends`|Used to retrieve all leaderboard entries for friends of the current user. The start and end parameters are ignored.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamLeaderboardSortMethod

> **Steamworks Enum**: [ISteamUserStats::ELeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardSortMethod)

This enum defines the sort method used to set whether a higher or lower score is better. You can set the sort method when creating a leaderboard with [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard) or in App Admin on the Steamworks website. You can retrieve the sort method for a given leaderboard with [GetLeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardSortMethod).

These constants are referenced by the following functions:

* [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard)
* [steam_userstats_leaderboard_sort_method](userstats#steam_userstats_leaderboard_sort_method)

<br>

|Member|Description|
|----|----|
|`None`|Only ever used when a leaderboard is invalid, you should never set this yourself.|
|`Ascending`|The top-score is the lowest number.|
|`Descending`|The top-score is the highest number.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamLeaderboardDisplayType

> **Steamworks Enum**: [ISteamUserStats::ELeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDisplayType)

This enum holds the display types used by the Steam Community web site to know how to format the leaderboard scores when displayed. You can set the display type when creating a leaderboard with [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard) or in the Steamworks partner backend. You can retrieve the display type for a given leaderboard with [GetLeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardDisplayType).

These constants are referenced by the following functions:

* [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard)
* [steam_userstats_leaderboard_display_type](userstats#steam_userstats_leaderboard_display_type)

<br>

|Member|Description|
|----|----|
|`None`|This is only ever used when a leaderboard is invalid, you should never set this yourself.|
|`Numeric`|The score is just a simple numerical value.|
|`TimeSeconds`|The score represents a time, in seconds.|
|`TimeMilliSeconds`|The score represents a time, in milliseconds.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamLeaderboardUploadScoreMethod

> **Steamworks Enum**: [ISteamUserStats::ELeaderboardUploadScoreMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardUploadScoreMethod)

This enum holds the possible sort methods used to set whether a higher or lower score is better. You can set the sort method when creating a leaderboard with [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard) or in App Admin on the Steamworks website. You can retrieve the sort method for a given leaderboard with [GetLeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardSortMethod).

These constants are referenced by the following functions:

* [steam_userstats_upload_leaderboard_score](userstats#steam_userstats_upload_leaderboard_score)

<br>

|Member|Description|
|----|----|
|`None`|Only ever used when a leaderboard is invalid, you should never set this yourself.|
|`KeepBest`|The top-score is the lowest number.|
|`ForceUpdate`|The top-score is the highest number.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsAchievementAndUnlockTime

> **Steamworks Struct**: N / A

This struct holds information about an achievement's status and unlock time.

This struct is referenced by the following functions:

* [steam_userstats_achievement_and_unlock_time](userstats#steam_userstats_achievement_and_unlock_time)
* [steam_userstats_user_achievement_and_unlock_time](userstats#steam_userstats_user_achievement_and_unlock_time)

<br>

|Member|Type|Description|
|----|----|----|
|achieved|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current user has unlocked the achievement.|
|unlock_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time that the achievement was unlocked; if `achieved` is `true`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsMostAchievedAchievementInfo

> **Steamworks Struct**: N / A

This struct holds info on the most achieved achievement for the game.

This struct is referenced by the following functions:

* [steam_userstats_most_achieved_achievement_info](userstats#steam_userstats_most_achieved_achievement_info)
* [steam_userstats_next_most_achieved_achievement_info](userstats#steam_userstats_next_most_achieved_achievement_info)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The 'API Name' of the achievement.|
|percent|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The percentage of people that have unlocked this achievement from 0 to 100.|
|achieved|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current user has unlocked this achievement.|
|iterator|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pass this to [steam_userstats_next_most_achieved_achievement_info](userstats#steam_userstats_next_most_achieved_achievement_info) to continue enumerating. `-1` means there are no more achievements to enumerate.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsDownloadedLeaderboardEntry

> **Steamworks Struct**: [ISteamUserStats::LeaderboardEntry_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardEntry_t)

This struct holds the data for a single entry in a leaderboard, as returned by [steam_userstats_downloaded_leaderboard_entry](userstats#steam_userstats_downloaded_leaderboard_entry).

This struct is referenced by the following functions:

* [steam_userstats_downloaded_leaderboard_entry](userstats#steam_userstats_downloaded_leaderboard_entry)

<br>

|Member|Type|Description|
|----|----|----|
|steam_id_user|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|User who this entry belongs to. You can use [steam_friends_get_friend_persona_name](friends#steam_friends_get_friend_persona_name) and [steam_friends_get_small_friend_avatar](friends#steam_friends_get_small_friend_avatar) to get more info.|
|global_rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The global rank of this entry ranging from [1..N], where N is the number of users with an entry in the leaderboard.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The raw score as set in the leaderboard.|
|details|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array of int32 values holding details about the entry.|
|ugc_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle for the UGC attached to this entry, or 0 if none is attached. See [steam_userstats_attach_leaderboard_ugc](userstats#steam_userstats_attach_leaderboard_ugc).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsLeaderboardFindResult

> **Steamworks Struct**: [ISteamUserStats::LeaderboardFindResult_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardFindResult_t)

This struct holds the result of a leaderboard find request.

This struct is referenced by the following functions:

* [steam_userstats_find_or_create_leaderboard](userstats#steam_userstats_find_or_create_leaderboard)
* [steam_userstats_find_leaderboard](userstats#steam_userstats_find_leaderboard)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|`SteamApiResult.Ok` when Steam delivered the result.|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the leaderboard that was found. Will be 0 if no leaderboard was found.|
|leaderboard_found|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a leaderboard was found; `true` if it was found.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsScoresDownloadedResult

> **Steamworks Struct**: [ISteamUserStats::LeaderboardScoresDownloaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoresDownloaded_t)

This struct holds the result when scores for a leaderboard have been downloaded and are ready to be retrieved.

This struct is referenced by the following functions:

* [steam_userstats_download_leaderboard_entries](userstats#steam_userstats_download_leaderboard_entries)
* [steam_userstats_download_leaderboard_entries_for_users](userstats#steam_userstats_download_leaderboard_entries_for_users)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|`SteamApiResult.Ok` when Steam delivered the result.|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle to the leaderboard that these entries belong to.|
|entries_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle used to retrieve each downloaded entry's data.|
|entry_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries downloaded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsScoreUploadedResult

> **Steamworks Struct**: [ISteamUserStats::LeaderboardScoreUploaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoreUploaded_t)

This struct holds the result indicating that a leaderboard score has been uploaded.

This struct is referenced by the following functions:

* [steam_userstats_upload_leaderboard_score](userstats#steam_userstats_upload_leaderboard_score)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|`SteamApiResult.Ok` if Steam uploaded the score; `SteamApiResult.Fail` if it did not (as `success` reports).|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Was the call successful? `true` if the call was successful, `false` on failure.|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle to the leaderboard that this score was uploaded to.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score that was attempted to set.|
|score_changed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the score on the leaderboard changed otherwise `false` if the existing score was better.|
|global_rank_new|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new global rank of the user on this leaderboard.|
|global_rank_previous|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The previous global rank of the user on this leaderboard; 0 if the user had no existing entry in the leaderboard.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsNumberOfCurrentPlayersResult

> **Steamworks Struct**: [ISteamUserStats::NumberOfCurrentPlayers_t](https://partner.steamgames.com/doc/api/ISteamUserStats#NumberOfCurrentPlayers_t)

This struct holds information on the current number of players for the current app if it has been received.

This struct is referenced by the following functions:

* [steam_userstats_number_of_current_players](userstats#steam_userstats_number_of_current_players)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|`SteamApiResult.Ok` if Steam returned the player count; `SteamApiResult.Fail` if it did not (as `success` reports).|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the call was successful; `true` if the player count was retrieved.|
|players|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of players currently playing the game.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsGlobalAchievementPercentagesReadyResult

> **Steamworks Struct**: [ISteamUserStats::GlobalAchievementPercentagesReady_t](https://partner.steamgames.com/doc/api/ISteamUserStats#GlobalAchievementPercentagesReady_t)

This struct holds global achievement unlock percentages that have been received from the server.

This struct is referenced by the following functions:

* [steam_userstats_request_global_achievement_percentages](userstats#steam_userstats_request_global_achievement_percentages)

<br>

|Member|Type|Description|
|----|----|----|
|game_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The game ID that the achievement percentages are for.|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsGlobalStatsReceivedResult

> **Steamworks Struct**: [ISteamUserStats::GlobalStatsReceived_t](https://partner.steamgames.com/doc/api/ISteamUserStats#GlobalStatsReceived_t)

This struct holds the result when global stats have been received from the server.

This struct is referenced by the following functions:

* [steam_userstats_request_global_stats](userstats#steam_userstats_request_global_stats)

<br>

|Member|Type|Description|
|----|----|----|
|game_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The game ID that the global stats are for.|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsAttachLeaderboardUgcResult

> **Steamworks Struct**: [ISteamUserStats::LeaderboardUGCSet_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardUGCSet_t)

This struct holds a result indicating that user generated content has been attached to one of the current user's leaderboard entries.

This struct is referenced by the following functions:

* [steam_userstats_attach_leaderboard_ugc](userstats#steam_userstats_attach_leaderboard_ugc)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|leaderboard_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle to the leaderboard that the UGC was attached to.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsAchievementIconFetched

> **Steamworks Struct**: [ISteamUserStats::UserAchievementIconFetched_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserAchievementIconFetched_t)

This struct holds the result of an achievement icon that has been fetched.

This struct is referenced by the following functions:

* [steam_userstats_set_callback_user_achievement_icon_fetched](userstats#steam_userstats_set_callback_user_achievement_icon_fetched)

<br>

|Member|Type|Description|
|----|----|----|
|game_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Game ID this achievement is for.|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the achievement that this callback is for.|
|achieved|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the icon for the achieved (`true`) or unachieved (`false`) version.|
|icon_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle to the image, which can be used with [steam_utils_get_image_rgba](utils#steam_utils_get_image_rgba) to get the image data. 0 means no image is set for the achievement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsUnloaded

> **Steamworks Struct**: [ISteamUserStats::UserStatsUnloaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserStatsUnloaded_t)

This struct holds information passed in a `UserStatsUnloaded_t` callback, which indicates that a user's stats have been unloaded.

This struct is referenced by the following functions:

* [steam_userstats_set_callback_user_stats_unloaded](userstats#steam_userstats_set_callback_user_stats_unloaded)

<br>

|Member|Type|Description|
|----|----|----|
|steam_id_user|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|User whose stats have been unloaded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsUserStatsReceived

> **Steamworks Struct**: [ISteamUserStats::UserStatsReceived_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserStatsReceived_t)

This struct holds the result of stats and achievements for a user having been received from the server.

This struct is referenced by the following functions:

* [steam_userstats_request_user_stats](userstats#steam_userstats_request_user_stats)
* [steam_userstats_set_callback_user_stats_received](userstats#steam_userstats_set_callback_user_stats_received)

<br>

|Member|Type|Description|
|----|----|----|
|game_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The game ID that these stats are for.|
|steam_id_user|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user whose stats were retrieved.|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsUserStatsStored

> **Steamworks Struct**: [ISteamUserStats::UserStatsStored_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserStatsStored_t)

This struct holds the result of a request to store the user stats.

This struct is referenced by the following functions:

* [steam_userstats_set_callback_user_stats_stored](userstats#steam_userstats_set_callback_user_stats_stored)

<br>

|Member|Type|Description|
|----|----|----|
|game_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Game ID that these stats are for.|
|result|[SteamApiResult](api#steamapiresult)|Returns whether the call was successful or not.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsUserAchievementStored

> **Steamworks Struct**: [ISteamUserStats::UserAchievementStored_t](https://partner.steamgames.com/doc/api/ISteamUserStats#UserAchievementStored_t)

This struct holds the result of a request to store the achievements on the server, or an "indicate progress" call. If both `cur_progress` and `max_progress` are zero, that means the achievement has been fully unlocked.

This struct is referenced by the following functions:

* [steam_userstats_set_callback_user_achievement_stored](userstats#steam_userstats_set_callback_user_achievement_stored)

<br>

|Member|Type|Description|
|----|----|----|
|game_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Game ID that this achievement is for.|
|achievement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the achievement.|
|cur_progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Current progress towards the achievement.|
|max_progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total amount of progress required to unlock.|
|group_achievement|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is a "group" achievement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsIntMinMax

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_userstats_achievement_progress_int](userstats#steam_userstats_achievement_progress_int).

This struct is referenced by the following functions:

* [steam_userstats_achievement_progress_int](userstats#steam_userstats_achievement_progress_int)

<br>

|Member|Type|Description|
|----|----|----|
|min|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The minimum value.|
|max|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStatsFloatMinMax

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_userstats_achievement_progress_float](userstats#steam_userstats_achievement_progress_float).

This struct is referenced by the following functions:

* [steam_userstats_achievement_progress_float](userstats#steam_userstats_achievement_progress_float)

<br>

|Member|Type|Description|
|----|----|----|
|min|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The minimum value.|
|max|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum value.|

<br>


---
