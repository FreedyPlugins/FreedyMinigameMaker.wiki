
## Preparing a mini game

Minigames require at least one player to play.
Minigames with no players are automatically deactivated.


## GUI inventory

`/fmg inv create <invName> <9|18|27|36|45|54> <title>`

`/fmg inv addItem <invName> <slotNumber>`

`/fut <player> gui <invName>`

`/fut <player> setGui <invName> <slotNumber> <savedItemName>`

`/fut <player> setGuiItem name <invName> <slotNumber> <itemName>`

`/fut <player> setGuiItem lore <invName> <slotNumber> <loreLine> <loreName>`

## item

`/fmg item <itemName>`

`/fut <player> give <itemName> [amount]`

`/fut <player> giveHand <itemName> [amount]`

`/fut <player> giveCursor <itemName> <cursor> [amount]`

`/fmg kit <kitName>`

`/fut <player> kit <kitName>`

## Scoreboard

`/fut <player> updateBoard <private|public|game> <title> <lineName> <lineNumber> <message>`

`/fut <player> updateBoard private testTitle §0§1 1 name: {player}`

## Conditional

`/fut <player> if <value1> == <value2> <command>`

`/fut <player> if <value1> /= <value2> <command>`

`/fut <player> if <value1> >= <value2> <command>`

`/fut <player> if <value1> <= <value2> <command>`

`/fut <player> if <value1>> <value2> <command>`

`/fut <player> if <value1> <<value2> <command>`


## Minigame event cancellation

`/fut <player> cancelEvent`
cancelEvent via fut <player> do ... fires immediately upon execution and cancels until the next command.
However, in the event command bundle, after cancelEvent is executed, the next command is executed and the corresponding game event is canceled.


## Mini Game Block Regen

`/fut <player> resetBlocks <gameName>`

`/fut <player> resetBlocks <gameName> <blocksName>`

`/fut <player> addBlock <world> <x> <y> <z> [blocksName]`

If you set the gameType to build in the mini game config,
Add blocks installed and destroyed by the player to the blocks to be regenerated like the addBlock command.