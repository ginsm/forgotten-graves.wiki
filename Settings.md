Welcome to the settings portion of the wiki. Below are a list of the settings, their JSON tag (used for [Client Side Options](#client-side-options)), and their respective descriptions.

 

## Main Settings

### Enable Graves
*JSON Tag: `enableGraves`*

*Default: `true`*

> This will prevent Forgotten Graves from placing graves. Your items and experience will be dropped as if Forgotten Graves was not installed.

 

### Send Grave Coordinates
*JSON Tag: `sendGraveCoordinates`*

*Default: `true`*

> This toggles whether a chat message should be sent to the user containing the coordinates of the placed grave.

 

### Grave Retrieval Type
*JSON Tag: `retrievalType`*

*Default: `ON_BOTH`*

> This controls the way that graves can be retrieved. There are 3 options:
> 
> `ON_BREAK` - Graves must be broken as if you were breaking a block.
>
> `ON_USE` - Graves must be retrieved by right-clicking them.
>
> `ON_BOTH` - Graves can be retrieved by either breaking or right clicking them.

 

### Grave Drop Type
*JSON Tag: `dropType`*

*Default: `PUT_IN_INVENTORY`*

> This controls the way that items are returned upon retrieval. There are 2 options:
>
> `PUT_IN_INVENTORY` - Items will be put back into the inventory, in the same slots as when you originally died, with the exception of Curse of Binding items.
> 
> `DROP_ITEMS` - Items will be dropped on the ground, similar to vanilla behavior.

 

### XP Storage Type
*JSON Tag: `expStorageType`*

*Default: `STORE_ALL_XP`*

> This controls how much experience is stored inside of graves. There are 3 options:
> 
> `STORE_ALL_XP` - All experience levels and points will be stored.
>
> `STORE_DEFAULT_XP` - The vanilla equation for dropping experience will be used.
>
> `STORE_CUSTOM_XP` - This option will store XP using the vanilla equation (`7 * level`) up to a given custom level (see [Max Custom XP Level](#max-custom-xp-level)).

 

### Max Custom XP Level
*JSON Tag: `maxCustomXPLevel`*

*Default: `30`*

> This represents the max level of experience that can be stored in a grave when [XP Storage Type](#xp-storage-type) is set to `STORE_CUSTOM_XP`.

 

## Item Decay Settings

### Max Item Decay Percent
*JSON Tag: `maxDecayPercent`*

*Default: `0` (0 = disabled)*

*Range: `0` to `100`*

> This represents the max amount of durability (percentage-wise) an item can 'decay' when a grave decays. I've found `80` to be a good value for this setting.
>
> [ Decay Percent ]
> 
> Each time a grave decays this feature will attempt to damage your items. The more damaged an item is the quicker it will decay in the grave; and vice versa, less damaged items decay slower.
>
> Decay can be represented as such: `maxDecayPercent * itemDamagePercent`. Given a `maxDecayPercent` of `80` an item with `4%` damage would only decay by `3.2%`. But an item with `60%` damage would decay by `48%`.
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

 

### Item Decay Breaks Items
*JSON Tag: `itemDecayBreaksItems`*

*Default: `false`*

> This setting causes items to break from the item decay process when enabled. Otherwise the items will stop decaying at `1` durability and never break.

 

## Server Settings

These settings cannot be handled by the client and are only meant to be set by server administrators. I would recommend checking out the [Commands](https://github.com/ginsm/forgotten-graves/wiki/Commands) page as well. There are a few commands that will help you manage the server settings without the need for a server restart; and even entirely from within the game itself (if you have [Mod Menu](https://www.curseforge.com/minecraft/mc-mods/modmenu) installed on the client).

 

### Enable Grave Robbing
*JSON Tag: `enableGraveRobbing`*

*Default: `false`*

> This toggles whether players can steal other player's graves.

 

### Minimum OP Override Lvl
*JSON Tag: `minOperatorOverrideLevel`*

*Default: `4`*

*Range: `-1` to `4`*

> This setting controls what operator level a player must have in order to override the grave protection for other players' graves.
> 
> Be careful, as setting this to `0` is effectively the same thing as having [Grave Robbing](#enable-grave-robbing) enabled.
>
> You can disable this completely by setting the value to `-1`.

 

### Client Side Options
*JSON Tag: `clientSideOptions`*

*Default: `""`*

> By default all settings are handled by the server; this means that any client settings will be ignored entirely. This setting allows you to specify which of the main settings should be handled by the client instead of the server.
>
> This setting expects a comma-separated list of JSON tags for each setting that you would like the client to handle. For example, if you would like each user to be able to set whether forgotten graves is enabled and if they receive a message containing coordinates, you would input this into the text field:
>
> `enableGraves,sendGraveCoordinates`
>
> If you would like to let your players change the drop type as well, you would simply add it to the list:
>
> `enableGraves,sendGraveCoordinates,dropType`

 
