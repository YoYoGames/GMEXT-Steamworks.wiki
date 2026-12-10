<a id="top"></a>

# **Home**

This extension wraps the [Steamworks API](https://partner.steamgames.com/doc/api) for games published on Steam. To use it your game must have been accepted onto Steam, either through a publisher or through the self-publishing system, and you need its app ID from the [Steamworks dashboard](https://partner.steamgames.com/dashboard).

The API is initialised for you before the first frame and shut down when the game ends. The one thing every game must do is call [steam_api_run_callbacks](api#steam_api_run_callbacks) every frame, since no callback fires until it is called. See [Getting Started](getting_started).

## Guides

These are the guides for the Steamworks extension:

* [Getting Started](getting_started)
* [Extension Options](extension_options)
* [Migrating from 2.x](migration_guide)

## Management

These are the functions that control the lifetime of the API:

 * [steam_api_run_callbacks](api#steam_api_run_callbacks) - required, once per frame
 * [steam_api_is_initialized](api#steam_api_is_initialized)
 * [steam_api_last_error](api#steam_api_last_error)
 * [steam_api_init](api#steam_api_init) - automatic; only for a manual retry
 * [steam_api_shutdown](api#steam_api_shutdown) - automatic


## Modules

The functions of the Steam API are split into the following modules, one per Steamworks interface:

* [API](api)
* [Friends](friends)
* [Apps](apps)
* [Screenshots](screenshots)
* [User](user)
* [Utils](utils)
* [UGC](ugc)
* [Input](input)
* [UserStats](userstats)
* [Music](music)
* [Timeline](timeline)
* [Inventory](inventory)
* [Remote Storage](remote_storage)
* [Matchmaking](matchmaking)
* [Networking](networking)
* [Parties](parties)

<br>

---
