Since v3.0.4, configs have been migrated to [owolib](https://www.curseforge.com/minecraft/mc-mods/owo-lib), and can be modified ingame via [modmenu](https://www.curseforge.com/minecraft/mc-mods/modmenu).

For manual editing, or for older versions, the config file can be found in `{Your Minecraft install directory}/config/fwaystones/config.json5`\
After editing the config, you can reload the settings ingame with the reload [command](https://github.com/LordDeatHunter/FabricWaystones/wiki/Commands).
## The default config
```json
{
    "worldgen": {
        "generate_in_villages": true,
        "unbreakable_generated_waystones": false,
        "min_per_village": 1,
        "max_per_village": 1,
        "village_waystone_weight": 2
    },
    "teleportation_cost": {
        "cost_type": "LEVEL",
        "cost_item": "minecraft:ender_pearl",
        "base_cost": 1,
        "cost_per_block_distance": 0.0,
        "cost_multiplier_between_dimensions": 1.0
    },
    "discover_with_item": "none",
    "take_amount_from_discover_item": 0,
    "consume_infinite_knowledge_scroll_on_use": false,
    "consume_local_void_on_use": true,
    "free_local_void_teleport": true,
    "store_waystone_data_on_sneak_break": true,
    "discover_waystone_on_map_use": false,
    "can_owners_redeem_payments": false,
    "waystone_block_hardness": 4.0,
    "waystone_block_required_mining_level": 1,
    "permission_level_for_breaking_waystones": "ANYONE",
    "global_mode_toggle_permission_levels": "OWNER",
    "teleportation_cooldown": {
        "cooldown_ticks_when_hurt": 0,
        "cooldown_ticks_from_abyss_watcher": 0,
        "cooldown_ticks_from_pocket_wormhole": 0,
        "cooldown_ticks_from_local_void": 0,
        "cooldown_ticks_from_void_totem": 0,
        "cooldown_ticks_from_waystone": 0
    },
    "disable_teleportation_from_dimensions": [],
    "disable_teleportation_to_dimensions": [],
    "ignore_dimension_blacklists_if_same_dimension": true,
    "add_waystone_structure_piece": {
        "minecraft:village/desert/houses": "desert_village_waystone",
        "minecraft:village/savanna/houses": "village_waystone",
        "minecraft:village/plains/houses": "village_waystone",
        "minecraft:village/taiga/houses": "village_waystone",
        "minecraft:village/snowy/houses": "village_waystone"
    }
}
```

## Worldgen
- `generate_in_villages` - For enabling/disabling waystone structures from generating in villages. If disabled, the other 3 options are ignored. Default: `true` (enabled)
- `unbreakable_generated_waystones` - Whether the generated Waystones should be unbreakable or not.
- `min_per_village` - The minimum amount of waystones to generate per village. Default: `1`
- `max_per_village` - The maximum amount of waystones to generate per village. Default: `1`
- `village_waystone_weight` - The structure weight of the village waystone. Only used if both `min_per_village` and `max_per_village` are set to a number less than 0. Default: `2`

## Teleportation cost:
- `cost_type` - The cost type for teleporting. Allowed options:
  - `HEALTH` (half hearts)
  - `HUNGER`
  - `LEVEL`
  - `EXPERIENCE`
  - `ITEM`
  - `NONE`
If the value is invalid, it defaults to `NONE`. Default: `LEVEL`
- `cost_item` - The item used for teleporting. Ignored if the `cost_type` isn't set to `ITEM`. Default: `minecraft:ender_pearl`
- `base_cost` - The amount of `cost_type` to take per teleportation. Eg. if the cost is set to `hp` and `cost` to 5, it would take 2.5 full hearts (or 5 half-hearts) to teleport. Default: `1`
- `cost_per_block_distance` - Cost addition per block distance. Calculated in the following way: `base_cost + distance * cost_per_block_distance`, where distance is the number of blocks the player is from the destination waystone. Default: `0.0`
- `cost_multiplier_between_dimensions` - Cost multiplier when crossing over dimensions. Calculated in the following way: `base_cost * cost_multiplier_between_dimensions`. Eg. if the `base_cost` is 5 and the multiplier is 3, the cost for traveling between dimensions would be 15. Default: `1.0`

## Teleportation Cooldown
- Option to add a "cooldown" that gets added to the player on teleporting to a waystone. Eg. if `cooldown_ticks_when_hurt` is set to `200` (200 ticks, or 10 seconds), after a player gets hit, they would have to wait 10 seconds before teleporting to a waystone. These cooldowns can also be applied on teleportation. By default, this option is turned off (set to 0 ticks)

## Dimension Blacklists
- `disable_teleportation_from_dimensions` - Takes in a list of dimensions. The player will not be able to teleport to other Waystones while in any of those dimensions. There are no blacklisted dimensions by default.
- `disable_teleportation_to_dimensions` - Takes in a list of dimensions. The player will not be able to teleport to Waystones found in those dimensions. There are no blacklisted dimensions by default.
- `ignore_dimension_blacklists_if_same_dimension` - When enabled, the dimension blacklist will be ignored if the destination Waystone is in the same dimension as the player.

Example usage (with all the Minecraft dimensions keys, for easier reference):

```json
"disable_teleportation_to_dimensions": [
    "minecraft:overworld",
    "minecraft:the_end",
    "minecraft:the_nether"
]
```

This config also allows a wildcard to cover all dimensions from a single namespace (from version 3.2.0). Eg. disabling teleportation from any of the [Ad Astra](https://github.com/terrarium-earth/Ad-Astra) dimensions:
```json
"disable_teleportation_from_dimensions": [
    "ad_astra:*"
]
```


## Structure Pool Pieces
The entries in `add_waystone_structure_piece` are in the form of `structure_pool: waystone_structure`.\
For example, adding the Desert Village Waystone structure as a "house" option for a desert village:\
`"minecraft:village/desert/houses": "desert_village_waystone"`\
`minecraft:village/desert/houses` is the identifier of the structure pool where we want to add the `desert_village_waystone` piece.\
With this, when Minecraft generates a desert village, when placing a house structure, it would also have a Waystone structure (Desert Waystone structure in this case) as a choice (depending on the Worldgen config).\
[Full list of Minecraft structure pools](https://minecraft.fandom.com/wiki/Village/Structure)\
[Full list of Fabric Waystones structures](https://github.com/LordDeatHunter/FabricWaystones/wiki/Structures/)

## Permission levels
Some config options take in "permission levels".
Options that take in permissions:
- `permission_level_for_breaking_waystones` - The required permission level to be able to break Waystones. Default: `ANYONE`,
- `global_mode_toggle_permission_levels`: The required permission level to be able to toggle Waystones as global. Default: `OWNER`

Available permission levels:
- `OWNER` (the owner of the Waystone)
- `OP` (opped players)
- `ANYONE`
- `NONE`

## Other
- `discover_with_item` - The item you need in order to open a waystone and mark it as discovered. Default: `none`
- `take_amount_from_discover_item` - The amount of "discover item" you need in order to mark a waystone as discovered. Default: `0`
- `consume_infinite_knowledge_scroll_on_use` - Whether to consume the [Scroll of Infinite Knowledge](https://github.com/LordDeatHunter/FabricWaystones/wiki/Items#scroll-of-infinite-knowledge) on use. Default: `false`
- `consume_local_void_on_use` - Whether to consume the [Local Void](https://github.com/LordDeatHunter/FabricWaystones/wiki/Items#local-void) on use. Default: `true`
- `free_local_void_teleport` - Whether or not the player should pay the teleportation cost when teleporting using the [Local Void](https://github.com/LordDeatHunter/FabricWaystones/wiki/Items#local-void). Default: `true` (free teleportation - no cost)
- `store_waystone_data_on_sneak_break` - Whether the waystone data should be stored inside the dropped item when mining the waystone while crouching. Default: `true`
- `can_owners_redeem_payments` - When teleporting, the cost item is stored inside the waystone. By default, only OPs can redeem the items. This toggles whether or not the waystone owners should be able to redeem these items. Default: `false`
- `waystone_block_hardness` - The hardness level of the block. Higher value = slower mining time. Default: `4.0`
- `waystone_block_required_mining_level` - The [mining level](https://minecraft.fandom.com/wiki/Tiers) required for a pickaxe (or other tool) to break the waystone. Default: `1` (requires stone tool or higher)
- `can_players_toggle_global_mode` - Whether players can change the `global` setting of a waystone. Default: `true`