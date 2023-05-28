# CURRENTLY OUTDATED, WILL UPDATE LATER

# Default server config
```
# Time to wait for the client to send back their mod list before kicking them.
# If the delay is too short, clients may not have enough time to send their response, depending on their internet.
# If the delay is too long, clients may hang around for too long.
# The player's movement, actions and chat messages are frozen at this time.
graceTime = 3000
# The reason for kicking a player due to them not responding to the server's request.
disconnectMessage = "You were kicked for not sending a response to the anticheat!\nThis is probably due to missing the anticheat client mod.\nInstall it here: https://github.com/DiffuseHyperion/InertiaAntiCheat/releases"
# Show additional information in server logs.
debug = false

[mods]
# Immediately kick players who have these mods in their modlist.
# The mod checks (and kicks) for blacklisted mods first.
# Enabling debug will show the full modlist of players joining, allowing you to discover mod names.
blacklist = ["Wurst Client", "Meteor Client"]
# The reason for kicking a player due to having blacklisted mods installed.
# Use ${blacklisted} as a placeholder for all blacklisted mods found on the player.
blacklistMessage = "You were kicked for having offending mods installed!\nRemove ${blacklisted} before rejoining the server."

# Immediately kick players who do not have these mods in their modlist.
# Enabling debug will show the full modlist of players joining, allowing you to discover mod names.
whitelist = []
# The reason for kicking a player due to not having whitelisted mods installed.
# Use ${whitelisted} as a placeholder for all whitelisted mods not found on the player.
whitelistMessage = "You were kicked for having not having required mods installed!\nInstall ${whitelisted} before rejoining the server."

# Alternatively, the server can create a MD5 hash of their modlist, and match it against this.
# Filling this variable will cause the server to disreguard blacklisted/whitelisted mods.
# This is recommended for modpacks.
hash = ""
# The reason for kicking a player due to their modlist hash not matching up.
hashMessage = "You were kicked for not matching the server's modlist!\nDid you install their modpack correctly?"
# Show each connecting player's modlist hash in your server logs. Useful to find out your modpack's hash.
showHash = true
```
*Note that Wrust and Meteor client is already blocked!*

## Blacklisting Mods
1. Set `debug = false` to `debug = true` in your config and restart the server.
2. Join your server with the mod you want to block installed.
3. You will see something like this in your logs:
`[12:28:03] [Netty Server IO #3/INFO] (InertiaAntiCheat) DiffuseHyperion is joining with the following modlist: [Collective, Fabric API, Fabric API Base, Fabric API Lookup API (v1), Fabric Biome API (v1), Fabric Block API (v1), Fabric BlockRenderLayer Registration (v1), Fabric Client Tags, Fabric Command API (v1), Fabric Command API (v2), Fabric Commands (v0), Fabric Containers (v0), Fabric Content Registries (v0), Fabric Convention Tags, Fabric Crash Report Info (v1), Fabric Data Generation API (v1), Fabric Dimensions API (v1), Fabric Entity Events (v1), Fabric Events Interaction (v0), Fabric Events Lifecycle (v0), Fabric Game Rule API (v1), Fabric Item API (v1), Fabric Item Group API (v1), Fabric Key Binding API (v1), Fabric Key Bindings (v0), Fabric Lifecycle Events (v1), Fabric Loot API (v2), Fabric Loot Tables (v1), Fabric Message API (v1), Fabric Mining Level API (v1), Fabric Models (v0), Fabric Networking API (v1), Fabric Networking (v0), Fabric Object Builder API (v1), Fabric Particles (v1), Fabric Recipe API (v1), Fabric Registry Sync (v0), Fabric Renderer API (v1), Fabric Renderer - Indigo, Fabric Renderer Registries (v1), Fabric Rendering Data Attachment (v1), Fabric Rendering Fluids (v1), Fabric Rendering (v0), Fabric Rendering (v1), Fabric Resource Conditions API (v1), Fabric Resource Loader (v0), Fabric Screen API (v1), Fabric Screen Handler API (v1), Fabric Sound API (v1), Fabric Transfer API (v1), Fabric Transitive Access Wideners (v1), Fabric Loader, Full Brightness Toggle, InertiaAntiCheat, OpenJDK 64-Bit Server VM, Minecraft, Sodium]`
4. If you want to block "Full Brightness Toggle", add it into your config's `blacklist`. For example:
`blacklist = ["Wurst Client", "Meteor Client", "Full Brightness Toggle"]`
5. Restart the server and enjoy!

## Whitelisting Mods
1. Do step 1-3 in [here](#blacklisting-mods)
2. If you want to force "Sodium", add it into your config's `whitelist`. For example:
`whitelist = ["Sodium"]`
3. Restart the server and enjoy!

## Checking against a hash
**This is useful for those running a modpack server, and want their players to only be running mods within the modpack.**
1. Set `hash` to something random to enable hashing on the server.
2. Set `showHash = false` to `showHash = true` in your config and restart the server.
3. Join your server with the modpack installed.
4. You will see something like this in your logs:
`[12:43:55] [Netty Server IO #2/INFO] (InertiaAntiCheat) DiffuseHyperions's modlist hash: us1aYuIabMCeofgnX+B7Bw==`
5. Set `hash` to the displayed hash. In this example, you would do: `hash = "us1aYuIabMCeofgnX+B7Bw=="`
6. Set `showHash = true` to `showHash = false` in your config and restart the server.
7. Enjoy!