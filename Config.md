This page covers the configuration options, their JSON name (used in `forgottegraves.json` and by the [Client Options](#client-options)), and their respective descriptions.

## Main Settings

### Enable Graves
*JSON Name: `graves`*

*Default: `true`*

> This will prevent Forgotten Graves from placing graves. Your items and experience will be dropped as if Forgotten Graves was not installed.

 

### Grave Coordinates
*JSON Name: `graveCoordinates`*

*Default: `true`*

> This toggles whether a chat message should be sent to the user containing the coordinates of the placed grave.

 

### Grave Retrieval Type
*JSON Name: `retrievalType`*

*Default: `BOTH`*

> This controls the way that graves can be retrieved. There are 3 options:
> 
> `BREAK` - Graves must be broken as if you were breaking a block.
>
> `USE` - Graves must be retrieved by right-clicking them.
>
> `BOTH` - Graves can be retrieved by either breaking or right-clicking them.

 

### Grave Drop Type
*JSON Name: `dropType`*

*Default: `INVENTORY`*

> This controls the way that items are returned upon retrieval. There are 2 options:
>
> `INVENTORY` - Items will be put back into the inventory, in the same slots as when you originally died, except for Curse of Binding items.
> 
> `DROP` - Items will be dropped on the ground, similar to vanilla behavior.

 

### XP Storage Type
*JSON Name: `expStorageType`*

*Default: `ALL`*

> This controls how much experience is stored inside of graves. There are 3 options:
> 
> `ALL` - All experience levels and points will be stored.
>
> `DEFAULT` - The vanilla equation for dropping experience will be used.
>
> `CUSTOM` - This option will store all XP up until the set custom level (see [Max Custom XP Level](#max-custom-xp-level)).

 

### Max Custom XP Level
*JSON Name: `maxCustomXPLevel`*

*Default: `30`*

> This represents the max level of experience that can be stored in a grave when [XP Storage Type](#xp-storage-type) is set to `STORE_CUSTOM_XP`.

 

## Floating Settings

### Float in Air
*JSON Name: `floatInAir`*

*Default: `false`*

> Determines whether a grave should float in the air or "sink" down to the first block below it that is not air.

 
### Float in Water
*JSON Name: `floatInWater`*

*Default: `false`*

> Determines whether a grave should float in water or "sink" down to the first block below it that is not water.

 
### Float in Lava
*JSON Name: `floatInLava`*

*Default: `true`*

> Determines whether a grave should float in lava or "sink" down to the first block below it that is not lava.

 

## Item Decay Settings

### Item Decay Modifier
*JSON Name: `decayModifier`*

*Default: `0` (0 = disabled)*

*Range: `0` to `100`*

> This represents the amount of durability (percentage-wise) an item can 'decay' when a grave decays. I've found `80` to be a good value for this setting.
>
> [ Decay Percent ]
> 
> Each time a grave decays this feature will attempt to damage your items. The more damaged an item is the quicker it will decay in the grave; and vice versa, less damaged items decay slower.
>
> Decay can be represented as such: `decayModifier * itemDamagePercent`. Given a `decayModifier` of `80` an item with `4%` damage would only decay by `3.2%`. But an item with `60%` damage would decay by `48%`.
>
> [ Decay Chance ]
>
> There is a 35% chance of an item decaying normally. This can be reduced by the unbreaking enchantment:
>
> Unbreaking I: 26.25% chance
> 
> Unbreaking II: 17.5% chance
> 
> Unbreaking III: 8.75% chance

 

### Decay Breaks Items
*JSON Name: `decayBreaksItems`*

*Default: `false`*

> This setting causes items to break from the item decay process when enabled. Otherwise, the items will stop decaying at `1` durability and never break.

 

## Server Settings

These settings cannot be handled by the client and are only meant to be set by server administrators. I would recommend checking out the [Commands](https://github.com/ginsm/forgotten-graves/wiki/Commands) page as well. There are a few commands that will help you manage the server settings without the need for a server restart; and even entirely from within the game itself (if you have [Mod Menu](https://www.curseforge.com/minecraft/mc-mods/modmenu) installed on the client).

 

### Grave Robbing
*JSON Name: `graveRobbing`*

*Default: `false`*

> This toggles whether players can steal another player's grave.

 

### Stored Graves Amount
*JSON Name: `storedGravesAmount`*

*Default: `15`*

*Range: `0` to `40`*

> This changes how many graves are backed up in storage; when the amount back up graves exceed this amount, the oldest grave backup is removed from storage.

 

### Destructive Delete
*JSON Name: `destructiveDeleteCommand`*

*Default: `false`*

> This changes how the delete command operates. When set to `false`, you can delete a grave from storage without it being removed from the world. When set to `true` it will delete the grave from storage *and* from the world.

 

### OP Override Level
*JSON Name: `OPOverrideLevel`*

*Default: `4`*

*Range: `-1` to `4`*

> This setting controls what operator level a player must have in order to override the grave protection for other players' graves.
> 
> Be careful, as setting this to `0` is effectively the same thing as having [Grave Robbing](#grave-robbing) enabled.
>
> You can disable this completely by setting the value to `-1`.

 

### Client Options
*JSON Name: `clientOptions`*

*Default: `[]`*

> By default, all settings are handled by the server; this means that any client settings will be ignored entirely. This setting allows you to specify which of the main settings should be handled by the client instead of the server.
>
> This setting expects an array of tags for each setting that you would like the client to handle. For example, if you would like each user to be able to set whether forgotten graves is enabled and if they receive a message containing coordinates:
>
> `["enableGraves","sendGraveCoordinates"]`
>
> If you would like to let your players change the drop type as well, you would simply add it to the list:
>
> `["enableGraves","sendGraveCoordinates","dropType"]`
 
