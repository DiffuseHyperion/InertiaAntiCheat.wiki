# Installation
The mod needs to be used by both the server and all clients.

_[Fabric API](https://modrinth.com/mod/fabric-api) is also needed for the mod to work._

***

# Configuration 

Most settings are already explained in the config file. Please read through them before making any changes.

There are mainly two things you should be concerned with your config:
- Transfer Method, which is how clients transfer their mods to your server.
- Validation Method, which is how your server checks your client's mods based on the transfer method.

## Transfer Method
There are 3 types of transfer methods, ranked from most secure and slowest to least secure but fastest:
- "data", which gets clients to send the entirety of each mod file.
- "id", which gets clients to send the mod ID of each mod.
  - Each Fabric mod requires a unique mod ID. This is most likely the same between different mod versions.
- "name", which gets clients to send the file name of each mod file.

To pick the transfer method you want, set `transfer.method` to the method you want.
For example, to pick the `"id"` transfer method:
```
[transfer]
method = "id"
```

## Validation Method
There are two types of validation methods:
- "individual", which checks received data against a blacklist and whitelist.
  - This is meant for banning certain cheat mods only, but allowing all other mods.
- "group", which calculates and checks a final combined hash from all the data received.
  - This is meant for modpacks.

To pick the validation method you want, set `validation.method` to the method you want.
For example, to pick the `"individual"` validation method:
```
[validation]
method = "individual"
```

There is a website developed to help you calculate the values you need to put into your config.
Head to...
  - https://iac.diffusehyperion.com/data if you are using the "data" transfer method.
  - https://iac.diffusehyperion.com/id if you are using the "id" transfer method.
  - https://iac.diffusehyperion.com/name if you are using the "name" transfer method.

Afterwards, follow the instructions on the left.

### Soft-whitelisting mods
This is a feature exclusive to the group validation method.

It allows you to exclude certain mods from being included in the final combined hash.

For example, you may want to soft-whitelist a zoom/fullbright/e.t.c mod for players who want one, but do not necessarily want it to be in your default modpack.

When adding your mods into the calculator, simply mark it as "soft-whitelisted" on the right. The combined hash should change.

After copying the combined hash into your config, you will also need to copy each soft-whitelisted mod into the config under `validation.group.softWhitelist`.

## Bypassing checks
The mod adds the permission `inertiaanticheat.bypass`, which allows users to bypass all mod checks. You can use any permission plugin to add this permission to players.
