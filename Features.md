## Generation & Retrieval
Upon dying, a grave will be generated where you died containing your inventory and experience; this includes [compatible mod](https://github.com/ginsm/forgotten-graves/wiki/Compatibility) inventories. And upon retrieving the grave, depending on your [retrieval type](https://github.com/ginsm/forgotten-graves/wiki/Config#grave-retrieval-type), the items may be auto-equipped or will simply be dropped. 

Please note that some mod inventories do not auto-equip; check the [compatibility](https://github.com/ginsm/forgotten-graves/wiki/Compatibility) page for more information about specific mods. Here are answers to a few other questions you might have about grave generation and retrieval:

### FAQ
#### Q: Is it safe to remove/add mods?
A: It is safe to remove or add compatible mods at any point in time. Any grave that was generated while a mod was installed will merge said mod's items into the vanilla inventory or drop them on the ground (depending on inventory space).

#### Q: How does retrieval type "INVENTORY" work?
A: It will automatically set your inventory to what it was when the grave was generated and then add the items you had on you while retrieving the grave back into your vanilla inventory or drop them on the ground (depending on inventory space).

#### Q: What if I die outside the world boundaries?
A: If you die outside the world boundaries, your grave will be placed within the world boundaries. For example, if you die below -64 in the Overworld your grave will generate 7 blocks higher than -64 (-57). And if you die above 320 in the Overworld your grave will generate at 318.

#### Q: Why does my grave "sink" when I die in the air or water?
A: Graves can be configured to sink in Air, Water, and Lava whilst generating. "Sinking" just means that if you die in any of these mediums the grave will generate on top of the first solid block below where you died. By default, graves only sink in Air and Water but float in Lava. If you'd like to change this functionality, change the [Floating](https://github.com/ginsm/forgotten-graves/wiki/Config#floating-settings) config options.

 

## Crafting
A grave can be crafted using the following recipe:

![](images/recipe.png)

You can do a few things with crafted graves that cannot be done with generated graves, such as [naming](https://github.com/ginsm/forgotten-graves/wiki/Graves#naming) them, setting [custom heads](https://github.com/ginsm/forgotten-graves/wiki/Graves#custom-heads), and picking them up after breaking them.

 

## Grave Access

By default, graves can only be accessed by the person who owns the grave and people who are operators. This can be changed further using the [OP Override Level](https://github.com/ginsm/forgotten-graves/wiki/Config#op-override-level) and [Grave Robbing](https://github.com/ginsm/forgotten-graves/wiki/Config#grave-robbing) configuration options.

 

## Decay

Graves decay over a period of time randomly. There are four stages of decay, as shown here, from left to right:

![](images/decay.png)

### Add Decay
You can add a single stage of decay to a crafted grave by right-clicking on the grave with a vine or mushroom in hand.

### Removing Decay
You can remove a single stage of decay by right-clicking on the grave with a shovel in hand. The shovel will receive 1 point of damage, depending on the shovel's unbreaking level and whether you're in creative mode or not.

### Preventing Decay
If you would like to prevent decay, you can right-click on a grave with Honeycomb in hand. The grave will no longer decay.

You can remove the effect of the Honeycomb by right-clicking the grave with a shovel or by breaking the grave (if 
it's crafted).

### Item Decay
By default, items do not decay when the grave decays. You can enable this functionality by adjusting the [Item Decay Modifier](https://github.com/ginsm/forgotten-graves/wiki/Config#item-decay-modifier) config option (a higher decay modifier value will result in quicker decaying). If you would like items to be able to be destroyed from decay you will want to adjust the [Decay Breaks Items](https://github.com/ginsm/forgotten-graves/wiki/Config#decay-breaks-items) config option as well.

 

## Grave Backups
Graves backups are stored on the server and are accessible even if the grave has already been claimed. You can read about the commands to access this functionality [here](https://github.com/ginsm/forgotten-graves/wiki/Commands#grave-backup-commands) and config options [here](https://github.com/ginsm/forgotten-graves/wiki/Config#stored-graves-amount).

This is intended to allow admins to better manage graves. It enables them to find the graves in the world easily, restore them to players, and delete them (see the `destructiveDeleteCommand` option). In addition, regular players can now see a list of their own graves and coordinates as well.

This functionality also acts as a fail-safe in case an issue occurs during grave placement or retrieval.

 

## Custom Heads
Crafted Graves can have any mob head or custom player skull added to it by right-clicking the grave with the head in hand.

 

## Naming
Crafted Graves can be named in an anvil at the cost of one experience level. The name will display on the headstone.

 

## Water-logging

Grave water-logging functions the same as vanilla. This means that right-clicking a grave with a water bucket in hand or placing the grave in a water source will result in it being waterlogged.

 

## Explosion
Graves cannot be destroyed by explosions. I may create a config option down the road that allows them to be destroyed, but currently it's not possible.
