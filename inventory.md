<a id="top"></a>

# **Inventory**

> **Steamworks Interface**: [ISteamInventory](https://partner.steamgames.com/doc/api/ISteamInventory)

The Inventory module contains functions, constants and structures that allow you to use the [Steam Inventory Service](https://partner.steamgames.com/doc/features/inventory).

> [!WARNING]
>
>  The Steamworks SDK limits the number of items that can be read from one stack to 65535.
> This is a limitation of the SDK rather than of the extension: the data type used for the `m_unQuantity` member of [SteamItemDetails_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamItemDetails_t) is uint16, which can hold a maximum value of 65535.
> 
> Since the limitation is per stack, you can work around it by transferring any amount over 65535 to a new stack using the function [steam_inventory_transfer_item_quantity](inventory#steam_inventory_transfer_item_quantity) and add the necessary logic to your game that keeps track of the excess amount on the second stack.
> For example, an amount of 100000 would be divided over two stacks as follows: the first stack holds 65535, the other the remaining 34465.

## Functions

These are the functions of the Inventory module:

* [steam_inventory_add_promo_item](inventory#steam_inventory_add_promo_item)
* [steam_inventory_add_promo_items](inventory#steam_inventory_add_promo_items)
* [steam_inventory_check_result_steam_id](inventory#steam_inventory_check_result_steam_id)
* [steam_inventory_consume_item](inventory#steam_inventory_consume_item)
* [steam_inventory_deserialize_result](inventory#steam_inventory_deserialize_result)
* [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result)
* [steam_inventory_exchange_items](inventory#steam_inventory_exchange_items)
* [steam_inventory_generate_items](inventory#steam_inventory_generate_items)
* [steam_inventory_get_all_items](inventory#steam_inventory_get_all_items)
* [steam_inventory_get_result_items](inventory#steam_inventory_get_result_items)
* [steam_inventory_get_result_status](inventory#steam_inventory_get_result_status)
* [steam_inventory_get_result_timestamp](inventory#steam_inventory_get_result_timestamp)
* [steam_inventory_request_eligible_promo_item_definition_ids](inventory#steam_inventory_request_eligible_promo_item_definition_ids)
* [steam_inventory_get_eligible_promo_item_definition_ids](inventory#steam_inventory_get_eligible_promo_item_definition_ids)
* [steam_inventory_load_item_definitions](inventory#steam_inventory_load_item_definitions)
* [steam_inventory_get_item_definition_ids](inventory#steam_inventory_get_item_definition_ids)
* [steam_inventory_get_items_by_id](inventory#steam_inventory_get_items_by_id)
* [steam_inventory_serialize_result](inventory#steam_inventory_serialize_result)
* [steam_inventory_get_result_item_property_keys_array](inventory#steam_inventory_get_result_item_property_keys_array)
* [steam_inventory_get_result_item_property](inventory#steam_inventory_get_result_item_property)
* [steam_inventory_start_purchase](inventory#steam_inventory_start_purchase)
* [steam_inventory_request_prices](inventory#steam_inventory_request_prices)
* [steam_inventory_get_num_items_with_prices](inventory#steam_inventory_get_num_items_with_prices)
* [steam_inventory_get_items_with_prices](inventory#steam_inventory_get_items_with_prices)
* [steam_inventory_start_update_properties](inventory#steam_inventory_start_update_properties)
* [steam_inventory_remove_property](inventory#steam_inventory_remove_property)
* [steam_inventory_set_property_string](inventory#steam_inventory_set_property_string)
* [steam_inventory_set_property_bool](inventory#steam_inventory_set_property_bool)
* [steam_inventory_set_property_int64](inventory#steam_inventory_set_property_int64)
* [steam_inventory_set_property_float](inventory#steam_inventory_set_property_float)
* [steam_inventory_submit_update_properties](inventory#steam_inventory_submit_update_properties)
* [steam_inventory_transfer_item_quantity](inventory#steam_inventory_transfer_item_quantity)
* [steam_inventory_trigger_item_drop](inventory#steam_inventory_trigger_item_drop)
* [steam_inventory_grant_promo_items](inventory#steam_inventory_grant_promo_items)
* [steam_inventory_get_item_definition_property](inventory#steam_inventory_get_item_definition_property)
* [steam_inventory_get_item_definition_property_keys](inventory#steam_inventory_get_item_definition_property_keys)
* [steam_inventory_get_item_price](inventory#steam_inventory_get_item_price)
* [steam_inventory_set_callback_result_ready](inventory#steam_inventory_set_callback_result_ready)
* [steam_inventory_clear_callback_result_ready](inventory#steam_inventory_clear_callback_result_ready)
* [steam_inventory_set_callback_full_update](inventory#steam_inventory_set_callback_full_update)
* [steam_inventory_clear_callback_full_update](inventory#steam_inventory_clear_callback_full_update)
* [steam_inventory_set_callback_definition_update](inventory#steam_inventory_set_callback_definition_update)
* [steam_inventory_clear_callback_definition_update](inventory#steam_inventory_clear_callback_definition_update)

## Constants

These are the constants and enums of the Inventory module:

* [SteamInventoryItemFlags](inventory#steaminventoryitemflags)

## Structs

These are the structs of the Inventory module:

* [SteamInventoryItemDefQuantity](inventory#steaminventoryitemdefquantity)
* [SteamInventoryItemInstanceQuantity](inventory#steaminventoryiteminstancequantity)
* [SteamInventoryItemWithPrice](inventory#steaminventoryitemwithprice)
* [SteamInventoryItemDetails](inventory#steaminventoryitemdetails)
* [SteamInventoryDeserializeResult](inventory#steaminventorydeserializeresult)
* [SteamInventoryItemPrice](inventory#steaminventoryitemprice)
* [SteamInventoryResultReady](inventory#steaminventoryresultready)
* [SteamInventoryFullUpdate](inventory#steaminventoryfullupdate)
* [SteamInventoryStartPurchaseResult](inventory#steaminventorystartpurchaseresult)
* [SteamInventoryEligiblePromoItemDefIdsResult](inventory#steaminventoryeligiblepromoitemdefidsresult)
* [SteamInventoryRequestPricesResult](inventory#steaminventoryrequestpricesresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_add_promo_item

> **Steamworks Function**: [ISteamInventory::AddPromoItem](https://partner.steamgames.com/doc/api/ISteamInventory#AddPromoItem)

This function grants a specific one-time promotional item to the current user.

This can be safely called from the client because the items it can grant can be locked down via policies in the itemdefs. One of the primary scenarios for this call is to grant an item to users who also own a specific other game. This can be useful if your game has custom UI for showing a specific promo item to the user otherwise if you want to grant multiple promotional items then use [steam_inventory_add_promo_items](inventory#steam_inventory_add_promo_items) or [steam_inventory_grant_promo_items](inventory#steam_inventory_grant_promo_items).

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_add_promo_item(item_def_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|item_def_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item definition id to grant the player.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory result handle

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_add_promo_items

> **Steamworks Function**: [ISteamInventory::AddPromoItems](https://partner.steamgames.com/doc/api/ISteamInventory#AddPromoItems)

This function grants a specific one-time promotional item to the current user.

This can be safely called from the client because the items it can grant can be locked down via policies in the itemdefs. One of the primary scenarios for this call is to grant an item to users who also own a specific other game. If you want to grant a single promotional item then use [steam_inventory_add_promo_item](inventory#steam_inventory_add_promo_item). If you want to grant all possible promo items then use [steam_inventory_grant_promo_items](inventory#steam_inventory_grant_promo_items).

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_add_promo_items(item_def_ids, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|item_def_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The list of items to grant the user.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory result handle

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_check_result_steam_id

> **Steamworks Function**: [ISteamInventory::CheckResultSteamID](https://partner.steamgames.com/doc/api/ISteamInventory#CheckResultSteamID)

This function checks whether an inventory result handle belongs to the specified Steam ID.

This is important when using [steam_inventory_deserialize_result](inventory#steam_inventory_deserialize_result), to verify that a remote player is not pretending to have a different user's inventory.

<br>

**Syntax:**

> ```gml
> steam_inventory_check_result_steam_id(result_handle, steam_id_expected)
> ```

|Argument|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The inventory result handle to check the Steam ID on.|
|steam_id_expected|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID to verify.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_consume_item

> **Steamworks Function**: [ISteamInventory::ConsumeItem](https://partner.steamgames.com/doc/api/ISteamInventory#ConsumeItem)

This function consumes items from a user's inventory. If the quantity of the given item goes to zero, it is permanently removed.

Once an item is removed it cannot be recovered. This is not for the faint of heart - if your game implements item removal at all, a high-friction UI confirmation process is highly recommended.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_consume_item(item_instance_id, quantity, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|item_instance_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item instance id to consume.|
|quantity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of items in that stack to consume.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory result handle

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_deserialize_result

> **Steamworks Function**: [ISteamInventory::DeserializeResult](https://partner.steamgames.com/doc/api/ISteamInventory#DeserializeResult)

This function deserializes a result set and verifies the signature bytes.

You should call [steam_inventory_check_result_steam_id](inventory#steam_inventory_check_result_steam_id) on the result handle when it completes to verify that a remote player is not pretending to have a different user's inventory.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

<br>

**Syntax:**

> ```gml
> steam_inventory_deserialize_result(data, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer holding the data to deserialise.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The length of the data, in bytes. Defaults to the buffer size minus the offset.|

<br>

**Returns:**

> [SteamInventoryDeserializeResult](inventory#steaminventorydeserializeresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_destroy_result

> **Steamworks Function**: [ISteamInventory::DestroyResult](https://partner.steamgames.com/doc/api/ISteamInventory#DestroyResult)

This function destroys a result handle and frees all associated memory.

<br>

**Syntax:**

> ```gml
> steam_inventory_destroy_result(result_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The inventory result handle to destroy.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_exchange_items

> **Steamworks Function**: [ISteamInventory::ExchangeItems](https://partner.steamgames.com/doc/api/ISteamInventory#ExchangeItems)

This function grants one item in exchange for a set of other items.

This can be used to implement crafting recipes or transmutations, or items which unpack themselves into other items (e.g., a chest).

See the [Steam Inventory Schema](https://partner.steamgames.com/doc/features/inventory/schema) documentation for more details.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_exchange_items(generate_items, destroy_items, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|generate_items|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamInventoryItemDefQuantity](inventory#steaminventoryitemdefquantity)|An array of structs holding itemdef IDs with their corresponding quantities.|
|destroy_items|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamInventoryItemInstanceQuantity](inventory#steaminventoryiteminstancequantity)|An array of structs holding item instance IDs with their corresponding quantities.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory result handle

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_generate_items

> **Steamworks Function**: [ISteamInventory::GenerateItems](https://partner.steamgames.com/doc/api/ISteamInventory#GenerateItems)

This function grants specific items to the current user, for developers only.

This API is only intended for prototyping - it is only usable by Steam accounts that belong to the publisher group for your game.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_generate_items(items, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|items|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamInventoryItemDefQuantity](inventory#steaminventoryitemdefquantity)|An array of structs holding items to give to the user.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory result handle

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_all_items

> **Steamworks Function**: [ISteamInventory::GetAllItems](https://partner.steamgames.com/doc/api/ISteamInventory#GetAllItems)

This function starts retrieving all items in the current user's inventory.

> [!NOTE]
>
>  Calls to this function are subject to rate limits and may return cached results if called too frequently. It is suggested that you call this function only when you are about to display the user's full inventory, or if you expect that the inventory may have changed.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_all_items()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory result handle

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_result_items

> **Steamworks Function**: [ISteamInventory::GetResultItems](https://partner.steamgames.com/doc/api/ISteamInventory#GetResultItems)

This function gets the items associated with an inventory result handle.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_result_items(result_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The inventory result handle to get the items for.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamInventoryItemDetails](inventory#steaminventoryitemdetails)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_result_status

> **Steamworks Function**: [ISteamInventory::GetResultStatus](https://partner.steamgames.com/doc/api/ISteamInventory#GetResultStatus)

This function finds out the status of an asynchronous inventory result handle.

This is a polling equivalent to registering a callback function for [SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t) (see [steam_inventory_set_callback_result_ready](inventory#steam_inventory_set_callback_result_ready)).

<br>

**Syntax:**

> ```gml
> steam_inventory_get_result_status(result_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The inventory result handle to get the status for.|

<br>

**Returns:**

> [SteamApiResult](api#steamapiresult)

Whether the call was successful or not.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_result_timestamp

> **Steamworks Function**: [ISteamInventory::GetResultTimestamp](https://partner.steamgames.com/doc/api/ISteamInventory#GetResultTimestamp)

This function gets the server time at which the result was generated. (as Unix epoch time (Time since Jan 1st, 1970))

You can compare this value against [steam_utils_get_server_real_time](utils#steam_utils_get_server_real_time) to determine the age of the result.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_result_timestamp(result_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The inventory result handle to get the timestamp for.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_request_eligible_promo_item_definition_ids

> **Steamworks Function**: [ISteamInventory::RequestEligiblePromoItemDefinitionsIDs](https://partner.steamgames.com/doc/api/ISteamInventory#RequestEligiblePromoItemDefinitionsIDs)

This function requests the list of "eligible" promo items that can be manually granted to the local user. These are promo items of type "manual" that won't be granted automatically.

> [!NOTE]
>
>  You must call this and wait for its callback before calling [steam_inventory_get_eligible_promo_item_definition_ids](inventory#steam_inventory_get_eligible_promo_item_definition_ids) - there is no offset/cursor parameter, this just primes Steam's client-side cache for the local user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_request_eligible_promo_item_definition_ids(callback)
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

> **Steamworks Callback**: [ISteamInventory::SteamInventoryEligiblePromoItemDefIDs_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryEligiblePromoItemDefIDs_t)

Returned after [steam_inventory_request_eligible_promo_item_definition_ids](inventory#steam_inventory_request_eligible_promo_item_definition_ids) is called.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryEligiblePromoItemDefIdsResult](inventory#steaminventoryeligiblepromoitemdefidsresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_eligible_promo_item_definition_ids

> **Steamworks Function**: [ISteamInventory::GetEligiblePromoItemDefinitionIDs](https://partner.steamgames.com/doc/api/ISteamInventory#GetEligiblePromoItemDefinitionIDs)

This function gets the list of item definition ids that a user can be granted.

You should call this while handling a [SteamInventoryEligiblePromoItemDefIDs_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryEligiblePromoItemDefIDs_t) call result to pull out the item definition ids.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_eligible_promo_item_definition_ids(max_item_defs)
> ```

|Argument|Type|Description|
|----|----|----|
|max_item_defs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of item definition ids to retrieve.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_load_item_definitions

> **Steamworks Function**: [ISteamInventory::LoadItemDefinitions](https://partner.steamgames.com/doc/api/ISteamInventory#LoadItemDefinitions)

This function triggers an asynchronous load and refresh of item definitions.

Item definitions are a mapping of "definition IDs" (integers between 1 and 999999999) to a set of string properties. Some of these properties are required to display items on the Steam community web site. Other properties can be defined by applications. There is no reason to call this function if your game hardcoded the numeric definition IDs (e.g. purple face mask = 20, blue weapon mod = 55) and does not allow for adding new item types without a client patch.

Note that the completion of the load is signalled through the callback set with [steam_inventory_set_callback_definition_update](inventory#steam_inventory_set_callback_definition_update).

<br>

**Syntax:**

> ```gml
> steam_inventory_load_item_definitions()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

This call will always return true.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_item_definition_ids

> **Steamworks Function**: [ISteamInventory::GetItemDefinitionIDs](https://partner.steamgames.com/doc/api/ISteamInventory#GetItemDefinitionIDs)

This function returns the set of all item definition IDs which are defined in the App Admin panel of the Steamworks website.

These item definitions may not necessarily be contiguous integers.

This should be called in response to a [SteamInventoryDefinitionUpdate_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryDefinitionUpdate_t) callback. There is no reason to call this function if your game hardcodes the numeric definition IDs (eg, purple face mask = 20, blue weapon mod = 55) and does not allow for adding new item types without a client patch.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_item_definition_ids(max_item_defs)
> ```

|Argument|Type|Description|
|----|----|----|
|max_item_defs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of item definition ids to retrieve.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_items_by_id

> **Steamworks Function**: [ISteamInventory::GetItemsByID](https://partner.steamgames.com/doc/api/ISteamInventory#GetItemsByID)

This function gets the state of a subset of the current user's inventory.

The subset is specified by an array of item instance IDs.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_get_items_by_id(item_instance_ids, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|item_instance_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A list of the item instance ids to update the state of.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_serialize_result

> **Steamworks Function**: [ISteamInventory::SerializeResult](https://partner.steamgames.com/doc/api/ISteamInventory#SerializeResult)

This function serialises a result set with a short signature which can't be forged or replayed across different game sessions.

A result set can be serialised on the local client, transmitted to other players via your game networking, and deserialised by the remote players. This is a secure way of preventing hackers from lying about posessing rare/high-value items. Serialises a result set with signature bytes to an output buffer. The size of a serialised result depends on the number of items which are being serialised. When securely transmitting items to other players, it is recommended to use [steam_inventory_get_items_by_id](inventory#steam_inventory_get_items_by_id) first to create a minimal result set.

<br>

**Syntax:**

> ```gml
> steam_inventory_serialize_result(result_handle, out_data)
> ```

|Argument|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The inventory result handle to serialise.|
|out_data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer that the serialised result will be copied into.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The number of bytes written.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_result_item_property_keys_array

> **Steamworks Function**: [ISteamInventory::GetResultItemProperty](https://partner.steamgames.com/doc/api/ISteamInventory#GetResultItemProperty)

This function gets the list of dynamic property names available on an item in an inventory result set.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_result_item_property_keys_array(result_handle, item_index)
> ```

|Argument|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The result handle containing the item to get the properties of.|
|item_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item within the result set to query.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_result_item_property

> **Steamworks Function**: [ISteamInventory::GetResultItemProperty](https://partner.steamgames.com/doc/api/ISteamInventory#GetResultItemProperty)

This function gets the dynamic properties from an item in an inventory result set.

Property names are always composed of ASCII letters, numbers, and/or underscores.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_result_item_property(result_handle, item_index, property_name)
> ```

|Argument|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The result handle containing the item to get the properties of.|
|item_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item within the result set to query.|
|property_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The property name to get the value for.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_start_purchase

> **Steamworks Function**: [ISteamInventory::StartPurchase](https://partner.steamgames.com/doc/api/ISteamInventory#StartPurchase)

This function starts the purchase process for the user, given a "shopping cart" of item definitions that the user would like to buy. The user will be prompted in the Steam Overlay to complete the purchase in their local currency, funding their Steam Wallet if necessary, etc.

If the purchase process was started successfully, then `order_id` and `transaction_id` will be valid in the [SteamInventoryStartPurchaseResult_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryStartPurchaseResult_t) call result.

If the user authorizes the transaction and completes the purchase, then the callback [SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t) will be triggered and you can then retrieve what new items the user has acquired.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the inventory result for when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_start_purchase(items, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|items|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamInventoryItemDefQuantity](inventory#steaminventoryitemdefquantity)|An array of structs holding itemdef IDs with their corresponding quantity.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryStartPurchaseResult_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryStartPurchaseResult_t)

Returned after [steam_inventory_start_purchase](inventory#steam_inventory_start_purchase) is called.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryStartPurchaseResult](inventory#steaminventorystartpurchaseresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_request_prices

> **Steamworks Function**: [ISteamInventory::RequestPrices](https://partner.steamgames.com/doc/api/ISteamInventory#RequestPrices)

This function requests prices for all item definitions that can be purchased in the user's local currency.

A [SteamInventoryRequestPricesResult_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryRequestPricesResult_t) call result will be returned with the user's local currency code. After that, you can call [steam_inventory_get_num_items_with_prices](inventory#steam_inventory_get_num_items_with_prices) and [steam_inventory_get_items_with_prices](inventory#steam_inventory_get_items_with_prices) to get prices for all the known item definitions, or [steam_inventory_get_item_price](inventory#steam_inventory_get_item_price) for a specific item definition.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_request_prices(callback)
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

> **Steamworks Callback**: [ISteamInventory::SteamInventoryRequestPricesResult_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryRequestPricesResult_t)

Returned after [steam_inventory_request_prices](inventory#steam_inventory_request_prices) is called.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryRequestPricesResult](inventory#steaminventoryrequestpricesresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_num_items_with_prices

> **Steamworks Function**: [ISteamInventory::GetNumItemsWithPrices](https://partner.steamgames.com/doc/api/ISteamInventory#GetNumItemsWithPrices)

This function, after a successful call to [steam_inventory_request_prices](inventory#steam_inventory_request_prices), returns the number of item definitions with valid pricing.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_num_items_with_prices()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_items_with_prices

> **Steamworks Function**: [ISteamInventory::GetItemsWithPrices](https://partner.steamgames.com/doc/api/ISteamInventory#GetItemsWithPrices)

This function, after a successful call to [steam_inventory_request_prices](inventory#steam_inventory_request_prices), gets all the pricing for applicable item definitions.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_items_with_prices()
> ```

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [SteamInventoryItemWithPrice](inventory#steaminventoryitemwithprice)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_start_update_properties

> **Steamworks Function**: [ISteamInventory::StartUpdateProperties](https://partner.steamgames.com/doc/api/ISteamInventory#StartUpdateProperties)

This function starts a transaction request to update [dynamic properties](https://partner.steamgames.com/doc/features/inventory/dynamicproperties) on items for the current user.

This call is rate-limited by user, so property modifications should be batched as much as possible (e.g. at the end of a map or game session). After calling `steam_inventory_set_property_*` or `steam_inventory_remove_property_*` for all the items that you want to modify, you will need to call [steam_inventory_submit_update_properties](inventory#steam_inventory_submit_update_properties) to send the request to the Steam servers. A [SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t) callback will be fired with the results of the operation.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result for [steam_inventory_submit_update_properties](inventory#steam_inventory_submit_update_properties) when you are done with it.

<br>

**Syntax:**

> ```gml
> steam_inventory_start_update_properties()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory update handle

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_remove_property

> **Steamworks Function**: [ISteamInventory::RemoveProperty](https://partner.steamgames.com/doc/api/ISteamInventory#RemoveProperty)

This function removes a [dynamic property](https://partner.steamgames.com/doc/features/inventory/dynamicproperties) for the given item.

<br>

**Syntax:**

> ```gml
> steam_inventory_remove_property(update_handle, item_instance_id, property_name)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The update handle corresponding to the transaction request, returned from [steam_inventory_start_update_properties](inventory#steam_inventory_start_update_properties).|
|item_instance_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the item being modified.|
|property_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The dynamic property being removed.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_set_property_string

> **Steamworks Function**: [ISteamInventory::SetProperty](https://partner.steamgames.com/doc/api/ISteamInventory#SetProperty)

This function sets a [dynamic property](https://partner.steamgames.com/doc/features/inventory/dynamicproperties) for the given item.

<br>

**Syntax:**

> ```gml
> steam_inventory_set_property_string(update_handle, item_instance_id, property_name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The update handle corresponding to the transaction request, returned from [steam_inventory_start_update_properties](inventory#steam_inventory_start_update_properties).|
|item_instance_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the item being modified.|
|property_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The dynamic property being added or updated.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string value being set.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_set_property_bool

> **Steamworks Function**: [ISteamInventory::SetProperty](https://partner.steamgames.com/doc/api/ISteamInventory#SetProperty)

This function sets a [dynamic property](https://partner.steamgames.com/doc/features/inventory/dynamicproperties) for the given item.

<br>

**Syntax:**

> ```gml
> steam_inventory_set_property_bool(update_handle, item_instance_id, property_name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The update handle corresponding to the transaction request, returned from [steam_inventory_start_update_properties](inventory#steam_inventory_start_update_properties).|
|item_instance_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the item being modified.|
|property_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The dynamic property being added or updated.|
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The boolean value being set.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_set_property_int64

> **Steamworks Function**: [ISteamInventory::SetProperty](https://partner.steamgames.com/doc/api/ISteamInventory#SetProperty)

This function sets a [dynamic property](https://partner.steamgames.com/doc/features/inventory/dynamicproperties) for the given item.

<br>

**Syntax:**

> ```gml
> steam_inventory_set_property_int64(update_handle, item_instance_id, property_name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The update handle corresponding to the transaction request, returned from [steam_inventory_start_update_properties](inventory#steam_inventory_start_update_properties).|
|item_instance_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the item being modified.|
|property_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The dynamic property being added or updated.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The 64 bit integer value being set.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_set_property_float

> **Steamworks Function**: [ISteamInventory::SetProperty](https://partner.steamgames.com/doc/api/ISteamInventory#SetProperty)

This function sets a [dynamic property](https://partner.steamgames.com/doc/features/inventory/dynamicproperties) for the given item.

<br>

**Syntax:**

> ```gml
> steam_inventory_set_property_float(update_handle, item_instance_id, property_name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The update handle corresponding to the transaction request, returned from [steam_inventory_start_update_properties](inventory#steam_inventory_start_update_properties).|
|item_instance_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the item being modified.|
|property_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The dynamic property being added or updated.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The floating point number value being set.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_submit_update_properties

> **Steamworks Function**: [ISteamInventory::SubmitUpdateProperties](https://partner.steamgames.com/doc/api/ISteamInventory#SubmitUpdateProperties)

This function submits the transaction request to modify [dynamic properties](https://partner.steamgames.com/doc/features/inventory/dynamicproperties) on items for the current user. See [steam_inventory_start_update_properties](inventory#steam_inventory_start_update_properties).

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result for when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_submit_update_properties(update_handle, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|update_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The update handle corresponding to the transaction request, returned from [steam_inventory_start_update_properties](inventory#steam_inventory_start_update_properties).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The new inventory result handle

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_transfer_item_quantity

> **Steamworks Function**: [ISteamInventory::TransferItemQuantity](https://partner.steamgames.com/doc/api/ISteamInventory#TransferItemQuantity)

This function transfers items between stacks within a user's inventory.

This can be used to stack, split, and move items. The source and destination items must have the same itemdef ID. To move items onto a destination stack specify the source, the quantity to move, and the destination item ID. To split an existing stack, pass `STEAM_INVENTORY_ITEM_INSTANCE_ID_INVALID` into `item_instance_id_dest`. A new item stack will be generated with the requested quantity.

> [!NOTE]
>
>  Tradability/marketability restrictions are copied along with transferred items. The destination stack receives the latest tradability/marketability date of any item in its composition.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_transfer_item_quantity(item_instance_id_source, quantity, item_instance_id_dest, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|item_instance_id_source|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The source item to transfer.|
|quantity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The quantity of the item that will be transferred from `item_instance_id_source` to `item_instance_id_dest`.|
|item_instance_id_dest|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The destination item.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory result handle

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_trigger_item_drop

> **Steamworks Function**: [ISteamInventory::TriggerItemDrop](https://partner.steamgames.com/doc/api/ISteamInventory#TriggerItemDrop)

This function triggers an item drop if the user has played a long enough period of time.

This period can be customised in two places:

* At the application level within Inventory Service: Playtime Item Grants. This will automatically apply to all "playtimegenerator" items that do not specify any overrides.
* In an individual "playtimegenerator" item definition. The settings would take precedence over any application-level settings.

Only item definitions which are marked as "playtime item generators" can be spawned.

Typically this function should be called at the end of a game or level or match or any point of significance in the game in which an item drop could occur. The granularity of the playtime generator settings is in minutes, so calling it more frequently than minutes is not useful and will be rate limited in the Steam client. The Steam servers will perform playtime accounting to prevent too-frequent drops. The servers will also manage adding the item to the players inventory.

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_trigger_item_drop(item_def_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|item_def_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item definition id, which must refer to an itemdefid of the type "playtimegenerator".|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory result handle

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_grant_promo_items

> **Steamworks Function**: [ISteamInventory::GrantPromoItems](https://partner.steamgames.com/doc/api/ISteamInventory#GrantPromoItems)

This function grants all potential one-time promotional items to the current user.

This can be safely called from the client because the items it can grant can be locked down via policies in the itemdefs. One of the primary scenarios for this call is to grant an item to users who also own a specific other game. If you want to grant specific promotional items rather than all of them see: [steam_inventory_add_promo_item](inventory#steam_inventory_add_promo_item) and [steam_inventory_add_promo_items](inventory#steam_inventory_add_promo_items).

> [!NOTE]
>
>  You must call [steam_inventory_destroy_result](inventory#steam_inventory_destroy_result) on the provided inventory result when you are done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_grant_promo_items(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The inventory result handle

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called once when the result handle returned by this function leaves the `SteamApiResult.Pending` state.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_item_definition_property

> **Steamworks Function**: [ISteamInventory::GetItemDefinitionProperty](https://partner.steamgames.com/doc/api/ISteamInventory#GetItemDefinitionProperty)

This function gets a string property from the specified item definition, or gets a property value for a specific item definition.

Note that some properties (for example, "name") may be localised and will depend on the current Steam language settings (see [steam_apps_get_current_game_language](apps#steam_apps_get_current_game_language)). Property names are always ASCII alphanumeric and underscores.

> [!NOTE]
>
>  Call [steam_inventory_load_item_definitions](inventory#steam_inventory_load_item_definitions) first, to ensure that items are ready to be used before calling [steam_inventory_get_item_definition_property](inventory#steam_inventory_get_item_definition_property).

<br>

**Syntax:**

> ```gml
> steam_inventory_get_item_definition_property(item_def_id, property_name)
> ```

|Argument|Type|Description|
|----|----|----|
|item_def_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item definition to get the property for.|
|property_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The property name to get the value for.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_item_definition_property_keys

> **Steamworks Function**: [ISteamInventory::GetItemDefinitionProperty](https://partner.steamgames.com/doc/api/ISteamInventory#GetItemDefinitionProperty)

This function gets the list of string property names available on the specified item definition.

Note that some properties (for example, "name") may be localised and will depend on the current Steam language settings (see [steam_apps_get_current_game_language](apps#steam_apps_get_current_game_language)). Property names are always ASCII alphanumeric and underscores.

> [!NOTE]
>
>  Call [steam_inventory_load_item_definitions](inventory#steam_inventory_load_item_definitions) first, to ensure that items are ready to be used before calling [steam_inventory_get_item_definition_property](inventory#steam_inventory_get_item_definition_property).

<br>

**Syntax:**

> ```gml
> steam_inventory_get_item_definition_property_keys(item_def_id)
> ```

|Argument|Type|Description|
|----|----|----|
|item_def_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item definition to get the properties for.|

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_get_item_price

> **Steamworks Function**: [ISteamInventory::GetItemPrice](https://partner.steamgames.com/doc/api/ISteamInventory#GetItemPrice)

This function, after a successful call to [steam_inventory_request_prices](inventory#steam_inventory_request_prices), gets the pricing for a specific item definition.

<br>

**Syntax:**

> ```gml
> steam_inventory_get_item_price(item_def_id)
> ```

|Argument|Type|Description|
|----|----|----|
|item_def_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item definition id to retrieve the price for.|

<br>

**Returns:**

> [SteamInventoryItemPrice](inventory#steaminventoryitemprice)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_set_callback_result_ready

> **Steamworks Function**: N / A

This function sets the function to be triggered whenever an inventory result transitions from `SteamApiResult.Pending` to any other completed state, see [steam_inventory_get_result_status](inventory#steam_inventory_get_result_status) for the complete list of states. There will always be exactly one callback per handle.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_set_callback_result_ready(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when an inventory result is ready.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

Called when an inventory result handle leaves the `SteamApiResult.Pending` state, for results that were not given their own callback.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryResultReady](inventory#steaminventoryresultready)|The handle and status of the completed result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_clear_callback_result_ready

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_inventory_set_callback_result_ready](inventory#steam_inventory_set_callback_result_ready).

<br>

**Syntax:**

> ```gml
> steam_inventory_clear_callback_result_ready()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_set_callback_full_update

> **Steamworks Function**: N / A

This function sets the function to be triggered when [steam_inventory_get_all_items](inventory#steam_inventory_get_all_items) successfully returns a result which is newer / fresher than the last known result. (It will not trigger if the inventory hasn't changed, or if results from two overlapping calls are reversed in flight and the earlier result is already known to be stale/out-of-date.)

The regular [SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t) callback will still be triggered immediately afterwards; this is an additional notification for your convenience.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_set_callback_full_update(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a full inventory update occurs.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryFullUpdate_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryFullUpdate_t)

Called when [steam_inventory_get_all_items](inventory#steam_inventory_get_all_items) returns a result that is newer than the last known one.

|Key|Type|Description|
|----|----|----|
|result|[SteamInventoryFullUpdate](inventory#steaminventoryfullupdate)|The handle of the new result.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_clear_callback_full_update

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_inventory_set_callback_full_update](inventory#steam_inventory_set_callback_full_update).

<br>

**Syntax:**

> ```gml
> steam_inventory_clear_callback_full_update()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_set_callback_definition_update

> **Steamworks Function**: N / A

This function sets the function to be triggered whenever item definitions have been updated, which could be in response to [steam_inventory_load_item_definitions](inventory#steam_inventory_load_item_definitions) or any time new item definitions are available (e.g., from the dynamic addition of new item types while players are still in-game).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_inventory_set_callback_definition_update(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when item definitions are updated.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamInventory::SteamInventoryDefinitionUpdate_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryDefinitionUpdate_t)

Called whenever the item definitions have been updated.

This callback receives no arguments.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_inventory_clear_callback_definition_update

> **Steamworks Function**: N / A

This function clears the callback function previously set using [steam_inventory_set_callback_definition_update](inventory#steam_inventory_set_callback_definition_update).

<br>

**Syntax:**

> ```gml
> steam_inventory_clear_callback_definition_update()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryItemFlags

> **Steamworks Enum**: [ISteamInventory::ESteamItemFlags](https://partner.steamgames.com/doc/api/ISteamInventory#ESteamItemFlags)

This enum holds bitflags that are set in a `SteamItemDetails_t` callback.

These constants are referenced by the following structs:

* [SteamInventoryItemDetails](inventory#steaminventoryitemdetails)

<br>

|Member|Description|
|----|----|
|`NoTrade`|This item is account-locked and cannot be traded or given away. This is an item status flag which is permanently attached to specific item instances.|
|`Removed`|The item has been destroyed, traded away, expired, or otherwise invalidated. This is an action confirmation flag which is only set one time, as part of a result set.|
|`Consumed`|The item quantity has been decreased by 1 via [steam_inventory_consume_item](inventory#steam_inventory_consume_item) API. This is an action confirmation flag which is only set one time, as part of a result set.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryItemDefQuantity

> **Steamworks Struct**: N / A

This struct holds an itemdef ID with a corresponding quantity.

This struct is referenced by the following functions:

* [steam_inventory_exchange_items](inventory#steam_inventory_exchange_items)
* [steam_inventory_generate_items](inventory#steam_inventory_generate_items)
* [steam_inventory_start_purchase](inventory#steam_inventory_start_purchase)

<br>

|Member|Type|Description|
|----|----|----|
|itemdef_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The itemdef ID.|
|quantity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The quantity of this itemdef ID.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryItemInstanceQuantity

> **Steamworks Struct**: N / A

This struct holds an item instance ID with a corresponding quantity.

This struct is referenced by the following functions:

* [steam_inventory_exchange_items](inventory#steam_inventory_exchange_items)

<br>

|Member|Type|Description|
|----|----|----|
|item_instance_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The itemdef ID.|
|quantity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The quantity of this item instance ID.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryItemWithPrice

> **Steamworks Struct**: N / A

This struct holds an item definition ID with its current price and its base price.

This struct is referenced by the following functions:

* [steam_inventory_get_items_with_prices](inventory#steam_inventory_get_items_with_prices)

<br>

|Member|Type|Description|
|----|----|----|
|itemdef_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item definition ID.|
|current_price|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current price for the item definition ID.|
|base_price|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The base price for the item definition ID.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryItemDetails

> **Steamworks Struct**: N / A

This struct holds information about a single result item.

See: [ISteamInventory::SteamItemDetails_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamItemDetails_t)

This struct is referenced by the following functions:

* [steam_inventory_get_result_items](inventory#steam_inventory_get_result_items)

<br>

|Member|Type|Description|
|----|----|----|
|item_instance_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The globally unique item instance handle.|
|item_def_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item definition number for the item.|
|quantity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current quantity of the item.|
|flags|[SteamInventoryItemFlags](inventory#steaminventoryitemflags)|A bitmasked collection of item flags for the item.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryDeserializeResult

> **Steamworks Struct**: N / A

This struct holds the result of a request to deserialise a result set.

This struct is referenced by the following functions:

* [steam_inventory_deserialize_result](inventory#steam_inventory_deserialize_result)

<br>

|Member|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new inventory result handle.|
|status|[SteamApiResult](api#steamapiresult)|Whether the call was successful or not.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryItemPrice

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_inventory_get_item_price](inventory#steam_inventory_get_item_price).

This struct is referenced by the following functions:

* [steam_inventory_get_item_price](inventory#steam_inventory_get_item_price)

<br>

|Member|Type|Description|
|----|----|----|
|current_price|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item price. Prices are rendered in the user's [local currency](https://partner.steamgames.com/doc/store/pricing/currencies).|
|base_price|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The item's base price.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryResultReady

> **Steamworks Struct**: [ISteamInventory::SteamInventoryResultReady_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryResultReady_t)

This struct holds information received in a `SteamInventoryResultReady_t` callback.

This struct is referenced by the following functions:

* [steam_inventory_add_promo_item](inventory#steam_inventory_add_promo_item)
* [steam_inventory_add_promo_items](inventory#steam_inventory_add_promo_items)
* [steam_inventory_consume_item](inventory#steam_inventory_consume_item)
* [steam_inventory_exchange_items](inventory#steam_inventory_exchange_items)
* [steam_inventory_generate_items](inventory#steam_inventory_generate_items)
* [steam_inventory_get_items_by_id](inventory#steam_inventory_get_items_by_id)
* [steam_inventory_submit_update_properties](inventory#steam_inventory_submit_update_properties)
* [steam_inventory_transfer_item_quantity](inventory#steam_inventory_transfer_item_quantity)
* [steam_inventory_trigger_item_drop](inventory#steam_inventory_trigger_item_drop)
* [steam_inventory_grant_promo_items](inventory#steam_inventory_grant_promo_items)
* [steam_inventory_set_callback_result_ready](inventory#steam_inventory_set_callback_result_ready)

<br>

|Member|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The inventory result which is now ready.|
|result|[SteamApiResult](api#steamapiresult)|The new status of the handle. This is equivalent to calling [steam_inventory_get_result_status](inventory#steam_inventory_get_result_status).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryFullUpdate

> **Steamworks Struct**: [ISteamInventory::SteamInventoryFullUpdate_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryFullUpdate_t)

This struct holds information returned in a `SteamInventoryFullUpdate_t` callback, which is triggered when [steam_inventory_get_all_items](inventory#steam_inventory_get_all_items) successfully returns a result which is newer / fresher than the last known result.

This struct is referenced by the following functions:

* [steam_inventory_set_callback_full_update](inventory#steam_inventory_set_callback_full_update)

<br>

|Member|Type|Description|
|----|----|----|
|result_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new inventory result handle.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryStartPurchaseResult

> **Steamworks Struct**: [ISteamInventory::SteamInventoryStartPurchaseResult_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryStartPurchaseResult_t)

This struct holds the result of the start of an inventory purchase.

This struct is referenced by the following functions:

* [steam_inventory_start_purchase](inventory#steam_inventory_start_purchase)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|order_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The auto-generated order id for the initiated purchase.|
|transaction_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The auto-generated transaction id for the initiated purchase.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryEligiblePromoItemDefIdsResult

> **Steamworks Struct**: [ISteamInventory::SteamInventoryEligiblePromoItemDefIDs_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryEligiblePromoItemDefIDs_t)

This struct holds the result of [steam_inventory_request_eligible_promo_item_definition_ids](inventory#steam_inventory_request_eligible_promo_item_definition_ids).

This struct is referenced by the following functions:

* [steam_inventory_request_eligible_promo_item_definition_ids](inventory#steam_inventory_request_eligible_promo_item_definition_ids)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|num_eligible_promo_item_defs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of eligible promo item definition ids available - pass this (or less) as `max_item_defs` to [steam_inventory_get_eligible_promo_item_definition_ids](inventory#steam_inventory_get_eligible_promo_item_definition_ids).|
|cached_data|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the data was retrieved from the cache and not the server.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamInventoryRequestPricesResult

> **Steamworks Struct**: [ISteamInventory::SteamInventoryRequestPricesResult_t](https://partner.steamgames.com/doc/api/ISteamInventory#SteamInventoryRequestPricesResult_t)

This struct holds the result of a request of prices.

This struct is referenced by the following functions:

* [steam_inventory_request_prices](inventory#steam_inventory_request_prices)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|currency|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string representing the user's [local currency](https://partner.steamgames.com/doc/store/pricing/currencies) code.|

<br>


---
