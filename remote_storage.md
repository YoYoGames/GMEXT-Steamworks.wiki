<a id="top"></a>

# **Remote Storage**

> **Steamworks Interface**: [ISteamRemoteStorage](https://partner.steamgames.com/doc/api/ISteamRemoteStorage)

This module provides functions for reading, writing, and accessing files which can be stored remotely in the Steam Cloud.

See [Steam Cloud](https://partner.steamgames.com/doc/features/cloud) for more information.

## Functions

These are the functions of the Remote Storage module:

* [steam_remote_storage_set_callback_published_file_subscribed](remote_storage#steam_remote_storage_set_callback_published_file_subscribed)
* [steam_remote_storage_clear_callback_published_file_subscribed](remote_storage#steam_remote_storage_clear_callback_published_file_subscribed)
* [steam_remote_storage_set_callback_published_file_unsubscribed](remote_storage#steam_remote_storage_set_callback_published_file_unsubscribed)
* [steam_remote_storage_clear_callback_published_file_unsubscribed](remote_storage#steam_remote_storage_clear_callback_published_file_unsubscribed)
* [steam_remote_storage_set_callback_local_file_change](remote_storage#steam_remote_storage_set_callback_local_file_change)
* [steam_remote_storage_clear_callback_local_file_change](remote_storage#steam_remote_storage_clear_callback_local_file_change)
* [steam_remote_storage_get_local_file_change_count](remote_storage#steam_remote_storage_get_local_file_change_count)
* [steam_remote_storage_get_local_file_change](remote_storage#steam_remote_storage_get_local_file_change)
* [steam_remote_storage_is_cloud_enabled_for_account](remote_storage#steam_remote_storage_is_cloud_enabled_for_account)
* [steam_remote_storage_is_cloud_enabled_for_app](remote_storage#steam_remote_storage_is_cloud_enabled_for_app)
* [steam_remote_storage_set_cloud_enabled_for_app](remote_storage#steam_remote_storage_set_cloud_enabled_for_app)
* [steam_remote_storage_file_write](remote_storage#steam_remote_storage_file_write)
* [steam_remote_storage_file_write_async](remote_storage#steam_remote_storage_file_write_async)
* [steam_remote_storage_file_read](remote_storage#steam_remote_storage_file_read)
* [steam_remote_storage_file_delete](remote_storage#steam_remote_storage_file_delete)
* [steam_remote_storage_file_exists](remote_storage#steam_remote_storage_file_exists)
* [steam_remote_storage_file_persisted](remote_storage#steam_remote_storage_file_persisted)
* [steam_remote_storage_get_file_size](remote_storage#steam_remote_storage_get_file_size)
* [steam_remote_storage_get_file_timestamp](remote_storage#steam_remote_storage_get_file_timestamp)
* [steam_remote_storage_get_file_count](remote_storage#steam_remote_storage_get_file_count)
* [steam_remote_storage_get_file_name_and_size](remote_storage#steam_remote_storage_get_file_name_and_size)
* [steam_remote_storage_get_quota](remote_storage#steam_remote_storage_get_quota)
* [steam_remote_storage_set_sync_platforms](remote_storage#steam_remote_storage_set_sync_platforms)
* [steam_remote_storage_get_sync_platforms](remote_storage#steam_remote_storage_get_sync_platforms)
* [steam_remote_storage_file_forget](remote_storage#steam_remote_storage_file_forget)
* [steam_remote_storage_file_write_stream_open](remote_storage#steam_remote_storage_file_write_stream_open)
* [steam_remote_storage_file_write_stream_write_chunk](remote_storage#steam_remote_storage_file_write_stream_write_chunk)
* [steam_remote_storage_file_write_stream_close](remote_storage#steam_remote_storage_file_write_stream_close)
* [steam_remote_storage_file_write_stream_cancel](remote_storage#steam_remote_storage_file_write_stream_cancel)
* [steam_remote_storage_get_cached_ugc_count](remote_storage#steam_remote_storage_get_cached_ugc_count)
* [steam_remote_storage_get_cached_ugc_handle](remote_storage#steam_remote_storage_get_cached_ugc_handle)
* [steam_remote_storage_get_ugc_details](remote_storage#steam_remote_storage_get_ugc_details)
* [steam_remote_storage_ugc_read](remote_storage#steam_remote_storage_ugc_read)
* [steam_remote_storage_file_share](remote_storage#steam_remote_storage_file_share)
* [steam_remote_storage_ugc_download](remote_storage#steam_remote_storage_ugc_download)
* [steam_remote_storage_ugc_download_to_location](remote_storage#steam_remote_storage_ugc_download_to_location)

## Constants

These are the constants and enums of the Remote Storage module:

* [SteamRemoteStoragePublishedFileVisibility](remote_storage#steamremotestoragepublishedfilevisibility)
* [SteamRemoteStoragePlatform](remote_storage#steamremotestorageplatform)
* [SteamRemoteStorageUgcReadAction](remote_storage#steamremotestorageugcreadaction)
* [SteamRemoteStorageWorkshopFileType](remote_storage#steamremotestorageworkshopfiletype)
* [SteamRemoteStorageLocalFileChangeType](remote_storage#steamremotestoragelocalfilechangetype)
* [SteamRemoteStorageFilePathType](remote_storage#steamremotestoragefilepathtype)

## Structs

These are the structs of the Remote Storage module:

* [SteamRemoteStorageFileNameAndSize](remote_storage#steamremotestoragefilenameandsize)
* [SteamRemoteStorageQuota](remote_storage#steamremotestoragequota)
* [SteamRemoteStorageUgcDetails](remote_storage#steamremotestorageugcdetails)
* [SteamRemoteStorageFileShareResult](remote_storage#steamremotestoragefileshareresult)
* [SteamRemoteStorageFileWriteAsyncResult](remote_storage#steamremotestoragefilewriteasyncresult)
* [SteamRemoteStorageDownloadUgcResult](remote_storage#steamremotestoragedownloadugcresult)
* [SteamRemoteStoragePublishedFileSubscribed](remote_storage#steamremotestoragepublishedfilesubscribed)
* [SteamRemoteStoragePublishedFileUnsubscribed](remote_storage#steamremotestoragepublishedfileunsubscribed)
* [SteamRemoteStorageLocalFileChange](remote_storage#steamremotestoragelocalfilechange)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_set_callback_published_file_subscribed

> **Steamworks Function**: N / A

This function sets the function to call when subscribed to a published file on remote storage.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_set_callback_published_file_subscribed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a published file is subscribed to.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamRemoteStorage::RemoteStoragePublishedFileSubscribed_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStoragePublishedFileSubscribed_t)

Called when the user subscribes to a published file.

|Key|Type|Description|
|----|----|----|
|result|[SteamRemoteStoragePublishedFileSubscribed](remote_storage#steamremotestoragepublishedfilesubscribed)|The details of the subscription.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_clear_callback_published_file_subscribed

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_remote_storage_set_callback_published_file_subscribed](remote_storage#steam_remote_storage_set_callback_published_file_subscribed).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_clear_callback_published_file_subscribed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_set_callback_published_file_unsubscribed

> **Steamworks Function**: N / A

This function sets the function to call when the user unsubscribes from a published file on remote storage.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_set_callback_published_file_unsubscribed(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a published file is unsubscribed from.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamRemoteStorage::RemoteStoragePublishedFileUnsubscribed_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStoragePublishedFileUnsubscribed_t)

Called when the user unsubscribes from a published file.

|Key|Type|Description|
|----|----|----|
|result|[SteamRemoteStoragePublishedFileUnsubscribed](remote_storage#steamremotestoragepublishedfileunsubscribed)|The details of the unsubscription.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_clear_callback_published_file_unsubscribed

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_remote_storage_set_callback_published_file_unsubscribed](remote_storage#steam_remote_storage_set_callback_published_file_unsubscribed).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_clear_callback_published_file_unsubscribed()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_set_callback_local_file_change

> **Steamworks Function**: N / A

This function sets the function to call in case of a local file change. If a Steam app is flagged for supporting dynamic Steam Cloud sync, and a sync occurs, this callback will be posted to the app if any local files changed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_set_callback_local_file_change(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a local file change is detected.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamRemoteStorage::RemoteStorageLocalFileChange_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageLocalFileChange_t)

Called after a Steam Cloud sync changed one or more local files while the game was running.

From 3.1.0 the callback receives an array of [SteamRemoteStorageLocalFileChange](remote_storage#steamremotestoragelocalfilechange), one for each file that changed. A callback that takes no arguments still works.

|Key|Type|Description|
|----|----|----|
|result|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamRemoteStorageLocalFileChange](remote_storage#steamremotestoragelocalfilechange)|The files that changed.|

<br>

**Example:**

```gml
steam_remote_storage_set_callback_local_file_change(function(_changes)
{
    for (var i = 0; i < array_length(_changes); i++)
    {
        if (_changes[i].change_type == SteamRemoteStorageLocalFileChangeType.FileUpdated)
        {
            reload_save(_changes[i].file);
        }
    }
});
```
The above code reloads each file a Steam Cloud sync updated while the game was running.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_clear_callback_local_file_change

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_remote_storage_set_callback_local_file_change](remote_storage#steam_remote_storage_set_callback_local_file_change).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_clear_callback_local_file_change()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_local_file_change_count

> **Steamworks Function**: [ISteamRemoteStorage::GetLocalFileChangeCount](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetLocalFileChangeCount)

This function gets the number of files that the last Steam Cloud sync changed while the game was running. Use it with [steam_remote_storage_get_local_file_change](remote_storage#steam_remote_storage_get_local_file_change) from the [steam_remote_storage_set_callback_local_file_change](remote_storage#steam_remote_storage_set_callback_local_file_change) callback; the callback also receives the changes as an array.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_local_file_change_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_local_file_change

> **Steamworks Function**: [ISteamRemoteStorage::GetLocalFileChange](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetLocalFileChange)

This function gets one of the files that the last Steam Cloud sync changed, by its index from 0 to [steam_remote_storage_get_local_file_change_count](remote_storage#steam_remote_storage_get_local_file_change_count) - 1. An index out of range returns `undefined`.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_local_file_change(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the change.|

<br>

**Returns:**

> [SteamRemoteStorageLocalFileChange](remote_storage#steamremotestoragelocalfilechange)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_is_cloud_enabled_for_account

> **Steamworks Function**: [ISteamRemoteStorage::IsCloudEnabledForAccount](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#IsCloudEnabledForAccount)

This function checks if the account wide Steam Cloud setting is enabled for this user; or if they disabled it in the Settings->Cloud dialog.

Ensure that you are also checking [steam_remote_storage_is_cloud_enabled_for_app](remote_storage#steam_remote_storage_is_cloud_enabled_for_app), as these two options are mutually exclusive.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_is_cloud_enabled_for_account()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_is_cloud_enabled_for_app

> **Steamworks Function**: [ISteamRemoteStorage::IsCloudEnabledForApp](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#IsCloudEnabledForApp)

This function checks if the per game Steam Cloud setting is enabled for this user; or if they disabled it in the Game Properties->Update dialog.

Ensure that you are also checking [steam_remote_storage_is_cloud_enabled_for_account](remote_storage#steam_remote_storage_is_cloud_enabled_for_account), as these two options are mutually exclusive.

It's generally recommended that you allow the user to toggle this setting within your in-game options, you can toggle it with [steam_remote_storage_set_cloud_enabled_for_app](remote_storage#steam_remote_storage_set_cloud_enabled_for_app).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_is_cloud_enabled_for_app()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_set_cloud_enabled_for_app

> **Steamworks Function**: [ISteamRemoteStorage::SetCloudEnabledForApp](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#SetCloudEnabledForApp)

This function toggles whether the Steam Cloud is enabled for your application.

This setting can be queried with [steam_remote_storage_is_cloud_enabled_for_app](remote_storage#steam_remote_storage_is_cloud_enabled_for_app).

> [!NOTE]
>
>  This must only ever be called as the direct result of the user explicitly requesting that it's enabled or not. This is typically accomplished with a checkbox within your in-game options.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_set_cloud_enabled_for_app(enabled)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Enable (`true`) or disable (`false`) the Steam Cloud for this application.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_write

> **Steamworks Function**: [ISteamRemoteStorage::FileWrite](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileWrite)

This function creates a new file, writes the bytes to the file, and then closes the file. If the target file already exists, it is overwritten.

> [!NOTE]
>
>  This is a synchronous call and as such is a will block your calling thread on the disk IO, and will also block the SteamAPI, which can cause other threads in your application to block. To avoid "hitching" due to a busy disk on the client machine using [steam_remote_storage_file_write_async](remote_storage#steam_remote_storage_file_write_async), the asynchronous version of this API is recommended.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_write(file_name, data, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to write to.|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer containing the bytes to write to the file.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to write, starting at the offset. Defaults to the bytes written to the buffer past the offset (its [buffer_tell](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_tell.htm) position minus the offset), so a grow buffer writes only what you've written to it, not its whole allocated size. If the position isn't past the offset, as for a buffer from [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) or one filled with [buffer_poke](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_poke.htm), it defaults to the buffer size minus the offset. Reading from the buffer moves its position too, so if you've read from it (for example a header after [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm)), pass `buffer_count` or seek back to 0 first.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_write_async

> **Steamworks Function**: [ISteamRemoteStorage::FileWriteAsync](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileWriteAsync)

This function creates a new file and asynchronously writes the raw byte data to the Steam Cloud, and then closes the file. If the target file already exists, it is overwritten.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_write_async(file_name, data, callback, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to write to.|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer holding the bytes to write to the file.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function to call upon completion.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to write. Defaults to the bytes written to the buffer past the offset (its [buffer_tell](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_tell.htm) position minus the offset), so a grow buffer writes only what you've written to it, not its whole allocated size. If the position isn't past the offset, as for a buffer from [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) or one filled with [buffer_poke](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_poke.htm), it defaults to the buffer size minus the offset. Reading from the buffer moves its position too, so if you've read from it (for example a header after [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm)), pass `buffer_count` or seek back to 0 first.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamRemoteStorage::RemoteStorageFileWriteAsyncComplete_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageFileWriteAsyncComplete_t)

|Key|Type|Description|
|----|----|----|
|result|[SteamRemoteStorageFileWriteAsyncResult](remote_storage#steamremotestoragefilewriteasyncresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_read

> **Steamworks Function**: [ISteamRemoteStorage::FileRead](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileRead)

This function opens a binary file, reads the contents of the file into a buffer, and then closes the file.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_read(file_name, out_data)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to read from.|
|out_data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer that the file will be read into. The size can be generally obtained from [steam_remote_storage_get_file_size](remote_storage#steam_remote_storage_get_file_size).|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The number of bytes read. It's 0 for an empty file, and also 0, with [steam_api_last_error](api#steam_api_last_error) saying why, if the buffer is empty or too small, the file doesn't exist, or the read fails.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_delete

> **Steamworks Function**: [ISteamRemoteStorage::FileDelete](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileDelete)

This function deletes a file from the local disk, and propagates that delete to the cloud.

This is meant to be used when a user actively deletes a file. Use [steam_remote_storage_file_forget](remote_storage#steam_remote_storage_file_forget) if you want to remove a file from the Steam Cloud but retain it on the user's local disk.

When a file has been deleted it can be re-written with [steam_remote_storage_file_write](remote_storage#steam_remote_storage_file_write) to reupload it to the Steam Cloud.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_delete(file_name)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file that will be deleted.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the file exists and has been successfully deleted; otherwise, `false` if the file did not exist.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_exists

> **Steamworks Function**: [ISteamRemoteStorage::FileExists](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileExists)

This function checks whether the specified file exists.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_exists(file_name)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the file exists; otherwise, `false`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_persisted

> **Steamworks Function**: [ISteamRemoteStorage::FilePersisted](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FilePersisted)

This function checks if a specific file is persisted in the Steam cloud.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_persisted(file_name)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the file exists and the file is persisted in the Steam Cloud, `false` if [steam_remote_storage_file_forget](remote_storage#steam_remote_storage_file_forget) was called on it and is only available locally.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_file_size

> **Steamworks Function**: [ISteamRemoteStorage::GetFileSize](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileSize)

This function gets the specified file's size in bytes.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_file_size(file_name)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The size of the file in bytes. Returns 0 if the file does not exist.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_file_timestamp

> **Steamworks Function**: [ISteamRemoteStorage::GetFileTimestamp](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileTimestamp)

This function gets the specified file's last modified timestamp in Unix epoch format (seconds since Jan 1st 1970).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_file_timestamp(file_name)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_file_count

> **Steamworks Function**: [ISteamRemoteStorage::GetFileCount](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileCount)

This function gets the total number of local files synchronised by Steam Cloud.

Used for enumeration with [steam_remote_storage_get_file_name_and_size](remote_storage#steam_remote_storage_get_file_name_and_size).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_file_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The number of files present for the current user, including files in subfolders.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_file_name_and_size

> **Steamworks Function**: [ISteamRemoteStorage::GetFileNameAndSize](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileNameAndSize)

This function gets the file name and size of a file from the index.

> [!NOTE]
>
>  You must call [steam_remote_storage_get_file_count](remote_storage#steam_remote_storage_get_file_count) first to get the number of files.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_file_name_and_size(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the file, this should be between 0 and the value returned by [steam_remote_storage_get_file_count](remote_storage#steam_remote_storage_get_file_count).|

<br>

**Returns:**

> [SteamRemoteStorageFileNameAndSize](remote_storage#steamremotestoragefilenameandsize)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_quota

> **Steamworks Function**: [ISteamRemoteStorage::GetQuota](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetQuota)

This function gets the number of bytes available, and used on the user's Steam Cloud storage.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_quota()
> ```

<br>

**Returns:**

> [SteamRemoteStorageQuota](remote_storage#steamremotestoragequota)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_set_sync_platforms

> **Steamworks Function**: [ISteamRemoteStorage::SetSyncPlatforms](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#SetSyncPlatforms)

This function allows you to specify which operating systems a file will be synchronised to.

Use this if you have a multiplatform game but have data which is incompatible between platforms.

Files default to `SteamRemoteStoragePlatform.All` when they are first created. You can use the bitwise OR operator, `|` to specify multiple platforms.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_set_sync_platforms(file_name, platforms)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file.|
|platforms|[SteamRemoteStoragePlatform](remote_storage#steamremotestorageplatform)|The platforms that the file will be synchronised to.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_sync_platforms

> **Steamworks Function**: [ISteamRemoteStorage::GetSyncPlatforms](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetSyncPlatforms)

This function obtains the platforms that the specified file will synchronise to.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_sync_platforms(file_name)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file.|

<br>

**Returns:**

> [SteamRemoteStoragePlatform](remote_storage#steamremotestorageplatform)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_forget

> **Steamworks Function**: [ISteamRemoteStorage::FileForget](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileForget)

This function deletes the file from remote storage, but leaves it on the local disk and remains accessible from the API.

When you are out of Cloud space, this can be used to allow calls to [steam_remote_storage_file_write](remote_storage#steam_remote_storage_file_write) to keep working without needing to make the user delete files.

How you decide which files to forget are up to you. It could be a simple Least Recently Used (LRU) queue or something more complicated.

Requiring the user to manage their Cloud-ised files for a game, while is possible to do, it is never recommended. For instance, "Which file would you like to delete so that you may store this new one?" removes a significant advantage of using the Cloud in the first place: its transparency.

Once a file has been deleted or forgotten, calling [steam_remote_storage_file_write](remote_storage#steam_remote_storage_file_write) will resynchronise it in the Cloud. Rewriting a forgotten file is the only way to make it persisted again.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_forget(file_name)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file that will be forgotten.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_write_stream_open

> **Steamworks Function**: [ISteamRemoteStorage::FileWriteStreamOpen](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileWriteStreamOpen)

This function creates a new file output stream allowing you to stream out data to the Steam Cloud file in chunks. If the target file already exists, it is not overwritten until [steam_remote_storage_file_write_stream_close](remote_storage#steam_remote_storage_file_write_stream_close) has been called.

To write data out to this stream you can use [steam_remote_storage_file_write_stream_write_chunk](remote_storage#steam_remote_storage_file_write_stream_write_chunk), and then to close or cancel you use [steam_remote_storage_file_write_stream_close](remote_storage#steam_remote_storage_file_write_stream_close) and [steam_remote_storage_file_write_stream_cancel](remote_storage#steam_remote_storage_file_write_stream_cancel) respectively.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_write_stream_open(file_name)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to write to.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The file write stream handle, or `STEAM_REMOTE_STORAGE_UGC_FILE_STREAM_HANDLE_INVALID` in case the stream couldn't be opened

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_write_stream_write_chunk

> **Steamworks Function**: [ISteamRemoteStorage::FileWriteStreamWriteChunk](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileWriteStreamWriteChunk)

This function writes a blob of data to the file write stream.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_write_stream_write_chunk(stream, data, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|stream|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The file write stream to write to.|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer containing the data to write to the stream.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to write, starting at the offset. Defaults to the bytes written to the buffer past the offset (its [buffer_tell](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_tell.htm) position minus the offset), so a grow buffer writes only what you've written to it, not its whole allocated size. If the position isn't past the offset, as for a buffer from [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) or one filled with [buffer_poke](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_poke.htm), it defaults to the buffer size minus the offset. Reading from the buffer moves its position too, so if you've read from it (for example a header after [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm)), pass `buffer_count` or seek back to 0 first.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the data was successfully written to the file write stream, `false` if not.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_write_stream_close

> **Steamworks Function**: [ISteamRemoteStorage::FileWriteStreamClose](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileWriteStreamClose)

This function closes a file write stream that was started by [steam_remote_storage_file_write_stream_open](remote_storage#steam_remote_storage_file_write_stream_open).

This flushes the stream to the disk, overwriting the existing file if there was one.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_write_stream_close(stream)
> ```

|Argument|Type|Description|
|----|----|----|
|stream|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The file write stream to close.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_write_stream_cancel

> **Steamworks Function**: [ISteamRemoteStorage::FileWriteStreamCancel](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileWriteStreamCancel)

This function cancels a file write stream that was started by [steam_remote_storage_file_write_stream_open](remote_storage#steam_remote_storage_file_write_stream_open).

This trashes all of the data written and closes the write stream, but if there was an existing file with this name, it remains untouched.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_write_stream_cancel(stream)
> ```

|Argument|Type|Description|
|----|----|----|
|stream|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The file write stream to cancel.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_cached_ugc_count

> **Steamworks Function**: [ISteamRemoteStorage::GetCachedUGCCount](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetCachedUGCCount)

This function returns the cached UGC count.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_cached_ugc_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_cached_ugc_handle

> **Steamworks Function**: [ISteamRemoteStorage::GetCachedUGCHandle](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetCachedUGCHandle)

This function gets a handle to the cached UGC with the given index.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_cached_ugc_handle(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the cached UGC, between 0 and the cached UGC count.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_get_ugc_details

> **Steamworks Function**: [ISteamRemoteStorage::GetUGCDetails](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetUGCDetails)

This function gets the details of the UGC content referred to by the given handle.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_get_ugc_details(ugc_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|ugc_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the UGC content to get the details for.|

<br>

**Returns:**

> [SteamRemoteStorageUgcDetails](remote_storage#steamremotestorageugcdetails)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_ugc_read

> **Steamworks Function**: [ISteamRemoteStorage::UGCRead](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#UGCRead)

This function reads the UGC content referred to by the given handle into a buffer.

<br>

**Syntax:**

> ```gml
> steam_remote_storage_ugc_read(ugc_handle, out_data, offset, action)
> ```

|Argument|Type|Description|
|----|----|----|
|ugc_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the UGC content to read.|
|out_data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer that the content will be read into.|
|offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset, in bytes, within the file at which to start reading.|
|action|[SteamRemoteStorageUgcReadAction](remote_storage#steamremotestorageugcreadaction)|The action to take when reading the content (controls how the file is held in memory after the read).|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_file_share

> **Steamworks Function**: [ISteamRemoteStorage::FileShare](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileShare)

This function shares the file with the given filename.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_file_share(file_name, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to share.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamRemoteStorage::RemoteStorageFileShareResult_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageFileShareResult_t)

This callback is fired in response to sharing a file, and provides a handle that can be used to refer to the shared file.

|Key|Type|Description|
|----|----|----|
|result|[SteamRemoteStorageFileShareResult](remote_storage#steamremotestoragefileshareresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_ugc_download

> **Steamworks Function**: [ISteamRemoteStorage::UGCDownload](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#UGCDownload)

This function downloads the UGC content referred to by the given handle.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_ugc_download(ugc_handle, priority, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|ugc_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the UGC content to download.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The download priority, where a lower value indicates a higher priority.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamRemoteStorage::RemoteStorageDownloadUGCResult_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageDownloadUGCResult_t)

This callback is fired in response to a UGC download request, and contains the details of the file that was downloaded.

|Key|Type|Description|
|----|----|----|
|result|[SteamRemoteStorageDownloadUgcResult](remote_storage#steamremotestoragedownloadugcresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_remote_storage_ugc_download_to_location

> **Steamworks Function**: [ISteamRemoteStorage::UGCDownloadToLocation](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#UGCDownloadToLocation)

This function downloads the UGC content referred to by the given handle to the given location.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_remote_storage_ugc_download_to_location(ugc_handle, location, priority, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|ugc_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the UGC content to download.|
|location|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file path to download the content to. A relative path is in the game's save area; an absolute path is used as it is.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The download priority, where a lower value indicates a higher priority.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamRemoteStorage::RemoteStorageDownloadUGCResult_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageDownloadUGCResult_t)

This callback is fired in response to a UGC download request, and contains the details of the file that was downloaded.

|Key|Type|Description|
|----|----|----|
|result|[SteamRemoteStorageDownloadUgcResult](remote_storage#steamremotestoragedownloadugcresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStoragePublishedFileVisibility

> **Steamworks Enum**: [ISteamRemoteStorage::ERemoteStoragePublishedFileVisibility](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#ERemoteStoragePublishedFileVisibility)

This enum holds the possible visibility states that a Workshop item can be in.

These constants are referenced by the following functions:

* [steam_ugc_set_item_visibility](ugc#steam_ugc_set_item_visibility)

These constants are referenced by the following structs:

* [SteamUgcQueryResult](ugc#steamugcqueryresult)

<br>

|Member|Description|
|----|----|
|`Public`|Visible to everyone.|
|`FriendsOnly`|Visible to friends only.|
|`Private`|Only visible to the creator. Setting an item to private is the closest that you can get to deleting a workshop item from the API.|
|`Unlisted`|Visible to everyone, but will not be returned in any global queries. Will also not be returned in any user lists unless the caller is the creator or a subscriber.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStoragePlatform

> **Steamworks Enum**: [ISteamRemoteStorage::ERemoteStoragePlatform](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#ERemoteStoragePlatform)

This enum holds the possible sync platform flags. These can be used with [steam_remote_storage_set_sync_platforms](remote_storage#steam_remote_storage_set_sync_platforms) to restrict a file to a specific OS.

These constants are referenced by the following functions:

* [steam_remote_storage_set_sync_platforms](remote_storage#steam_remote_storage_set_sync_platforms)
* [steam_remote_storage_get_sync_platforms](remote_storage#steam_remote_storage_get_sync_platforms)

<br>

|Member|Description|
|----|----|
|`None`|This file will not be downloaded on any platform.|
|`Windows`|This file will download on Windows.|
|`OSX`|This file will download on macOS.|
|`PS3`|This file will download on the Playstation 3.|
|`Linux`|This file will download on SteamOS/Linux.|
|`Switch`|This file will download on Nintendo Switch.|
|`Android`|This file will download on Android.|
|`IOS`|This file will download on iOS.|
|`All`|This file will download on every platform. This is the default.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageUgcReadAction

> **Steamworks Enum**: [ISteamRemoteStorage::EUGCReadAction](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#EUGCReadAction)

This enum holds the possible UGC Read Actions used with [steam_remote_storage_ugc_read](remote_storage#steam_remote_storage_ugc_read).

These constants are referenced by the following functions:

* [steam_remote_storage_ugc_read](remote_storage#steam_remote_storage_ugc_read)

<br>

|Member|Description|
|----|----|
|`ContinueReadingUntilFinished`|Keeps the file handle open unless the last byte is read. You can use this when reading large files (over 100MB) in sequential chunks.|
|`ContinueReading`|Keeps the file handle open. Use this when using [steam_remote_storage_ugc_read](remote_storage#steam_remote_storage_ugc_read) to seek to different parts of the file.|
|`Close`|Frees the file handle.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageWorkshopFileType

> **Steamworks Enum**: [ISteamRemoteStorage::EWorkshopFileType](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#EWorkshopFileType)

This enum holds members that represent the way that a shared file will be shared with the community.

These constants are referenced by the following functions:

* [steam_ugc_create_item](ugc#steam_ugc_create_item)

These constants are referenced by the following structs:

* [SteamUgcQueryResult](ugc#steamugcqueryresult)

<br>

|Member|Description|
|----|----|
|`Community`|Normal Workshop item that can be subscribed to.|
|`Microtransaction`|Workshop item that is meant to be voted on for the purpose of selling in-game. (See: [Curated Workshop](https://partner.steamgames.com/doc/features/workshop#curated_workshop))|
|`Collection`|A collection of Workshop items.|
|`Art`|Artwork.|
|`Video`|External video.|
|`Screenshot`|Screenshot.|
|`Game`|Unused, used to be for Greenlight game entries.|
|`Software`|Unused, used to be for Greenlight software entries.|
|`Concept`|Unused, used to be for Greenlight concepts.|
|`WebGuide`|Steam web guide.|
|`IntegratedGuide`|Application integrated guide.|
|`Merch`|Workshop merchandise meant to be voted on for the purpose of being sold.|
|`ControllerBinding`|Steam Controller bindings.|
|`SteamworksAccessInvite`|Only used internally in Steam.|
|`SteamVideo`|Steam video.|
|`GameManagedItem`|Managed completely by the game, not the user, and not shown on the web.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageLocalFileChangeType

> **Steamworks Enum**: [ISteamRemoteStorage::ERemoteStorageLocalFileChange](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#ERemoteStorageLocalFileChange)

This enum says how a Steam Cloud sync changed a local file.

These constants are referenced by the following structs:

* [SteamRemoteStorageLocalFileChange](remote_storage#steamremotestoragelocalfilechange)

<br>

|Member|Description|
|----|----|
|`Invalid`|The change is invalid.|
|`FileUpdated`|The file was updated from another device.|
|`FileDeleted`|The file was deleted by another device.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageFilePathType

> **Steamworks Enum**: [ISteamRemoteStorage::ERemoteStorageFilePathType](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#ERemoteStorageFilePathType)

This enum says what kind of path a [SteamRemoteStorageLocalFileChange](remote_storage#steamremotestoragelocalfilechange) gives.

These constants are referenced by the following structs:

* [SteamRemoteStorageLocalFileChange](remote_storage#steamremotestoragelocalfilechange)

<br>

|Member|Description|
|----|----|
|`Invalid`|The path is invalid.|
|`Absolute`|The file is an absolute path.|
|`APIFilename`|The file is a Steam Cloud file name, as used with the `steam_remote_storage_file_*` functions.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageFileNameAndSize

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_remote_storage_get_file_name_and_size](remote_storage#steam_remote_storage_get_file_name_and_size).

This struct is referenced by the following functions:

* [steam_remote_storage_get_file_name_and_size](remote_storage#steam_remote_storage_get_file_name_and_size)

<br>

|Member|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file at the specified index, if it exists, or an empty string (`""`) if the file doesn't exist.|
|file_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The file size in bytes.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageQuota

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_remote_storage_get_quota](remote_storage#steam_remote_storage_get_quota).

This struct is referenced by the following functions:

* [steam_remote_storage_get_quota](remote_storage#steam_remote_storage_get_quota)

<br>

|Member|Type|Description|
|----|----|----|
|total_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total amount of bytes the user has access to.|
|available_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes available.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageUgcDetails

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_remote_storage_get_ugc_details](remote_storage#steam_remote_storage_get_ugc_details).

This struct is referenced by the following functions:

* [steam_remote_storage_get_ugc_details](remote_storage#steam_remote_storage_get_ugc_details)

<br>

|Member|Type|Description|
|----|----|----|
|ugc_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle to the piece of user generated content.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID.|
|size_in_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the file in bytes.|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file name.|
|steam_id_owner|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the owner.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageFileShareResult

> **Steamworks Struct**: [ISteamRemoteStorage::RemoteStorageFileShareResult_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageFileShareResult_t)

This struct holds the response to sharing a file, and provides a handle that can be used to refer to the shared file.

This struct is referenced by the following functions:

* [steam_remote_storage_file_share](remote_storage#steam_remote_storage_file_share)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|ugc_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle that can be shared with users and features.|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file that was shared.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageFileWriteAsyncResult

> **Steamworks Struct**: [ISteamRemoteStorage::RemoteStorageFileWriteAsyncComplete_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageFileWriteAsyncComplete_t)

This struct holds the response when writing a file asynchronously with [steam_remote_storage_file_write_async](remote_storage#steam_remote_storage_file_write_async).

This struct is referenced by the following functions:

* [steam_remote_storage_file_write_async](remote_storage#steam_remote_storage_file_write_async)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|If the local write was successful then this will be `SteamApiResult.OK` - any other value likely indicates that the filename is invalid or the available quota would have been exceeded by the requested write.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageDownloadUgcResult

> **Steamworks Struct**: [ISteamRemoteStorage::RemoteStorageDownloadUGCResult_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageDownloadUGCResult_t)

This struct holds the response to a UGC download request, and contains the details of the file that was downloaded.

This struct is referenced by the following functions:

* [steam_remote_storage_ugc_download](remote_storage#steam_remote_storage_ugc_download)
* [steam_remote_storage_ugc_download_to_location](remote_storage#steam_remote_storage_ugc_download_to_location)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|ugc_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the file that was attempted to be downloaded.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID the file was shared from.|
|size_in_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the file that was downloaded, in bytes.|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file that was downloaded.|
|steam_id_owner|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user who created this content.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStoragePublishedFileSubscribed

> **Steamworks Struct**: [ISteamRemoteStorage::RemoteStoragePublishedFileSubscribed_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStoragePublishedFileSubscribed_t)

This struct holds information passed in a `RemoteStoragePublishedFileSubscribed_t` callback.

This struct is referenced by the following functions:

* [steam_remote_storage_set_callback_published_file_subscribed](remote_storage#steam_remote_storage_set_callback_published_file_subscribed)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|ID of the app that will consume this file.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The published file ID.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStoragePublishedFileUnsubscribed

> **Steamworks Struct**: [ISteamRemoteStorage::RemoteStoragePublishedFileUnsubscribed_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStoragePublishedFileUnsubscribed_t)

This struct holds information passed in a `RemoteStoragePublishedFileUnsubscribed_t` callback.

This struct is referenced by the following functions:

* [steam_remote_storage_set_callback_published_file_unsubscribed](remote_storage#steam_remote_storage_set_callback_published_file_unsubscribed)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|ID of the app that will consume this file.|
|published_file_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The published file ID.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamRemoteStorageLocalFileChange

This struct describes a file that a Steam Cloud sync changed on disk.

This struct is referenced by the following functions:

* [steam_remote_storage_set_callback_local_file_change](remote_storage#steam_remote_storage_set_callback_local_file_change)
* [steam_remote_storage_get_local_file_change](remote_storage#steam_remote_storage_get_local_file_change)

<br>

|Member|Type|Description|
|----|----|----|
|file|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file's name in the Steam Cloud, or its absolute path, as `path_type` says.|
|change_type|[SteamRemoteStorageLocalFileChangeType](remote_storage#steamremotestoragelocalfilechangetype)|Whether the file was updated or deleted.|
|path_type|[SteamRemoteStorageFilePathType](remote_storage#steamremotestoragefilepathtype)|Whether `file` is a Steam Cloud file name or an absolute path.|

<br>


---
