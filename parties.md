<a id="top"></a>

# **Parties**

> **Steamworks Interface**: [ISteamParties](https://partner.steamgames.com/doc/api/isteamparties)

The Parties module exposes Steam's party beacon API. Party beacons let a game advertise open party slots in Steam locations, let other users discover those beacons through Steam, and return a connection string when a user joins.

## Beacon locations

These functions query locations where the local user can post a party beacon:

* [steam_parties_get_num_available_beacon_locations](parties#steam_parties_get_num_available_beacon_locations)
* [steam_parties_get_available_beacon_locations](parties#steam_parties_get_available_beacon_locations)
* [steam_parties_get_beacon_location_data](parties#steam_parties_get_beacon_location_data)

## Hosting beacons

These functions create and manage the local user's party beacon:

* [steam_parties_create_beacon](parties#steam_parties_create_beacon)
* [steam_parties_on_reservation_completed](parties#steam_parties_on_reservation_completed)
* [steam_parties_change_num_open_slots](parties#steam_parties_change_num_open_slots)
* [steam_parties_destroy_beacon](parties#steam_parties_destroy_beacon)

## Joining beacons

These functions browse and join party beacons visible to the local user:

* [steam_parties_get_num_active_beacons](parties#steam_parties_get_num_active_beacons)
* [steam_parties_get_beacon_by_index](parties#steam_parties_get_beacon_by_index)
* [steam_parties_get_beacon_details](parties#steam_parties_get_beacon_details)
* [steam_parties_join_party](parties#steam_parties_join_party)

## Constants

These enums are used by the Parties module:

* [STEAM_PARTIES_BEACON_LOCATION](parties#steam_parties_beacon_location)
* [STEAM_PARTIES_BEACON_LOCATION_DATA](parties#steam_parties_beacon_location_data)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_get_num_available_beacon_locations

> **Steamworks Function**: [ISteamParties::GetNumAvailableBeaconLocations](https://partner.steamgames.com/doc/api/isteamparties#GetNumAvailableBeaconLocations)

This function returns the number of Steam locations where the local user can post a party beacon. Use the returned `count` to size UI and to decide whether [steam_parties_get_available_beacon_locations](parties#steam_parties_get_available_beacon_locations) has anything useful to return.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_parties_get_num_available_beacon_locations()
> ```

<br>

**Returns:**

> [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)

A struct containing `ok` ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) and `count` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)). `count` is `0` when `ok` is `false`.

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when Steam updates the list of locations where the local user can post a party beacon.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_parties_available_beacon_locations_updated"`.|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of available beacon locations after the update.|

<br>

**Example:**

```gml
var _locations = steam_parties_get_num_available_beacon_locations();
if (_locations.ok && _locations.count > 0)
{
    show_debug_message("Party beacon locations: " + string(_locations.count));
}
```
The above code checks whether Steam has any locations where this user can advertise a party.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_get_available_beacon_locations

> **Steamworks Function**: [ISteamParties::GetAvailableBeaconLocations](https://partner.steamgames.com/doc/api/isteamparties#GetAvailableBeaconLocations)

This function returns the Steam locations where the local user can post a party beacon. The `location_types` and `location_ids` arrays use matching indexes, so `location_types[i]` and `location_ids[i]` describe the same location.

<br>

**Syntax:**

> ```gml
> steam_parties_get_available_beacon_locations()
> ```

<br>

**Returns:**

> [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)

A struct containing `ok` ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)), `count` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)), `location_types` ([Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)), and `location_ids` ([Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)). The `location_types` array contains real-valued location types. The `location_ids` array contains int64 location IDs.

<br>

**Example:**

```gml
var _locations = steam_parties_get_available_beacon_locations();
if (_locations.ok)
{
    for (var i = 0; i < _locations.count; i++)
    {
        var _type = _locations.location_types[i];
        var _id = _locations.location_ids[i];
        var _name = steam_parties_get_beacon_location_data(_type, _id, STEAM_PARTIES_BEACON_LOCATION_DATA.DATA_NAME);
        show_debug_message("Beacon location: " + _name);
    }
}
```
The above code lists every location returned by Steam and reads the display name for each one.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_get_num_active_beacons

> **Steamworks Function**: [ISteamParties::GetNumActiveBeacons](https://partner.steamgames.com/doc/api/isteamparties#GetNumActiveBeacons)

This function returns the number of active party beacons visible to the local user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_parties_get_num_active_beacons()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when Steam updates the visible active beacon list.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_parties_active_beacons_updated"`.|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of active beacons after the update.|

<br>

**Example:**

```gml
var _count = steam_parties_get_num_active_beacons();
for (var i = 0; i < _count; i++)
{
    var _beacon_id = steam_parties_get_beacon_by_index(i);
    var _details = steam_parties_get_beacon_details(_beacon_id);
    if (_details.ok)
    {
        show_debug_message("Beacon metadata: " + _details.metadata);
    }
}
```
The above code iterates through the active beacons visible to the local user.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_get_beacon_by_index

> **Steamworks Function**: [ISteamParties::GetBeaconByIndex](https://partner.steamgames.com/doc/api/isteamparties#GetBeaconByIndex)

This function returns the beacon ID at the given active-beacon index. Valid indexes are from `0` to one less than the value returned by [steam_parties_get_num_active_beacons](parties#steam_parties_get_num_active_beacons).

<br>

**Syntax:**

> ```gml
> steam_parties_get_beacon_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The active beacon index.|

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _beacon_id = steam_parties_get_beacon_by_index(0);
if (_beacon_id != 0)
{
    steam_parties_join_party(_beacon_id);
}
```
The above code requests to join the first active beacon, if one exists.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_get_beacon_details

> **Steamworks Function**: [ISteamParties::GetBeaconDetails](https://partner.steamgames.com/doc/api/isteamparties#GetBeaconDetails)

This function returns details for a visible active party beacon.

<br>

**Syntax:**

> ```gml
> steam_parties_get_beacon_details(beacon_id)
> ```

|Argument|Type|Description|
|----|----|----|
|beacon_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The beacon ID returned by [steam_parties_get_beacon_by_index](parties#steam_parties_get_beacon_by_index).|

<br>

**Returns:**

> [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)

A struct containing `ok` ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)), `beacon_owner_steam_id` ([Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)), `location_type` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)), `location_id` ([Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)), and `metadata` ([String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)). The ID fields are `0` and `metadata` is an empty string when `ok` is `false`.

<br>

**Example:**

```gml
var _details = steam_parties_get_beacon_details(beacon_id);
if (_details.ok)
{
    show_debug_message("Beacon owner: " + string(_details.beacon_owner_steam_id));
    show_debug_message("Beacon metadata: " + _details.metadata);
}
```
The above code reads the owner and metadata for a beacon.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_get_beacon_location_data

> **Steamworks Function**: [ISteamParties::GetBeaconLocationData](https://partner.steamgames.com/doc/api/isteamparties#GetBeaconLocationData)

This function returns a display string for a beacon location, such as its name or icon URL.

<br>

**Syntax:**

> ```gml
> steam_parties_get_beacon_location_data(location_type, location_id, data_kind)
> ```

|Argument|Type|Description|
|----|----|----|
|location_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Beacon location type.|
|location_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Beacon location ID.|
|data_kind|[STEAM_PARTIES_BEACON_LOCATION_DATA](parties#steam_parties_beacon_location_data)|The location data field to read.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _locations = steam_parties_get_available_beacon_locations();
if (_locations.ok && _locations.count > 0)
{
    var _name = steam_parties_get_beacon_location_data(
        _locations.location_types[0],
        _locations.location_ids[0],
        STEAM_PARTIES_BEACON_LOCATION_DATA.DATA_NAME
    );
}
```
The above code reads the display name for the first available beacon location.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_create_beacon

> **Steamworks Function**: [ISteamParties::CreateBeacon](https://partner.steamgames.com/doc/api/isteamparties#CreateBeacon)

This function starts creating a party beacon at a Steam location. Steam shows the beacon in that location and lets up to `open_slots` users reserve a place in the party. Only one beacon can be active for the local process at a time.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_parties_create_beacon(open_slots, location_type, location_id, connect_string, metadata)
> ```

|Argument|Type|Description|
|----|----|----|
|open_slots|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of open reservation slots.|
|location_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Beacon location type returned by [steam_parties_get_available_beacon_locations](parties#steam_parties_get_available_beacon_locations).|
|location_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Beacon location ID returned by [steam_parties_get_available_beacon_locations](parties#steam_parties_get_available_beacon_locations).|
|connect_string|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|String passed to users who join through this beacon.|
|metadata|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Metadata visible to users browsing beacons.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when Steam completes the create-beacon request.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_parties_create_beacon"`.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether Steam created the beacon successfully.|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam `EResult` value for the operation.|
|beacon_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|ID of the created beacon.|

<br>

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when a user reserves a slot in one of the local user's party beacons. After the user has connected to the game, call [steam_parties_on_reservation_completed](parties#steam_parties_on_reservation_completed).

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_parties_reservation_notification"`.|
|beacon_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Beacon ID that received the reservation.|
|joiner_steam_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam ID of the user who reserved a slot.|

<br>

**Example:**

```gml
var _locations = steam_parties_get_available_beacon_locations();
if (_locations.ok && _locations.count > 0)
{
    steam_parties_create_beacon(
        3,
        _locations.location_types[0],
        _locations.location_ids[0],
        "join:127.0.0.1:7777",
        "Public party"
    );
}
```
The above code creates a party beacon at the first available Steam location.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_on_reservation_completed

> **Steamworks Function**: [ISteamParties::OnReservationCompleted](https://partner.steamgames.com/doc/api/isteamparties#OnReservationCompleted)

This function tells Steam that the game accepted a user who reserved a slot through a beacon. Call it after handling a `"steam_parties_reservation_notification"` event and after the user has connected to the game.

<br>

**Syntax:**

> ```gml
> steam_parties_on_reservation_completed(beacon_id, user_steam_id)
> ```

|Argument|Type|Description|
|----|----|----|
|beacon_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Beacon ID from the reservation notification.|
|user_steam_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam ID of the user whose reservation was completed.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (async_load[? "event_type"] == "steam_parties_reservation_notification")
{
    var _beacon_id = async_load[? "beacon_id"];
    var _joiner = async_load[? "joiner_steam_id"];
    steam_parties_on_reservation_completed(_beacon_id, _joiner);
}
```
The above code acknowledges a completed reservation after receiving Steam's notification.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_destroy_beacon

> **Steamworks Function**: [ISteamParties::DestroyBeacon](https://partner.steamgames.com/doc/api/isteamparties#DestroyBeacon)

This function destroys a party beacon created by the local user.

<br>

**Syntax:**

> ```gml
> steam_parties_destroy_beacon(beacon_id)
> ```

|Argument|Type|Description|
|----|----|----|
|beacon_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The beacon ID to destroy.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
steam_parties_destroy_beacon(global.beacon_id);
```
The above code stops advertising the stored party beacon.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_change_num_open_slots

> **Steamworks Function**: [ISteamParties::ChangeNumOpenSlots](https://partner.steamgames.com/doc/api/isteamparties#ChangeNumOpenSlots)

This function starts updating the number of open reservation slots on a party beacon. Call it when users join or leave through another route so Steam can advertise the current number of available slots.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_parties_change_num_open_slots(beacon_id, open_slots)
> ```

|Argument|Type|Description|
|----|----|----|
|beacon_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The beacon ID to update.|
|open_slots|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|New number of open reservation slots.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when Steam completes the open-slot update request.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_parties_change_num_open_slots"`.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether Steam updated the slot count successfully.|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam `EResult` value for the operation.|

<br>

**Example:**

```gml
steam_parties_change_num_open_slots(global.beacon_id, 2);
```
The above code updates an existing beacon to advertise two open slots.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_parties_join_party

> **Steamworks Function**: [ISteamParties::JoinParty](https://partner.steamgames.com/doc/api/isteamparties#JoinParty)

This function starts a request to join the party advertised by a beacon. If Steam accepts the join, the async event includes the beacon owner's Steam ID and the connection string supplied by the host.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm).

<br>

**Syntax:**

> ```gml
> steam_parties_join_party(beacon_id)
> ```

|Argument|Type|Description|
|----|----|----|
|beacon_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The beacon ID to join.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Steam Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm)

This event is triggered when Steam completes the join-party request.

|Key|Type|Description|
|----|----|----|
|event_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"steam_parties_join_party"`.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether Steam accepted the join request.|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam `EResult` value for the operation.|
|beacon_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Beacon ID that was joined.|
|beacon_owner_steam_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Steam ID of the beacon owner.|
|connect_string|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Connection string supplied by the beacon owner.|

<br>

**Example:**

```gml
steam_parties_join_party(beacon_id);
```

```gml
if (async_load[? "event_type"] == "steam_parties_join_party" && async_load[? "success"])
{
    var _connect_string = async_load[? "connect_string"];
    show_debug_message("Connect with: " + _connect_string);
}
```
The above code requests to join a beacon and handles the connection string returned by Steam.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# STEAM_PARTIES_BEACON_LOCATION

> **Steamworks Enumeration**: [ESteamPartyBeaconLocationType](https://partner.steamgames.com/doc/api/isteamparties#ESteamPartyBeaconLocationType)

This enum contains the location types used by party beacon locations.

<br>

|Member|Description|
|----|----|
|`TYPE_INVALID`|Invalid location type.|
|`CHAT_GROUP`|Steam chat group location.|
|`TYPE_MAX`|Sentinel value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# STEAM_PARTIES_BEACON_LOCATION_DATA

> **Steamworks Enumeration**: [ESteamPartyBeaconLocationData](https://partner.steamgames.com/doc/api/isteamparties#ESteamPartyBeaconLocationData)

This enum contains the data fields that can be read with [steam_parties_get_beacon_location_data](parties#steam_parties_get_beacon_location_data).

These constants are referenced by the following functions:

* [steam_parties_get_beacon_location_data](parties#steam_parties_get_beacon_location_data)

<br>

|Member|Description|
|----|----|
|`DATA_INVALID`|Invalid data field.|
|`DATA_NAME`|Display name for the location.|
|`ICON_URL_SMALL`|Small icon URL for the location.|
|`ICON_URL_MEDIUM`|Medium icon URL for the location.|
|`ICON_URL_LARGE`|Large icon URL for the location.|

<br>


---
