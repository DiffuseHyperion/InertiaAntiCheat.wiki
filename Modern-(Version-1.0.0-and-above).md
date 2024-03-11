# Installation
The mod needs to be used by both the server and all clients.

_[Fabric API](https://modrinth.com/mod/fabric-api) is also needed for the mod to work._

**Warning! You need to use versions 0.93.0 or above for the mod to work.**

**This is because [a (extremely old) bug](https://github.com/FabricMC/fabric/pull/3495) was only fixed on version 0.93.0, which is crucial for the mod to work.**

***

# Configuration 

Most settings are already explained in the config file. Please read through them before making any changes.

## Individual method
**This is for blacklisting and whitelisting specific mods only.**

This is great if you want to ban certain cheat mods only, but allow all others.

### Blacklisting Mods
1. Head to https://iac.diffusehyperion.com
2. Select / Drag all mods you want to be blacklisted.
3. Select the algorithm you are using.
4. Copy each mod's checksum on the right into your config's blacklist. 
    - For example: `blacklist = ["c20218d611730cfd0eb000897e6968fd", "deb5a3c8b3fd1bd572c05b649099c12d"]`
5. (OPTIONAL) Add the actual name of blacklisted mods into your config. 
    - For example: `friendlyBlacklist = ["Blacklisted Mods:", "Wrust Client", "Meteor Client"]`

### Whitelisting Mods
1. Head to https://iac.diffusehyperion.com
2. Select / Drag all mods you want to be whitelisted.
3. Select the algorithm you are using.
4. Copy each mod's checksum on the right into your config's whitelist. 
    - For example: `whitelist = ["a207fcc0ea334a8bdb95a955e51f5bcb"]`
5. (OPTIONAL) Add the actual name of whitelisted mods into your config. 
    - For example: `friendlyWhitelist = ["Whitelisted Mods:", "Simple Voice Chat"]`

## Group method
**This is for only allowing a set of mods to join your server only.**

This is useful for those running a server with a modpack, and want their players to only be running mods within the modpack.

### Soft-whitelisting mods
**This allows clients to use optional client mods that the owner has allowed.**

For example, you may want to soft-whitelist a zoom/fullbright/e.t.c mod for players who want one, but do not necessarily want it to be in your default modpack. 

1. Head to https://iac.diffusehyperion.com
2. Select / Drag all mods within your modpack, including those you want to be whitelisted.
3. Select the algorithm you are using.
4. Mark all mods you want to be soft whitelisted on the box to the right.
5. Submit your mods.
6. Copy the combined checksum at the top into your config.
    - For example: `checksum = ["a12ea040af5bc8ec78a55b2802c1960b"]
7. (OPTIONAL) Add the actual name of your modpack into your config. 
    - For example: `friendlyChecksum = ["Requires Modpack:", "My Modpack!"]`
8. Add each soft whitelisted mod's checksum into your config's soft whitelist.
    - For example: `softWhitelist = ["a207fcc0ea334a8bdb95a955e51f5bcb"]`

## Bypassing checks
The mod adds the permission `inertiaanticheat.bypass`, which allows users to bypass all mod checks. You can use any permission plugin to add this permission to players.
