<a id="top"></a>

# **API**

> **Steamworks Interface**: N / A

This module contains general management functions.

See: https://partner.steamgames.com/doc/api/steam_api

## Functions

These are the functions of the API module:

* [steam_api_last_error](api#steam_api_last_error)
* [steam_api_is_initialized](api#steam_api_is_initialized)
* [steam_api_init](api#steam_api_init)
* [steam_api_release_current_thread_memory](api#steam_api_release_current_thread_memory)
* [steam_api_restart_app_if_necessary](api#steam_api_restart_app_if_necessary)
* [steam_api_run_callbacks](api#steam_api_run_callbacks)
* [steam_api_shutdown](api#steam_api_shutdown)

## Constants

These are the constants and enums of the API module:

* [SteamApiAccountType](api#steamapiaccounttype)
* [SteamApiDenyReason](api#steamapidenyreason)
* [SteamApiGameIdType](api#steamapigameidtype)
* [SteamApiLaunchOptionType](api#steamapilaunchoptiontype)
* [SteamApiMarketingMessageFlag](api#steamapimarketingmessageflag)
* [SteamApiNotificationPosition](api#steamapinotificationposition)
* [SteamApiUniverse](api#steamapiuniverse)
* [SteamApiUserHasLicenseForAppResult](api#steamapiuserhaslicenseforappresult)
* [SteamApiVoiceResult](api#steamapivoiceresult)
* [SteamApiResult](api#steamapiresult)
* [SteamAuthSessionResponse](api#steamauthsessionresponse)
* [SteamMarketNotAllowedReasonFlags](api#steammarketnotallowedreasonflags)
* [macros](api#macros)

## Structs

These are the structs of the API module:

* [SteamId](api#steamid)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_api_last_error

> **Steamworks Function**: N / A

This function returns a string containing the last error that occurred.

<br>

**Syntax:**

> ```gml
> steam_api_last_error()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_api_is_initialized

> **Steamworks Function**: N / A

This function returns whether the Steam API is currently initialised or not.

<br>

**Syntax:**

> ```gml
> steam_api_is_initialized()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_api_init

> **Steamworks Function**: [SteamAPI_Init](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Init)

This function initialises the Steamworks API and returns if this was successful or not.

<br>

**Syntax:**

> ```gml
> steam_api_init(own_app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|own_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_api_release_current_thread_memory

> **Steamworks Function**: [SteamAPI_ReleaseCurrentThreadMemory](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_ReleaseCurrentThreadMemory)

This function frees the internal Steamworks API memory associated with the calling thread.

Most Steamworks API functions allocate a small amount of thread-local memory for parameter storage, calling this will manually free such memory. This function is called automatically by [steam_api_run_callbacks](api#steam_api_run_callbacks), so a program that only ever accesses the Steamworks API from a single thread never needs to explicitly call this function.

<br>

**Syntax:**

> ```gml
> steam_api_release_current_thread_memory()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_api_restart_app_if_necessary

> **Steamworks Function**: [SteamAPI_RestartAppIfNecessary](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RestartAppIfNecessary)

This function checks if your executable was launched through Steam and relaunches it through Steam if it wasn't.

See [Initialization and Shutdown](https://partner.steamgames.com/doc/sdk/api#initialization_and_shutdown) for additional information.

<br>

**Syntax:**

> ```gml
> steam_api_restart_app_if_necessary(own_app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|own_app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_api_run_callbacks

> **Steamworks Function**: [SteamAPI_RunCallbacks](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RunCallbacks)

This function dispatches callbacks and call results to all of the registered listeners.

It's best to call this at >10Hz, the more time between calls, the more potential latency between receiving events or results from the Steamworks API. Most games call this once per render-frame. All registered listener functions will be invoked during this call, in the caller's thread context.

> [!WARNING]
>
>  This function is required to be called in order for the Steamworks extension to work. Certain callbacks are only triggered when you call this function. We recommend you place this function in a persistent controller object that calls it inside its [Step Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_api_run_callbacks()
> ```

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::SteamServersConnected_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServersConnected_t)

Called when a connection to the Steam back-end has been established.
This means the Steam client now has a working connection to the Steam servers. Usually this will have occurred before the game has launched, and should only be seen if the user has dropped connection due to a networking issue or a Steam server update.

This callback has no fields.

<br>

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::SteamServersDisconnected_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServersDisconnected_t)

Called if the client has lost connection to the Steam servers.

Real-time services will be disabled until a matching [SteamServersConnected_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServersConnected_t) has been posted.

|Key|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The reason we were disconnected from Steam.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_api_shutdown

> **Steamworks Function**: [SteamAPI_Shutdown](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Shutdown)

This function shuts down the Steamworks API, releases pointers and frees memory.

You should call this during process shutdown if possible.

This will not unhook the [Steam overlay](https://partner.steamgames.com/doc/features/overlay) from your game as there's no guarantee that your rendering API is done using it.

> [!WARNING]
>
>  This function is required to be called in order for the Steamworks extension to work. We recommend you place this function in the [Game End Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Other_Events.htm) of a controller object. You need to check if this is not a [game_restart](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/General_Game_Control/game_restart.htm).

<br>

**Syntax:**

> ```gml
> steam_api_shutdown()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiAccountType

> **Steamworks Enum**: [EAccountType](https://partner.steamgames.com/doc/api/steam_api#EAccountType)

This enum holds the different Steam account types.

These constants are referenced by the following structs:

* [SteamId](api#steamid)

<br>

|Member|Description|
|----|----|
|`Invalid`|Used for invalid Steam IDs.|
|`Individual`|Regular user account.|
|`Multiseat`|Multiseat (e.g. cybercafe) account.|
|`GameServer`|Persistent (not anonymous) game server account.|
|`AnonGameServer`|Anonymous game server account.|
|`Pending`|Pending.|
|`ContentServer`|Valve internal content server account.|
|`Clan`|Steam Group (clan).|
|`Chat`|Steam group chat or lobby.|
|`ConsoleUser`|Fake Steam ID for local PSN account on PS3 or Live account on 360, etc.|
|`AnonUser`|Anonymous user account. (Used to create an account or reset a password)|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiDenyReason

> **Steamworks Enum**: [EDenyReason](https://partner.steamgames.com/doc/api/steam_api#EDenyReason)

This enum holds the result values when a client failed to join or has been kicked from a game server.

These constants are referenced by the following structs:

* [SteamUserClientGameServerDeny](user#steamuserclientgameserverdeny)

<br>

|Member|Description|
|----|----|
|`Invalid`|Unknown.|
|`InvalidVersion`|The client and server are not the same version.|
|`Generic`|Generic.|
|`NotLoggedOn`|The client is not logged on.|
|`NoLicense`|The client does not have a license to play this game.|
|`Cheater`|The client is VAC banned.|
|`LoggedInElsewhere`|The client is logged in elsewhere.|
|`UnknownText`|UnknownText.|
|`IncompatibleAnticheat`|IncompatibleAnticheat.|
|`MemoryCorruption`|MemoryCorruption.|
|`IncompatibleSoftware`|IncompatibleSoftware.|
|`SteamConnectionLost`|The server lost connection to Steam.|
|`SteamConnectionError`|The server had a general error connecting to Steam.|
|`SteamResponseTimedOut`|The server timed out connecting to Steam.|
|`SteamValidationStalled`|The client has not authed with Steam yet.|
|`SteamOwnerLeftGuestUser`|The owner of the shared game has left, called for each guest of the owner.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiGameIdType

> **Steamworks Enum**: [EGameIDType](https://partner.steamgames.com/doc/api/steam_api#EGameIDType)

This enum holds the different types of game ID.

<br>

|Member|Description|
|----|----|
|`App`|The Game ID is a regular Steam app.|
|`GameMod`|The Game ID is a mod.|
|`Shortcut`|The game ID is a shortcut.|
|`P2p`|The game ID is a P2P file.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiLaunchOptionType

> **Steamworks Enum**: [ELaunchOptionType](https://partner.steamgames.com/doc/api/steam_api#ELaunchOptionType)

This enum contains codes for well defined launch options, corresponds to "Launch Type" in the application's Launch Options which can be found on the [General Installation Settings](https://partner.steamgames.com/apps/config/) page.

<br>

|Member|Description|
|----|----|
|`None`|Unspecified.|
|`Default`|Runs the app in default mode.|
|`SafeMode`|Runs the game in safe mode.|
|`Multiplayer`|Runs the game in multiplayer mode.|
|`Config`|Runs config tool for this game.|
|`Openvr`|Runs game in VR mode using OpenVR.|
|`Server`|Runs dedicated server for this game.|
|`Editor`|Runs game editor.|
|`Manual`|Shows game manual.|
|`Benchmark`|Runs game benchmark.|
|`Option1`|Generic run option, uses description field for game name.|
|`Option2`|Generic run option, uses description field for game name.|
|`Option3`|Generic run option, uses description field for game name.|
|`OculusVr`|Runs game in VR mode using the Oculus SDK.|
|`OpenvrOverlay`|Runs an OpenVR dashboard overlay.|
|`Osvr`|Runs game in VR mode using the OSVR SDK.|
|`Dialog`|Show launch options dialog.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiMarketingMessageFlag

> **Steamworks Enum**: [EMarketingMessageFlags](https://partner.steamgames.com/doc/api/steam_api#EMarketingMessageFlags)

This enum holds internal Steam marketing message flags that change how a client should handle them.

<br>

|Member|Description|
|----|----|
|`None`|None.|
|`HighPriority`|High priority.|
|`PlatformWindows`|Windows.|
|`PlatformMac`|Mac.|
|`PlatformLinux`|Linux.|
|`PlatformRestrictions`|Aggregate flags.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiNotificationPosition

> **Steamworks Enum**: [ENotificationPosition](https://partner.steamgames.com/doc/api/steam_api#ENotificationPosition)

This enum holds the possible positions to have the overlay show notifications in.

These constants are referenced by the following functions:

* [steam_utils_set_overlay_notification_position](utils#steam_utils_set_overlay_notification_position)

<br>

|Member|Description|
|----|----|
|`TopLeft`|Top-left corner.|
|`TopRight`|Top-right corner.|
|`BottomLeft`|Bottom-left corner.|
|`BottomRight`|Bottom-right corner.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiUniverse

> **Steamworks Enum**: [EUniverse](https://partner.steamgames.com/doc/api/steam_api#EUniverse)

This enum holds the different Steam universes. Each universe is a self-contained Steam instance.

These constants are referenced by the following functions:

* [steam_utils_get_connected_universe](utils#steam_utils_get_connected_universe)

These constants are referenced by the following structs:

* [SteamId](api#steamid)

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid.|
|`Public`|The standard public universe.|
|`Beta`|Beta universe used inside Valve.|
|`Internal`|Internal universe used inside Valve.|
|`Dev`|Dev universe used inside Valve.|
|`Max`|Max value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiUserHasLicenseForAppResult

> **Steamworks Enum**: [EUserHasLicenseForAppResult](https://partner.steamgames.com/doc/api/steam_api#EUserHasLicenseForAppResult)

This enum holds the possible results of [steam_user_user_has_license_for_app](user#steam_user_user_has_license_for_app).

These constants are referenced by the following functions:

* [steam_user_user_has_license_for_app](user#steam_user_user_has_license_for_app)

<br>

|Member|Description|
|----|----|
|`HasLicense`|The user has a license for specified app.|
|`DoesNotHaveLicense`|The user does not have a license for the specified app.|
|`NoAuth`|The user has not been authenticated.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiVoiceResult

> **Steamworks Enum**: [EVoiceResult](https://partner.steamgames.com/doc/api/steam_api#EVoiceResult)

This enum holds the possible results for use with the [Steam Voice](https://partner.steamgames.com/doc/features/voice) functions.

These constants are referenced by the following structs:

* [SteamUserAvailableVoice](user#steamuseravailablevoice)
* [SteamUserGetVoiceResult](user#steamusergetvoiceresult)
* [SteamUserDecompressVoiceResult](user#steamuserdecompressvoiceresult)

<br>

|Member|Description|
|----|----|
|`Ok`|The call has completed successfully.|
|`NotInitialized`|The Steam Voice interface has not been initialized.|
|`NotRecording`|Steam Voice is not currently recording.|
|`NoData`|There is no voice data available.|
|`BufferTooSmall`|The provided buffer is too small to receive the data.|
|`DataCorrupted`|The voice data has been corrupted.|
|`Restricted`|The user is chat restricted.|
|`UnsupportedCodec`|Deprecated.|
|`ReceiverOutOfDate`|Deprecated.|
|`ReceiverDidNotAnswer`|Deprecated.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamApiResult

> **Steamworks Enum**: [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult)

This enum holds the possible Steam error result codes.

These constants are referenced by the following functions:

* [steam_api_run_callbacks](api#steam_api_run_callbacks)
* [steam_inventory_get_result_status](inventory#steam_inventory_get_result_status)
* [steam_inventory_request_prices](inventory#steam_inventory_request_prices)
* [steam_networking_sockets_accept_connection](networking#steam_networking_sockets_accept_connection)
* [steam_networking_sockets_send_message_to_connection](networking#steam_networking_sockets_send_message_to_connection)
* [steam_networking_sockets_flush_messages_on_connection](networking#steam_networking_sockets_flush_messages_on_connection)

These constants are referenced by the following structs:

* [SteamAppsFileDetailsResult](apps#steamappsfiledetailsresult)
* [SteamFriendsGetFollowerCountResult](friends#steamfriendsgetfollowercountresult)
* [SteamFriendsIsFollowingResult](friends#steamfriendsisfollowingresult)
* [SteamFriendsEnumerateFollowingListResult](friends#steamfriendsenumeratefollowinglistresult)
* [SteamScreenshotsScreenshotReady](screenshots#steamscreenshotsscreenshotready)
* [SteamUserEncryptedAppTicketResponse](user#steamuserencryptedappticketresponse)
* [SteamUserDurationControl](user#steamuserdurationcontrol)
* [SteamUserGetAuthSessionTicketResponse](user#steamusergetauthsessionticketresponse)
* [SteamUserGetTicketForWebApiResponse](user#steamusergetticketforwebapiresponse)
* [SteamUserSteamServersDisconnected](user#steamusersteamserversdisconnected)
* [SteamUserSteamServerConnectFailure](user#steamusersteamserverconnectfailure)
* [SteamUgcQueryResult](ugc#steamugcqueryresult)
* [SteamUgcQueryCompleted](ugc#steamugcquerycompleted)
* [SteamUgcCreateItemResult](ugc#steamugccreateitemresult)
* [SteamUgcSubmitItemUpdateResult](ugc#steamugcsubmititemupdateresult)
* [SteamUgcSubscribeItemResult](ugc#steamugcsubscribeitemresult)
* [SteamUgcUnsubscribeItemResult](ugc#steamugcunsubscribeitemresult)
* [SteamUgcFavoriteItemsListChanged](ugc#steamugcfavoriteitemslistchanged)
* [SteamUgcSetUserItemVoteResult](ugc#steamugcsetuseritemvoteresult)
* [SteamUgcGetUserItemVoteResult](ugc#steamugcgetuseritemvoteresult)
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
* [SteamUserStatsGlobalAchievementPercentagesReadyResult](userstats#steamuserstatsglobalachievementpercentagesreadyresult)
* [SteamUserStatsGlobalStatsReceivedResult](userstats#steamuserstatsglobalstatsreceivedresult)
* [SteamUserStatsAttachLeaderboardUgcResult](userstats#steamuserstatsattachleaderboardugcresult)
* [SteamUserStatsUserStatsReceived](userstats#steamuserstatsuserstatsreceived)
* [SteamUserStatsUserStatsStored](userstats#steamuserstatsuserstatsstored)
* [SteamInventoryDeserializeResult](inventory#steaminventorydeserializeresult)
* [SteamInventoryResultReady](inventory#steaminventoryresultready)
* [SteamInventoryStartPurchaseResult](inventory#steaminventorystartpurchaseresult)
* [SteamInventoryEligiblePromoItemDefIdsResult](inventory#steaminventoryeligiblepromoitemdefidsresult)
* [SteamInventoryRequestPricesResult](inventory#steaminventoryrequestpricesresult)
* [SteamRemoteStorageFileShareResult](remote_storage#steamremotestoragefileshareresult)
* [SteamRemoteStorageFileWriteAsyncResult](remote_storage#steamremotestoragefilewriteasyncresult)
* [SteamRemoteStorageDownloadUgcResult](remote_storage#steamremotestoragedownloadugcresult)
* [SteamMatchmakingLobbyCreated](matchmaking#steammatchmakinglobbycreated)
* [SteamPartiesCreateBeaconResult](parties#steampartiescreatebeaconresult)
* [SteamPartiesJoinPartyResult](parties#steampartiesjoinpartyresult)
* [SteamPartiesChangeNumOpenSlotsResult](parties#steampartieschangenumopenslotsresult)

<br>

|Member|Description|
|----|----|
|`None`|No result.|
|`Ok`|Success.|
|`Fail`|Generic failure.|
|`NoConnection`|Your Steam client doesn't have a connection to the back-end.|
|`InvalidPassword`|Password/ticket is invalid.|
|`LoggedInElsewhere`|The user is logged in elsewhere.|
|`InvalidProtocolVer`|Protocol version is incorrect.|
|`InvalidParam`|A parameter is incorrect.|
|`FileNotFound`|File was not found.|
|`Busy`|Called method is busy - action not taken.|
|`InvalidState`|Called object was in an invalid state.|
|`InvalidName`|The name was invalid.|
|`InvalidEmail`|The email was invalid.|
|`DuplicateName`|The name is not unique.|
|`AccessDenied`|Access is denied.|
|`Timeout`|Operation timed out.|
|`Banned`|The user is VAC2 banned.|
|`AccountNotFound`|Account not found.|
|`InvalidSteamId`|The Steam ID was invalid.|
|`ServiceUnavailable`|The requested service is currently unavailable.|
|`NotLoggedOn`|The user is not logged on.|
|`Pending`|Request is pending, it may be in process or waiting on third party.|
|`EncryptionFailure`|Encryption or Decryption failed.|
|`InsufficientPrivilege`|Insufficient privilege.|
|`LimitExceeded`|Too much of a good thing.|
|`Revoked`|Access has been revoked (used for revoked guest passes.)|
|`Expired`|License/Guest pass the user is trying to access is expired.|
|`AlreadyRedeemed`|Guest pass has already been redeemed by account, cannot be used again.|
|`DuplicateRequest`|The request is a duplicate and the action has already occurred in the past, ignored this time.|
|`AlreadyOwned`|All the games in this guest pass redemption request are already owned by the user.|
|`IpNotFound`|IP address not found.|
|`PersistFailed`|Failed to write change to the data store.|
|`LockingFailed`|Failed to acquire access lock for this operation.|
|`LogonSessionReplaced`|The logon session has been replaced.|
|`ConnectFailed`|Failed to connect.|
|`HandshakeFailed`|The authentication handshake has failed.|
|`IoFailure`|There has been a generic IO failure.|
|`RemoteDisconnect`|The remote server has disconnected.|
|`ShoppingCartNotFound`|Failed to find the shopping cart requested.|
|`Blocked`|A user blocked the action.|
|`Ignored`|The target is ignoring sender.|
|`NoMatch`|Nothing matching the request found.|
|`AccountDisabled`|The account is disabled.|
|`ServiceReadOnly`|This service is not accepting content changes right now.|
|`AccountNotFeatured`|Account doesn't have value, so this feature isn't available.|
|`AdministratorOK`|Allowed to take this action, but only because requester is admin.|
|`ContentVersion`|A Version mismatch in content transmitted within the Steam protocol.|
|`TryAnotherCM`|The current CM can't service the user making a request, user should try another.|
|`PasswordRequiredToKickSession`|You are already logged in elsewhere, this cached credential login has failed.|
|`AlreadyLoggedInElsewhere`|The user is logged in elsewhere. (Use `SteamApiResult.LoggedInElsewhere` instead!)|
|`Suspended`|Long running operation has suspended/paused. (e.g. content download.)|
|`Cancelled`|Operation has been canceled, typically by user. (e.g. a content download.)|
|`DataCorruption`|Operation canceled because data is ill formed or unrecoverable.|
|`DiskFull`|Operation canceled - not enough disk space.|
|`RemoteCallFailed`|The remote or IPC call has failed.|
|`PasswordUnset`|Password could not be verified as it's unset server side.|
|`ExternalAccountUnlinked`|External account (PSN, Facebook...) is not linked to a Steam account.|
|`PSNTicketInvalid`|PSN ticket was invalid.|
|`ExternalAccountAlreadyLinked`|External account (PSN, Facebook...) is already linked to some other account, must explicitly request to replace/delete the link first.|
|`RemoteFileConflict`|The sync cannot resume due to a conflict between the local and remote files.|
|`IllegalPassword`|The requested new password is not allowed.|
|`SameAsPreviousValue`|New value is the same as the old one. This is used for secret question and answer.|
|`AccountLogonDenied`|Account login denied due to 2nd factor authentication failure.|
|`CannotUseOldPassword`|The requested new password is not legal.|
|`InvalidLoginAuthCode`|Account login denied due to auth code invalid.|
|`AccountLogonDeniedNoMail`|Account login denied due to 2nd factor auth failure - and no mail has been sent.|
|`HardwareNotCapableOfIPT`|The user's hardware does not support Intel's Identity Protection Technology (IPT).|
|`IPTInitError`|Intel's Identity Protection Technology (IPT) has failed to initialize.|
|`ParentalControlRestricted`|Operation failed due to parental control restrictions for current user.|
|`FacebookQueryError`|Facebook query returned an error.|
|`ExpiredLoginAuthCode`|Account login denied due to an expired auth code.|
|`IPLoginRestrictionFailed`|The login failed due to an IP restriction.|
|`AccountLockedDown`|The current user's account is currently locked for use. This is likely due to a hijacking and pending ownership verification.|
|`AccountLogonDeniedVerifiedEmailRequired`|The logon failed because the account's email is not verified.|
|`NoMatchingURL`|There is no URL matching the provided values.|
|`BadResponse`|Bad Response due to a Parse failure, missing field, etc.|
|`RequirePasswordReEntry`|The user cannot complete the action until they re-enter their password.|
|`ValueOutOfRange`|The value entered is outside the acceptable range.|
|`UnexpectedError`|Something happened that we didn't expect to ever happen.|
|`Disabled`|The requested service has been configured to be unavailable.|
|`InvalidCEGSubmission`|The files submitted to the CEG server are not valid.|
|`RestrictedDevice`|The device being used is not allowed to perform this action.|
|`RegionLocked`|The action could not be complete because it is region restricted.|
|`RateLimitExceeded`|Temporary rate limit exceeded, try again later, different from `SteamApiResult.LimitExceeded` which may be permanent.|
|`AccountLoginDeniedNeedTwoFactor`|Need two-factor code to login.|
|`ItemDeleted`|The thing we're trying to access has been deleted.|
|`AccountLoginDeniedThrottle`|Login attempt failed, try to throttle response to possible attacker.|
|`TwoFactorCodeMismatch`|Two factor authentication (Steam Guard) code is incorrect.|
|`TwoFactorActivationCodeMismatch`|The activation code for two-factor authentication (Steam Guard) didn't match.|
|`AccountAssociatedToMultiplePartners`|The current account has been associated with multiple partners.|
|`NotModified`|The data has not been modified.|
|`NoMobileDevice`|The account does not have a mobile device associated with it.|
|`TimeNotSynced`|The time presented is out of range or tolerance.|
|`SmsCodeFailed`|SMS code failure - no match, none pending, etc.|
|`AccountLimitExceeded`|Too many accounts access this resource.|
|`AccountActivityLimitExceeded`|Too many changes to this account.|
|`PhoneActivityLimitExceeded`|Too many changes to this phone.|
|`RefundToWallet`|Cannot refund to payment method, must use wallet.|
|`EmailSendFailure`|Cannot send an email.|
|`NotSettled`|Can't perform operation until payment has settled.|
|`NeedCaptcha`|The user needs to provide a valid captcha.|
|`GSLTDenied`|A game server login token owned by this token's owner has been banned.|
|`GSOwnerDenied`|Game server owner is denied for some other reason such as account locked, community ban, vac ban, missing phone, etc.|
|`InvalidItemType`|The type of thing we were requested to act on is invalid.|
|`IPBanned`|The IP address has been banned from taking this action.|
|`GSLTExpired`|This Game Server Login Token (GSLT) has expired from disuse; it can be reset for use.|
|`InsufficientFunds`|User doesn't have enough wallet funds to complete the action.|
|`TooManyPending`|There are too many of this thing pending already|
|`NoSiteLicensesFound`|NoSiteLicensesFound.|
|`WGNetworkSendExceeded`|WGNetworkSendExceeded.|
|`AccountNotFriends`|AccountNotFriends.|
|`LimitedUserAccount`|LimitedUserAccount.|
|`CantRemoveItem`|CantRemoveItem.|
|`AccountDeleted`|AccountDeleted.|
|`ExistingUserCancelledLicense`|ExistingUserCancelledLicense.|
|`CommunityCooldown`|CommunityCooldown.|
|`NoLauncherSpecified`|NoLauncherSpecified.|
|`MustAgreeToSSA`|MustAgreeToSSA.|
|`LauncherMigrated`|LauncherMigrated.|
|`SteamRealmMismatch`|SteamRealmMismatch.|
|`InvalidSignature`|InvalidSignature.|
|`ParseFailure`|ParseFailure.|
|`NoVerifiedPhone`|NoVerifiedPhone.|
|`InsufficientBattery`|InsufficientBattery.|
|`ChargerRequired`|ChargerRequired.|
|`CachedCredentialInvalid`|CachedCredentialInvalid.|
|`PhoneNumberIsVOIP`|PhoneNumberIsVOIP.|
|`NotSupported`|NotSupported.|
|`FamilySizeLimitExceeded`|FamilySizeLimitExceeded.|
|`OfflineAppCacheInvalid`|OfflineAppCacheInvalid.|
|`TryLater`|TryLater.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamAuthSessionResponse

> **Steamworks Enum**: [EAuthSessionResponse](https://partner.steamgames.com/doc/api/steam_api#EAuthSessionResponse)

This enum holds callback return values for the [ISteamUser::ValidateAuthTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#ValidateAuthTicketResponse_t) callback which is posted as a response to [steam_user_begin_auth_session](user#steam_user_begin_auth_session) and [ISteamGameServer::BeginAuthSession](https://partner.steamgames.com/doc/api/ISteamGameServer#BeginAuthSession).

These constants are referenced by the following structs:

* [SteamUserValidateAuthTicketResponse](user#steamuservalidateauthticketresponse)

<br>

|Member|Description|
|----|----|
|`OK`|Steam has verified the user is online, the ticket is valid and ticket has not been reused.|
|`UserNotConnectedToSteam`|The user in question is not connected to Steam.|
|`NoLicenseOrExpired`|The user doesn't have a license for this App ID or the ticket has expired.|
|`VACBanned`|The user is VAC banned for this game.|
|`LoggedInElseWhere`|The user account has logged in elsewhere and the session containing the game instance has been disconnected.|
|`VACCheckTimedOut`|VAC has been unable to perform anti-cheat checks on this user.|
|`AuthTicketCanceled`|The ticket has been canceled by the issuer.|
|`AuthTicketInvalidAlreadyUsed`|This ticket has already been used, it is not valid.|
|`AuthTicketInvalid`|This ticket is not from a user instance currently connected to Steam.|
|`PublisherIssuedBan`|The user is banned for this game. The ban came via the web api and not VAC.|
|`AuthTicketNetworkIdentityFailure`|The network identity in the ticket does not match the server authenticating the ticket.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamMarketNotAllowedReasonFlags

> **Steamworks Enum**: [EMarketNotAllowedReasonFlags]()

This enum holds reasons a user may not use the Community Market.

These constants are referenced by the following structs:

* [SteamUserMarketEligibilityResponse](user#steamusermarketeligibilityresponse)

<br>

|Member|Description|
|----|----|
|`None`|None.|
|`TemporaryFailure`|Temporary failure.|
|`AccountDisabled`|Disabled account.|
|`AccountLockedDown`|Locked account.|
|`AccountLimited`|Limited account (no purchases).|
|`TradeBanned`|The account is banned from trading items.|
|`AccountNotTrusted`|Wallet funds aren't tradable because the user has had no purchase activity in the last year or has had no purchases prior to last month.|
|`SteamGuardNotEnabled`|The user doesn't have Steam Guard enabled.|
|`SteamGuardOnlyRecentlyEnabled`|The user has Steam Guard, but it hasn't been enabled for the required number of days.|
|`RecentPasswordReset`|The user has recently forgotten their password and reset it.|
|`NewPaymentMethod`|The user has recently funded his or her wallet with a new payment method.|
|`InvalidCookie`|An invalid cookie was sent by the user.|
|`UsingNewDevice`|The user has Steam Guard, but is using a new computer or web browser.|
|`RecentSelfRefund`|The user has recently refunded a store purchase by his or herself.|
|`NewPaymentMethodCannotBeVerified`|The user has recently funded his or her wallet with a new payment method that cannot be verified.|
|`NoRecentPurchases`|Not only is the account not trusted, but they have no recent purchases at all.|
|`AcceptedWalletGift`|User accepted a wallet gift that was recently purchased.|
|`TradeCooldown`|User did something that triggered a trade cooldown (like reversing trades).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# macros



<br>

|Member|Description|
|----|----|
|`STEAM_API_BREAKPAD_INVALID_HANDLE`|(value: '0')|
|`STEAM_API_GAME_EXTRA_INFO_MAX`|(value: '64')|
|`STEAM_API_SALT_SIZE`|(value: '8')|
|`STEAM_API_GID_NIL`|(value: '-1')|
|`STEAM_API_AUTH_TICKET_INVALID`|(value: '0')|
|`STEAM_API_JOB_ID_NIL`|(value: '-1')|
|`STEAM_API_TXN_ID_NIL`|(value: '-1')|
|`STEAM_API_TXN_ID_UNKNOWN`|(value: '0')|
|`STEAM_API_API_CALL_INVALID`|(value: '0x0')|
|`STEAM_API_APP_ID_INVALID`|(value: '0x0')|
|`STEAM_API_BUNDLE_ID_INVALID`|(value: '0')|
|`STEAM_API_CELL_ID_INVALID`|(value: '0xFFFFFFFF')|
|`STEAM_API_DEPOT_ID_INVALID`|(value: '0x0')|
|`STEAM_API_ASSET_CLASS_ID_INVALID`|(value: '0x0')|
|`STEAM_API_MANIFEST_ID_INVALID`|(value: '0')|
|`STEAM_API_STEAM_ACCOUNT_ID_MASK`|(value: '0xFFFFFFFF')|
|`STEAM_API_STEAM_ACCOUNT_INSTANCE_MASK`|(value: '0x000FFFFF')|
|`STEAM_API_STEAM_USER_CONSOLE_INSTANCE`|(value: '2')|
|`STEAM_API_STEAM_USER_DESKTOP_INSTANCE`|(value: '1')|
|`STEAM_API_STEAM_USER_WEB_INSTANCE`|(value: '4')|
|`STEAM_API_PACKAGE_ID_FREE_SUB`|(value: '0x0')|
|`STEAM_API_PACKAGE_ID_INVALID`|(value: '0xFFFFFFFF')|
|`STEAM_API_PARTNER_ID_INVALID`|(value: '0')|
|`STEAM_API_PHYSICAL_ITEM_ID_INVALID`|(value: '0x0')|
|`STEAM_API_QUERY_PORT_ERROR`|(value: '0xFFFE')|
|`STEAM_API_QUERY_PORT_NOT_INITIALIZED`|(value: '0xFFFF')|
|`STEAM_ID_NIL`|(value: '0')|
|`STEAM_ID_NON_STEAM_GS`|(value: '2')|
|`STEAM_FRIENDS_MAX_FRIENDS_GROUP_NAME`|(value: '64')|
|`STEAM_FRIENDS_MAX_RICH_PRESENCE_KEY_LENGTH`|(value: '64')|
|`STEAM_FRIENDS_MAX_RICH_PRESENCE_KEYS`|(value: '20')|
|`STEAM_FRIENDS_MAX_RICH_PRESENCE_VALUE_LENGTH`|(value: '256')|
|`STEAM_FRIENDS_PERSONA_NAME_MAX`|(value: '128')|
|`STEAM_FRIENDS_ENUMERATE_FOLLOWERS_MAX`|(value: '50')|
|`STEAM_FRIENDS_FRIENDS_GROUP_LIMIT`|(value: '100')|
|`STEAM_FRIENDS_CHAT_METADATA_MAX`|(value: '8192')|
|`STEAM_FRIENDS_PERSONA_NAME_MAX_UTF16`|(value: '32')|
|`STEAM_FRIENDS_GROUP_ID_INVALID`|(value: '-1')|
|`STEAM_FRIENDS_INTERFACE_VERSION`|(value: '"SteamFriends015"')|
|`STEAM_APPS_APP_PROOF_OF_PURCHASE_KEY_MAX`|(value: '240')|
|`STEAM_APPS_INTERFACE_VERSION`|(value: '"STEAMAPPS_INTERFACE_VERSION008"')|
|`STEAM_SCREENSHOTS_INVALID_SCREENSHOT_HANDLE`|(value: '0')|
|`STEAM_SCREENSHOTS_UFS_TAG_TYPE_MAX`|(value: '255')|
|`STEAM_SCREENSHOTS_UFS_TAG_VALUE_MAX`|(value: '255')|
|`STEAM_SCREENSHOTS_MAX_TAGGED_PUBLISHED_FILES`|(value: '32')|
|`STEAM_SCREENSHOTS_MAX_TAGGED_USERS`|(value: '32')|
|`STEAM_SCREENSHOTS_THUMB_WIDTH`|(value: '200')|
|`STEAM_SCREENSHOTS_INTERFACE_VERSION`|(value: '"STEAMSCREENSHOTS_INTERFACE_VERSION003"')|
|`STEAM_USER_INTERFACE_VERSION`|(value: '"SteamUser019"')|
|`STEAM_USER_ENCRYPTED_APP_TICKET_SYMMETRIC_KEY_LEN`|(value: '32')|
|`STEAM_UTILS_INTERFACE_VERSION`|(value: '"SteamUtils009"')|
|`STEAM_UGC_NUM_RESULTS_PER_PAGE`|(value: '50')|
|`STEAM_UGC_DEVELOPER_METADATA_MAX`|(value: '5000')|
|`STEAM_UGC_QUERY_HANDLE_INVALID`|(value: '-1')|
|`STEAM_UGC_UPDATE_HANDLE_INVALID`|(value: '-1')|
|`STEAM_UGC_INTERFACE_VERSION`|(value: '"STEAMUGC_INTERFACE_VERSION015"')|
|`STEAM_INPUT_INTERFACE_VERSION`|(value: '"SteamInput006"')|
|`STEAM_INPUT_HANDLE_ALL_CONTROLLERS`|(value: '-1')|
|`STEAM_INPUT_MAX_ANALOG_ACTIONS`|(value: '24')|
|`STEAM_INPUT_MAX_ANALOG_ACTION_DATA`|(value: '1.0')|
|`STEAM_INPUT_MAX_COUNT`|(value: '16')|
|`STEAM_INPUT_MAX_DIGITAL_ACTIONS`|(value: '256')|
|`STEAM_INPUT_MAX_ORIGINS`|(value: '8')|
|`STEAM_INPUT_MIN_ANALOG_ACTION_DATA`|(value: '-1.0')|
|`STEAM_USER_STATS_LEADERBOARD_NAME_MAX`|(value: '128')|
|`STEAM_USER_STATS_STAT_NAME_MAX`|(value: '128')|
|`STEAM_USER_STATS_LEADERBOARD_DETAILS_MAX`|(value: '64')|
|`STEAM_USER_STATS_INTERFACE_VERSION`|(value: '"STEAMUSERSTATS_INTERFACE_VERSION011"')|
|`STEAM_MUSIC_INTERFACE_VERSION`|(value: '"STEAMMUSIC_INTERFACE_VERSION001"')|
|`STEAM_TIMELINE_MAX_TIMELINE_PRIORITY`|(value: '1000')|
|`STEAM_INVENTORY_RESULT_INVALID`|(value: '-1')|
|`STEAM_INVENTORY_ITEM_INSTANCE_ID_INVALID`|(value: '-1')|
|`STEAM_INVENTORY_INTERFACE_VERSION`|(value: '"STEAMINVENTORY_INTERFACE_V003"')|
|`STEAM_REMOTE_STORAGE_FILENAME_MAX`|(value: '260')|
|`STEAM_REMOTE_STORAGE_PUBLISHED_DOCUMENT_CHANGE_DESCRIPTION_MAX`|(value: '8000')|
|`STEAM_REMOTE_STORAGE_PUBLISHED_DOCUMENT_DESCRIPTION_MAX`|(value: '8000')|
|`STEAM_REMOTE_STORAGE_PUBLISHED_DOCUMENT_TITLE_MAX`|(value: '129')|
|`STEAM_REMOTE_STORAGE_PUBLISHED_FILE_URL_MAX`|(value: '256')|
|`STEAM_REMOTE_STORAGE_TAG_LIST_MAX`|(value: '1025')|
|`STEAM_REMOTE_STORAGE_PUBLISHED_FILE_ID_INVALID`|(value: '0')|
|`STEAM_REMOTE_STORAGE_PUBLISHED_FILE_UPDATE_HANDLE_INVALID`|(value: '-1')|
|`STEAM_REMOTE_STORAGE_UGC_FILE_STREAM_HANDLE_INVALID`|(value: '-1')|
|`STEAM_REMOTE_STORAGE_UGC_HANDLE_INVALID`|(value: '-1')|
|`STEAM_REMOTE_STORAGE_ENUMERATE_PUBLISHED_FILES_MAX_RESULTS`|(value: '50')|
|`STEAM_REMOTE_STORAGE_MAX_CLOUD_FILE_CHUNK_SIZE`|(value: '104857600')|
|`STEAM_REMOTE_STORAGE_INTERFACE_VERSION`|(value: '"STEAMREMOTESTORAGE_INTERFACE_VERSION014"')|
|`STEAM_MATCHMAKING_SERVER_QUERY_INVALID`|(value: '0xffffffff')|
|`STEAM_MATCHMAKING_MAX_LOBBY_KEY_LENGTH`|(value: '255')|
|`STEAM_MATCHMAKING_FAVORITE_FLAG_FAVORITE`|(value: '0x01')|
|`STEAM_MATCHMAKING_FAVORITE_FLAG_HISTORY`|(value: '0x02')|
|`STEAM_MATCHMAKING_FAVORITE_FLAG_NONE`|(value: '0x00')|
|`STEAM_MATCHMAKING_SERVERS_INTERFACE_VERSION`|(value: '"SteamMatchMakingServers002"')|
|`STEAM_MATCHMAKING_INTERFACE_VERSION`|(value: '"SteamMatchMaking009"')|
|`STEAM_NETWORKING_POLL_GROUP_INVALID`|(value: '0')|
|`STEAM_NETWORKING_SOCKETS_MAX_MESSAGE_SIZE_SEND`|(value: '524288')|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamId

> **Steamworks Struct**: [steam_api::CSteamID](https://partner.steamgames.com/doc/api/steam_api#CSteamID)

This struct holds details about the globally unique identifier for all Steam accounts, Steam groups, Lobbies and Chat rooms.

This struct is referenced by the following functions:

* [steam_user_decode_steam_id](user#steam_user_decode_steam_id)

<br>

|Member|Type|Description|
|----|----|----|
|id64|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unique ID.|
|account_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The account ID.|
|account_instance|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The account instance.|
|universe|[SteamApiUniverse](api#steamapiuniverse)|The universe, or self-contained Steam instance, this account belongs to.|
|account_type|[SteamApiAccountType](api#steamapiaccounttype)|The type of account.|
|is_valid|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this Steam ID is valid.|
|is_lobby|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this Steam ID is a lobby.|
|is_individual|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is an individual user account ID.|
|is_game_server|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is a persistent (not anonymous) game server account ID.|
|is_anon_game_server|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is an anonymous game server account.|
|is_anon_user|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is an anonymous user account.|
|is_content_server|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is a content server account ID.|
|is_clan|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is a clan account ID.|
|is_chat|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is a chat account ID.|

<br>


---
