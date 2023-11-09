### When Forge?
There's a [WIP Architectury port](https://github.com/LordDeatHunter/FabricWaystones/pull/202) that works on both Forge & Fabric, but there are a lot of missing features and/or.\
For now, you can try [Sinytra Connector](https://www.curseforge.com/minecraft/mc-mods/sinytra-connector) (just keep in mind that it is still in Beta).

### How do I transfer my pets/mounts
Unfortunately, due to limitations from Minecraft itself, this is not a feature/improvement that could be added easily.\
This is a planned feature for the future, and there is an [open issue](https://github.com/LordDeatHunter/FabricWaystones/issues/168) tracking this.

### How do I remove/change a recipe?
You can do so using Vanilla Minecraft's built in [Data packs](https://minecraft.wiki/w/Data_pack), or with a mod that does similar things, such as [CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker) or [KubeJS](https://kubejs.com/).

### Can I favorite/bookmark/move my Waystone list?
As of now, no, but it is a planned feature.

### Why do (discovered) Waystones keep disappearing from my list?
### Why do I get waystone duplicates
These are bugs that a lot of people have reported, but I've been unable to reproduce them thus far. If you have any specific details on reproducing, please check these opened issues and post a comment if they're related:
- [#111 - New waystone placed far away removed all entries from fw_waystones.dat](https://github.com/LordDeatHunter/FabricWaystones/issues/111)
- [#145 - Duplicate waystones that can't be forgotten](https://github.com/LordDeatHunter/FabricWaystones/issues/145)
- [#162 - Waystones resetting on restart](https://github.com/LordDeatHunter/FabricWaystones/issues/162)
- [#224 - Activated Waystones vanish off the list](https://github.com/LordDeatHunter/FabricWaystones/issues/224)

## Multiplayer-specific issues
### Waystones disappear when placed / Items not doing anything (in multiplayer)
Most likely, the server you're on does not have Fabric Waystones installed.

### Unable to interact with Waystones (in multiplayer)
If the Waystone is located near spawn, check if the server has spawn protection enabled.
If not, ask for help in the discord or open an issue.

### Chunks with Waystones don't load
Make sure you have the mod installed on your client.