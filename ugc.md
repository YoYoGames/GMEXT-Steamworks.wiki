<a id="top"></a>

# **UGC**

> **Steamworks Interface**: [ISteamUGC](https://partner.steamgames.com/doc/api/ISteamUGC)

This module contains functions to create, consume, and interact with the [Steam Workshop](https://partner.steamgames.com/doc/features/workshop).

## Functions

These are the functions of the UGC module:

* [steam_ugc_add_app_dependency](ugc#steam_ugc_add_app_dependency)
* [steam_ugc_add_dependency](ugc#steam_ugc_add_dependency)
* [steam_ugc_add_excluded_tag](ugc#steam_ugc_add_excluded_tag)
* [steam_ugc_add_item_key_value_tag](ugc#steam_ugc_add_item_key_value_tag)
* [steam_ugc_add_item_preview_file](ugc#steam_ugc_add_item_preview_file)
* [steam_ugc_add_item_preview_video](ugc#steam_ugc_add_item_preview_video)
* [steam_ugc_add_item_to_favorites](ugc#steam_ugc_add_item_to_favorites)
* [steam_ugc_add_required_key_value_tag](ugc#steam_ugc_add_required_key_value_tag)
* [steam_ugc_add_required_tag](ugc#steam_ugc_add_required_tag)
* [steam_ugc_add_required_tag_group](ugc#steam_ugc_add_required_tag_group)
* [steam_ugc_init_workshop_for_game_server](ugc#steam_ugc_init_workshop_for_game_server)
* [steam_ugc_create_item](ugc#steam_ugc_create_item)
* [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request)
* [steam_ugc_create_query_ugc_details_request](ugc#steam_ugc_create_query_ugc_details_request)
* [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request)
* [steam_ugc_delete_item](ugc#steam_ugc_delete_item)
* [steam_ugc_download_item](ugc#steam_ugc_download_item)
* [steam_ugc_get_app_dependencies](ugc#steam_ugc_get_app_dependencies)
* [steam_ugc_get_item_download_info](ugc#steam_ugc_get_item_download_info)
* [steam_ugc_get_item_install_info](ugc#steam_ugc_get_item_install_info)
* [steam_ugc_get_item_state](ugc#steam_ugc_get_item_state)
* [steam_ugc_get_item_update_progress](ugc#steam_ugc_get_item_update_progress)
* [steam_ugc_get_num_subscribed_items](ugc#steam_ugc_get_num_subscribed_items)
* [steam_ugc_get_subscribed_items](ugc#steam_ugc_get_subscribed_items)
* [steam_ugc_get_query_ugc_result](ugc#steam_ugc_get_query_ugc_result)
* [steam_ugc_get_query_ugc_num_tags](ugc#steam_ugc_get_query_ugc_num_tags)
* [steam_ugc_get_query_ugc_tag](ugc#steam_ugc_get_query_ugc_tag)
* [steam_ugc_get_query_ugc_tag_display_name](ugc#steam_ugc_get_query_ugc_tag_display_name)
* [steam_ugc_get_query_ugc_preview_url](ugc#steam_ugc_get_query_ugc_preview_url)
* [steam_ugc_get_query_ugc_metadata](ugc#steam_ugc_get_query_ugc_metadata)
* [steam_ugc_get_query_ugc_children](ugc#steam_ugc_get_query_ugc_children)
* [steam_ugc_get_query_ugc_statistic](ugc#steam_ugc_get_query_ugc_statistic)
* [steam_ugc_get_query_ugc_num_additional_previews](ugc#steam_ugc_get_query_ugc_num_additional_previews)
* [steam_ugc_get_query_ugc_additional_preview](ugc#steam_ugc_get_query_ugc_additional_preview)
* [steam_ugc_get_supported_game_version_data](ugc#steam_ugc_get_supported_game_version_data)
* [steam_ugc_get_query_ugc_num_key_value_tags](ugc#steam_ugc_get_query_ugc_num_key_value_tags)
* [steam_ugc_get_query_ugc_key_value_tag](ugc#steam_ugc_get_query_ugc_key_value_tag)
* [steam_ugc_get_query_ugc_content_descriptors](ugc#steam_ugc_get_query_ugc_content_descriptors)
* [steam_ugc_remove_app_dependency](ugc#steam_ugc_remove_app_dependency)
* [steam_ugc_remove_dependency](ugc#steam_ugc_remove_dependency)
* [steam_ugc_remove_item_from_favorites](ugc#steam_ugc_remove_item_from_favorites)
* [steam_ugc_remove_all_item_key_value_tags](ugc#steam_ugc_remove_all_item_key_value_tags)
* [steam_ugc_remove_item_key_value_tags](ugc#steam_ugc_remove_item_key_value_tags)
* [steam_ugc_remove_item_preview](ugc#steam_ugc_remove_item_preview)
* [steam_ugc_add_content_descriptor](ugc#steam_ugc_add_content_descriptor)
* [steam_ugc_remove_content_descriptor](ugc#steam_ugc_remove_content_descriptor)
* [steam_ugc_set_required_game_versions](ugc#steam_ugc_set_required_game_versions)
* [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request)
* [steam_ugc_release_query_ugc_request](ugc#steam_ugc_release_query_ugc_request)
* [steam_ugc_set_callback_item_installed](ugc#steam_ugc_set_callback_item_installed)
* [steam_ugc_clear_callback_item_installed](ugc#steam_ugc_clear_callback_item_installed)
* [steam_ugc_set_callback_download_item_result](ugc#steam_ugc_set_callback_download_item_result)
* [steam_ugc_clear_callback_download_item_result](ugc#steam_ugc_clear_callback_download_item_result)
* [steam_ugc_set_allow_cached_response](ugc#steam_ugc_set_allow_cached_response)
* [steam_ugc_set_cloud_file_name_filter](ugc#steam_ugc_set_cloud_file_name_filter)
* [steam_ugc_set_item_content](ugc#steam_ugc_set_item_content)
* [steam_ugc_set_item_description](ugc#steam_ugc_set_item_description)
* [steam_ugc_set_item_metadata](ugc#steam_ugc_set_item_metadata)
* [steam_ugc_set_item_preview](ugc#steam_ugc_set_item_preview)
* [steam_ugc_set_item_tags](ugc#steam_ugc_set_item_tags)
* [steam_ugc_set_item_title](ugc#steam_ugc_set_item_title)
* [steam_ugc_set_item_update_language](ugc#steam_ugc_set_item_update_language)
* [steam_ugc_get_user_content_descriptor_preferences](ugc#steam_ugc_get_user_content_descriptor_preferences)
* [steam_ugc_set_items_disabled_locally](ugc#steam_ugc_set_items_disabled_locally)
* [steam_ugc_set_item_visibility](ugc#steam_ugc_set_item_visibility)
* [steam_ugc_set_language](ugc#steam_ugc_set_language)
* [steam_ugc_set_match_any_tag](ugc#steam_ugc_set_match_any_tag)
* [steam_ugc_set_ranked_by_trend_days](ugc#steam_ugc_set_ranked_by_trend_days)
* [steam_ugc_set_return_additional_previews](ugc#steam_ugc_set_return_additional_previews)
* [steam_ugc_set_return_children](ugc#steam_ugc_set_return_children)
* [steam_ugc_set_return_key_value_tags](ugc#steam_ugc_set_return_key_value_tags)
* [steam_ugc_set_return_long_description](ugc#steam_ugc_set_return_long_description)
* [steam_ugc_set_return_metadata](ugc#steam_ugc_set_return_metadata)
* [steam_ugc_set_return_only_ids](ugc#steam_ugc_set_return_only_ids)
* [steam_ugc_set_return_playtime_stats](ugc#steam_ugc_set_return_playtime_stats)
* [steam_ugc_set_return_total_only](ugc#steam_ugc_set_return_total_only)
* [steam_ugc_set_search_text](ugc#steam_ugc_set_search_text)
* [steam_ugc_set_subscriptions_load_order](ugc#steam_ugc_set_subscriptions_load_order)
* [steam_ugc_set_user_item_vote](ugc#steam_ugc_set_user_item_vote)
* [steam_ugc_get_user_item_vote](ugc#steam_ugc_get_user_item_vote)
* [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update)
* [steam_ugc_start_playtime_tracking](ugc#steam_ugc_start_playtime_tracking)
* [steam_ugc_stop_playtime_tracking](ugc#steam_ugc_stop_playtime_tracking)
* [steam_ugc_stop_playtime_tracking_for_all_items](ugc#steam_ugc_stop_playtime_tracking_for_all_items)
* [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update)
* [steam_ugc_subscribe_item](ugc#steam_ugc_subscribe_item)
* [steam_ugc_suspend_downloads](ugc#steam_ugc_suspend_downloads)
* [steam_ugc_unsubscribe_item](ugc#steam_ugc_unsubscribe_item)
* [steam_ugc_set_callback_user_subscribed_items_list_changed](ugc#steam_ugc_set_callback_user_subscribed_items_list_changed)
* [steam_ugc_clear_callback_user_subscribed_items_list_changed](ugc#steam_ugc_clear_callback_user_subscribed_items_list_changed)
* [steam_ugc_update_item_preview_file](ugc#steam_ugc_update_item_preview_file)
* [steam_ugc_update_item_preview_video](ugc#steam_ugc_update_item_preview_video)
* [steam_ugc_show_workshop_eula](ugc#steam_ugc_show_workshop_eula)
* [steam_ugc_get_workshop_eula_status](ugc#steam_ugc_get_workshop_eula_status)
* [steam_ugc_get_num_supported_game_versions](ugc#steam_ugc_get_num_supported_game_versions)

## Constants

These are the constants and enums of the UGC module:

* [SteamUgcMatchingUgcType](ugc#steamugcmatchingugctype)
* [SteamUgcQuery](ugc#steamugcquery)
* [SteamUgcItemPreviewType](ugc#steamugcitempreviewtype)
* [SteamUgcContentDescriptorId](ugc#steamugccontentdescriptorid)
* [SteamUgcItemState](ugc#steamugcitemstate)
* [SteamUgcItemUpdateStatus](ugc#steamugcitemupdatestatus)
* [SteamUgcStatisticType](ugc#steamugcstatistictype)

## Structs

These are the structs of the UGC module:

* [SteamUgcItemDownloadInfo](ugc#steamugcitemdownloadinfo)
* [SteamUgcItemInstallInfo](ugc#steamugciteminstallinfo)
* [SteamUgcItemUpdateProgress](ugc#steamugcitemupdateprogress)
* [SteamUgcQueryResult](ugc#steamugcqueryresult)
* [SteamUgcAdditionalPreview](ugc#steamugcadditionalpreview)
* [SteamUgcKeyValueTag](ugc#steamugckeyvaluetag)
* [SteamUgcItemInstalled](ugc#steamugciteminstalled)
* [SteamUgcUserSubscribedItemsListChanged](ugc#steamugcusersubscribeditemslistchanged)
* [SteamUgcQueryCompleted](ugc#steamugcquerycompleted)
* [SteamUgcCreateItemResult](ugc#steamugccreateitemresult)
* [SteamUgcSubmitItemUpdateResult](ugc#steamugcsubmititemupdateresult)
* [SteamUgcSubscribeItemResult](ugc#steamugcsubscribeitemresult)
* [SteamUgcUnsubscribeItemResult](ugc#steamugcunsubscribeitemresult)
* [SteamUgcFavoriteItemsListChanged](ugc#steamugcfavoriteitemslistchanged)
* [SteamUgcSetUserItemVoteResult](ugc#steamugcsetuseritemvoteresult)
* [SteamUgcGetUserItemVoteResult](ugc#steamugcgetuseritemvoteresult)
* [SteamUgcSupportedGameVersionData](ugc#steamugcsupportedgameversiondata)
* [SteamUgcDeleteItemResult](ugc#steamugcdeleteitemresult)
* [SteamUgcAddAppDependencyResult](ugc#steamugcaddappdependencyresult)
* [SteamUgcRemoveAppDependencyResult](ugc#steamugcremoveappdependencyresult)
* [SteamUgcAddUGCDependencyResult](ugc#steamugcaddugcdependencyresult)
* [SteamUgcRemoveUGCDependencyResult](ugc#steamugcremoveugcdependencyresult)
* [SteamUgcGetAppDependenciesResult](ugc#steamugcgetappdependenciesresult)
* [SteamUgcStartPlaytimeTrackingResult](ugc#steamugcstartplaytimetrackingresult)
* [SteamUgcStopPlaytimeTrackingResult](ugc#steamugcstopplaytimetrackingresult)
* [SteamUgcDownloadItemResult](ugc#steamugcdownloaditemresult)
* [SteamUgcWorkshopEULAStatusResult](ugc#steamugcworkshopeulastatusresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_app_dependency

> **Steamworks Function**: [ISteamUGC::AddAppDependency](https://partner.steamgames.com/doc/api/ISteamUGC#AddAppDependency)

This function adds a dependency between the given item and the app ID. This list of dependencies can be retrieved by calling [steam_ugc_get_app_dependencies](ugc#steam_ugc_get_app_dependencies). This is a soft-dependency that is displayed on the web.
It is up to the application to determine whether the item can actually be used or not.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_app_dependency(published_file_id, app_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to add the dependency to.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The required app or DLC to add as a dependency.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::AddAppDependencyResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#AddAppDependencyResult_t)

Triggered upon completion.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcAddAppDependencyResult](ugc#steamugcaddappdependencyresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_dependency

> **Steamworks Function**: [ISteamUGC::AddDependency](https://partner.steamgames.com/doc/api/ISteamUGC#AddDependency)

This function adds a workshop item as a dependency to the specified item.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_dependency(parent_published_file_id, child_published_file_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|parent_published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to add a dependency to.|
|child_published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The dependency to add to the parent.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::AddUGCDependencyResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#AddUGCDependencyResult_t)

Triggered upon completion.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcAddUGCDependencyResult](ugc#steamugcaddugcdependencyresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_excluded_tag

> **Steamworks Function**: [ISteamUGC::AddExcludedTag](https://partner.steamgames.com/doc/api/ISteamUGC#AddExcludedTag)

This function adds an excluded tag to a pending UGC Query. This will only return UGC without the specified tag.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_excluded_tag(query_handle, tag_name)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise.|
|tag_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The tag that must NOT be attached to the UGC for it to be received.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_item_key_value_tag

> **Steamworks Function**: [ISteamUGC::AddItemKeyValueTag](https://partner.steamgames.com/doc/api/ISteamUGC#AddItemKeyValueTag)

This function adds a key-value tag pair to an item. Keys can map to multiple different values (1-to-many relationship).

Key names are restricted to alpha-numeric characters and the '_' character.

Both keys and values cannot exceed 255 characters in length.

Key-value tags are searchable by exact match only.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_item_key_value_tag(update_handle, key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item update handle to customise.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to set on the item.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to map to the key.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_item_preview_file

> **Steamworks Function**: [ISteamUGC::AddItemPreviewFile](https://partner.steamgames.com/doc/api/ISteamUGC#AddItemPreviewFile)

This function adds an additional preview file for the item.

Then the format of the image should be one that both the web and the application (if necessary) can render and must be under 1MB. Suggested formats include JPG, PNG and GIF.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_item_preview_file(update_handle, preview_file_path, preview_type)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item update handle to customise.|
|preview_file_path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the local image. A relative path is looked for in the game's save area, then in its included files.|
|preview_type|[SteamUgcItemPreviewType](ugc#steamugcitempreviewtype)|The type of this preview.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_item_preview_video

> **Steamworks Function**: [ISteamUGC::AddItemPreviewVideo](https://partner.steamgames.com/doc/api/ISteamUGC#AddItemPreviewVideo)

This function adds an additional video preview from YouTube for the item.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_item_preview_video(update_handle, video_id)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item update handle to customise.|
|video_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The YouTube video ID to add (e.g. "jHgZh4GV9G0").|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_item_to_favorites

> **Steamworks Function**: [ISteamUGC::AddItemToFavorites](https://partner.steamgames.com/doc/api/ISteamUGC#AddItemToFavorites)

This function adds a workshop item to the user's favourites list.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_item_to_favorites(app_id, published_file_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID that this item belongs to.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to add to the user's favourites list.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::UserFavoriteItemsListChanged_t](https://partner.steamgames.com/doc/api/ISteamUGC#UserFavoriteItemsListChanged_t)

Called when an item is added to or removed from the user's list of favourite workshop items.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcFavoriteItemsListChanged](ugc#steamugcfavoriteitemslistchanged)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_required_key_value_tag

> **Steamworks Function**: [ISteamUGC::AddRequiredKeyValueTag](https://partner.steamgames.com/doc/api/ISteamUGC#AddRequiredKeyValueTag)

This function adds a required key-value tag to a pending UGC Query. This will only return workshop items that have a key = `key` and a value = `value`.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_required_key_value_tag(query_handle, key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key-value key that must be attached to the UGC for it to be received.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key-value value associated with the key that must be attached to the UGC for it to be received.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_required_tag

> **Steamworks Function**: [ISteamUGC::AddRequiredTag](https://partner.steamgames.com/doc/api/ISteamUGC#AddRequiredTag)

This function adds a required tag to a pending UGC Query.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_required_tag(query_handle, tag_name)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise.|
|tag_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The tag that must be attached to the UGC for it to be received.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_required_tag_group

> **Steamworks Function**: [ISteamUGC::AddRequiredTagGroup](https://partner.steamgames.com/doc/api/ISteamUGC#AddRequiredTagGroup)

This function adds the requirement that the returned items from the pending UGC Query have at least one of the tags in the given set (logical "or"). For each tag group that is added, at least one tag from each group is required to be on the matching items.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_add_required_tag_group(query_handle, tags_csv)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise.|
|tags_csv|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A set of tags where at least one of the tags must be attached to the UGC.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_init_workshop_for_game_server

> **Steamworks Function**: [ISteamUGC::BInitWorkshopForGameServer](https://partner.steamgames.com/doc/api/ISteamUGC#BInitWorkshopForGameServer)

This function lets game servers set a specific workshop folder before issuing any UGC commands.

This is helpful if you want to support multiple game servers running out of the same install folder.

<br>

**Syntax:**

> ```gml
> steam_ugc_init_workshop_for_game_server(workshop_depot_id, folder)
> ```

|Argument|Type|Description|
|----|----|----|
|workshop_depot_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The depot ID of the game server.|
|folder|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute path to store the workshop content.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_create_item

> **Steamworks Function**: [ISteamUGC::CreateItem](https://partner.steamgames.com/doc/api/ISteamUGC#CreateItem)

This function creates a new workshop item with no content attached yet.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_create_item(consumer_app_id, workshop_file_type, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|consumer_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID that will be using this item.|
|workshop_file_type|[SteamRemoteStorageWorkshopFileType](remote_storage#steamremotestorageworkshopfiletype)|The type of UGC to create.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::CreateItemResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#CreateItemResult_t)

Called when a new workshop item has been created.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcCreateItemResult](ugc#steamugccreateitemresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_create_query_all_ugc_request

> **Steamworks Function**: [ISteamUGC::CreateQueryAllUGCRequest](https://partner.steamgames.com/doc/api/ISteamUGC#CreateQueryAllUGCRequest)

This function queries for all matching UGC. You can use this to list all of the available UGC for your app.

This will return up to 50 results as declared by `STEAM_UGC_NUM_RESULTS_PER_PAGE`. You can make subsequent calls to this function, increasing the `page` each time to get the next set of results.

> [!NOTE]
>
>  Either `consumer_app_id` or `creator_app_id` must have a valid app ID.

> [!NOTE]
>
>  You must release the handle returned by this function by calling [steam_ugc_release_query_ugc_request](ugc#steam_ugc_release_query_ugc_request) when you are done with it.

To query for the UGC associated with a single user you can use [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_create_query_all_ugc_request(query_type, matching_ugc_type, creator_app_id, consumer_app_id, page)
> ```

|Argument|Type|Description|
|----|----|----|
|query_type|[SteamUgcQuery](ugc#steamugcquery)|Used to specify the sorting and filtering for this call.|
|matching_ugc_type|[SteamUgcMatchingUgcType](ugc#steamugcmatchingugctype)|Used to specify the type of UGC queried for.|
|creator_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID where the item was created. This may be different than `consumer_app_id` if your item creation tool is a separate App ID.|
|consumer_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID of the current game. Do not pass the creation tool's app ID if it is a separate app.|
|page|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The page number of the results to receive. This should start at 1 on the first call.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_create_query_ugc_details_request

> **Steamworks Function**: [ISteamUGC::CreateQueryUGCDetailsRequest](https://partner.steamgames.com/doc/api/ISteamUGC#CreateQueryUGCDetailsRequest)

This function queries for the details of specific UGC items. There is currently a 1,000 limit for the number of items you can request, but this may be lifted in the future.

> [!NOTE]
>
>  Either `consumer_app_id` or `creator_app_id` must have a valid app ID.

> [!NOTE]
>
>  You must release the handle returned by this function by calling [steam_ugc_release_query_ugc_request](ugc#steam_ugc_release_query_ugc_request) when you are done with it.

To query all the UGC for your app you can use [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request) instead.

<br>

**Syntax:**

> ```gml
> steam_ugc_create_query_ugc_details_request(published_file_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The list of workshop items to get the details for.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_create_query_user_ugc_request

> **Steamworks Function**: [ISteamUGC::CreateQueryUserUGCRequest](https://partner.steamgames.com/doc/api/ISteamUGC#CreateQueryUserUGCRequest)

This function queries UGC associated with a user. You can use this to list the UGC the user is subscribed to amongst other things.

This will return up to 50 results as declared by `STEAM_UGC_NUM_RESULTS_PER_PAGE`. You can make subsequent calls to this function, increasing the `page` each time to get the next set of results.

> [!NOTE]
>
>  Either `consumer_app_id` or `creator_app_id` must have a valid app ID.

> [!NOTE]
>
>  You must release the handle returned by this function by calling [steam_ugc_release_query_ugc_request](ugc#steam_ugc_release_query_ugc_request) when you are done with it.

To query all the UGC for your app you can use [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request) instead.

<br>

**Syntax:**

> ```gml
> steam_ugc_create_query_user_ugc_request(account_id, list_type, matching_ugc_type, sort_order, creator_app_id, consumer_app_id, page)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The account ID to query UGC for.|
|list_type|[SteamUserUgcList](user#steamuserugclist)|Used to specify the type of list to get.|
|matching_ugc_type|[SteamUgcMatchingUgcType](ugc#steamugcmatchingugctype)|Used to specify the type of UGC queried for.|
|sort_order|[SteamUserUgcListSortOrder](user#steamuserugclistsortorder)|Used to specify the order that the list will be sorted in.|
|creator_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID where the item was created. This may differ if your creation tool is a separate app from the game.|
|consumer_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID of the current game. Do not pass the creation tool's app ID if it is a separate app.|
|page|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The page number of the results to receive. This should start at 1 on the first call.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_delete_item

> **Steamworks Function**: [ISteamUGC::DeleteItem](https://partner.steamgames.com/doc/api/ISteamUGC#DeleteItem)

This function deletes the item without prompting the user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_delete_item(published_file_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to delete.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::DeleteItemResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#DeleteItemResult_t)

Called when a workshop item has been deleted.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcDeleteItemResult](ugc#steamugcdeleteitemresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_download_item

> **Steamworks Function**: [ISteamUGC::DownloadItem](https://partner.steamgames.com/doc/api/ISteamUGC#DownloadItem)

This function downloads or updates a workshop item.

If the return value is `true` then register and wait for the Callback [DownloadItemResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#DownloadItemResult_t) before calling [steam_ugc_get_item_install_info](ugc#steam_ugc_get_item_install_info) or accessing the workshop item on disk.

If the workshop item has an item state of `SteamUgcItemState.NeedsUpdate`, then this function can be called to initiate the update. Do not access the workshop item on disk until the callback `DownloadItemResult_t` is called.

The `DownloadItemResult_t` callback contains the app ID associated with the workshop item. It should be compared against the running app ID as the handler will be called for all item downloads regardless of the running application.

Note that the result is delivered through the callback set with [steam_ugc_set_callback_download_item_result](ugc#steam_ugc_set_callback_download_item_result).

<br>

**Syntax:**

> ```gml
> steam_ugc_download_item(published_file_id, high_priority)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to download.|
|high_priority|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to start the download in high priority, pausing any existing in-progress Steam downloads to immediately begin this workshop item.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_app_dependencies

> **Steamworks Function**: [ISteamUGC::GetAppDependencies](https://partner.steamgames.com/doc/api/ISteamUGC#GetAppDependencies)

This function gets the app dependencies associated with the given published file ID. These are "soft" dependencies that are shown on the web. It is up to the application to determine whether an item can be used or not.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_get_app_dependencies(published_file_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to get app dependencies for.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::GetAppDependenciesResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#GetAppDependenciesResult_t)

Called when getting the app dependencies for an item.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcGetAppDependenciesResult](ugc#steamugcgetappdependenciesresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_item_download_info

> **Steamworks Function**: [ISteamUGC::GetItemDownloadInfo](https://partner.steamgames.com/doc/api/ISteamUGC#GetItemDownloadInfo)

This function gets info about a pending download of a workshop item that has `SteamUgcItemState.NeedsUpdate` set.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_item_download_info(published_file_id)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to get the download info for.|

<br>

**Returns:**

> [SteamUgcItemDownloadInfo](ugc#steamugcitemdownloadinfo)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_item_install_info

> **Steamworks Function**: [ISteamUGC::GetItemInstallInfo](https://partner.steamgames.com/doc/api/ISteamUGC#GetItemInstallInfo)

This function gets info about currently installed content on the disc for workshop items that have `SteamUgcItemState.Installed` set.

Calling this sets the "used" flag on the workshop item for the current player and adds it to their `SteamUserUgcList.UsedOrPlayed` list.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_item_install_info(published_file_id)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to get the install info for.|

<br>

**Returns:**

> [SteamUgcItemInstallInfo](ugc#steamugciteminstallinfo)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_item_state

> **Steamworks Function**: [ISteamUGC::GetItemState](https://partner.steamgames.com/doc/api/ISteamUGC#GetItemState)

This function gets the current state of a workshop item on this client.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_item_state(published_file_id)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to get the state for.|

<br>

**Returns:**

> [SteamUgcItemState](ugc#steamugcitemstate)

The item state. Should be used with the [SteamUgcItemState](ugc#steamugcitemstate) flags to determine the state of the workshop item.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_item_update_progress

> **Steamworks Function**: [ISteamUGC::GetItemUpdateProgress](https://partner.steamgames.com/doc/api/ISteamUGC#GetItemUpdateProgress)

This function gets the progress of an item update.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_item_update_progress(update_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The update handle to get the progress for.|

<br>

**Returns:**

> [SteamUgcItemUpdateProgress](ugc#steamugcitemupdateprogress)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_num_subscribed_items

> **Steamworks Function**: [ISteamUGC::GetNumSubscribedItems](https://partner.steamgames.com/doc/api/ISteamUGC#GetNumSubscribedItems)

This function gets the total number of items the current user is subscribed to for the game or application. By default, this function will exclude locally disabled items.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_num_subscribed_items(include_locally_disabled)
> ```

|Argument|Type|Description|
|----|----|----|
|include_locally_disabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to include locally disabled items in the return value or not. This argument is required: pass `false` to leave them out.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_subscribed_items

> **Steamworks Function**: [ISteamUGC::GetSubscribedItems](https://partner.steamgames.com/doc/api/ISteamUGC#GetSubscribedItems)

This function gets a list of all of the items the current user is subscribed to for the current game, excluding any that have been locally disabled by the user.

By default, the items are returned in the order that the user subscribed to them. Users can change the ordering in the Steam Client, or you can do so via the [steam_ugc_set_subscriptions_load_order](ugc#steam_ugc_set_subscriptions_load_order) call.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_subscribed_items(max_entries, include_locally_disabled)
> ```

|Argument|Type|Description|
|----|----|----|
|max_entries|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of items to return. This typically matches the value returned by [steam_ugc_get_num_subscribed_items](ugc#steam_ugc_get_num_subscribed_items).|
|include_locally_disabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to include locally disabled items in the return value or not. This argument is required: pass `false` to leave them out.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_result

> **Steamworks Function**: [ISteamUGC::GetQueryUGCResult](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCResult)

This function retrieves the details of an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_result(query_handle, index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|

<br>

**Returns:**

> [SteamUgcQueryResult](ugc#steamugcqueryresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_num_tags

> **Steamworks Function**: [ISteamUGC::GetQueryUGCNumTags](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCNumTags)

This function retrieves the number of tags of an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_num_tags(query_handle, index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_tag

> **Steamworks Function**: [ISteamUGC::GetQueryUGCTag](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCTag)

This function retrieves a tag associated with an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

Before calling this you should call [steam_ugc_get_query_ugc_num_tags](ugc#steam_ugc_get_query_ugc_num_tags) to get the number of tags.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_tag(query_handle, index, tag_index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|
|tag_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the tag to get.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_tag_display_name

> **Steamworks Function**: [ISteamUGC::GetQueryUGCTagDisplayName](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCTagDisplayName)

This function retrieves the display name of a tag associated with an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

Before calling this you should call [steam_ugc_get_query_ugc_num_tags](ugc#steam_ugc_get_query_ugc_num_tags) to get the number of tags.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_tag_display_name(query_handle, index, tag_index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|
|tag_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the tag to get the display name of.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_preview_url

> **Steamworks Function**: [ISteamUGC::GetQueryUGCPreviewURL](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCPreviewURL)

This function retrieves the URL to the preview image of an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_preview_url(query_handle, index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_metadata

> **Steamworks Function**: [ISteamUGC::GetQueryUGCMetadata](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCMetadata)

This function retrieves the developer set metadata of an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_metadata(query_handle, index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_children

> **Steamworks Function**: [ISteamUGC::GetQueryUGCChildren](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCChildren)

This function retrieves the ids of any child items of an individual workshop item after receiving a querying UGC call result. These items can either be a part of a collection or some other dependency (see [steam_ugc_add_dependency](ugc#steam_ugc_add_dependency)).

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_children(query_handle, index, max_entries)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|
|max_entries|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of child item ids to return.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_statistic

> **Steamworks Function**: [ISteamUGC::GetQueryUGCStatistic](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCStatistic)

This function retrieves various statistics of an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_statistic(query_handle, index, stat_type)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|
|stat_type|[SteamUgcStatisticType](ugc#steamugcstatistictype)|The statistic to retrieve.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_num_additional_previews

> **Steamworks Function**: [ISteamUGC::GetQueryUGCNumAdditionalPreviews](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCNumAdditionalPreviews)

This function retrieves the number of additional previews of an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

You can then call [steam_ugc_get_query_ugc_additional_preview](ugc#steam_ugc_get_query_ugc_additional_preview) to get the details of each additional preview.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_num_additional_previews(query_handle, index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_additional_preview

> **Steamworks Function**: [ISteamUGC::GetQueryUGCAdditionalPreview](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCAdditionalPreview)

This function retrieves the details of an additional preview associated with an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

Before calling this you should call [steam_ugc_get_query_ugc_num_additional_previews](ugc#steam_ugc_get_query_ugc_num_additional_previews) to get number of additional previews.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_additional_preview(query_handle, index, preview_index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|
|preview_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the additional preview to get the details of.|

<br>

**Returns:**

> [SteamUgcAdditionalPreview](ugc#steamugcadditionalpreview)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_supported_game_version_data

> **Steamworks Function**: [ISteamUGC::GetSupportedGameVersionData](https://partner.steamgames.com/doc/api/ISteamUGC#GetSupportedGameVersionData)

This function retrieves what Steam (beta) branches this item version is valid for. If the minimum branch is an empty string, then it is valid for all versions up to the maximum branch. If the maximum branch is an empty string, then the this item version is valid for every branch published after the minimum branch. If both strings are empty, then this item version is valid for all Steam branches. The version that is downloaded by the Steam client is dictated by what versions are valid for the item and what Steam (beta) branch the user has opted into.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_supported_game_version_data(query_handle, index, version_index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item.|
|version_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item version.|

<br>

**Returns:**

> [SteamUgcSupportedGameVersionData](ugc#steamugcsupportedgameversiondata)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_num_key_value_tags

> **Steamworks Function**: [ISteamUGC::GetQueryUGCNumKeyValueTags](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCNumKeyValueTags)

This function retrieves the number of key-value tags of an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_num_key_value_tags(query_handle, index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_key_value_tag

> **Steamworks Function**: [ISteamUGC::GetQueryUGCKeyValueTag](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCKeyValueTag)

This function retrieves the details of a key-value tag associated with an individual workshop item after receiving a querying UGC call result.

You should call this in a loop to get the details of all the workshop items returned.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

Before calling this you should call [steam_ugc_get_query_ugc_num_key_value_tags](ugc#steam_ugc_get_query_ugc_num_key_value_tags) to get number of tags.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_key_value_tag(query_handle, index, key_value_tag_index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|
|key_value_tag_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the tag to get the details of.|

<br>

**Returns:**

> [SteamUgcKeyValueTag](ugc#steamugckeyvaluetag)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_query_ugc_content_descriptors

> **Steamworks Function**: [ISteamUGC::GetQueryUGCContentDescriptors](https://partner.steamgames.com/doc/api/ISteamUGC#GetQueryUGCContentDescriptors)

This function retrieves an array of [SteamUgcContentDescriptorId](ugc#steamugccontentdescriptorid) set on the item.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_query_ugc_content_descriptors(query_handle, index, max_descriptors)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to get the results from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get the details of.|
|max_descriptors|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of content descriptors to return.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamUgcContentDescriptorId](ugc#steamugccontentdescriptorid)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_remove_app_dependency

> **Steamworks Function**: [ISteamUGC::RemoveAppDependency](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveAppDependency)

This function removes the dependency between the given item and the app ID. This list of dependencies can be retrieved by calling [steam_ugc_get_app_dependencies](ugc#steam_ugc_get_app_dependencies).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_remove_app_dependency(published_file_id, app_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to remove the dependency from.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app or DLC to remove as a dependency.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::RemoveAppDependencyResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveAppDependencyResult_t)

Triggered upon completion.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcRemoveAppDependencyResult](ugc#steamugcremoveappdependencyresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_remove_dependency

> **Steamworks Function**: [ISteamUGC::RemoveDependency](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveDependency)

This function removes a workshop item as a dependency from the specified item.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_remove_dependency(parent_published_file_id, child_published_file_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|parent_published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to remove a dependency from.|
|child_published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The dependency to remove from the parent.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::RemoveUGCDependencyResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveUGCDependencyResult_t)

Triggered upon completion.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcRemoveUGCDependencyResult](ugc#steamugcremoveugcdependencyresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_remove_item_from_favorites

> **Steamworks Function**: [ISteamUGC::RemoveItemFromFavorites](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveItemFromFavorites)

This function removes a workshop item from the user's favourites list.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_remove_item_from_favorites(app_id, published_file_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID that this item belongs to.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to remove from the user's favourites list.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::UserFavoriteItemsListChanged_t](https://partner.steamgames.com/doc/api/ISteamUGC#UserFavoriteItemsListChanged_t)

Called when an item is added to or removed from the user's list of favourite workshop items.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcFavoriteItemsListChanged](ugc#steamugcfavoriteitemslistchanged)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_remove_all_item_key_value_tags

> **Steamworks Function**: [ISteamUGC::RemoveAllItemKeyValueTags](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveAllItemKeyValueTags)

This function removes all existing key-value tags from an item.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_remove_all_item_key_value_tags(update_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item update handle to customise.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_remove_item_key_value_tags

> **Steamworks Function**: [ISteamUGC::RemoveItemKeyValueTags](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveItemKeyValueTags)

This function removes an existing key-value tag from an item.

You can only call this up to 100 times per item update. If you need to remove more tags than that you'll need to make subsequent item updates.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_remove_item_key_value_tags(update_handle, key)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item update handle to customise.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to remove from the item.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_remove_item_preview

> **Steamworks Function**: [ISteamUGC::RemoveItemPreview](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveItemPreview)

This function removes an existing preview from an item.

<br>

**Syntax:**

> ```gml
> steam_ugc_remove_item_preview(update_handle, index)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item update handle to customise.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the preview to remove from the item.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_add_content_descriptor

> **Steamworks Function**: [ISteamUGC::AddContentDescriptor](https://partner.steamgames.com/doc/api/ISteamUGC#AddContentDescriptor)

This function sets the given [SteamUgcContentDescriptorId](ugc#steamugccontentdescriptorid) on the item.

<br>

**Syntax:**

> ```gml
> steam_ugc_add_content_descriptor(update_handle, descriptor_id)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item update handle to customise.|
|descriptor_id|[SteamUgcContentDescriptorId](ugc#steamugccontentdescriptorid)|The content descriptor to set on the item.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_remove_content_descriptor

> **Steamworks Function**: [ISteamUGC::RemoveContentDescriptor](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveContentDescriptor)

This function removes the given [SteamUgcContentDescriptorId](ugc#steamugccontentdescriptorid) from the item.

<br>

**Syntax:**

> ```gml
> steam_ugc_remove_content_descriptor(update_handle, descriptor_id)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item update handle to customise.|
|descriptor_id|[SteamUgcContentDescriptorId](ugc#steamugccontentdescriptorid)|The content descriptor to remove from the item.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_required_game_versions

> **Steamworks Function**: [ISteamUGC::SetRequiredGameVersions](https://partner.steamgames.com/doc/api/ISteamUGC#SetRequiredGameVersions)

This function sets what Steam (beta) branches this item is valid for. An empty string for either `game_branch_min` or `game_branch_max` means that it will match any version on that end of the range. This will only be applied if the actual content has been changed. Users will download the version of the item that is valid for the Steam (beta) branch they have opted into.

<br>

**Syntax:**

> ```gml
> steam_ugc_set_required_game_versions(update_handle, game_branch_min, game_branch_max)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item update handle to customise.|
|game_branch_min|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the minimum Steam branch this item is valid for.|
|game_branch_max|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the maximum Steam branch this item is valid for.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_send_query_ugc_request

> **Steamworks Function**: [ISteamUGC::SendQueryUGCRequest](https://partner.steamgames.com/doc/api/ISteamUGC#SendQueryUGCRequest)

This function sends a UGC query to Steam.

This must be called with a handle obtained from [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request), [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request), or [steam_ugc_create_query_ugc_details_request](ugc#steam_ugc_create_query_ugc_details_request) to actually send the request to Steam. Before calling this you should use one more of the following functions to customise your query:

[steam_ugc_add_required_tag](ugc#steam_ugc_add_required_tag), [steam_ugc_add_excluded_tag](ugc#steam_ugc_add_excluded_tag), [steam_ugc_set_return_only_ids](ugc#steam_ugc_set_return_only_ids), [steam_ugc_set_return_key_value_tags](ugc#steam_ugc_set_return_key_value_tags), [steam_ugc_set_return_long_description](ugc#steam_ugc_set_return_long_description), [steam_ugc_set_return_metadata](ugc#steam_ugc_set_return_metadata), [steam_ugc_set_return_children](ugc#steam_ugc_set_return_children), [steam_ugc_set_return_additional_previews](ugc#steam_ugc_set_return_additional_previews), [steam_ugc_set_return_total_only](ugc#steam_ugc_set_return_total_only), [steam_ugc_set_language](ugc#steam_ugc_set_language), [steam_ugc_set_allow_cached_response](ugc#steam_ugc_set_allow_cached_response), [steam_ugc_set_cloud_file_name_filter](ugc#steam_ugc_set_cloud_file_name_filter), [steam_ugc_set_match_any_tag](ugc#steam_ugc_set_match_any_tag), [steam_ugc_set_search_text](ugc#steam_ugc_set_search_text), [steam_ugc_set_ranked_by_trend_days](ugc#steam_ugc_set_ranked_by_trend_days), [steam_ugc_add_required_key_value_tag](ugc#steam_ugc_add_required_key_value_tag)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_send_query_ugc_request(query_handle, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query request handle to send.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t)

Called when a UGC query request has completed.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcQueryCompleted](ugc#steamugcquerycompleted)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_release_query_ugc_request

> **Steamworks Function**: [ISteamUGC::ReleaseQueryUGCRequest](https://partner.steamgames.com/doc/api/ISteamUGC#ReleaseQueryUGCRequest)

This function releases a UGC query handle when you are done with it to free up memory.

<br>

**Syntax:**

> ```gml
> steam_ugc_release_query_ugc_request(query_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to release.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_callback_item_installed

> **Steamworks Function**: N / A

This function sets the function to be called when a workshop item has been installed or updated.

> [!NOTE]
>
>  This callback goes out to all running applications, ensure that the app ID associated with the item matches what you expect.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_callback_item_installed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a workshop item is installed.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::ItemInstalled_t](https://partner.steamgames.com/doc/api/ISteamUGC#ItemInstalled_t)

Called when a workshop item has been installed or updated.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcItemInstalled](ugc#steamugciteminstalled)|The details of the installed item.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_clear_callback_item_installed

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_ugc_set_callback_item_installed](ugc#steam_ugc_set_callback_item_installed).

<br>

**Syntax:**

> ```gml
> steam_ugc_clear_callback_item_installed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_callback_download_item_result

> **Steamworks Function**: N / A

This function sets the function to be called when a workshop item download initiated by [steam_ugc_download_item](ugc#steam_ugc_download_item) has finished (successfully or not).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_callback_download_item_result(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a workshop item download completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::DownloadItemResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#DownloadItemResult_t)

Called when a workshop item download started with [steam_ugc_download_item](ugc#steam_ugc_download_item) has finished.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcDownloadItemResult](ugc#steamugcdownloaditemresult)|The details of the download.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_clear_callback_download_item_result

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_ugc_set_callback_download_item_result](ugc#steam_ugc_set_callback_download_item_result).

<br>

**Syntax:**

> ```gml
> steam_ugc_clear_callback_download_item_result()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_allow_cached_response

> **Steamworks Function**: [ISteamUGC::SetAllowCachedResponse](https://partner.steamgames.com/doc/api/ISteamUGC#SetAllowCachedResponse)

This function sets whether results will be returned from the cache for the specific period of time on a pending UGC Query.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_allow_cached_response(query_handle, max_age_seconds)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|max_age_seconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum amount of time that an item can be returned without a cache invalidation.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_cloud_file_name_filter

> **Steamworks Function**: [ISteamUGC::SetCloudFileNameFilter](https://partner.steamgames.com/doc/api/ISteamUGC#SetCloudFileNameFilter)

This function sets to only return items that have a specific filename on a pending UGC Query.

> [!NOTE]
>
>  This can only be used with [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request).

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_cloud_file_name_filter(query_handle, match_cloud_file_name)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|match_cloud_file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filename that returned items must have in order to match the query.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_item_content

> **Steamworks Function**: [ISteamUGC::SetItemContent](https://partner.steamgames.com/doc/api/ISteamUGC#SetItemContent)

This function sets the folder that will be stored as the content for an item.

For efficient upload and download, files should not be merged or compressed into single files (e.g. zip files).

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_item_content(update_handle, content_folder)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|content_folder|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to a local folder containing the content for the item. A relative path is looked for in the game's save area, then in its included files.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_item_description

> **Steamworks Function**: [ISteamUGC::SetItemDescription](https://partner.steamgames.com/doc/api/ISteamUGC#SetItemDescription)

This function sets a new description for an item.

The description must be limited to the length defined by `STEAM_REMOTE_STORAGE_PUBLISHED_DOCUMENT_DESCRIPTION_MAX`.

You can set what language this is for by using [steam_ugc_set_item_update_language](ugc#steam_ugc_set_item_update_language), if no language is set then "english" is assumed.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_item_description(update_handle, description)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new description of the item, with a maximum length of 8000 bytes.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_item_metadata

> **Steamworks Function**: [ISteamUGC::SetItemMetadata](https://partner.steamgames.com/doc/api/ISteamUGC#SetItemMetadata)

This function sets arbitrary metadata for an item. This metadata can be returned from queries without having to download and install the actual content.

The metadata must be limited to the size defined by `STEAM_UGC_DEVELOPER_METADATA_MAX`.

> [!NOTE]
>
>   This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_item_metadata(update_handle, metadata)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|metadata|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The metadata to set for the item, with a maximum length of 5000 bytes.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_item_preview

> **Steamworks Function**: [ISteamUGC::SetItemPreview](https://partner.steamgames.com/doc/api/ISteamUGC#SetItemPreview)

This function sets the primary preview image for the item.

The format should be one that both the web and the application (if necessary) can render. Suggested formats include JPG, PNG and GIF.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_item_preview(update_handle, preview_file)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|preview_file|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to a local preview file (image) to use as the primary preview for the item. A relative path is looked for in the game's save area, then in its included files.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_item_tags

> **Steamworks Function**: [ISteamUGC::SetItemTags](https://partner.steamgames.com/doc/api/ISteamUGC#SetItemTags)

This function sets arbitrary developer specified tags on an item.

Each tag must be limited to 255 characters. Tag names can only include printable characters, excluding ','. For reference on what characters are allowed, refer to http://en.cppreference.com/w/c/string/byte/isprint.

<br>

**Syntax:**

> ```gml
> steam_ugc_set_item_tags(update_handle, tags_csv)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|tags_csv|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of strings holding the tags to set on the item.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_item_title

> **Steamworks Function**: [ISteamUGC::SetItemTitle](https://partner.steamgames.com/doc/api/ISteamUGC#SetItemTitle)

This function sets a new title for an item.

The title must be limited to the size defined by `STEAM_REMOTE_STORAGE_PUBLISHED_DOCUMENT_TITLE_MAX`.

You can set what language this is for by using [steam_ugc_set_item_update_language](ugc#steam_ugc_set_item_update_language), if no language is set then "english" is assumed.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_item_title(update_handle, title)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new title of the item, with a maximum length of 128 bytes.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_item_update_language

> **Steamworks Function**: [ISteamUGC::SetItemUpdateLanguage](https://partner.steamgames.com/doc/api/ISteamUGC#SetItemUpdateLanguage)

This function sets the language of the title and description that will be set in this item update.

This must be in the format of the [API language code](https://partner.steamgames.com/doc/store/localization#supported_languages).

If this is not set then "english" is assumed.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_item_update_language(update_handle, language)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|language|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The language to set, as a Steam supported [API language code](https://partner.steamgames.com/doc/store/localization/languages).|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_user_content_descriptor_preferences

> **Steamworks Function**: [ISteamUGC::GetUserContentDescriptorPreferences](https://partner.steamgames.com/doc/api/ISteamUGC#GetUserContentDescriptorPreferences)

This function retrieves an array of [SteamUgcContentDescriptorId](ugc#steamugccontentdescriptorid) the local user has excluded from search/download.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_user_content_descriptor_preferences(max_descriptors)
> ```

|Argument|Type|Description|
|----|----|----|
|max_descriptors|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of content descriptors to return.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamUgcContentDescriptorId](ugc#steamugccontentdescriptorid)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_items_disabled_locally

> **Steamworks Function**: [ISteamUGC::SetItemsDisabledLocally](https://partner.steamgames.com/doc/api/ISteamUGC#SetItemsDisabledLocally)

This function sets whether the items should be disabled locally or not. This means that it will not be returned in [steam_ugc_get_num_subscribed_items](ugc#steam_ugc_get_num_subscribed_items) and [steam_ugc_get_subscribed_items](ugc#steam_ugc_get_subscribed_items) by default.

<br>

**Syntax:**

> ```gml
> steam_ugc_set_items_disabled_locally(published_file_ids, disabled_locally)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array of the unique IDs of the published items to set the disabled state for.|
|disabled_locally|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the items should be disabled locally (`true`) or enabled (`false`).|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_item_visibility

> **Steamworks Function**: [ISteamUGC::SetItemVisibility](https://partner.steamgames.com/doc/api/ISteamUGC#SetItemVisibility)

This function sets the visibility of an item.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_item_visibility(update_handle, visibility)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|visibility|[SteamRemoteStoragePublishedFileVisibility](remote_storage#steamremotestoragepublishedfilevisibility)|The desired visibility to set for the item.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_language

> **Steamworks Function**: [ISteamUGC::SetLanguage](https://partner.steamgames.com/doc/api/ISteamUGC#SetLanguage)

This function sets the language to return the title and description in for the items on a pending UGC Query.

This must be in the format of the [API Language code](https://partner.steamgames.com/doc/store/localization#supported_languages).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_language(query_handle, language)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|language|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The language to return the title and description in, as a Steam supported [API language code](https://partner.steamgames.com/doc/store/localization/languages).|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_match_any_tag

> **Steamworks Function**: [ISteamUGC::SetMatchAnyTag](https://partner.steamgames.com/doc/api/ISteamUGC#SetMatchAnyTag)

This function sets whether workshop items will be returned if they have one or more matching tags, or if all tags need to match on a pending UGC Query.

> [!NOTE]
>
>  This can only be used with [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_match_any_tag(query_handle, match_any_tag)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|match_any_tag|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, items must have at least one of the required tags to match; if `false`, items must have all of the required tags.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_ranked_by_trend_days

> **Steamworks Function**: [ISteamUGC::SetRankedByTrendDays](https://partner.steamgames.com/doc/api/ISteamUGC#SetRankedByTrendDays)

This function sets whether the order of the results will be updated based on the rank of items over a number of days on a pending UGC Query.

> [!NOTE]
>
>  This can only be used with [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_ranked_by_trend_days(query_handle, days)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|days|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of days to rank items over, used with the `SteamUgcQuery.RankedByTrend` query type.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_return_additional_previews

> **Steamworks Function**: [ISteamUGC::SetReturnAdditionalPreviews](https://partner.steamgames.com/doc/api/ISteamUGC#SetReturnAdditionalPreviews)

This function sets whether to return any additional images/videos attached to the items on a pending UGC Query.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_return_additional_previews(query_handle, return_additional_previews)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|return_additional_previews|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to return any additional previews (images and videos) for the items in the query results.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_return_children

> **Steamworks Function**: [ISteamUGC::SetReturnChildren](https://partner.steamgames.com/doc/api/ISteamUGC#SetReturnChildren)

This function sets whether to return the IDs of the child items of the item on a pending UGC Query.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_return_children(query_handle, return_children)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|return_children|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to return the IDs of the child items of each item in the query results.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_return_key_value_tags

> **Steamworks Function**: [ISteamUGC::SetReturnKeyValueTags](https://partner.steamgames.com/doc/api/ISteamUGC#SetReturnKeyValueTags)

This function sets whether to return any key-value tags for the items on a pending UGC Query.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_return_key_value_tags(query_handle, return_key_value_tags)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|return_key_value_tags|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to return any key-value tags for the items in the query results.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_return_long_description

> **Steamworks Function**: [ISteamUGC::SetReturnLongDescription](https://partner.steamgames.com/doc/api/ISteamUGC#SetReturnLongDescription)

This function sets whether to return the full description for the items on a pending UGC Query.

If you don't set this then you only receive the summary which is the description truncated at 255 bytes.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_return_long_description(query_handle, return_long_description)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|return_long_description|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to return the full description for the items in the query results.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_return_metadata

> **Steamworks Function**: [ISteamUGC::SetReturnMetadata](https://partner.steamgames.com/doc/api/ISteamUGC#SetReturnMetadata)

This function sets whether to return the developer-specified metadata for the items on a pending UGC Query.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_return_metadata(query_handle, return_metadata)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|return_metadata|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to return the developer-specified metadata for the items in the query results.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_return_only_ids

> **Steamworks Function**: [ISteamUGC::SetReturnOnlyIDs](https://partner.steamgames.com/doc/api/ISteamUGC#SetReturnOnlyIDs)

This function sets whether to only return IDs instead of all the details on a pending UGC Query.

This is useful for when you don't need all the information (e.g. you just want to get the IDs of the items a user has in their favourites list.)

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_return_only_ids(query_handle, return_only_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|return_only_ids|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to only return the IDs of the items, omitting all other details, in the query results.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_return_playtime_stats

> **Steamworks Function**: [ISteamUGC::SetReturnPlaytimeStats](https://partner.steamgames.com/doc/api/ISteamUGC#SetReturnPlaytimeStats)

This function sets whether to return the playtime stats on a pending UGC Query.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_return_playtime_stats(query_handle, days)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|days|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of days worth of playtime stats to return for the items in the query results.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_return_total_only

> **Steamworks Function**: [ISteamUGC::SetReturnTotalOnly](https://partner.steamgames.com/doc/api/ISteamUGC#SetReturnTotalOnly)

This function sets whether to only return the total number of matching items on a pending UGC Query.

The actual items will not be returned when [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) is called.

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_return_total_only(query_handle, return_total_only)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|return_total_only|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to only return the total number of matching items, without returning any item details.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_search_text

> **Steamworks Function**: [ISteamUGC::SetSearchText](https://partner.steamgames.com/doc/api/ISteamUGC#SetSearchText)

This function sets a string that items need to match in either the title or the description on a pending UGC Query.

> [!NOTE]
>
>  This can only be used with [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).

> [!NOTE]
>
>  This must be set before you send a UGC Query handle using [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_search_text(query_handle, search_text)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to customise, as returned by [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|search_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The text that items must match in either their title or description to be returned.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_subscriptions_load_order

> **Steamworks Function**: [ISteamUGC::SetSubscriptionsLoadOrder](https://partner.steamgames.com/doc/api/ISteamUGC#SetSubscriptionsLoadOrder)

This function sets the local load order for these items. If there are any items not in the given list, they will sort by the time subscribed.

<br>

**Syntax:**

> ```gml
> steam_ugc_set_subscriptions_load_order(published_file_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array of the unique IDs of the subscribed items, in the desired load order.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_user_item_vote

> **Steamworks Function**: [ISteamUGC::SetUserItemVote](https://partner.steamgames.com/doc/api/ISteamUGC#SetUserItemVote)

This function allows the user to rate a workshop item up or down.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_user_item_vote(published_file_id, vote_up, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique ID of the workshop item to vote on.|
|vote_up|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to vote the item up (`true`) or down (`false`).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::SetUserItemVoteResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#SetUserItemVoteResult_t)

Called when the user has voted on a workshop item.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcSetUserItemVoteResult](ugc#steamugcsetuseritemvoteresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_user_item_vote

> **Steamworks Function**: [ISteamUGC::GetUserItemVote](https://partner.steamgames.com/doc/api/ISteamUGC#GetUserItemVote)

This function gets the user's vote status on a workshop item.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_get_user_item_vote(published_file_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique ID of the workshop item to get the user's vote status for.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::GetUserItemVoteResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#GetUserItemVoteResult_t)

Called when the user's current vote on a workshop item has been retrieved.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcGetUserItemVoteResult](ugc#steamugcgetuseritemvoteresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_start_item_update

> **Steamworks Function**: [ISteamUGC::StartItemUpdate](https://partner.steamgames.com/doc/api/ISteamUGC#StartItemUpdate)

This function starts the item update process.

This gets you a handle that you can use to modify the item before finally sending off the update to the server with [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_start_item_update(consumer_app_id, published_file_id)
> ```

|Argument|Type|Description|
|----|----|----|
|consumer_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID that will consume this item.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique ID of the workshop item to update.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A handle that you can use with future calls to modify the item before finally sending the update.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_start_playtime_tracking

> **Steamworks Function**: [ISteamUGC::StartPlaytimeTracking](https://partner.steamgames.com/doc/api/ISteamUGC#StartPlaytimeTracking)

This function starts tracking playtime on a set of workshop items.

When your app shuts down, playtime tracking will automatically stop.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_start_playtime_tracking(published_file_ids, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array of the unique IDs of the workshop items to start tracking playtime for.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::StartPlaytimeTrackingResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#StartPlaytimeTrackingResult_t)

Called when workshop item playtime tracking has started.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcStartPlaytimeTrackingResult](ugc#steamugcstartplaytimetrackingresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_stop_playtime_tracking

> **Steamworks Function**: [ISteamUGC::StopPlaytimeTracking](https://partner.steamgames.com/doc/api/ISteamUGC#StopPlaytimeTracking)

This function stops tracking playtime on a set of workshop items. This will increment the number of "playtime" sessions for those items by one.

When your app shuts down, playtime tracking will automatically stop.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_stop_playtime_tracking(published_file_ids, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array of the unique IDs of the workshop items to stop tracking playtime for.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::StopPlaytimeTrackingResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#StopPlaytimeTrackingResult_t)

Called when workshop item playtime tracking has stopped.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcStopPlaytimeTrackingResult](ugc#steamugcstopplaytimetrackingresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_stop_playtime_tracking_for_all_items

> **Steamworks Function**: [ISteamUGC::StopPlaytimeTrackingForAllItems](https://partner.steamgames.com/doc/api/ISteamUGC#StopPlaytimeTrackingForAllItems)

This function stops tracking playtime of all workshop items.

When your app shuts down, playtime tracking will automatically stop. This will increment the number of "playtime" sessions for those all items that were being tracked by one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_stop_playtime_tracking_for_all_items(callback)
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

> **Steamworks Callback**: [ISteamUGC::StopPlaytimeTrackingResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#StopPlaytimeTrackingResult_t)

Called when workshop item playtime tracking has stopped.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcStopPlaytimeTrackingResult](ugc#steamugcstopplaytimetrackingresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_submit_item_update

> **Steamworks Function**: [ISteamUGC::SubmitItemUpdate](https://partner.steamgames.com/doc/api/ISteamUGC#SubmitItemUpdate)

This function uploads the changes made to an item to the Steam Workshop.

You can track the progress of an item update with [steam_ugc_get_item_update_progress](ugc#steam_ugc_get_item_update_progress).

> [!NOTE]
>
>  Steam only reads the folder set with [steam_ugc_set_item_content](ugc#steam_ugc_set_item_content) and the file set with [steam_ugc_set_item_preview](ugc#steam_ugc_set_item_preview) when the update is submitted. If either can't be found, those functions still return `true`, and the callback's `result` is `SteamApiResult.Fail`. Write the item's files with relative names (GameMaker puts them in the save area) and pass the same relative names.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_submit_item_update(update_handle, change_note, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|change_note|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A change note detailing what was altered in this item update; can be an empty string.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::SubmitItemUpdateResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#SubmitItemUpdateResult_t)

Called when a workshop item update has been submitted and uploaded.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcSubmitItemUpdateResult](ugc#steamugcsubmititemupdateresult)|The result of this operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_subscribe_item

> **Steamworks Function**: [ISteamUGC::SubscribeItem](https://partner.steamgames.com/doc/api/ISteamUGC#SubscribeItem)

This function subscribes to a workshop item. It will be downloaded and installed as soon as possible.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_subscribe_item(published_file_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique ID of the workshop item to subscribe to.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamRemoteStorage::RemoteStorageSubscribePublishedFileResult_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageSubscribePublishedFileResult_t)

Called when the user has subscribed to a piece of UGC.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcSubscribeItemResult](ugc#steamugcsubscribeitemresult)|The result of this operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_suspend_downloads

> **Steamworks Function**: [ISteamUGC::SuspendDownloads](https://partner.steamgames.com/doc/api/ISteamUGC#SuspendDownloads)

This function suspends and resumes all workshop downloads.

If you call this with `suspend` set to `true` then downloads will be suspended until you resume them by setting `suspend` to `false` or when the game ends.

<br>

**Syntax:**

> ```gml
> steam_ugc_suspend_downloads(suspend)
> ```

|Argument|Type|Description|
|----|----|----|
|suspend|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to suspend (`true`) or resume (`false`) all workshop downloads.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_unsubscribe_item

> **Steamworks Function**: [ISteamUGC::UnsubscribeItem](https://partner.steamgames.com/doc/api/ISteamUGC#UnsubscribeItem)

This function unsubscribes from a workshop item. This will result in the item being removed after the game quits.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_unsubscribe_item(published_file_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique ID of the workshop item to unsubscribe from.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamRemoteStorage::RemoteStorageUnsubscribePublishedFileResult_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageUnsubscribePublishedFileResult_t)

Called when the user has unsubscribed from a piece of UGC.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcUnsubscribeItemResult](ugc#steamugcunsubscribeitemresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_set_callback_user_subscribed_items_list_changed

> **Steamworks Function**: N / A

This function sets the function to be called when the user has added or removed an item to/from their subscriptions for the returned app ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_set_callback_user_subscribed_items_list_changed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the user's list of subscribed items changes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUGC::UserSubscribedItemsListChanged_t](https://partner.steamgames.com/doc/api/ISteamUGC#UserSubscribedItemsListChanged_t)

Called when the user adds an item to, or removes an item from, their subscriptions.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcUserSubscribedItemsListChanged](ugc#steamugcusersubscribeditemslistchanged)|The app ID whose subscriptions changed.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_clear_callback_user_subscribed_items_list_changed

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_ugc_set_callback_user_subscribed_items_list_changed](ugc#steam_ugc_set_callback_user_subscribed_items_list_changed).

<br>

**Syntax:**

> ```gml
> steam_ugc_clear_callback_user_subscribed_items_list_changed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_update_item_preview_file

> **Steamworks Function**: [ISteamUGC::UpdateItemPreviewFile](https://partner.steamgames.com/doc/api/ISteamUGC#UpdateItemPreviewFile)

This function updates an existing additional preview file for the item.

If the preview type is an image then the format should be one that both the web and the application (if necessary) can render, and must be under 1MB. Suggested formats include JPG, PNG and GIF.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_update_item_preview_file(update_handle, index, preview_file)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The (zero-based) index of the preview file to update.|
|preview_file|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the local image file that will replace the existing preview. A relative path is looked for in the game's save area, then in its included files.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_update_item_preview_video

> **Steamworks Function**: [ISteamUGC::UpdateItemPreviewVideo](https://partner.steamgames.com/doc/api/ISteamUGC#UpdateItemPreviewVideo)

This function updates an additional video preview from YouTube for the item.

> [!NOTE]
>
>  This must be set before you submit the UGC update handle using [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update).

<br>

**Syntax:**

> ```gml
> steam_ugc_update_item_preview_video(update_handle, index, video_id)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item update handle, as returned by [steam_ugc_start_item_update](ugc#steam_ugc_start_item_update).|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The (zero-based) index of the preview video to update.|
|video_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the YouTube video that will replace the existing preview video.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_show_workshop_eula

> **Steamworks Function**: [ISteamUGC::ShowWorkshopEULA](https://partner.steamgames.com/doc/api/ISteamUGC#ShowWorkshopEULA)

This function shows the app's latest Workshop EULA to the user in an overlay window, where they can accept it or not.

<br>

**Syntax:**

> ```gml
> steam_ugc_show_workshop_eula()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_workshop_eula_status

> **Steamworks Function**: [ISteamUGC::GetWorkshopEULAStatus](https://partner.steamgames.com/doc/api/ISteamUGC#GetWorkshopEULAStatus)

This function asynchronously retrieves data about whether the user accepted the Workshop EULA for the current app.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_ugc_get_workshop_eula_status(callback)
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

> **Steamworks Callback**: [ISteamUGC::WorkshopEULAStatus_t](https://partner.steamgames.com/doc/api/ISteamUGC#WorkshopEULAStatus_t)

Triggered upon completion of the request.

|Key|Type|Description|
|----|----|----|
|result|[SteamUgcWorkshopEULAStatusResult](ugc#steamugcworkshopeulastatusresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_ugc_get_num_supported_game_versions

> **Steamworks Function**: [ISteamUGC::GetNumSupportedGameVersions](https://partner.steamgames.com/doc/api/ISteamUGC#GetNumSupportedGameVersions)

This function returns the number of supported game versions; items can have multiple versions, whose support can be valid for a range of Steam beta branches.

> [!NOTE]
>
>  This must only be called with the handle obtained from a successful [SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t) call result.

<br>

**Syntax:**

> ```gml
> steam_ugc_get_num_supported_game_versions(query_handle, index)
> ```

|Argument|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UGC query handle to query, as returned by [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The (zero-based) index of the item within the query results to get the number of supported game versions for.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcMatchingUgcType

> **Steamworks Enum**: [ISteamUGC::EUGCMatchingUGCType](https://partner.steamgames.com/doc/api/ISteamUGC#EUGCMatchingUGCType)

This enum specifies the types of UGC to obtain from a call to [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) or [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request).

These constants are referenced by the following functions:

* [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request)
* [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request)

<br>

|Member|Description|
|----|----|
|`Items`|Both Microtransaction items and Ready-to-use items.|
|`Items_Mtx`|Microtransaction items. (See: [Curated Workshop](https://partner.steamgames.com/doc/features/workshop#curated_workshop))|
|`Items_ReadyToUse`|Regular in game items that players have uploaded. (See: [Ready-To-Use Workshop](https://partner.steamgames.com/doc/features/workshop#ready-to-use_workshop))|
|`Collections`|Shared collections of UGC.|
|`Artwork`|Artwork which has been shared.|
|`Videos`|Videos which have been shared.|
|`Screenshots`|Screenshots which have been shared.|
|`AllGuides`|Both web guides and integrated guides.|
|`WebGuides`|Guides that are only available on the Steam Community.|
|`IntegratedGuides`|Guides that you can use within your game. (Like Dota 2's in game character guides.)|
|`UsableInGame`|Ready-to-use items and integrated guides.|
|`ControllerBindings`|Controller Bindings which have been shared.|
|`GameManagedItems`|Game managed items (Not managed by users.)|
|`All`|Return everything.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcQuery

> **Steamworks Enum**: [ISteamUGC::EUGCQuery](https://partner.steamgames.com/doc/api/ISteamUGC#EUGCQuery)

This enum is used with [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request) to specify the sorting and filtering for queries across all available UGC.

These constants are referenced by the following functions:

* [steam_ugc_create_query_all_ugc_request](ugc#steam_ugc_create_query_all_ugc_request)

<br>

|Member|Description|
|----|----|
|`RankedByVote`|Sort by vote popularity all-time.|
|`RankedByPublicationDate`|Sort by publication date descending.|
|`AcceptedForGameRankedByAcceptanceDate`|Sort by date accepted (for mtx items).|
|`RankedByTrend`|Sort by vote popularity within the given "trend" period (set in [steam_ugc_set_ranked_by_trend_days](ugc#steam_ugc_set_ranked_by_trend_days))|
|`FavoritedByFriendsRankedByPublicationDate`|Filter to items the user's friends have favorited, sorted by publication date descending.|
|`CreatedByFriendsRankedByPublicationDate`|Filter to items created by friends, sorted by publication date descending.|
|`RankedByNumTimesReported`|Sort by report weight descending.|
|`CreatedByFollowedUsersRankedByPublicationDate`|Filter to items created by users that the current user has followed, sorted by publication date descending.|
|`NotYetRated`|Filtered to the user's voting queue.|
|`RankedByTotalVotesAsc`|Sort by total # of votes ascending (used internally for building the user's voting queue)|
|`RankedByVotesUp`|Sort by number of votes up descending. Will use the "trend" period if specified (set in [steam_ugc_set_ranked_by_trend_days](ugc#steam_ugc_set_ranked_by_trend_days))|
|`RankedByTextSearch`|Sort by keyword text search relevancy.|
|`RankedByTotalUniqueSubscriptions`|Sort by lifetime total unique # of subscribers descending.|
|`RankedByPlaytimeTrend`|Sort by total playtime in the "trend" period descending (set with [steam_ugc_set_ranked_by_trend_days](ugc#steam_ugc_set_ranked_by_trend_days))|
|`RankedByTotalPlaytime`|Sort by total lifetime playtime descending.|
|`RankedByAveragePlaytimeTrend`|Sort by average playtime in the "trend" period descending (set in [steam_ugc_set_ranked_by_trend_days](ugc#steam_ugc_set_ranked_by_trend_days))|
|`RankedByLifetimeAveragePlaytime`|Soft by lifetime average playtime descending.|
|`RankedByPlaytimeSessionsTrend`|Sort by number of play sessions in the "trend" period descending (set in [steam_ugc_set_ranked_by_trend_days](ugc#steam_ugc_set_ranked_by_trend_days))|
|`RankedByLifetimePlaytimeSessions`|Sort by number of lifetime play sessions descending.|
|`RankedByLastUpdatedDate`|Sort by last updated time.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcItemPreviewType

> **Steamworks Enum**: [ISteamUGC::EItemPreviewType](https://partner.steamgames.com/doc/api/ISteamUGC#EItemPreviewType)

This enum holds the flags that specify the type of preview an item has. Set with [steam_ugc_add_item_preview_file](ugc#steam_ugc_add_item_preview_file), and received with [steam_ugc_get_query_ugc_additional_preview](ugc#steam_ugc_get_query_ugc_additional_preview).

These constants are referenced by the following functions:

* [steam_ugc_add_item_preview_file](ugc#steam_ugc_add_item_preview_file)

These constants are referenced by the following structs:

* [SteamUgcAdditionalPreview](ugc#steamugcadditionalpreview)

<br>

|Member|Description|
|----|----|
|`Image`|Standard web viewable image file. Supported types: PNG, JPG, and GIF.|
|`YouTubeVideo`|YouTube video ID. (e.g. "jHgZh4GV9G0")|
|`Sketchfab`|Sketchfab model ID.|
|`EnvironmentMap_HorizontalCross`|Standard image file containing a map of an environment in a horizontal cross layout. Supported types: PNG, JPG, and GIF.|
|`EnvironmentMap_LatLong`|Standard image file containing a map of an environment in a LatLong layout. Supported types: PNG, JPG, and GIF. Not currently used in web views.|
|`Clip`|Clip ID is stored.|
|`ReservedMax`|Reserved. You can specify your own types above this value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcContentDescriptorId

> **Steamworks Enum**: [ISteamUGC::EUGCContentDescriptorID](https://partner.steamgames.com/doc/api/ISteamUGC#EUGCContentDescriptorID)

This enum holds the filters that define what user-generated content users want to see under the *Mature Content Filtering* section in their preferences.

These constants are referenced by the following functions:

* [steam_ugc_get_query_ugc_content_descriptors](ugc#steam_ugc_get_query_ugc_content_descriptors)
* [steam_ugc_add_content_descriptor](ugc#steam_ugc_add_content_descriptor)
* [steam_ugc_remove_content_descriptor](ugc#steam_ugc_remove_content_descriptor)
* [steam_ugc_get_user_content_descriptor_preferences](ugc#steam_ugc_get_user_content_descriptor_preferences)

<br>

|Member|Description|
|----|----|
|`NudityOrSexualContent`|Some Nudity or Sexual Content: Contains content that has some nudity or sexual themes, but not as the primary focus.|
|`FrequentViolenceOrGore`|Frequent Violence or Gore: Contains content that features extreme violence or gore.|
|`AdultOnlySexualContent`|Adult Only Sexual Content: Contains content that is sexually explicit or graphic and is intended for adults only. Users must affirm that they are at least eighteen years old before they can view content with this content descriptor.|
|`GratuitousSexualContent`|Frequent Nudity or Sexual Content: Contains content that primarily features nudity or sexual themes. Users must affirm that they are at least eighteen years old before they can view content with this content descriptor.|
|`AnyMatureContent`|General Mature Content: Contains mature topics that may not be appropriate for all audiences.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcItemState

> **Steamworks Enum**: [ISteamUGC::EItemState](https://partner.steamgames.com/doc/api/ISteamUGC#EItemState)

This enum specifies an item's state. These are flags that can be combined. Returned by [steam_ugc_get_item_state](ugc#steam_ugc_get_item_state).

These constants are referenced by the following functions:

* [steam_ugc_get_item_state](ugc#steam_ugc_get_item_state)

<br>

|Member|Description|
|----|----|
|`None`|The item is not tracked on client.|
|`Subscribed`|The current user is subscribed to this item. Not just cached.|
|`LegacyItem`|The item was created with the old workshop functions in [Remote Storage](remote_storage).|
|`Installed`|Item is installed and usable (but may be out of date).|
|`NeedsUpdate`|The item needs an update. Either because it's not installed yet or creator updated the content.|
|`Downloading`|The item update is currently downloading.|
|`DownloadPending`|[steam_ugc_download_item](ugc#steam_ugc_download_item) was called for this item, the content isn't available until [SteamUgcDownloadItemResult](ugc#steamugcdownloaditemresult) is fired.|
|`DisabledLocally`|The item is disabled locally.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcItemUpdateStatus

> **Steamworks Enum**: [ISteamUGC::EItemUpdateStatus](https://partner.steamgames.com/doc/api/ISteamUGC#EItemUpdateStatus)

This enum specifies the status of a [`UGCUpdateHandle_t`](https://partner.steamgames.com/doc/api/ISteamUGC#UGCUpdateHandle_t) after a call to [steam_ugc_get_item_update_progress](ugc#steam_ugc_get_item_update_progress), returned by [steam_ugc_get_item_update_progress](ugc#steam_ugc_get_item_update_progress).

These constants are referenced by the following structs:

* [SteamUgcItemUpdateProgress](ugc#steamugcitemupdateprogress)

<br>

|Member|Description|
|----|----|
|`Invalid`|The item update handle was invalid, the job might be finished, a [SteamUgcSubmitItemUpdateResult](ugc#steamugcsubmititemupdateresult) call result should have been returned for it.|
|`PreparingConfig`|The item update is processing configuration data.|
|`PreparingContent`|The item update is reading and processing content files.|
|`UploadingContent`|The item update is uploading content changes to Steam.|
|`UploadingPreviewFile`|The item update is uploading new preview file image.|
|`CommittingChanges`|The item update is committing all changes.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcStatisticType

> **Steamworks Enum**: [ISteamUGC::EItemStatistic](https://partner.steamgames.com/doc/api/ISteamUGC#EItemStatistic)

This enum is used to retrieve item statistics with [steam_ugc_get_query_ugc_statistic](ugc#steam_ugc_get_query_ugc_statistic).

These constants are referenced by the following functions:

* [steam_ugc_get_query_ugc_statistic](ugc#steam_ugc_get_query_ugc_statistic)

<br>

|Member|Description|
|----|----|
|`NumSubscriptions`|Gets the number of subscriptions.|
|`NumFavorites`|Gets the number of favourites.|
|`NumFollowers`|Gets the number of followers.|
|`NumUniqueSubscriptions`|Gets the number of unique subscriptions.|
|`NumUniqueFavorites`|Gets the number of unique favourites.|
|`NumUniqueFollowers`|Gets the number of unique followers.|
|`NumUniqueWebsiteViews`|Gets the number of unique views the item has on its Steam Workshop page.|
|`ReportScore`|Gets the number of times the item has been reported.|
|`NumSecondsPlayed`|Gets the total number of seconds this item has been used across all players.|
|`NumPlaytimeSessions`|Gets the total number of play sessions this item has been used in.|
|`NumComments`|Gets the number of comments on the items that steam has on its Steam Workshop page.|
|`NumSecondsPlayedDuringTimePeriod`|Gets the number of seconds this item has been used over the given time period.|
|`NumPlaytimeSessionsDuringTimePeriod`|Gets the number of sessions this item has been used in over the given time period.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcItemDownloadInfo

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_ugc_get_item_download_info](ugc#steam_ugc_get_item_download_info).

This struct is referenced by the following functions:

* [steam_ugc_get_item_download_info](ugc#steam_ugc_get_item_download_info)

<br>

|Member|Type|Description|
|----|----|----|
|bytes_downloaded|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the current bytes downloaded.|
|bytes_total|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total bytes. This is only valid after the download has started.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcItemInstallInfo

> **Steamworks Struct**: N / A

This struct hold information returned by [steam_ugc_get_item_install_info](ugc#steam_ugc_get_item_install_info).

This struct is referenced by the following functions:

* [steam_ugc_get_item_install_info](ugc#steam_ugc_get_item_install_info)

<br>

|Member|Type|Description|
|----|----|----|
|size_on_disk|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the workshop item in bytes.|
|folder|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute path to the folder containing the content by copying it.|
|timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time when the workshop item was last updated.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcItemUpdateProgress

> **Steamworks Struct**: N / A

This struct holds the result of [steam_ugc_get_item_update_progress](ugc#steam_ugc_get_item_update_progress).

This struct is referenced by the following functions:

* [steam_ugc_get_item_update_progress](ugc#steam_ugc_get_item_update_progress)

<br>

|Member|Type|Description|
|----|----|----|
|status|[SteamUgcItemUpdateStatus](ugc#steamugcitemupdatestatus)|The current status.|
|bytes_processed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current number of bytes uploaded.|
|bytes_total|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of bytes that will be uploaded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcQueryResult

> **Steamworks Struct**: [ISteamUGC::SteamUGCDetails_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCDetails_t)

This struct holds the details of an individual workshop item after receiving a querying UGC call result.

This struct is referenced by the following functions:

* [steam_ugc_get_query_ugc_result](ugc#steam_ugc_get_query_ugc_result)

<br>

|Member|Type|Description|
|----|----|----|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The globally unique item handle to this piece of UGC.|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The title of the item.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description of the item.|
|time_created|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Time when the published item was created, provided in Unix epoch format (time since Jan 1st, 1970).|
|time_updated|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Time when the published item was last updated, provided in Unix epoch format (time since Jan 1st, 1970).|
|visibility|[SteamRemoteStoragePublishedFileVisibility](remote_storage#steamremotestoragepublishedfilevisibility)|The visibility of the item.|
|banned|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the item was banned.|
|accepted_for_use|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the developer of this app has specifically flagged this item as accepted in the Workshop. (See: [Curated Workshop](https://partner.steamgames.com/doc/features/workshop#curated_workshop))|
|tags_truncated|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the list of tags was too long to be returned in the provided buffer, and were therefore truncated.|
|tags|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Comma separated list of all tags associated with this item.|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|file_type|[SteamRemoteStorageWorkshopFileType](remote_storage#steamremotestorageworkshopfiletype)|The type of the item.|
|creator_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|App Id of the app that created this item.|
|consumer_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|App Id of the app that will consume this item.|
|owner_steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user who created this content.|
|time_added_to_user_list|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Time when the user added the published item to their list (not always applicable), provided in Unix epoch format (time since Jan 1st, 1970).|
|handle_file|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the primary file.|
|handle_preview_file|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the preview file.|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The cloud filename of the primary file.|
|file_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The file size of the primary file.|
|preview_file_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The file size of the preview file.|
|url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL associated with this item. (For a video or a website.)|
|votes_up|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of votes up.|
|votes_down|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of votes down.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The bayesian average for up votes / total votes, between [0,1].|
|num_children|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of items in the collection if `file_type` is `SteamRemoteStorageWorkshopFileType.Collection`, or the number of items this specific item has a dependency on (see [steam_ugc_add_dependency](ugc#steam_ugc_add_dependency)).|
|total_files_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total file size of all files in the content package.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcAdditionalPreview

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_ugc_get_query_ugc_additional_preview](ugc#steam_ugc_get_query_ugc_additional_preview).

This struct is referenced by the following functions:

* [steam_ugc_get_query_ugc_additional_preview](ugc#steam_ugc_get_query_ugc_additional_preview)

<br>

|Member|Type|Description|
|----|----|----|
|url_or_video_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL or Video ID of the additional preview.|
|preview_type|[SteamUgcItemPreviewType](ugc#steamugcitempreviewtype)|The type of preview that was returned.|
|original_file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcKeyValueTag

> **Steamworks Struct**: N / A

This struct holds a key-value tag returned by [steam_ugc_get_query_ugc_key_value_tag](ugc#steam_ugc_get_query_ugc_key_value_tag).

This struct is referenced by the following functions:

* [steam_ugc_get_query_ugc_key_value_tag](ugc#steam_ugc_get_query_ugc_key_value_tag)

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcItemInstalled

> **Steamworks Struct**: [ISteamUGC::ItemInstalled_t](https://partner.steamgames.com/doc/api/ISteamUGC#ItemInstalled_t)

This struct holds information passed to a `ISteamUGC::ItemInstalled_t` callback, which is called when a workshop item has been installed or updated.

> [!NOTE]
>
>  This callback goes out to all running applications, ensure that the app ID associated with the item matches what you expect.

This struct is referenced by the following functions:

* [steam_ugc_set_callback_item_installed](ugc#steam_ugc_set_callback_item_installed)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID associated with the workshop item.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item that has finished installing. This can be used with [steam_ugc_get_item_install_info](ugc#steam_ugc_get_item_install_info) to access the information about the item.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcUserSubscribedItemsListChanged

> **Steamworks Struct**: [ISteamUGC::UserSubscribedItemsListChanged_t](https://partner.steamgames.com/doc/api/ISteamUGC#UserSubscribedItemsListChanged_t)

This struct holds information about when the user has added or removed an item to/from their subscriptions for the returned app ID.

This struct is referenced by the following functions:

* [steam_ugc_set_callback_user_subscribed_items_list_changed](ugc#steam_ugc_set_callback_user_subscribed_items_list_changed)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The related app ID.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcQueryCompleted

> **Steamworks Struct**: [ISteamUGC::SteamUGCQueryCompleted_t](https://partner.steamgames.com/doc/api/ISteamUGC#SteamUGCQueryCompleted_t)

This struct holds info on a completed UGC query request.

This struct is referenced by the following functions:

* [steam_ugc_send_query_ugc_request](ugc#steam_ugc_send_query_ugc_request)

<br>

|Member|Type|Description|
|----|----|----|
|query_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the query that completed.|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|num_results_returned|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of results returned in this query.|
|total_matching_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of items that matched the query in the database.|
|cached_data|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the returned data was retrieved from the local cache rather than from the server.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcCreateItemResult

> **Steamworks Struct**: [ISteamUGC::CreateItemResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#CreateItemResult_t)

This struct holds info on the creation of a new workshop item.

This struct is referenced by the following functions:

* [steam_ugc_create_item](ugc#steam_ugc_create_item)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the newly created workshop item.|
|legal_agreement_required|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Does the user need to accept the Steam Workshop legal agreement (`true`) or not (`false`)? See the [Workshop Legal Agreement](https://partner.steamgames.com/doc/features/workshop/implementation#Legal) for more information.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcSubmitItemUpdateResult

> **Steamworks Struct**: [ISteamUGC::SubmitItemUpdateResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#SubmitItemUpdateResult_t)

This struct holds info returned when a workshop item update has been submitted and uploaded.

This struct is referenced by the following functions:

* [steam_ugc_submit_item_update](ugc#steam_ugc_submit_item_update)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|legal_agreement_required|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the user needs to accept the Steam Workshop legal agreement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcSubscribeItemResult

> **Steamworks Struct**: [ISteamRemoteStorage::RemoteStorageSubscribePublishedFileResult_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageSubscribePublishedFileResult_t)

This struct holds info on the user subscribing to a piece of UGC.

This struct is referenced by the following functions:

* [steam_ugc_subscribe_item](ugc#steam_ugc_subscribe_item)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item that the user subscribed to.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcUnsubscribeItemResult

> **Steamworks Struct**: [ISteamRemoteStorage::RemoteStorageUnsubscribePublishedFileResult_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageUnsubscribePublishedFileResult_t)

This struct holds info on the user subscribing from a piece of UGC.

This struct is referenced by the following functions:

* [steam_ugc_unsubscribe_item](ugc#steam_ugc_unsubscribe_item)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item that the user unsubscribed from.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcFavoriteItemsListChanged

> **Steamworks Struct**: [ISteamUGC::UserFavoriteItemsListChanged_t](https://partner.steamgames.com/doc/api/ISteamUGC#UserFavoriteItemsListChanged_t)

This struct holds information received in a `ISteamUGC::UserFavoriteItemsListChanged_t` callback.

This struct is referenced by the following functions:

* [steam_ugc_add_item_to_favorites](ugc#steam_ugc_add_item_to_favorites)
* [steam_ugc_remove_item_from_favorites](ugc#steam_ugc_remove_item_from_favorites)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item which was added/removed.|
|was_add_request|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the item was added to (`true`) or removed from (`false`) the user's favourites.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcSetUserItemVoteResult

> **Steamworks Struct**: [ISteamUGC::SetUserItemVoteResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#SetUserItemVoteResult_t)

This struct holds info on a workshop item vote.

This struct is referenced by the following functions:

* [steam_ugc_set_user_item_vote](ugc#steam_ugc_set_user_item_vote)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item that was voted on.|
|vote_up|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The vote that was set; `true` for an up vote, `false` for a down vote.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcGetUserItemVoteResult

> **Steamworks Struct**: [ISteamUGC::GetUserItemVoteResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#GetUserItemVoteResult_t)

This struct holds info on the retrieval of a workshop item.

This struct is referenced by the following functions:

* [steam_ugc_get_user_item_vote](ugc#steam_ugc_get_user_item_vote)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item the vote information is for.|
|voted_up|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the user has voted the item up.|
|voted_down|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the user has voted the item down.|
|vote_skipped|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the user has skipped voting on the item.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcSupportedGameVersionData

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_ugc_get_supported_game_version_data](ugc#steam_ugc_get_supported_game_version_data).

This struct is referenced by the following functions:

* [steam_ugc_get_supported_game_version_data](ugc#steam_ugc_get_supported_game_version_data)

<br>

|Member|Type|Description|
|----|----|----|
|game_branch_min|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The minimum Steam (beta) branch this version of the item supports.|
|game_branch_max|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The maximum Steam (beta) branch version this version of the item supports.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcDeleteItemResult

> **Steamworks Struct**: [ISteamUGC::DeleteItemResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#DeleteItemResult_t)

This struct holds info on the deletion of a workshop item.

This struct is referenced by the following functions:

* [steam_ugc_delete_item](ugc#steam_ugc_delete_item)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item that was deleted.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcAddAppDependencyResult

> **Steamworks Struct**: [ISteamUGC::AddAppDependencyResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#AddAppDependencyResult_t)

This struct holds information about an app dependency result.

This struct is referenced by the following functions:

* [steam_ugc_add_app_dependency](ugc#steam_ugc_add_app_dependency)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parent workshop item that the dependency was added to.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app/dlc.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcRemoveAppDependencyResult

> **Steamworks Struct**: [ISteamUGC::AddAppDependencyResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#AddAppDependencyResult_t)

This struct holds information about the removal of an app dependency.

This struct is referenced by the following functions:

* [steam_ugc_remove_app_dependency](ugc#steam_ugc_remove_app_dependency)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parent workshop item that the dependency was removed from.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app/dlc.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcAddUGCDependencyResult

> **Steamworks Struct**: [ISteamUGC::AddUGCDependencyResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#AddUGCDependencyResult_t)

This struct holds information about the adding of a dependency.

This struct is referenced by the following functions:

* [steam_ugc_add_dependency](ugc#steam_ugc_add_dependency)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parent workshop item that the dependency was added to.|
|child_published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The child workshop item which was added as a dependency to the parent item.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcRemoveUGCDependencyResult

> **Steamworks Struct**: [ISteamUGC::RemoveUGCDependencyResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#RemoveUGCDependencyResult_t)

This struct holds information about the result of a dependency removal.

This struct is referenced by the following functions:

* [steam_ugc_remove_dependency](ugc#steam_ugc_remove_dependency)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parent workshop item that the dependency was removed from.|
|child_published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The child workshop item which was removed as a dependency from the parent item.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcGetAppDependenciesResult

> **Steamworks Struct**: [ISteamUGC::GetAppDependenciesResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#GetAppDependenciesResult_t)

This struct holds the result of getting the app dependencies for an item.

This struct is referenced by the following functions:

* [steam_ugc_get_app_dependencies](ugc#steam_ugc_get_app_dependencies)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item to get app dependencies for.|
|app_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Array of app dependencies.|
|num_app_dependencies|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of app dependencies.|
|total_num_app_dependencies|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Total app dependencies found.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcStartPlaytimeTrackingResult

> **Steamworks Struct**: [ISteamUGC::StartPlaytimeTrackingResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#StartPlaytimeTrackingResult_t)

This struct holds the result when workshop item playtime tracking has started.

This struct is referenced by the following functions:

* [steam_ugc_start_playtime_tracking](ugc#steam_ugc_start_playtime_tracking)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcStopPlaytimeTrackingResult

> **Steamworks Struct**: [ISteamUGC::StopPlaytimeTrackingResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#StopPlaytimeTrackingResult_t)

This struct holds the result when workshop item playtime tracking has stopped.

This struct is referenced by the following functions:

* [steam_ugc_stop_playtime_tracking](ugc#steam_ugc_stop_playtime_tracking)
* [steam_ugc_stop_playtime_tracking_for_all_items](ugc#steam_ugc_stop_playtime_tracking_for_all_items)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcDownloadItemResult

> **Steamworks Struct**: [ISteamUGC::DownloadItemResult_t](https://partner.steamgames.com/doc/api/ISteamUGC#DownloadItemResult_t)

This struct holds info on the download of a workshop item.

This struct is referenced by the following functions:

* [steam_ugc_set_callback_download_item_result](ugc#steam_ugc_set_callback_download_item_result)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID associated with this workshop item.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The workshop item that has finished downloading.|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUgcWorkshopEULAStatusResult

> **Steamworks Struct**: [ISteamUGC::WorkshopEULAStatus_t](https://partner.steamgames.com/doc/api/ISteamUGC#WorkshopEULAStatus_t)

This struct holds info returned in a workshop EULA status callback.

This struct is referenced by the following functions:

* [steam_ugc_get_workshop_eula_status](ugc#steam_ugc_get_workshop_eula_status)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The related app ID.|
|version|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The version of the signed EULA, if applicable.|
|time_action|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp of when the user signed the EULA, if applicable.|
|accepted|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the user accepted the given version, `false` otherwise. Note that this can be `true` if the user accepted an older version of the EULA.|
|needs_action|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the user needs to accept the latest Workshop EULA, `false` otherwise.|

<br>


---
