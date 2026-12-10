<a id="top"></a>

# **User**

> **Steamworks Interface**: [ISteamUser](https://partner.steamgames.com/doc/api/ISteamUser)

This module contains functions for accessing and manipulating Steam user information.

This is also where the APIs for [Steam Voice](https://partner.steamgames.com/doc/features/voice) are exposed.

## Functions

These are the functions of the User module:

* [steam_user_advertise_game](user#steam_user_advertise_game)
* [steam_user_begin_auth_session](user#steam_user_begin_auth_session)
* [steam_user_is_behind_nat](user#steam_user_is_behind_nat)
* [steam_user_is_phone_identifying](user#steam_user_is_phone_identifying)
* [steam_user_is_phone_requiring_verification](user#steam_user_is_phone_requiring_verification)
* [steam_user_is_phone_verified](user#steam_user_is_phone_verified)
* [steam_user_is_two_factor_enabled](user#steam_user_is_two_factor_enabled)
* [steam_user_logged_on](user#steam_user_logged_on)
* [steam_user_set_duration_control_online_state](user#steam_user_set_duration_control_online_state)
* [steam_user_cancel_auth_ticket](user#steam_user_cancel_auth_ticket)
* [steam_user_decompress_voice](user#steam_user_decompress_voice)
* [steam_user_end_auth_session](user#steam_user_end_auth_session)
* [steam_user_get_auth_session_ticket](user#steam_user_get_auth_session_ticket)
* [steam_user_get_h_steam_user](user#steam_user_get_h_steam_user)
* [steam_user_get_player_steam_level](user#steam_user_get_player_steam_level)
* [steam_user_get_steam_id](user#steam_user_get_steam_id)
* [steam_user_decode_steam_id](user#steam_user_decode_steam_id)
* [steam_user_start_voice_recording](user#steam_user_start_voice_recording)
* [steam_user_stop_voice_recording](user#steam_user_stop_voice_recording)
* [steam_user_get_voice_optimal_sample_rate](user#steam_user_get_voice_optimal_sample_rate)
* [steam_user_get_available_voice](user#steam_user_get_available_voice)
* [steam_user_get_voice](user#steam_user_get_voice)
* [steam_user_request_encrypted_app_ticket](user#steam_user_request_encrypted_app_ticket)
* [steam_user_get_encrypted_app_ticket](user#steam_user_get_encrypted_app_ticket)
* [steam_user_get_game_badge_level](user#steam_user_get_game_badge_level)
* [steam_user_request_auth_ticket_for_web_api](user#steam_user_request_auth_ticket_for_web_api)
* [steam_user_fetch_auth_ticket_for_web_api](user#steam_user_fetch_auth_ticket_for_web_api)
* [steam_user_get_duration_control](user#steam_user_get_duration_control)
* [steam_user_request_store_auth_url](user#steam_user_request_store_auth_url)
* [steam_user_get_market_eligibility](user#steam_user_get_market_eligibility)
* [steam_user_track_app_usage_event](user#steam_user_track_app_usage_event)
* [steam_user_user_has_license_for_app](user#steam_user_user_has_license_for_app)
* [steam_user_set_callback_steam_servers_connected](user#steam_user_set_callback_steam_servers_connected)
* [steam_user_clear_callback_steam_servers_connected](user#steam_user_clear_callback_steam_servers_connected)
* [steam_user_set_callback_steam_server_connect_failure](user#steam_user_set_callback_steam_server_connect_failure)
* [steam_user_clear_callback_steam_server_connect_failure](user#steam_user_clear_callback_steam_server_connect_failure)
* [steam_user_set_callback_steam_servers_disconnected](user#steam_user_set_callback_steam_servers_disconnected)
* [steam_user_clear_callback_steam_servers_disconnected](user#steam_user_clear_callback_steam_servers_disconnected)
* [steam_user_set_callback_client_game_server_deny](user#steam_user_set_callback_client_game_server_deny)
* [steam_user_clear_callback_client_game_server_deny](user#steam_user_clear_callback_client_game_server_deny)
* [steam_user_set_callback_licenses_updated](user#steam_user_set_callback_licenses_updated)
* [steam_user_clear_callback_licenses_updated](user#steam_user_clear_callback_licenses_updated)
* [steam_user_set_callback_microtxn_authorization_response](user#steam_user_set_callback_microtxn_authorization_response)
* [steam_user_clear_callback_microtxn_authorization_response](user#steam_user_clear_callback_microtxn_authorization_response)
* [steam_user_set_callback_get_auth_session_ticket_response](user#steam_user_set_callback_get_auth_session_ticket_response)
* [steam_user_clear_callback_get_auth_session_ticket_response](user#steam_user_clear_callback_get_auth_session_ticket_response)
* [steam_user_set_callback_validate_auth_ticket_response](user#steam_user_set_callback_validate_auth_ticket_response)
* [steam_user_clear_callback_validate_auth_ticket_response](user#steam_user_clear_callback_validate_auth_ticket_response)

## Constants

These are the constants and enums of the User module:

* [SteamUserDurationControlProgress](user#steamuserdurationcontrolprogress)
* [SteamUserDurationControlNotification](user#steamuserdurationcontrolnotification)
* [SteamUserBeginAuthSessionResult](user#steamuserbeginauthsessionresult)
* [SteamUserDurationControlOnlineState](user#steamuserdurationcontrolonlinestate)
* [SteamUserUgcList](user#steamuserugclist)
* [SteamUserUgcListSortOrder](user#steamuserugclistsortorder)

## Structs

These are the structs of the User module:

* [SteamUserStoreAuthUrlResponse](user#steamuserstoreauthurlresponse)
* [SteamUserEncryptedAppTicketResponse](user#steamuserencryptedappticketresponse)
* [SteamUserDurationControl](user#steamuserdurationcontrol)
* [SteamUserMarketEligibilityResponse](user#steamusermarketeligibilityresponse)
* [SteamUserAuthSessionTicket](user#steamuserauthsessionticket)
* [SteamUserGetAuthSessionTicketResponse](user#steamusergetauthsessionticketresponse)
* [SteamUserAvailableVoice](user#steamuseravailablevoice)
* [SteamUserGetVoiceResult](user#steamusergetvoiceresult)
* [SteamUserDecompressVoiceResult](user#steamuserdecompressvoiceresult)
* [SteamUserValidateAuthTicketResponse](user#steamuservalidateauthticketresponse)
* [SteamUserGetTicketForWebApiResponse](user#steamusergetticketforwebapiresponse)
* [SteamUserSteamServersDisconnected](user#steamusersteamserversdisconnected)
* [SteamUserSteamServerConnectFailure](user#steamusersteamserverconnectfailure)
* [SteamUserClientGameServerDeny](user#steamuserclientgameserverdeny)
* [SteamUserMicroTxnAuthorizationResponse](user#steamusermicrotxnauthorizationresponse)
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

# steam_user_advertise_game

> **Steamworks Function**: [ISteamUser::AdvertiseGame](https://partner.steamgames.com/doc/api/ISteamUser#AdvertiseGame)

This function sets the rich presence data for an unsecured game server that the user is playing on. This allows friends to be able to view the game info and join your game.

When you are using Steam authentication system this call is never required, the auth system automatically sets the appropriate rich presence.

<br>

**Syntax:**

> ```gml
> steam_user_advertise_game(steam_id_game_server, server_ip, server_port)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id_game_server|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This should be `STEAM_ID_NON_STEAM_GS` ([k_steamIDNonSteamGS](https://partner.steamgames.com/doc/api/steam_api#k_steamIDNonSteamGS)) if you're setting the IP/Port, otherwise it should be `STEAM_ID_NIL` ([k_steamIDNil](https://partner.steamgames.com/doc/api/steam_api#k_steamIDNil)) if you're clearing this.|
|server_ip|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The IP of the game server in host order, i.e 127.0.0.1 == 0x7f000001.|
|server_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The connection port of the game server, in host order.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_begin_auth_session

> **Steamworks Function**: [ISteamUser::BeginAuthSession](https://partner.steamgames.com/doc/api/ISteamUser#BeginAuthSession)

This function authenticates the ticket from the entity Steam ID to be sure it is valid and isn't reused. Note that identity is not confirmed until the response callback is received and the return value in that callback is checked for success.

The ticket is created on the entity with [steam_user_get_auth_session_ticket](user#steam_user_get_auth_session_ticket) or [ISteamGameServer::GetAuthSessionTicket](https://partner.steamgames.com/doc/api/ISteamGameServer#GetAuthSessionTicket) and then needs to be provided over the network for the other end to validate.

This registers for additional [ValidateAuthTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#ValidateAuthTicketResponse_t) callbacks if the entity goes offline or cancels the ticket. See [SteamAuthSessionResponse](api#steamauthsessionresponse) for more information.

When the multiplayer session terminates you must call [steam_user_end_auth_session](user#steam_user_end_auth_session).

See also: [User Authentication and Ownership](https://partner.steamgames.com/doc/features/auth)

Note that the validation result is delivered through the callback set with [steam_user_set_callback_validate_auth_ticket_response](user#steam_user_set_callback_validate_auth_ticket_response).

<br>

**Syntax:**

> ```gml
> steam_user_begin_auth_session(auth_ticket, steam_id, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|auth_ticket|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The auth ticket to validate. The size of the buffer must be the ticket size provided by the call that created the ticket.|
|steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The entity's Steam ID that sent this ticket.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the ticket in bytes. Defaults to the buffer size minus the offset.|

<br>

**Returns:**

> [SteamUserBeginAuthSessionResult](user#steamuserbeginauthsessionresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_is_behind_nat

> **Steamworks Function**: [ISteamUser::BIsBehindNAT](https://partner.steamgames.com/doc/api/ISteamUser#BIsBehindNAT)

This function checks if the current user looks like they are behind a NAT device.

This is only valid if the user is connected to the Steam servers and may not catch all forms of NAT.

<br>

**Syntax:**

> ```gml
> steam_user_is_behind_nat()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_is_phone_identifying

> **Steamworks Function**: [ISteamUser::BIsPhoneIdentifying](https://partner.steamgames.com/doc/api/ISteamUser#BIsPhoneIdentifying)

This function checks whether the user's phone number is used to uniquely identify them.

<br>

**Syntax:**

> ```gml
> steam_user_is_phone_identifying()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_is_phone_requiring_verification

> **Steamworks Function**: [ISteamUser::BIsPhoneRequiringVerification](https://partner.steamgames.com/doc/api/ISteamUser#BIsPhoneRequiringVerification)

This function checks whether the current user's phone number is awaiting (re)verification.

<br>

**Syntax:**

> ```gml
> steam_user_is_phone_requiring_verification()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_is_phone_verified

> **Steamworks Function**: [ISteamUser::BIsPhoneVerified](https://partner.steamgames.com/doc/api/ISteamUser#BIsPhoneVerified)

This function checks whether the current user has verified their phone number.

See the [Steam Guard Mobile Authenticator](https://support.steampowered.com/kb_article.php?ref=8625-wrah-9030) page on the customer facing Steam Support site for more information.

<br>

**Syntax:**

> ```gml
> steam_user_is_phone_verified()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_is_two_factor_enabled

> **Steamworks Function**: [ISteamUser::BIsTwoFactorEnabled](https://partner.steamgames.com/doc/api/ISteamUser#BIsTwoFactorEnabled)

This function checks whether the current user has Steam Guard two factor authentication enabled on their account.

See the [Steam Guard Mobile Authenticator](https://support.steampowered.com/kb_article.php?ref=8625-wrah-9030) page on the customer facing Steam Support site for more information.

<br>

**Syntax:**

> ```gml
> steam_user_is_two_factor_enabled()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_logged_on

> **Steamworks Function**: [ISteamUser::BLoggedOn](https://partner.steamgames.com/doc/api/ISteamUser#BLoggedOn)

This function checks if the current user's Steam client is connected to the Steam servers.

If it's not then no real-time services provided by the Steamworks API will be enabled. The Steam client will automatically be trying to recreate the connection as often as possible. When the connection is restored a [SteamServersConnected_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServersConnected_t) callback will be posted.

You usually don't need to check for this yourself. All of the API calls that rely on this will check internally. Forcefully disabling stuff when the player loses access is usually not a very good experience for the player and you could be preventing them from accessing APIs that do not need a live connection to Steam.

<br>

**Syntax:**

> ```gml
> steam_user_logged_on()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the Steam client current has a live connection to the Steam servers; otherwise, `false` if there is no active connection due to either a networking issue on the local machine, or the Steam server is down/busy.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_duration_control_online_state

> **Steamworks Function**: [ISteamUser::BSetDurationControlOnlineState](https://partner.steamgames.com/doc/api/ISteamUser#BSetDurationControlOnlineState)

This function allows the game to specify the offline/online gameplay state for Steam china duration control.

<br>

**Syntax:**

> ```gml
> steam_user_set_duration_control_online_state(state)
> ```

|Argument|Type|Description|
|----|----|----|
|state|[SteamUserDurationControlOnlineState](user#steamuserdurationcontrolonlinestate)|The new gameplay state.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the online state was set successfully; otherwise, `false`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_cancel_auth_ticket

> **Steamworks Function**: [ISteamUser::CancelAuthTicket](https://partner.steamgames.com/doc/api/ISteamUser#CancelAuthTicket)

This function cancels an auth ticket received from [steam_user_get_auth_session_ticket](user#steam_user_get_auth_session_ticket) or [steam_user_request_auth_ticket_for_web_api](user#steam_user_request_auth_ticket_for_web_api). This should be called when no longer playing with the specified entity.

See also: [User Authentication and Ownership](https://partner.steamgames.com/doc/features/auth)

<br>

**Syntax:**

> ```gml
> steam_user_cancel_auth_ticket(auth_ticket_handle)
> ```

|Argument|Type|Description|
|----|----|----|
|auth_ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The active auth ticket to cancel.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_decompress_voice

> **Steamworks Function**: [ISteamUser::DecompressVoice](https://partner.steamgames.com/doc/api/ISteamUser#DecompressVoice)

This function decodes the compressed voice data returned by [steam_user_get_voice](user#steam_user_get_voice).

The output data is raw single-channel 16-bit PCM audio. The decoder supports any sample rate from 11025 to 48000. See [steam_user_get_voice_optimal_sample_rate](user#steam_user_get_voice_optimal_sample_rate) for more information.

It is recommended that you start with a 20KiB buffer and then reallocate as necessary.

See [Steam Voice](https://partner.steamgames.com/doc/features/voice) for more information.

<br>

**Syntax:**

> ```gml
> steam_user_decompress_voice(compressed, dest, desired_sample_rate, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|compressed|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The compressed data received from [steam_user_get_voice](user#steam_user_get_voice).|
|dest|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer where the raw audio data will be returned. This can then be passed to your audio subsystems for playback.|
|desired_sample_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The sample rate that will be returned. This can be from 11025 to 48000, you should either use the rate that works best for your audio playback system, which likely takes the user's audio hardware into account, or you can use [steam_user_get_voice_optimal_sample_rate](user#steam_user_get_voice_optimal_sample_rate) to get the native sample rate of the Steam voice decoder.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes. Defaults to the buffer size minus the offset.|

<br>

**Returns:**

> [SteamUserDecompressVoiceResult](user#steamuserdecompressvoiceresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_end_auth_session

> **Steamworks Function**: [ISteamUser::EndAuthSession](https://partner.steamgames.com/doc/api/ISteamUser#EndAuthSession)

This function ends an auth session that was started with [steam_user_begin_auth_session](user#steam_user_begin_auth_session). This should be called when no longer playing with the specified entity.

See: [User Authentication and Ownership](https://partner.steamgames.com/doc/features/auth)

<br>

**Syntax:**

> ```gml
> steam_user_end_auth_session(steam_id)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The entity to end the active auth session with.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_auth_session_ticket

> **Steamworks Function**: [ISteamUser::GetAuthSessionTicket](https://partner.steamgames.com/doc/api/ISteamUser#GetAuthSessionTicket)

This function retrieves an authentication ticket to be sent to the entity who wishes to authenticate you.

After calling this you can send the ticket to the entity where they can then call [steam_user_begin_auth_session](user#steam_user_begin_auth_session) / [ISteamGameServer::BeginAuthSession](https://partner.steamgames.com/doc/api/ISteamGameServer#BeginAuthSession) to verify this entity's integrity.

> [!NOTE]
>
>  This API can not be used to create a ticket for use by the [ISteamUserAuth::AuthenticateUserTicket](https://partner.steamgames.com/doc/webapi/ISteamUserAuth#AuthenticateUserTicket) Web API. Use the [steam_user_request_auth_ticket_for_web_api](user#steam_user_request_auth_ticket_for_web_api) call instead.

Note that the ticket is only ready to be sent once the callback set with [steam_user_set_callback_get_auth_session_ticket_response](user#steam_user_set_callback_get_auth_session_ticket_response) has fired for it.

<br>

**Syntax:**

> ```gml
> steam_user_get_auth_session_ticket(out_ticket, identity_type=undefined, identity_value=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|out_ticket|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer where the new auth ticket will be copied into if the call was successful. Typically a buffer size of 1024 will be sufficient. However, in certain cases (e.g., when an application has a large amount of available DLC), a larger buffer size may be required.|
|identity_type|[SteamNetworkingIdentityType](networking#steamnetworkingidentitytype)|The type of the remote system's identity that will authenticate the ticket. Omit for no identity. If it is peer-to-peer then the user steam ID (`SteamId`). If it is a game server, then the game server steam ID may be used if it was obtained from a trusted 3rd party (`SteamId`), otherwise use the IP address (`IpAddress`). If it is a service, a string identifier of that service if one is provided (`GenericString`).|
|identity_value|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identity's payload - shape depends on `identity_type`: `SteamId` is a Real (the steam ID); `IpAddress` is a `{ip: String, port: Real}` struct; `GenericString` is a String; `GenericBytes` is an Array of Real (0-255 each, up to 32 elements). Omit/undefined when `identity_type` is omitted.|

<br>

**Returns:**

> [SteamUserAuthSessionTicket](user#steamuserauthsessionticket)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_h_steam_user

> **Steamworks Function**: [ISteamUser::GetHSteamUser](https://partner.steamgames.com/doc/api/ISteamUser#GetHSteamUser)

This function gets the Steam user handle that this interface represents.

This is only used internally by the API, and by a few select interfaces that support multi-user.

<br>

**Syntax:**

> ```gml
> steam_user_get_h_steam_user()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_player_steam_level

> **Steamworks Function**: [ISteamUser::GetPlayerSteamLevel](https://partner.steamgames.com/doc/api/ISteamUser#GetPlayerSteamLevel)

This function gets the Steam level of the user, as shown on their Steam community profile.

<br>

**Syntax:**

> ```gml
> steam_user_get_player_steam_level()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_steam_id

> **Steamworks Function**: [ISteamUser::GetSteamID](https://partner.steamgames.com/doc/api/ISteamUser#GetSteamID)

This function gets the Steam ID of the account currently logged into the Steam client. This is commonly called the 'current user', or 'local user'.

A Steam ID is a unique identifier for a Steam accounts, Steam groups, Lobbies and Chat rooms, and used to differentiate users in all parts of the Steamworks API.

<br>

**Syntax:**

> ```gml
> steam_user_get_steam_id()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_decode_steam_id

> **Steamworks Function**: N / A

This function gets information about the given Steam ID and returns it in a struct.

<br>

**Syntax:**

> ```gml
> steam_user_decode_steam_id(steam_id)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID to get information about.|

<br>

**Returns:**

> [SteamId](api#steamid)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_start_voice_recording

> **Steamworks Function**: [ISteamUser::StartVoiceRecording](https://partner.steamgames.com/doc/api/ISteamUser#StartVoiceRecording)

This function starts voice recording.

Once started, use [steam_user_get_available_voice](user#steam_user_get_available_voice) and [steam_user_get_voice](user#steam_user_get_voice) to get the data, and then call [steam_user_stop_voice_recording](user#steam_user_stop_voice_recording) when the user has released their push-to-talk hotkey or the game session has completed.

See [Steam Voice](https://partner.steamgames.com/doc/features/voice) for more information.

<br>

**Syntax:**

> ```gml
> steam_user_start_voice_recording()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_stop_voice_recording

> **Steamworks Function**: [ISteamUser::StartVoiceRecording](https://partner.steamgames.com/doc/api/ISteamUser#StartVoiceRecording)

This function stops voice recording.

Because people often release push-to-talk keys early, the system will keep recording for a little bit after this function is called. As such, [steam_user_get_voice](user#steam_user_get_voice) should continue to be called until it returns `SteamApiVoiceResult.NotRecording`, only then will voice recording be stopped.

<br>

**Syntax:**

> ```gml
> steam_user_stop_voice_recording()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_voice_optimal_sample_rate

> **Steamworks Function**: [ISteamUser::GetVoiceOptimalSampleRate](https://partner.steamgames.com/doc/api/ISteamUser#GetVoiceOptimalSampleRate)

This function gets the native sample rate of the Steam voice decoder.

Using this sample rate for [steam_user_decompress_voice](user#steam_user_decompress_voice) will perform the least CPU processing. However, the final audio quality will depend on how well the audio device (and/or your application's audio output SDK) deals with lower sample rates. You may find that you get the best audio output quality when you ignore this function and use the native sample rate of your audio output device, which is usually 48000 or 44100.

See [Steam Voice](https://partner.steamgames.com/doc/features/voice) for more information.

<br>

**Syntax:**

> ```gml
> steam_user_get_voice_optimal_sample_rate()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_available_voice

> **Steamworks Function**: [ISteamUser::GetAvailableVoice](https://partner.steamgames.com/doc/api/ISteamUser#GetAvailableVoice)

This function checks to see if there is captured audio data available from [steam_user_get_voice](user#steam_user_get_voice), and gets the size of the data.

Most applications will only use compressed data and should ignore the other parameters, which exist primarily for backwards compatibility. See [steam_user_get_voice](user#steam_user_get_voice) for further explanation of "uncompressed" data.

See [Steam Voice](https://partner.steamgames.com/doc/features/voice) for more information.

<br>

**Syntax:**

> ```gml
> steam_user_get_available_voice()
> ```

<br>

**Returns:**

> [SteamUserAvailableVoice](user#steamuseravailablevoice)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_voice

> **Steamworks Function**: [ISteamUser::GetVoice](https://partner.steamgames.com/doc/api/ISteamUser#GetVoice)

This function reads captured audio data from the microphone buffer.

The compressed data can be transmitted by your application and decoded back into raw audio data using [steam_user_decompress_voice](user#steam_user_decompress_voice) on the other side. The compressed data provided is in an arbitrary format and is not meant to be played directly.

This should be called once per frame, and at worst no more than four times a second to keep the microphone input delay as low as possible. Calling this any less may result in gaps in the returned stream.

It is recommended that you pass in an 8 kilobytes or larger destination buffer for compressed audio. Static buffers are recommended for performance reasons. However, if you would like to allocate precisely the right amount of space for a buffer before each call you may use [steam_user_get_available_voice](user#steam_user_get_available_voice) to find out how much data is available to be read.

> [!NOTE]
>
>  "Uncompressed" audio is a deprecated feature and should not be used by most applications. It is raw single-channel 16-bit PCM wave data which may have been run through preprocessing filters and/or had silence removed, so the uncompressed audio could have a shorter duration than you expect. There may be no data at all during long periods of silence. Also, fetching uncompressed audio will cause [steam_user_get_voice](user#steam_user_get_voice) to discard any leftover compressed audio, so you must fetch both types at once. Finally, [steam_user_get_available_voice](user#steam_user_get_available_voice) is not precisely accurate when the uncompressed size is requested. So if you really need to use uncompressed audio, you should call [steam_user_get_voice](user#steam_user_get_voice) GetVoice frequently with two very large (20KiB+) output buffers instead of trying to allocate perfectly-sized buffers. Most applications should ignore all of these details and leave the "uncompressed" parameters as 0.

See [Steam Voice](https://partner.steamgames.com/doc/features/voice) for more information.

<br>

**Syntax:**

> ```gml
> steam_user_get_voice(want_compressed, dest_compressed, want_uncompressed, dest_uncompressed, desired_sample_rate)
> ```

|Argument|Type|Description|
|----|----|----|
|want_compressed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This should always be `true`.|
|dest_compressed|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer where the audio data will be copied into.|
|want_uncompressed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Deprecated.|
|dest_uncompressed|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Deprecated.|
|desired_sample_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Deprecated.|

<br>

**Returns:**

> [SteamUserGetVoiceResult](user#steamusergetvoiceresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_request_encrypted_app_ticket

> **Steamworks Function**: [ISteamUser::RequestEncryptedAppTicket](https://partner.steamgames.com/doc/api/ISteamUser#RequestEncryptedAppTicket)

This function requests an application ticket encrypted with the secret "encrypted app ticket key".

The encryption key can be obtained from the [Encrypted App Ticket Key](https://partner.steamgames.com/apps/sdkauth/) page on the App Admin for your app.

There can only be one [EncryptedAppTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#EncryptedAppTicketResponse_t) pending, and this call is subject to a 60 second rate limit.

After receiving the response you should call [steam_user_get_encrypted_app_ticket](user#steam_user_get_encrypted_app_ticket) to get the ticket data, and then you need to send it to a secure server to be decrypted with the [SteamEncryptedAppTicket](https://partner.steamgames.com/doc/api/SteamEncryptedAppTicket) functions.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_request_encrypted_app_ticket(data_to_include, callback, buffer_offset=undefined, buffer_count=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|data_to_include|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The data which will be encrypted into the ticket.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|
|buffer_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the buffer, in bytes. Defaults to 0.|
|buffer_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The length of the data, in bytes. Defaults to the buffer size minus the offset.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::EncryptedAppTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#EncryptedAppTicketResponse_t)

Called when an encrypted application ticket has been received.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserEncryptedAppTicketResponse](user#steamuserencryptedappticketresponse)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_encrypted_app_ticket

> **Steamworks Function**: [ISteamUser::GetEncryptedAppTicket](https://partner.steamgames.com/doc/api/ISteamUser#GetEncryptedAppTicket)

This function retrieves an encrypted ticket.

This should be called after requesting an encrypted app ticket with [steam_user_request_encrypted_app_ticket](user#steam_user_request_encrypted_app_ticket) and receiving the [EncryptedAppTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#EncryptedAppTicketResponse_t) call result. You should then pass this encrypted ticket to your secure servers to be decrypted using your secret key using [SteamEncryptedAppTicket::BDecryptTicket](https://partner.steamgames.com/doc/api/SteamEncryptedAppTicket#BDecryptTicket).

> [!NOTE]
>
>  If you call this without calling [steam_user_request_encrypted_app_ticket](user#steam_user_request_encrypted_app_ticket), the call may succeed but you will likely get a stale ticket.

<br>

**Syntax:**

> ```gml
> steam_user_get_encrypted_app_ticket(out_ticket)
> ```

|Argument|Type|Description|
|----|----|----|
|out_ticket|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The encrypted app ticket is copied into this buffer.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The number of bytes copied into the buffer.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_game_badge_level

> **Steamworks Function**: [ISteamUser::GetGameBadgeLevel](https://partner.steamgames.com/doc/api/ISteamUser#GetGameBadgeLevel)

This function gets the level of the user's Steam badge for your game.

The user can have two different badges for a series; the regular badge (max level 5) and the foil badge (max level 1).

<br>

**Syntax:**

> ```gml
> steam_user_get_game_badge_level(series, foil)
> ```

|Argument|Type|Description|
|----|----|----|
|series|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If you only have one set of cards, the series will be 1.|
|foil|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to check if they have received the foil badge.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_request_auth_ticket_for_web_api

> **Steamworks Function**: [ISteamUser::GetAuthTicketForWebApi](https://partner.steamgames.com/doc/api/ISteamUser#GetAuthTicketForWebApi)

This function requests an authentication ticket for use with the ISteamUserAuth Web API.

The ticket handle is returned synchronously, but the ticket bytes are not ready until `callback` fires. Once it fires with a successful result, call [steam_user_fetch_auth_ticket_for_web_api](user#steam_user_fetch_auth_ticket_for_web_api) with the same handle to copy the ticket bytes into a buffer.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_request_auth_ticket_for_web_api(identity, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|identity|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identity of the remote service that will authenticate the ticket, as a string identifier. Pass an empty string if none was provided.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the ticket is ready to fetch.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The ticket handle, used to correlate the callback and to call [steam_user_fetch_auth_ticket_for_web_api](user#steam_user_fetch_auth_ticket_for_web_api).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::GetTicketForWebApiResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#GetTicketForWebApiResponse_t)

Called when the requested ticket is ready (or has failed).

|Key|Type|Description|
|----|----|----|
|result|[SteamUserGetTicketForWebApiResponse](user#steamusergetticketforwebapiresponse)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_fetch_auth_ticket_for_web_api

> **Steamworks Function**: N / A

This function copies the ticket bytes held natively for a completed [steam_user_request_auth_ticket_for_web_api](user#steam_user_request_auth_ticket_for_web_api) callback into a GML buffer. The held bytes are released once fetched.

<br>

**Syntax:**

> ```gml
> steam_user_fetch_auth_ticket_for_web_api(auth_ticket_handle, out_ticket)
> ```

|Argument|Type|Description|
|----|----|----|
|auth_ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ticket handle returned by [steam_user_request_auth_ticket_for_web_api](user#steam_user_request_auth_ticket_for_web_api).|
|out_ticket|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Returns the ticket bytes by copying them into this buffer. Size it to at least [SteamUserGetTicketForWebApiResponse](user#steamusergetticketforwebapiresponse)'s `ticket_size` field from the callback.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_duration_control

> **Steamworks Function**: [ISteamUser::GetDurationControl](https://partner.steamgames.com/doc/api/ISteamUser#GetDurationControl)

This function retrieves anti indulgence / duration control for the current user / game combination.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_get_duration_control(callback)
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

> **Steamworks Callback**: [ISteamUser::DurationControl_t](https://partner.steamgames.com/doc/api/ISteamUser#DurationControl_t)

Called when the user's playtime/duration-control information has been received (used for the anti-addiction / playtime systems required in some regions).

|Key|Type|Description|
|----|----|----|
|result|[SteamUserDurationControl](user#steamuserdurationcontrol)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_request_store_auth_url

> **Steamworks Function**: [ISteamUser::RequestStoreAuthURL](https://partner.steamgames.com/doc/api/ISteamUser#RequestStoreAuthURL)

This function requests a URL that authenticates an in-game browser for store checkout, then redirects.

As long as the in-game browser accepts and handles session cookies, Steam microtransaction checkout pages will automatically recognise the user instead of presenting a login page.

> [!NOTE]
>
>  The URL has a very short lifetime to prevent history-snooping attacks, so you should only call this API when you are about to launch the browser, or else immediately navigate to the result URL using a hidden browser window.

> [!NOTE]
>
>  The resulting authorisation cookie has an expiration time of one day, so it would be a good idea to request and visit a new auth URL every 12 hours.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_request_store_auth_url(redirect_url, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|redirect_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL to redirect the user to once the in-game browser has been authenticated for the store.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call upon completion.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::StoreAuthURLResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#StoreAuthURLResponse_t)

Called when a store authentication URL has been received.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserStoreAuthUrlResponse](user#steamuserstoreauthurlresponse)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_get_market_eligibility

> **Steamworks Function**: [ISteamUser::GetMarketEligibility](https://partner.steamgames.com/doc/api/ISteamUser#GetMarketEligibility)

This function checks whether or not an account is allowed to use the market.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_get_market_eligibility(callback)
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

> **Steamworks Callback**: [ISteamUser::MarketEligibilityResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#MarketEligibilityResponse_t)

Called when the user's Steam Community Market eligibility has been received.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserMarketEligibilityResponse](user#steamusermarketeligibilityresponse)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_track_app_usage_event

> **Steamworks Function**: [ISteamUser::TrackAppUsageEvent](https://partner.steamgames.com/doc/api/ISteamUser#TrackAppUsageEvent)

This function was previously used by a few games to track usage events before Stats and Achievements (now deprecated).

<br>

**Syntax:**

> ```gml
> steam_user_track_app_usage_event(game_id, app_usage_event, extra_info)
> ```

|Argument|Type|Description|
|----|----|----|
|game_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The game ID that the usage event applies to.|
|app_usage_event|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of app usage event to track.|
|extra_info|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Additional information describing the event.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_user_has_license_for_app

> **Steamworks Function**: [ISteamUser::UserHasLicenseForApp](https://partner.steamgames.com/doc/api/ISteamUser#UserHasLicenseForApp)

This function checks if the user owns a specific piece of Downloadable Content (DLC).

This can only be called after sending the user's auth ticket to [ISteamGameServer::BeginAuthSession](https://partner.steamgames.com/doc/api/ISteamGameServer#BeginAuthSession).

<br>

**Syntax:**

> ```gml
> steam_user_user_has_license_for_app(steam_id, app_id)
> ```

|Argument|Type|Description|
|----|----|----|
|steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the user to check.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The DLC App ID to check if the user owns it.|

<br>

**Returns:**

> [SteamApiUserHasLicenseForAppResult](api#steamapiuserhaslicenseforappresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_callback_steam_servers_connected

> **Steamworks Function**: N / A

This function sets the function to be called when a connection to the Steam servers is established.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_set_callback_steam_servers_connected(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a connection to the Steam servers is established.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::SteamServersConnected_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServersConnected_t)

Called when a connection to the Steam servers has been established.

This callback receives no arguments.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_clear_callback_steam_servers_connected

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_user_set_callback_steam_servers_connected](user#steam_user_set_callback_steam_servers_connected).

<br>

**Syntax:**

> ```gml
> steam_user_clear_callback_steam_servers_connected()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_callback_steam_server_connect_failure

> **Steamworks Function**: N / A

This function sets the function to be called when a connection attempt has failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_set_callback_steam_server_connect_failure(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when a connection attempt to the Steam servers fails.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::SteamServerConnectFailure_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServerConnectFailure_t)

Called when a connection attempt to the Steam servers has failed.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserSteamServerConnectFailure](user#steamusersteamserverconnectfailure)|The details of the failure.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_clear_callback_steam_server_connect_failure

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_user_set_callback_steam_server_connect_failure](user#steam_user_set_callback_steam_server_connect_failure).

<br>

**Syntax:**

> ```gml
> steam_user_clear_callback_steam_server_connect_failure()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_callback_steam_servers_disconnected

> **Steamworks Function**: N / A

This function sets the function to be called if the client has lost connection to the Steam servers.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_set_callback_steam_servers_disconnected(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the connection to the Steam servers is lost.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::SteamServersDisconnected_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServersDisconnected_t)

Called when the client has lost its connection to the Steam servers.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserSteamServersDisconnected](user#steamusersteamserversdisconnected)|The reason for the disconnection.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_clear_callback_steam_servers_disconnected

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_user_set_callback_steam_servers_disconnected](user#steam_user_set_callback_steam_servers_disconnected).

<br>

**Syntax:**

> ```gml
> steam_user_clear_callback_steam_servers_disconnected()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_callback_client_game_server_deny

> **Steamworks Function**: N / A

This function sets the function to be called when a message is sent by the Steam server to the client telling it to disconnect from the specified game server, which it may be in the process of or already connected to. The game client should immediately disconnect upon receiving this message.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_set_callback_client_game_server_deny(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when Steam requests that the client disconnect from a game server.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::ClientGameServerDeny_t](https://partner.steamgames.com/doc/api/ISteamUser#ClientGameServerDeny_t)

Called when the Steam servers tell the client to disconnect from the given game server.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserClientGameServerDeny](user#steamuserclientgameserverdeny)|The details of the denial.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_clear_callback_client_game_server_deny

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_user_set_callback_client_game_server_deny](user#steam_user_set_callback_client_game_server_deny).

<br>

**Syntax:**

> ```gml
> steam_user_clear_callback_client_game_server_deny()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_callback_licenses_updated

> **Steamworks Function**: N / A

This function sets the function to be called whenever the user's licences (owned packages) changes.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_set_callback_licenses_updated(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the user's licences (owned packages) change.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::LicensesUpdated_t](https://partner.steamgames.com/doc/api/ISteamUser#LicensesUpdated_t)

Called whenever the user's licences (owned packages) change.

This callback receives no arguments.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_clear_callback_licenses_updated

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_user_set_callback_licenses_updated](user#steam_user_set_callback_licenses_updated).

<br>

**Syntax:**

> ```gml
> steam_user_clear_callback_licenses_updated()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_callback_microtxn_authorization_response

> **Steamworks Function**: N / A

This function sets the function to be called when a user has responded to a microtransaction authorisation request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_set_callback_microtxn_authorization_response(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when the user responds to a microtransaction authorisation request.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::MicroTxnAuthorizationResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#MicroTxnAuthorizationResponse_t)

Called when the user has responded to a microtransaction authorisation request.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserMicroTxnAuthorizationResponse](user#steamusermicrotxnauthorizationresponse)|The details of the response.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_clear_callback_microtxn_authorization_response

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_user_set_callback_microtxn_authorization_response](user#steam_user_set_callback_microtxn_authorization_response).

<br>

**Syntax:**

> ```gml
> steam_user_clear_callback_microtxn_authorization_response()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_callback_get_auth_session_ticket_response

> **Steamworks Function**: N / A

This function sets the function to call when an auth session ticket has been created.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_set_callback_get_auth_session_ticket_response(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when an auth session ticket has been created.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::GetAuthSessionTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#GetAuthSessionTicketResponse_t)

Called when a ticket requested with [steam_user_get_auth_session_ticket](user#steam_user_get_auth_session_ticket) is ready to be used.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserGetAuthSessionTicketResponse](user#steamusergetauthsessionticketresponse)|The details of the ticket.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_clear_callback_get_auth_session_ticket_response

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_user_set_callback_get_auth_session_ticket_response](user#steam_user_set_callback_get_auth_session_ticket_response).

<br>

**Syntax:**

> ```gml
> steam_user_clear_callback_get_auth_session_ticket_response()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_set_callback_validate_auth_ticket_response

> **Steamworks Function**: N / A

This function sets the function to be called when an auth ticket has been validated.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> steam_user_set_callback_validate_auth_ticket_response(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to be called when an auth ticket has been validated.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

> **Steamworks Callback**: [ISteamUser::ValidateAuthTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#ValidateAuthTicketResponse_t)

Called when an auth ticket passed to [steam_user_begin_auth_session](user#steam_user_begin_auth_session) has been validated, and again if its status changes later.

|Key|Type|Description|
|----|----|----|
|result|[SteamUserValidateAuthTicketResponse](user#steamuservalidateauthticketresponse)|The details of the validation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# steam_user_clear_callback_validate_auth_ticket_response

> **Steamworks Function**: N / A

This function clears the callback previously set with [steam_user_set_callback_validate_auth_ticket_response](user#steam_user_set_callback_validate_auth_ticket_response).

<br>

**Syntax:**

> ```gml
> steam_user_clear_callback_validate_auth_ticket_response()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserDurationControlProgress

> **Steamworks Enum**: [ISteamUser::EDurationControlProgress](https://partner.steamgames.com/doc/api/ISteamUser#EDurationControlProgress)

This enum describes playtime restrictions that apply for games with duration control / anti-indulgence enabled for minor Steam China users.

These constants are referenced by the following structs:

* [SteamUserDurationControl](user#steamuserdurationcontrol)

<br>

|Member|Description|
|----|----|
|`Full`|Normal play.|
|`Half`|(This value is deprecated)|
|`None`|User's playtime has run out. Steam will terminate the game soon.|
|`ExitSoon_3h`|Warns that the allowed gameplay limits are about to expire and the user will soon be forced to exit.|
|`ExitSoon_5h`|Warns that the allowed gameplay limits are about to expire and the user will soon be forced to exit.|
|`ExitSoon_Night`|Warns that the allowed gameplay limits are about to expire and the user will soon be forced to exit.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserDurationControlNotification

> **Steamworks Enum**: [ISteamUser::EDurationControlNotification](https://partner.steamgames.com/doc/api/ISteamUser#EDurationControlNotification)

This enum describes which notification timer has expired, for steam china duration control feature. Some of these notifications are deprecated and are no longer sent.

These constants are referenced by the following structs:

* [SteamUserDurationControl](user#steamuserdurationcontrol)

<br>

|Member|Description|
|----|----|
|`None`|Callback is just informing you about progress, no notification to show.|
|`OneHour`|Player has been playing for an hour - game can show something at this time if desired.|
|`ThreeHours`|(deprecated)|
|`HalfProgress`|(deprecated)|
|`NoProgress`|No progress.|
|`ExitSoon_3h`|Player has been playing for the allowed time and should exit the game.|
|`ExitSoon_5h`|Player has been playing for the allowed time and should exit the game.|
|`ExitSoon_Night`|Player has been playing until the locally allowed time of day (10PM) and should exit the game.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserBeginAuthSessionResult

> **Steamworks Enum**: [EBeginAuthSessionResult](https://partner.steamgames.com/doc/api/steam_api#EBeginAuthSessionResult)

This enum holds the results returned from [steam_user_begin_auth_session](user#steam_user_begin_auth_session) and [ISteamGameServer::BeginAuthSession](https://partner.steamgames.com/doc/api/ISteamGameServer#BeginAuthSession).

These constants are referenced by the following functions:

* [steam_user_begin_auth_session](user#steam_user_begin_auth_session)

<br>

|Member|Description|
|----|----|
|`Ok`|Ticket is valid for this game and this Steam ID.|
|`InvalidTicket`|The ticket is invalid.|
|`DuplicateRequest`|A ticket has already been submitted for this Steam ID.|
|`InvalidVersion`|Ticket is from an incompatible interface version.|
|`GameMismatch`|Ticket is not for this game.|
|`ExpiredTicket`|Ticket has expired.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserDurationControlOnlineState

> **Steamworks Enum**: [ISteamUser::EDurationControlOnlineState](https://partner.steamgames.com/doc/api/ISteamUser#EDurationControlOnlineState)

This enum describes the online/offline play state of a game.

These constants are referenced by the following functions:

* [steam_user_set_duration_control_online_state](user#steam_user_set_duration_control_online_state)

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid.|
|`Offline`|Offline play.|
|`Online`|Online play.|
|`OnlineHighPri`|Online play - game requests that Steam not force exit the game.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserUgcList

> **Steamworks Enum**: [ISteamUGC::EUserUGCList](https://partner.steamgames.com/doc/api/ISteamUGC#EUserUGCList)

This enum is used with [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) to obtain different lists of published UGC for a user.

These constants are referenced by the following functions:

* [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request)

<br>

|Member|Description|
|----|----|
|`Published`|List of files the user has published. (equivalent to http://steamcommunity.com/my/myworkshopfiles/?browsesort=myfiles)|
|`VotedOn`|List of files the user has voted on. Includes both VotedUp and VotedDown.|
|`VotedUp`|List of files the user has voted up. (Restricted to the current user only).|
|`VotedDown`|List of files the user has voted down. (Restricted to the current user only).|
|`WillVoteLater`|Deprecated, do not use (restricted to the current user only).|
|`Favorited`|List of files the user has favorited. (equivalent to http://steamcommunity.com/my/myworkshopfiles/?browsesort=myfavorites)|
|`Subscribed`|List of files the user has subscribed to. (Restricted to the current user only). (equivalent to http://steamcommunity.com/my/myworkshopfiles/?browsesort=mysubscriptions)|
|`UsedOrPlayed`|List of files the user has spent time in game with. (equivalent to http://steamcommunity.com/my/myworkshopfiles/?browsesort=myplayedfiles)|
|`Followed`|List of files the user is following updates for.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserUgcListSortOrder

> **Steamworks Enum**: [ISteamUGC::EUserUGCListSortOrder](https://partner.steamgames.com/doc/api/ISteamUGC#EUserUGCListSortOrder)

This enum is used with [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request) to specify the sort order for user published UGC lists. Defaults to creation order descending.

These constants are referenced by the following functions:

* [steam_ugc_create_query_user_ugc_request](ugc#steam_ugc_create_query_user_ugc_request)

<br>

|Member|Description|
|----|----|
|`CreationOrderDesc`|Returns items by creation date. Descending - the newest items are first. (Corresponds to "sortmethod=newestfirst" on the workshop page)|
|`CreationOrderAsc`|Returns items by creation date. Ascending - the oldest items are first. (Corresponds to "sortmethod=oldestfirst" on the workshop page)|
|`TitleAsc`|Returns items by name. (Corresponds to "sortmethod=alpha" on the workshop page)|
|`LastUpdatedDesc`|Returns the most recently updated items first. (Corresponds to "sortmethod=lastupdated" on the workshop page)|
|`SubscriptionDateDesc`|Returns the most recently subscribed items first. (Corresponds to "sortmethod=subscriptiondate" on the workshop page)|
|`VoteScoreDesc`|Returns the items with the more recent score updates first. (Corresponds to "sortmethod=score" on the workshop page)|
|`ForModeration`|Returns the items that have been reported for moderation. (Corresponds to "sortmethod=formoderation" on the workshop page)|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserStoreAuthUrlResponse

> **Steamworks Struct**: [ISteamUser::StoreAuthURLResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#StoreAuthURLResponse_t)

This struct holds information on a received store authentication URL.

This struct is referenced by the following functions:

* [steam_user_request_store_auth_url](user#steam_user_request_store_auth_url)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|`SteamApiResult.Ok` when Steam delivered the result.|
|url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The authenticated URL that was requested.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserEncryptedAppTicketResponse

> **Steamworks Struct**: [ISteamUser::EncryptedAppTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#EncryptedAppTicketResponse_t)

This struct holds information returned upon receipt of an encrypted application ticket.

This struct is referenced by the following functions:

* [steam_user_request_encrypted_app_ticket](user#steam_user_request_encrypted_app_ticket)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|Was the call successful? Possible results:<br><br>* `SteamApiResult.Ok` - Success.<br>* `SteamApiResult.NoConnection` - A connection to Steam could not be established.<br>* `SteamApiResult.DuplicateRequest` - There is already a pending request.<br>* `SteamApiResult.LimitExceeded` - This call is subject to a 60 second rate limit, and you have exceeded that.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserDurationControl

> **Steamworks Struct**: [ISteamUser::DurationControl_t](https://partner.steamgames.com/doc/api/ISteamUser#DurationControl_t)

This struct holds information on a user's playtime/duration-control information.

This struct is referenced by the following functions:

* [steam_user_get_duration_control](user#steam_user_get_duration_control)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The app ID the duration control information applies to.|
|applicable|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether duration control is applicable to this user and app (i.e. whether the user is subject to the playtime restrictions).|
|csecs_last_5h|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of seconds the user has played in the last 5 hours, in centiseconds.|
|progress|[SteamUserDurationControlProgress](user#steamuserdurationcontrolprogress)|The current duration-control progress level (a `SteamUserDurationControlProgress` value describing whether the user should be encouraged to take a break).|
|notification|[SteamUserDurationControlNotification](user#steamuserdurationcontrolnotification)|The notification that should be shown to the user, if any.|
|csecs_today|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|csecs_remaining|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserMarketEligibilityResponse

> **Steamworks Struct**: [ISteamUser::MarketEligibilityResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#MarketEligibilityResponse_t)

This struct holds info on a user's Steam Community Market eligibility.

This struct is referenced by the following functions:

* [steam_user_get_market_eligibility](user#steam_user_get_market_eligibility)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|`SteamApiResult.Ok` when Steam delivered the result.|
|allowed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the user is allowed to use the Steam Community Market.|
|not_allowed_reason|[SteamMarketNotAllowedReasonFlags](api#steammarketnotallowedreasonflags)|The reason the user is not allowed to use the market, if applicable (an [SteamMarketNotAllowedReasonFlags](api#steammarketnotallowedreasonflags) bitfield).|
|allowed_at_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Unix timestamp of when the user will be allowed to use the market, if currently restricted.|
|day_steam_guard_required_days|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of days Steam Guard must have been active before the user is allowed to use the market.|
|day_new_device_cooldown|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of days a newly added device must wait before the user is allowed to use the market.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserAuthSessionTicket

> **Steamworks Struct**: N / A

This struct holds the result of a call to [steam_user_get_auth_session_ticket](user#steam_user_get_auth_session_ticket).

This struct is referenced by the following functions:

* [steam_user_get_auth_session_ticket](user#steam_user_get_auth_session_ticket)

<br>

|Member|Type|Description|
|----|----|----|
|auth_ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The auth ticket handle.|
|ticket_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the ticket as written to the buffer.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserGetAuthSessionTicketResponse

> **Steamworks Struct**: [ISteamUser::GetAuthSessionTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#GetAuthSessionTicketResponse_t)

This struct holds the result when creating an auth session ticket.

This struct is referenced by the following functions:

* [steam_user_set_callback_get_auth_session_ticket_response](user#steam_user_set_callback_get_auth_session_ticket_response)

<br>

|Member|Type|Description|
|----|----|----|
|auth_ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle to the ticket that was created.|
|result|[SteamApiResult](api#steamapiresult)|The result of the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserAvailableVoice

> **Steamworks Struct**: N / A

This struct holds information about the size of available voice data.

This struct is referenced by the following functions:

* [steam_user_get_available_voice](user#steam_user_get_available_voice)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiVoiceResult](api#steamapivoiceresult)|The result of the request.|
|compressed_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the available voice data in bytes.|
|uncompressed_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Deprecated.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserGetVoiceResult

> **Steamworks Struct**: N / A

This struct holds the result of a call to [steam_user_get_voice](user#steam_user_get_voice).

This struct is referenced by the following functions:

* [steam_user_get_voice](user#steam_user_get_voice)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiVoiceResult](api#steamapivoiceresult)|The result of the call.|
|written_compressed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes written into the buffer passed to the function.|
|written_uncompressed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes uncompressed.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserDecompressVoiceResult

> **Steamworks Struct**: N / A

This struct holds information returned by [steam_user_decompress_voice](user#steam_user_decompress_voice).

This struct is referenced by the following functions:

* [steam_user_decompress_voice](user#steam_user_decompress_voice)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiVoiceResult](api#steamapivoiceresult)|The result of the request.|
|written_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes written to the buffer.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserValidateAuthTicketResponse

> **Steamworks Struct**: [ISteamUser::ValidateAuthTicketResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#ValidateAuthTicketResponse_t)

This struct holds the result of validating an auth ticket.

This struct is referenced by the following functions:

* [steam_user_set_callback_validate_auth_ticket_response](user#steam_user_set_callback_validate_auth_ticket_response)

<br>

|Member|Type|Description|
|----|----|----|
|steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID of the entity that provided the auth ticket.|
|owner_steam_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Steam ID that owns the game, this will be different from `steam_id` if the game is being accessed via Steam Family Sharing.|
|auth_session_response|[SteamAuthSessionResponse](api#steamauthsessionresponse)|The result of the validation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserGetTicketForWebApiResponse

> **Steamworks Struct**: [ISteamUser::GetTicketForWebApiResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#GetTicketForWebApiResponse_t)

This struct holds information returned by [steam_user_request_auth_ticket_for_web_api](user#steam_user_request_auth_ticket_for_web_api).

This struct is referenced by the following functions:

* [steam_user_request_auth_ticket_for_web_api](user#steam_user_request_auth_ticket_for_web_api)

<br>

|Member|Type|Description|
|----|----|----|
|auth_ticket_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ticket handle whose bytes are ready to fetch with [steam_user_fetch_auth_ticket_for_web_api](user#steam_user_fetch_auth_ticket_for_web_api).|
|result|[SteamApiResult](api#steamapiresult)|The result of the request.|
|ticket_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of ticket bytes held and available to fetch. `0` on failure.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserSteamServersDisconnected

> **Steamworks Struct**: [ISteamUser::SteamServersDisconnected_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServersDisconnected_t)

This struct holds information about the reason the client has lost connection to the Steam servers.

This struct is referenced by the following functions:

* [steam_user_set_callback_steam_servers_disconnected](user#steam_user_set_callback_steam_servers_disconnected)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The reason the client was disconnected from Steam.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserSteamServerConnectFailure

> **Steamworks Struct**: [ISteamUser::SteamServerConnectFailure_t](https://partner.steamgames.com/doc/api/ISteamUser#SteamServerConnectFailure_t)

This struct holds information about a failed connection attempt.

This struct is referenced by the following functions:

* [steam_user_set_callback_steam_server_connect_failure](user#steam_user_set_callback_steam_server_connect_failure)

<br>

|Member|Type|Description|
|----|----|----|
|result|[SteamApiResult](api#steamapiresult)|The reason why the connection failed.|
|still_retrying|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the Steam client is still trying to connect to the server.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserClientGameServerDeny

> **Steamworks Struct**: [ISteamUser::ClientGameServerDeny_t](https://partner.steamgames.com/doc/api/ISteamUser#ClientGameServerDeny_t)

This struct holds information Sent by the Steam server to the client telling it to disconnect from the specified game server, which it may be in the process of or already connected to.

This struct is referenced by the following functions:

* [steam_user_set_callback_client_game_server_deny](user#steam_user_set_callback_client_game_server_deny)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The App ID this call is for. Verify that it's the same as the current App ID with [steam_utils_get_app_id](utils#steam_utils_get_app_id).|
|game_server_ip|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The IP of the game server that is telling us to disconnect, in host order, i.e 127.0.0.1 == 0x7f000001.|
|game_server_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The port of the game server that is telling us to disconnect, in host order.|
|secure|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the game server is VAC secure.|
|reason|[SteamApiDenyReason](api#steamapidenyreason)|The deny reason.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# SteamUserMicroTxnAuthorizationResponse

> **Steamworks Struct**: [ISteamUser::MicroTxnAuthorizationResponse_t](https://partner.steamgames.com/doc/api/ISteamUser#MicroTxnAuthorizationResponse_t)

This struct holds information passed in a `ISteamUser::MicroTxnAuthorizationResponse_t` callback, which is called when a user has responded to a microtransaction authorisation request.

This struct is referenced by the following functions:

* [steam_user_set_callback_microtxn_authorization_response](user#steam_user_set_callback_microtxn_authorization_response)

<br>

|Member|Type|Description|
|----|----|----|
|app_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|App ID for this microtransaction.|
|order_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Order ID provided for the microtransaction.|
|authorized|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the user authorised the transaction.|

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
