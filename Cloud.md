<<<<<<< HEAD
<a id="top"></a>

# **Cloud**

The Steam Cloud provides an easy and transparent remote file storage system for your game. All files written to disk using the cloud functions will be replicated to the Steam servers after the game exits. If the user then changes computers, the files will then be downloaded to the new computer before the game launches, meaning that the game can then access the files by reading them using the appropriate Steam functions. The Steam Client does the work of ensuring that the files are kept synchronized across all computers the user may be accessing.

> [!NOTE]
>
>  By default, the Cloud is not enabled for a game on Steamworks. it must be enabled previously from the 'Cloud' tab of the Steamworks game admin, where you should set the byte and file quota. The next time you publish your games Steamworks configuration, the Cloud storage will be ready to use.

## Functions

The following functions can be used to access the Steam Cloud from within GameMaker:

* [steam_is_cloud_enabled_for_app](cloud#steam_is_cloud_enabled_for_app)
* [steam_is_cloud_enabled_for_account](cloud#steam_is_cloud_enabled_for_account)
* [steam_get_quota_total](cloud#steam_get_quota_total)
* [steam_get_quota_free](cloud#steam_get_quota_free)
* [steam_file_exists](cloud#steam_file_exists)
* [steam_file_size](cloud#steam_file_size)
* [steam_file_persisted](cloud#steam_file_persisted)
* [steam_file_write](cloud#steam_file_write)
* [steam_file_write_file](cloud#steam_file_write_file)
* [steam_file_read](cloud#steam_file_read)
* [steam_file_read_buffer](cloud#steam_file_read_buffer)
* [steam_file_write_buffer](cloud#steam_file_write_buffer)
* [steam_file_share](cloud#steam_file_share)
* [steam_file_delete](cloud#steam_file_delete)
* [steam_get_local_file_change](cloud#steam_get_local_file_change)
* [steam_get_local_file_change_count](cloud#steam_get_local_file_change_count)
* [steam_file_get_list](cloud#steam_file_get_list)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [SteamLocalFileChange](cloud#steamlocalfilechange)
* [SteamCloudFileEntry](cloud#steamcloudfileentry)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [steam_local_file_change](cloud#steam_local_file_change)
* [steam_local_file_path_type](cloud#steam_local_file_path_type)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_is_cloud_enabled_for_app

With this function you can check to make sure that the Steam Cloud service is enabled for your game. It will return `true` if it is and `false` otherwise.

> [!WARNING]
>
>  This does not automatically mean that you can use the Cloud functions as the user can switch off Cloud synchronization from their Steam Client. You can check this using the function [steam_is_cloud_enabled_for_account](cloud#steam_is_cloud_enabled_for_account), but, even if it is disabled for the user (and enabled for the game), the functions will still work to store and retrieve data from a local copy of all files, it will just not upload them to the cloud on the game end, nor synchronize on the game start.

<br>

**Syntax:**

> ```gml
> steam_is_cloud_enabled_for_app()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_cloud_enabled_for_app())
{
    quota = steam_get_quota_total();
}
```
The above code checks to see if the Steam Cloud is enabled for the game and if so it gets the size of the storage quota and stores it in a variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_is_cloud_enabled_for_account

With this function you can check to make sure that the Steam Cloud service is enabled by the user in their Steam Client settings. It will return `true` if it is and `false` otherwise.

> [!WARNING]
>
>  This does not automatically mean that you can store data to the Cloud, as it will also have to have been enabled for your game (you can check this using the function [steam_is_cloud_enabled_for_app](cloud#steam_is_cloud_enabled_for_app)). If the Steam Cloud is enabled for your game, but the user has it switched off locally, you can still use the Cloud functions to store and retrieve data from a local copy of all files, it will just not upload them to the cloud on the game end, nor synchronize on the game start.

<br>

**Syntax:**

> ```gml
> steam_is_cloud_enabled_for_account()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_cloud_enabled_for_account())
{
    steam_file_share("Save.txt");
}
```
The above code checks to see if the user has the Steam Cloud enabled and if it returns `true`, it will then synchronize the given file.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_quota_total

When using the Steam Cloud to store and synchronize files, you must set up the *quota* of space that your game will need. This quota is enforced on each Cloud-enabled game, on a per-user-per-game basis, so, for example, if the quota for Game X is 1 megabyte, then each Steam account that owns Game X may store, at most, 1 megabyte of data associated with that game in the Cloud. Any other Cloud-enabled games that the user owns (say, Game Y) will not be affected by the data stored by Game X. The default quota for new Steamworks games is one gigabyte, but you can change this from the Steamworks control panel for your game.

> [!NOTE]
>
>  Once the quota is exhausted file writes will fail. If you think it may be possible for the quota to be exhausted for the user of your game, you should create code to handle it, as by doing nothing you leave users in a situation where they are unable to fix things and that will lead to a poor experience of your game.

<br>

**Syntax:**

> ```gml
> steam_get_quota_total()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_cloud_enabled_for_app())
{
    quota = steam_get_quota_total();
}
```
The above code checks to see if the Steam Cloud is enabled for the game and if so it gets the size of the storage quota and stores it in a variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_quota_free

With this function you can find out how much free space is left for the user of the Steam Cloud quota. The value returned is in *bytes*.

<br>

**Syntax:**

> ```gml
> steam_get_quota_free()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_cloud_enabled_for_app())
{
    quota = steam_get_quota_free();
}
```
The above code checks to see if the Steam Cloud is enabled for the game and if so it gets the size of the free storage space and stores it in a variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_exists

With this function you can check to see if a file from the Steam Cloud exists or not, with a return value of `true` if it exists, or `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_file_exists(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to check for.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_file_exists("Save.txt"))
{
    save_str = steam_file_read("Save.txt");
}
```
The above code checks to see if a file exists on the Steam Cloud and if it does, it opens it and reads its contents into the variable "save_str".

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_size

With this function you can check the size of a file stored on the Steam Cloud. The returned real number is the size, in bytes, of the file.

<br>

**Syntax:**

> ```gml
> steam_file_size(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to check the size of.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
file_bytes = steam_file_size("Save.txt");
```
The above code stores the size of a file from the Steam Cloud in the variable "file_bytes".

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_persisted

With this function you can check the given file to see if it has been synchronized with the Steam Cloud. A return value of `true` means that it is, while `false` means it is not.

<br>

**Syntax:**

> ```gml
> steam_file_persisted(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to check.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (!steam_file_persisted("Save.txt"))
{
    steam_file_share("Save.txt");
}
```
The above code will check to see if a file has been stored to the Steam Cloud, and if it has not it will then synchronize it.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_write

You can use this function to write data to a file, which will then be synchronized with the Steam Cloud when the user exits the game. if the file does not exist, this function will create it for you, and if it does already exist, it will overwrite any data that is already stored within the file with the new data string. The function will return a value of 0 if it fails for whatever reason and a value greater than 0 if it succeeds.

<br>

**Syntax:**

> ```gml
> steam_file_write(filename, data, size)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to write to.|
|data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The data to write (a string).|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the size of the data to be written.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _fname = "SaveData.txt";
var _data = string(global.Level) + "|" + string(global.Points) + "|" + string(global.HP);
var _len = string_length(_data);
steam_file_write_file(_fname, _data, _len);
```
The above code will prepare a number of local variables and then use them to write to (or create) a file which will then be synchronized with the Steam Cloud.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_write_file

With this function you can copy the contents of a locally saved file to a file that is synchronized with the Steam Cloud. The local file *must exist* before using this function, and it will return a value of 0 if it fails for whatever reason and a value greater than 0 if it succeeds.

<br>

**Syntax:**

> ```gml
> steam_file_write_file(steam_filename, local_filename)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Steam Cloud file to copy over.|
|local_filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local file to use to copy from.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_file_write_file("rm_koala.png", "Koala2.png");
```
The above code will copy the contents of the file "Koala2.png" to the Steam Cloud file "rm_koala.png".

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_read

This function will read the contents of the given file into a string which can later be parsed in your game.

<br>

**Syntax:**

> ```gml
> steam_file_read(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to read from.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
if steam_file_exists("Save.txt")
{
    save_str = steam_file_read("Save.txt");
}
```
The above code checks to see if a file exists on the Steam Cloud and if it does, it opens it and reads its contents into the variable "save_str".

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_read_buffer

This function will read the contents of the given file into a buffer. You can read contents into an existing buffer. Returns undefined on error and a buffer ID on success.

> [!WARNING]
>
>  As this function deals with buffers, you are responsible for deallocating the buffer with [buffer_delete](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) when you no longer need it, as this function will not do it for you. You will get a hard to debug memory leak if you don't delete the buffers you no longer need.

<br>

**Syntax:**

> ```gml
> steam_file_read_buffer(filename, bufferId=undefined, offset=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to read from.|
|bufferId|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|OPTIONAL: ID of the buffer to read into, or -1 to create a new one. You are responsible for calling buffer_delete in both cases.|
|offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|OPTIONAL: Offset at which to begin writing data into the buffer, if creating a new buffer this argument is ignored.|

<br>

 <br>

<br>

**Returns:**

> [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var buff = steam_file_read_buffer("Save.bin");
if (!is_undefined(buff)) {
    buffer_seek(buff, buffer_seek_start, 0);
    var number = buffer_read(buff, buffer_s32);
    var str = buffer_read(buff, buffer_string);
    buffer_delete(buff);
}
```
The above code reads the file "Save.bin" into a buffer and then deletes it.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_write_buffer

You can use this function to write data to a file, which will then be synchronized with the Steam Cloud when the user exits the game. if the file does not exist, this function will create it for you, and if it does already exist, it will overwrite any data that is already stored within the file with the new data. The function will return false if it fails for whatever reason and true if it succeeds.

> [!WARNING]
>
>  As this function deals with buffers, you are responsible for deallocating the buffer with [buffer_delete](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) when you no longer need it, as this function will not do it for you. You will get a hard to debug memory leak if you don't delete the buffers you no longer need.

<br>

**Syntax:**

> ```gml
> steam_file_write_buffer(filename, bufferId)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to write or create.|
|bufferId|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|ID of the buffer to read from, any seek positions are ignored and the buffer will be read in full.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var buff = buffer_create(1, buffer_grow, 1);
buffer_write(buff, buffer_string, "hampsterdance");
buffer_write(buff, buffer_f64, 123.45);
steam_file_write_buffer("Save.bin", buff);
buffer_delete(buff);
```
The above code creates a buffer, writes some random data, saves the buffer into Steam Cloud and then deletes the buffer.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_share

With this function you can force your game to synchronize the given file with the Steam Cloud. This is not normally necessary due to the fact that the game will synchronize automatically at the end of the player's session, nor is it recommended by Steam, but it can be useful to ensure sensitive information is synchronized immediately. The function will return a value of 0 if it fails for whatever reason and a value greater than 0 if it succeeds.

<br>

**Syntax:**

> ```gml
> steam_file_share(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file synchronize.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (!steam_file_persisted("Save.txt"))
{
    steam_file_share("Save.txt");
}
```
The above code will check to see if a file has been stored to the Steam Cloud, and if it has not it will then synchronize it.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_delete

This function will delete the given file from the Steam Cloud. The function will return a value of 0 if it fails for whatever reason and a value greater than 0 if it succeeds.

<br>

**Syntax:**

> ```gml
> steam_file_delete(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file delete.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_file_exists("Save.txt"))
{
    steam_file_delete("Save.txt");
}
```
The above code will check to see if a file exists, and if it does, it deletes the file from the Steam Cloud.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_local_file_change

This function gets the changes in a local file.

<br>

**Syntax:**

> ```gml
> steam_get_local_file_change()
> ```

<br>

 <br>

<br>

**Returns:**

> [SteamLocalFileChange](cloud#steamlocalfilechange)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_local_file_change_count

This function gets the number of changes in a local file change event.

<br>

**Syntax:**

> ```gml
> steam_get_local_file_change_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_get_list

This function returns a list of all currently stored files in the user's cloud storage as an array, an empty array is returned on failure.

<br>

**Syntax:**

> ```gml
> steam_file_get_list()
> ```

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamCloudFileEntry](cloud#steamcloudfileentry)

<br>

**Example:**

```gml
var i = 0;
var _files = steam_file_get_list();
for (var i = 0, _len = array_length(_files); i < _len; ++i)
{
	var _file = _files[i];
	draw_text(50, 100 + i++ * 30, _file.file_name + " size is " + string(_file.file_size));
	// steam_file_delete(_file.file_name); // etc.
}
```
The above code will enumerate through all cloud files and draw their information on the screen.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_local_file_change

These constants are referenced by the following structs:

* [SteamLocalFileChange](cloud#steamlocalfilechange)

<br>

|Member|Description|
|----|----|
|`steam_local_file_change_invalid`|impossible value|
|`steam_local_file_change_updated`|file's contents were updated|
|`steam_local_file_change_deleted`|the file was deleted|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_local_file_path_type

These constants are referenced by the following structs:

* [SteamLocalFileChange](cloud#steamlocalfilechange)

<br>

|Member|Description|
|----|----|
|`steam_local_file_path_type_invalid`|An impossible value|
|`steam_local_file_path_type_absolute`|The absolute path to a file inside the Auto Cloud folder (should be your save folder, which means it should be already in the filesystem sandbox). Use [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) or any other function to read the file.|
|`steam_local_file_path_type_api_filename`|A file for the steam_file_* functions. Pass `name` to the steam_file_* functions.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamLocalFileChange

This struct provides details on what happened in a local file change.

This struct is referenced by the following functions:

* [steam_get_local_file_change](cloud#steam_get_local_file_change)

<br>

|Member|Type|Description|
|----|----|----|
|local_file_change|[steam_local_file_change](cloud#steam_local_file_change)|The type of change that happened to the file|
|file_path_type|[steam_local_file_path_type](cloud#steam_local_file_path_type)|The type of file path|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This is either a full path or an API filename.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamCloudFileEntry

This struct provides information about a file in a file list

This struct is referenced by the following functions:

* [steam_file_get_list](cloud#steam_file_get_list)

<br>

|Member|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The full name of the file|
|file_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the file in bytes|

=======
<a id="top"></a>

# **Cloud**

The Steam Cloud provides an easy and transparent remote file storage system for your game. All files written to disk using the cloud functions will be replicated to the Steam servers after the game exits. If the user then changes computers, the files will then be downloaded to the new computer before the game launches, meaning that the game can then access the files by reading them using the appropriate Steam functions. The Steam Client does the work of ensuring that the files are kept synchronized across all computers the user may be accessing.

> [!NOTE]
>
>  By default, the Cloud is not enabled for a game on Steamworks. it must be enabled previously from the 'Cloud' tab of the Steamworks game admin, where you should set the byte and file quota. The next time you publish your games Steamworks configuration, the Cloud storage will be ready to use.

## Functions

The following functions can be used to access the Steam Cloud from within GameMaker:

* [steam_is_cloud_enabled_for_app](cloud#steam_is_cloud_enabled_for_app)
* [steam_is_cloud_enabled_for_account](cloud#steam_is_cloud_enabled_for_account)
* [steam_get_quota_total](cloud#steam_get_quota_total)
* [steam_get_quota_free](cloud#steam_get_quota_free)
* [steam_file_exists](cloud#steam_file_exists)
* [steam_file_size](cloud#steam_file_size)
* [steam_file_persisted](cloud#steam_file_persisted)
* [steam_file_write](cloud#steam_file_write)
* [steam_file_write_file](cloud#steam_file_write_file)
* [steam_file_read](cloud#steam_file_read)
* [steam_file_read_buffer](cloud#steam_file_read_buffer)
* [steam_file_write_buffer](cloud#steam_file_write_buffer)
* [steam_file_share](cloud#steam_file_share)
* [steam_file_delete](cloud#steam_file_delete)
* [steam_get_local_file_change](cloud#steam_get_local_file_change)
* [steam_get_local_file_change_count](cloud#steam_get_local_file_change_count)
* [steam_file_get_list](cloud#steam_file_get_list)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [SteamLocalFileChange](cloud#steamlocalfilechange)
* [SteamCloudFileEntry](cloud#steamcloudfileentry)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [steam_local_file_change](cloud#steam_local_file_change)
* [steam_local_file_path_type](cloud#steam_local_file_path_type)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_is_cloud_enabled_for_app

With this function you can check to make sure that the Steam Cloud service is enabled for your game. It will return `true` if it is and `false` otherwise.

> [!WARNING]
>
>  This does not automatically mean that you can use the Cloud functions as the user can switch off Cloud synchronization from their Steam Client. You can check this using the function [steam_is_cloud_enabled_for_account](cloud#steam_is_cloud_enabled_for_account), but, even if it is disabled for the user (and enabled for the game), the functions will still work to store and retrieve data from a local copy of all files, it will just not upload them to the cloud on the game end, nor synchronize on the game start.

<br>

**Syntax:**

> ```gml
> steam_is_cloud_enabled_for_app()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_cloud_enabled_for_app())
{
    quota = steam_get_quota_total();
}
```
The above code checks to see if the Steam Cloud is enabled for the game and if so it gets the size of the storage quota and stores it in a variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_is_cloud_enabled_for_account

With this function you can check to make sure that the Steam Cloud service is enabled by the user in their Steam Client settings. It will return `true` if it is and `false` otherwise.

> [!WARNING]
>
>  This does not automatically mean that you can store data to the Cloud, as it will also have to have been enabled for your game (you can check this using the function [steam_is_cloud_enabled_for_app](cloud#steam_is_cloud_enabled_for_app)). If the Steam Cloud is enabled for your game, but the user has it switched off locally, you can still use the Cloud functions to store and retrieve data from a local copy of all files, it will just not upload them to the cloud on the game end, nor synchronize on the game start.

<br>

**Syntax:**

> ```gml
> steam_is_cloud_enabled_for_account()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_cloud_enabled_for_account())
{
    steam_file_share("Save.txt");
}
```
The above code checks to see if the user has the Steam Cloud enabled and if it returns `true`, it will then synchronize the given file.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_quota_total

When using the Steam Cloud to store and synchronize files, you must set up the *quota* of space that your game will need. This quota is enforced on each Cloud-enabled game, on a per-user-per-game basis, so, for example, if the quota for Game X is 1 megabyte, then each Steam account that owns Game X may store, at most, 1 megabyte of data associated with that game in the Cloud. Any other Cloud-enabled games that the user owns (say, Game Y) will not be affected by the data stored by Game X. The default quota for new Steamworks games is one gigabyte, but you can change this from the Steamworks control panel for your game.

> [!NOTE]
>
>  Once the quota is exhausted file writes will fail. If you think it may be possible for the quota to be exhausted for the user of your game, you should create code to handle it, as by doing nothing you leave users in a situation where they are unable to fix things and that will lead to a poor experience of your game.

<br>

**Syntax:**

> ```gml
> steam_get_quota_total()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_cloud_enabled_for_app())
{
    quota = steam_get_quota_total();
}
```
The above code checks to see if the Steam Cloud is enabled for the game and if so it gets the size of the storage quota and stores it in a variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_quota_free

With this function you can find out how much free space is left for the user of the Steam Cloud quota. The value returned is in *bytes*.

<br>

**Syntax:**

> ```gml
> steam_get_quota_free()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_is_cloud_enabled_for_app())
{
    quota = steam_get_quota_free();
}
```
The above code checks to see if the Steam Cloud is enabled for the game and if so it gets the size of the free storage space and stores it in a variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_exists

With this function you can check to see if a file from the Steam Cloud exists or not, with a return value of `true` if it exists, or `false` otherwise.

<br>

**Syntax:**

> ```gml
> steam_file_exists(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to check for.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_file_exists("Save.txt"))
{
    save_str = steam_file_read("Save.txt");
}
```
The above code checks to see if a file exists on the Steam Cloud and if it does, it opens it and reads its contents into the variable "save_str".

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_size

With this function you can check the size of a file stored on the Steam Cloud. The returned real number is the size, in bytes, of the file.

<br>

**Syntax:**

> ```gml
> steam_file_size(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to check the size of.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
file_bytes = steam_file_size("Save.txt");
```
The above code stores the size of a file from the Steam Cloud in the variable "file_bytes".

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_persisted

With this function you can check the given file to see if it has been synchronized with the Steam Cloud. A return value of `true` means that it is, while `false` means it is not.

<br>

**Syntax:**

> ```gml
> steam_file_persisted(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to check.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (!steam_file_persisted("Save.txt"))
{
    steam_file_share("Save.txt");
}
```
The above code will check to see if a file has been stored to the Steam Cloud, and if it has not it will then synchronize it.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_write

You can use this function to write data to a file, which will then be synchronized with the Steam Cloud when the user exits the game. if the file does not exist, this function will create it for you, and if it does already exist, it will overwrite any data that is already stored within the file with the new data string. The function will return a value of 0 if it fails for whatever reason and a value greater than 0 if it succeeds.

<br>

**Syntax:**

> ```gml
> steam_file_write(filename, data, size)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to write to.|
|data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The data to write (a string).|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the size of the data to be written.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _fname = "SaveData.txt";
var _data = string(global.Level) + "|" + string(global.Points) + "|" + string(global.HP);
var _len = string_length(_data);
steam_file_write_file(_fname, _data, _len);
```
The above code will prepare a number of local variables and then use them to write to (or create) a file which will then be synchronized with the Steam Cloud.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_write_file

With this function you can copy the contents of a locally saved file to a file that is synchronized with the Steam Cloud. The local file *must exist* before using this function, and it will return a value of 0 if it fails for whatever reason and a value greater than 0 if it succeeds.

<br>

**Syntax:**

> ```gml
> steam_file_write_file(steam_filename, local_filename)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Steam Cloud file to copy over.|
|local_filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local file to use to copy from.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_file_write_file("rm_koala.png", "Koala2.png");
```
The above code will copy the contents of the file "Koala2.png" to the Steam Cloud file "rm_koala.png".

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_read

This function will read the contents of the given file into a string which can later be parsed in your game.

<br>

**Syntax:**

> ```gml
> steam_file_read(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to read from.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
if steam_file_exists("Save.txt")
{
    save_str = steam_file_read("Save.txt");
}
```
The above code checks to see if a file exists on the Steam Cloud and if it does, it opens it and reads its contents into the variable "save_str".

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_read_buffer

This function will read the contents of the given file into a buffer. You can read contents into an existing buffer. Returns undefined on error and a buffer ID on success.

> [!WARNING]
>
>  As this function deals with buffers, you are responsible for deallocating the buffer with [buffer_delete](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) when you no longer need it, as this function will not do it for you. You will get a hard to debug memory leak if you don't delete the buffers you no longer need.

<br>

**Syntax:**

> ```gml
> steam_file_read_buffer(filename, bufferId=undefined, offset=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to read from.|
|bufferId|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|OPTIONAL: ID of the buffer to read into, or -1 to create a new one. You are responsible for calling buffer_delete in both cases.|
|offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|OPTIONAL: Offset at which to begin writing data into the buffer, if creating a new buffer this argument is ignored.|

<br>

 <br>

<br>

**Returns:**

> [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var buff = steam_file_read_buffer("Save.bin");
if (!is_undefined(buff)) {
    buffer_seek(buff, buffer_seek_start, 0);
    var number = buffer_read(buff, buffer_s32);
    var str = buffer_read(buff, buffer_string);
    buffer_delete(buff);
}
```
The above code reads the file "Save.bin" into a buffer and then deletes it.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_write_buffer

You can use this function to write data to a file, which will then be synchronized with the Steam Cloud when the user exits the game. if the file does not exist, this function will create it for you, and if it does already exist, it will overwrite any data that is already stored within the file with the new data. The function will return false if it fails for whatever reason and true if it succeeds.

> [!WARNING]
>
>  As this function deals with buffers, you are responsible for deallocating the buffer with [buffer_delete](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) when you no longer need it, as this function will not do it for you. You will get a hard to debug memory leak if you don't delete the buffers you no longer need.

<br>

**Syntax:**

> ```gml
> steam_file_write_buffer(filename, bufferId)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to write or create.|
|bufferId|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|ID of the buffer to read from, any seek positions are ignored and the buffer will be read in full.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var buff = buffer_create(1, buffer_grow, 1);
buffer_write(buff, buffer_string, "hampsterdance");
buffer_write(buff, buffer_f64, 420.69);
steam_file_write_buffer("Save.bin", buff);
buffer_delete(buff);
```
The above code creates a buffer, writes some random data, saves the buffer into Steam Cloud and then deletes the buffer.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_share

With this function you can force your game to synchronize the given file with the Steam Cloud. This is not normally necessary due to the fact that the game will synchronize automatically at the end of the player's session, nor is it recommended by Steam, but it can be useful to ensure sensitive information is synchronized immediately. The function will return a value of 0 if it fails for whatever reason and a value greater than 0 if it succeeds.

<br>

**Syntax:**

> ```gml
> steam_file_share(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file synchronize.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (!steam_file_persisted("Save.txt"))
{
    steam_file_share("Save.txt");
}
```
The above code will check to see if a file has been stored to the Steam Cloud, and if it has not it will then synchronize it.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_delete

This function will delete the given file from the Steam Cloud. The function will return a value of 0 if it fails for whatever reason and a value greater than 0 if it succeeds.

<br>

**Syntax:**

> ```gml
> steam_file_delete(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file delete.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (steam_file_exists("Save.txt"))
{
    steam_file_delete("Save.txt");
}
```
The above code will check to see if a file exists, and if it does, it deletes the file from the Steam Cloud.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_local_file_change

This function gets the changes in a local file.

<br>

**Syntax:**

> ```gml
> steam_get_local_file_change()
> ```

<br>

 <br>

<br>

**Returns:**

> [SteamLocalFileChange](cloud#steamlocalfilechange)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_get_local_file_change_count

This function gets the number of changes in a local file change event.

<br>

**Syntax:**

> ```gml
> steam_get_local_file_change_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_file_get_list

This function returns a list of all currently stored files in the user's cloud storage as an array, an empty array is returned on failure.

<br>

**Syntax:**

> ```gml
> steam_file_get_list()
> ```

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamCloudFileEntry](cloud#steamcloudfileentry)

<br>

**Example:**

```gml
var i = 0;
var _files = steam_file_get_list();
for (var i = 0, _len = array_length(_files); i < _len; ++i)
{
	var _file = _files[i];
	draw_text(50, 100 + i++ * 30, _file.file_name + " size is " + string(_file.file_size));
	// steam_file_delete(_file.file_name); // etc.
}
```
The above code will enumerate through all cloud files and draw their information on the screen.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_local_file_change

These constants are referenced by the following structs:

* [SteamLocalFileChange](cloud#steamlocalfilechange)

<br>

|Member|Description|
|----|----|
|`steam_local_file_change_invalid`|impossible value|
|`steam_local_file_change_updated`|file's contents were updated|
|`steam_local_file_change_deleted`|the file was deleted|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_local_file_path_type

These constants are referenced by the following structs:

* [SteamLocalFileChange](cloud#steamlocalfilechange)

<br>

|Member|Description|
|----|----|
|`steam_local_file_path_type_invalid`|An impossible value|
|`steam_local_file_path_type_absolute`|The absolute path to a file inside the Auto Cloud folder (should be your save folder, which means it should be already in the filesystem sandbox). Use [buffer_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_load.htm) or any other function to read the file.|
|`steam_local_file_path_type_api_filename`|A file for the steam_file_* functions. Pass `name` to the steam_file_* functions.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamLocalFileChange

This struct provides details on what happened in a local file change.

This struct is referenced by the following functions:

* [steam_get_local_file_change](cloud#steam_get_local_file_change)

<br>

|Member|Type|Description|
|----|----|----|
|local_file_change|[steam_local_file_change](cloud#steam_local_file_change)|The type of change that happened to the file|
|file_path_type|[steam_local_file_path_type](cloud#steam_local_file_path_type)|The type of file path|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This is either a full path or an API filename.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamCloudFileEntry

This struct provides information about a file in a file list

This struct is referenced by the following functions:

* [steam_file_get_list](cloud#steam_file_get_list)

<br>

|Member|Type|Description|
|----|----|----|
|file_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The full name of the file|
|file_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the file in bytes|

>>>>>>> origin/master
<br>