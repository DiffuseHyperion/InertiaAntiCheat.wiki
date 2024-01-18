# Installation
The mod needs to be used by both the server and all clients.

_[Fabric API](https://modrinth.com/mod/fabric-api) will also be needed._

# Configuration 

Most settings are already explained in the config file. Please read through them before making any settings.

By default, Wrust and Meteor client is already blocked. Refer to the insructions below to see how to block more mods.

## Default server config
```
# Time to wait for the client to send back their mod list before kicking them.
# If the delay is too short, clients may not have enough time to send their response, depending on their internet.
# If the delay is too long, clients may hang around for too long.
# The player's movement, actions and chat messages are frozen at this time.
[grace]
graceTime = 3000
# The reason for kicking a player due to them not responding to the server's request.
disconnectMessage = "You were kicked for not sending a response to the anticheat!\nThis is probably due to missing the anticheat client mod.\nInstall it here: https://modrinth.com/mod/inertiaanticheat"
# Title text to show when the player is frozen. (when the server is waiting for a response from the player)
# Make this empty to disable showing titles.
titleText = "Please wait..."
# Make this empty to disable showing subtitles.
subtitleText = "The server is checking your mods..."

[mods]
# Shw the mod list of everybody who joins.
# Useful for discovering the true mod name of the mods you want to target!
showMods = true

# Immediately kick players who have these mods in their modlist.
# The mod checks (and kicks) for blacklisted mods first.
# Enabling debug will show the full modlist of players joining, allowing you to discover mod names.
blacklist = ["Wurst Client", "Meteor Client"]
# The reason for kicking a player due to having blacklisted mods installed.
# Use ${blacklisted} as a placeholder for all blacklisted mods found on the player.
blacklistMessage = "You were kicked for having illegal mods installed!\nRemove ${blacklisted} before rejoining the server."

# Immediately kick players who do not have these mods in their modlist.
# Enabling debug will show the full modlist of players joining, allowing you to discover mod names.
whitelist = []
# The reason for kicking a player due to not having whitelisted mods installed.
# Use ${whitelisted} as a placeholder for all whitelisted mods not found on the player.
whitelistMessage = "You were kicked for having not having required mods installed!\nInstall ${whitelisted} before rejoining the server."

[hash]
# Alternatively, the server can create a MD5 hash of their modlist, and match it against this.
# This is recommended for modpacks.

# Show each connecting player's modlist hash in your server logs. Useful to find out your modpack's hash.
showHash = true

# The hash for the server to check against. See "showHash" for more details.
# Filling this will cause the server to disreguard blacklisted/whitelisted mods.
hash = ""
# The reason for kicking a player due to their modlist hash not matching up.
hashMessage = "You were kicked for not matching the server's modlist!\nDid you install their modpack correctly?"

[debug]
# Show additional information in server logs.
debug = false
# do not touch pls :)
version = 1
```

## Blacklisting Mods
1. Join your server with the mod you want to block installed.
2. You will see something like this in your logs:
`[12:28:03] [Netty Server IO #3/INFO] (InertiaAntiCheat) DiffuseHyperion is joining with the following modlist: [Collective, Fabric API, Fabric API Base, Fabric API Lookup API (v1), Fabric Biome API (v1), Fabric Block API (v1), Fabric BlockRenderLayer Registration (v1), Fabric Client Tags, Fabric Command API (v1), Fabric Command API (v2), Fabric Commands (v0), Fabric Containers (v0), Fabric Content Registries (v0), Fabric Convention Tags, Fabric Crash Report Info (v1), Fabric Data Generation API (v1), Fabric Dimensions API (v1), Fabric Entity Events (v1), Fabric Events Interaction (v0), Fabric Events Lifecycle (v0), Fabric Game Rule API (v1), Fabric Item API (v1), Fabric Item Group API (v1), Fabric Key Binding API (v1), Fabric Key Bindings (v0), Fabric Lifecycle Events (v1), Fabric Loot API (v2), Fabric Loot Tables (v1), Fabric Message API (v1), Fabric Mining Level API (v1), Fabric Models (v0), Fabric Networking API (v1), Fabric Networking (v0), Fabric Object Builder API (v1), Fabric Particles (v1), Fabric Recipe API (v1), Fabric Registry Sync (v0), Fabric Renderer API (v1), Fabric Renderer - Indigo, Fabric Renderer Registries (v1), Fabric Rendering Data Attachment (v1), Fabric Rendering Fluids (v1), Fabric Rendering (v0), Fabric Rendering (v1), Fabric Resource Conditions API (v1), Fabric Resource Loader (v0), Fabric Screen API (v1), Fabric Screen Handler API (v1), Fabric Sound API (v1), Fabric Transfer API (v1), Fabric Transitive Access Wideners (v1), Fabric Loader, Full Brightness Toggle, InertiaAntiCheat, OpenJDK 64-Bit Server VM, Minecraft, Sodium]`
3. If you want to block "Full Brightness Toggle", add it into your config's `blacklist`. For example:
`blacklist = ["Wurst Client", "Meteor Client", "Full Brightness Toggle"]`
4. Restart the server and enjoy!
5. Optionally, set `showMods = true` to `showMods = false` to decrease clutter in your logs.

## Whitelisting Mods
1. Do step 1-2 in [here](#blacklisting-mods)
2. If you want to force "Sodium", add it into your config's whitelist. For example: `whitelist = ["Sodium"]`
3. Restart the server and enjoy!
4. Optionally, set `showMods = true` to `showMods = false` to decrease clutter in your logs.

## Checking against a hash
**This is useful for those running a modpack server, and want their players to only be running mods within the modpack.**
1. Join your server with the modpack installed.
2. You will see something like this in your logs:
`[12:43:55] [Netty Server IO #2/INFO] (InertiaAntiCheat) DiffuseHyperions's modlist hash: us1aYuIabMCeofgnX+B7Bw==`
3. Add the displayed hash into the `hash` list. In this example, you would add: `hash = ["us1aYuIabMCeofgnX+B7Bw=="]`
4. Restart the server and enjoy!
5. Optionally, set `showHash = true` to `showHash = false` to decrease clutter in your logs.

## Soft-whitelisting mods
**This will only be in effect is hash mode is being used!**

**This allows clients to use optional client mods that the owner has allowed.**
1. Set `showMods = false` to `showMods = true` to see mod names.
2. Restart the server and join with the mods you want to be soft-whitelisted.
3. Add the mod into the soft whitelist. For example: `softWhitelist = ["Sodium"]`
4. Set `showHash = false` to `showHash = true` to see modlist hashes.
5. Restart the server and follow the steps in [here](#checking-against-a-hash).

## Bypassing checks
The mod adds the permission `inertiaanticheat.bypass`, which allows users to bypass all mod checks. You can use any permission plugin to add this permission to players.

# End to End encryption

Enabling end-to-end encryption will encrypt mod lists coming from clients, ensuring that outside sources cannot see or modify client's modlists.

This does NOT prevent clients from spoofing their mod lists.

## How does it work specifically?

**Here is an image of how the joining process looks like:**

![explaination image](https://cdn.discordapp.com/attachments/983309905257697300/1117273857544425562/image.png)

*i did this in ms paint lol im not an artist*

## Initialization process

 - When enabled, the server will generate/re-generate/read your private and public RSA keys in your config files.

 - The client will also generate/re-generate/read their own AES keys by default for end-to-end encryption support. 

   - This can be turned off in the client's config, but they will lose access to servers with end-to-end encryption enabled.

## Request and response process

1. When a client joins, the server will send their RSA public key to the client along with their mod list request.

2. The client will then encrypt their mod list using their AES key, then encrypt their AES key with the public RSA key.

3. They will then send both encrypted mod list and AES key to the server as their response.

4. The server will then decrypt the AES key using their RSA private key, then decrypt the mod list using the AES key.

### Why use AES keys instead of encrypting the mod list using the RSA public key?

This is done to reduce the size of the RSA key, because you need a pretty big key to encrypt a pretty big mod list.
