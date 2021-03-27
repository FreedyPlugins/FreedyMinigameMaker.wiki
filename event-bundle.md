## `preJoinCmd`
Fired just before the player joins the minigame.

## `joinCmd`
Fired when the player joins a minigame.

## `preQuitCmd`
Fired just before the player leaves the minigame.

## `quitCmd`
Fired when the player exits the minigame.

## `conStartCmd`
Runs when the minigame is started.

## `preConEndCmd`
Runs just before the minigame ends.

## `conEndCmd`
The mini-game ends and runs.

## `interactCmd` 
`{actionName} {action} {itemName} {itemAmount} {itemDurability} {itemType}`
Fired when a player participating in a minigame clicks or interacts with something other than an entity.

## `interactEntityCmd` 
`{entityName} {entityType} {itemName} {itemDurability} {itemType}`
Fired when a player participating in a minigame clicks an entity.

## `itemConsumeCmd`
Fired when a player participating in a mini-game eats food or uses an item.

## `PlayerInventoryClickCmd` 
`{slot} {invType} {clickType}`
Fired when the player clicks on the saved inventory.

## `moveCmd:` 
`{fromBlockType} {fromBlockX} {fromBlockY} {fromBlockZ} {fromBlockFace} {fromBlockWorld} {toBlockType} {toBlockX} {toBlockY} {toBlockZ} {toBlockFace} {toBlockWorld}`
Executed when the player participating in the mini-game moves one space by block.

## `blockBreakCmd` 
`{blockType} {blockX} {blockY} {blockZ} {blockFace}`
Fired when a player participating in a mini game breaks a block.

## `blockPlaceCmd` 
`{blockType} {blockX} {blockY} {blockZ} {blockFace}`
Runs when a player participating in a minigame installs a block.

## `blockDamageCmd` 
`{blockType} {blockX} {blockY} {blockZ} {blockFace}`
Fired when a player participating in a mini game hits a block.

## `preDeathCmd` 
`{killerType} {killerName}`
Fires just before the player in the minigame dies.

## `damagedCmd` 
`{entityName} {entityType} {itemName} {itemAmount} {itemDurability} {itemType}`
Fires when a player participating in a minigame deals damage to an entity.

## `damageCmd` 
`{cause}`
Executed when a player participating in a mini-game takes damage.

## `projectileCmd` 
`{cause} {damage} {projectileType} {projectileName} {projectileUuid} {entityName} {entityType}`
Executed when a player participating in a mini-game takes damage from a projectile.

## `projectileHitCmd` 
`{projectileType} {projectileName} {projectileUuid} {entityName} {entityType} {blockType} {blockX} {blockY} {blockZ} {blockFace}`
Fired when the projectile hits an entity or block.

## `itemHeldCmd` 
`{newSlot} {previousSlot}`
Fired when the player changes the 9-space hotbar slot.

## `swapHandCmd` 
`{itemName} {itemAmount} {itemDurability} {itemType} {offItemName} {offItemAmount} {offItemDurability} {offItemType}`
Fired when the player replaces an item via the F key.

## `sneakCmd`
Fired when the player moves with the SHIFT key.

## `dropCmd` 
`{itemName} {itemAmount} {itemDurability} {itemType}`
Fired when a player participating in a mini-game drops an item.

## `pickupCmd` 
`{itemName} {itemAmount} {itemDurability} {itemType}`
Fired when a player participating in a mini-game picks up an item.

## `chatCmd` 
`{format} {chat}`
Fired when a player participating in a minigame hits a chat.

## `commandCmd` 
`{command} {args}`
Executed when a player participating in a minigame hits a command.

## `worldChangeCmd` 
`{fromWorld} {toWorld}`
Fired when a player participating in a mini-game moves around the world.

## `fishingThrowCmd` 
`{entityUuid} {entityName} {entityType} {hookLoc}`
It runs when throwing a fishing rod.

## `fishingBackCmd` 
`{entityUuid} {entityName} {entityType} {hookLoc}`
Fired when retrieving a fishing rod.

## `vehicleDamageCmd` 
`{vehicleName} {vehicleType}`
Fired when a player participating in a minigame deals damage to a boat or cart.

## `vehicleExitCmd` 
`{vehicleName} {vehicleType}`
Fired when a player participating in a mini-game is riding and disembarking a boat or cart.

## `vehicleCollisionCmd` 
`{vehicleName} {vehicleType}`
Fires when a boat or cart in a player participating in a minigame collides with an entity.

## `Command bundle name Cmd` 
`{custom function}`
`/fut <minigame player> do command bundle custom function 1, value 1, custom function 2, value 2 ...`
It is executed through the do run command.

`keeped command bundle name Cmd` 
`{custom function}`
`/fut <minigame player> do keeped Command bundle name Custom function 1, value 1, custom function 2, value 2 ...`
It is executed through the do run command. Keeped bundles are not replaced by data functions. So you have to replace the data function with the meaningless /fut <player> execute fut <player> ... statement in front of it. Also, the {player} syntax is not replaced, so you need to add a custom function through the do command. /fut <player> do keepedTestBundle player, {player} Run the keepedTestBundleCmd command bundle like this. The advantage of these keeped bundles is that data functions can be newly loaded every week in the while statement, and data can be newly loaded in the iteration statement of the allPlayer data function.

## `<invName>ClickCmd` 
`{slot}`
When a GUI menu with a menu name is clicked, the command bundle is executed to the clicked location {slot}.

