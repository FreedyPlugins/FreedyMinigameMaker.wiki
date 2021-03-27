## syntax list

### `{allPlayer}`
Substitute the names of all players participating in the minigame.
Commands with this syntax are executed for the number of players participating in the minigame.

### `{onlinePlayer}`
Substitute the names of all players participating in the server.
Commands with this syntax are executed for the number of players participating in the server.

### `{playerName}` or `{player}` (both are the same)
It will be replaced with the name of the player who caused this command to be triggered.

### `{playerIndex}`
Replace this command with the participating player listing number of the player who caused this command to be triggered.

### `{maxPlayers}`
It replaces the maximum number of people entering the mini game.

### `{randomPlayer}`
Replaces the name of the player who randomly selected one of the players participating in the mini-game.

### `{playerAmount}`
At the beginning of the minigame, it replaces the number of players participating.

### `{playerSize}`
Replaces the number of players participating in the minigame.

### `{isPlaying}`
Replaces whether the minigame is playing or not. True if true, false if false

### `{isWaiting}`
Replaces whether the minigame is waiting for play or not. True if true, false if false

### `{game}` or `{gameName}` (both are the same)
Replaces the minigame name saved in the config file.

### `{gameType}`
Replaces the type of minigame.

### `{randomNumer}`
Generates a random number that is a rational number between 0 and 1. This is Math.random().

### `{playerIsOp}`
True if the player has an oppie, false otherwise

### `{playerUuid}`
Replace the player's UUID.

### `{x}`
Replaces the player's X coordinate.

### `{y}`
Replaces the player's Y coordinate.

### `{z}`
Replaces the player's Z coordinate.

### `{eyeX}`
Replaces the X coordinate of the player's point of view.

### `{eyeY}`
Replaces the Y coordinate of the player's point of view.

### `{eyeZ}`
Substitute the Z coordinate for the player's point of view.

### `{yaw}`
Replaces the player's cost.

### `{pitch}`
Replaces the player's pitch value.

### `{world}`
Replaces the world name the player is in.

### `{playerName}`
Substitute the player's name. Same as {player}.

### `{playerCursor}`
Replaces the location of the space where the player's hand is.

### `{playerIndex}`
Replaces the number of players the player is in the mini-game. It starts with 0, not 1.

### `{playerHealth}`
Replaces the player's health.

### `{playerFood}`
Replaces the player’s hunger

### `{playerExp}`
Replaces the player's experience.

### `{playerIsBlocking}`
Replace if the player is breaking blocks.

### `{playerIsLeashed}`
Replace if the player is running.

### `{playerIsSneaking}`
Replaces if the player is being shrunk.

### `{playerIsGliding}`
Replaces if player is gliding with elytra.

### `{playerIsSwimming}`
Replaces if the player is swimming.

### `{playerIsSleeping}`
Replaces whether the player is sleeping in bed.

### `{math(add, 1, 2)}`
Substitute the value of 1 plus 2. Besides add, there are remainder, multiply, and divide.

### `{playerData(testData)}`
Replaced with player data that was saved separately.

### `{data(testData)}`
It is replaced with the minigame data that was saved separately.

### `{miniGamedata(test, isPlaying)}`

Prints whether the test minigame has started. Instead of isPlaying, you can use playerList to display all players participating in the mini-game. Other than that, it is replaced with the mini-game data stored separately.

### `{color(&aHello)}`
Replace with green text. For servers that support rgb, {color(&F&F&F&F&F)} is possible.

### `{numeric(1004)}`
The number 1004 replaces whether it is a number or not

### `{entityLoc(ce5e7f96-6c5d-43c1-a948-1c8c2388e47a)}`
Replace the position of the Uuid entity

### `{entityName(ce5e7f96-6c5d-43c1-a948-1c8c2388e47a)}`
Replace the name of the entity in Uuid

### `{entityType(ce5e7f96-6c5d-43c1-a948-1c8c2388e47a)}`
Replace Uuid's entity type

### `{topLoc(world, 10, 5, -1)}`
Replace the block coordinate at the highest position among the y coordinates of the block in the above coordinates.

### `{contain(ㅁ, ㄱ, ㄴ, ㄷ, ㄹ, ㅁ)}`
Substitutes for ㅁ among ㄱ, ㄴ, ㄷ, ㄹ, ㅁ

### `{softContain(e, Hello, My name is Bruce)}`
Replaces "Hello, My name is Bruce" with English e

### `{sub(1, 3, hello)}`
Hello, cut from 1 to 3 of the string to replace Hello

### `{blockName(world, 10, 5, -1)}`
Replace the code of the block at the coordinates above

### `{playerList(default)}`
Prints all player names in the minigame. If all is not the default, all online player names are replaced.

###'{add(four, one, two, three)}`
Prints a list of four, two, and three.

### `{remove(one, one, two, three)}`
Prints a list of days, two, and three with days removed.

### `{file(playerPoint-ce5e7f96-6c5d-43c1-a948-1c8c2388e47a)}`
The value with playerPoint in front of the UUID above is retrieved from data.yml. If there is no value, none is displayed. If you attach a dot (.) between a character and a character, the character after the character is saved in the character that precedes it. If only the UUID is put in front of the dot, an error will occur, so any character must be put in front of the UUID.

### `{date(<date format>)}`
https://nowonbun.tistory.com/502

### `{length(abcde)}`
Prints abcde's character length (5).

### `{indexOf(0, 10, 20, 30)}`
Replaces the 0th data out of 10, 20, 30.

### `{valueOf(20, 10, 20, 30)}`
Out of 10, 20, 30, 2 is replaced by replacing the index of 20 data.

### `{sizeOf(one, two, three, four)}`
Replaces the number of lists of days, two, three, four.

### `{shuffle(1, 2, 3)}`
1, 2, 3 are mixed and replaced.

### `{highList(1, 2, 3)}`
Substitutes 3, 2, 1 listed in highest order.

### `{flip(3, 1, 2)}`
Reverse the order and replace 2, 1, 3.

### `{lowestNumber(1, 2, 3)}`
Replace the smallest number.

### `{highestNumber(1, 2, 3)}`
Replaces the largest number.

### `{randomNumber(0, 9)}`
Choose one of the numbers from 0 to 9 and replace it.

### `{random(apple, bread, cheese)}`
Select one of apple, bread, and cheese and replace.

### `{constant(testMessage)}`
Replace with minigame constants saved in the config file.

### `{playerTargetBlock(100)}`
Replaces the position of the block that the player is looking at within 100 blocks.

### `{playerTargetEntity(100)}`
Replaces the UUID of the entity the player is looking at within 100 blocks.

### `{hasPerm(perm.command)}`
Replaces whether the player has permission.

### `{itemAmount(1)}`
Prints the number of items in the 1st slot in the player's inventory.

### `{itemType(1)}`
Prints the first slot item type in the player's inventory.

### `{replace(hello, hello, goodbye, goodbye, goodbye, goodbye, friends)}`
Replaces the list of all of your friends who changed hello to hello, goodbye, goodbye, goodbye, goodbye.

### `{integer(3.1415926535897932384626)}`
Substitute 3 with the decimal point removed.

### `{abs(-7)}`
If -7 has a minus sign, it replaces the removed value of 7.

### `{cos(3)}`
Substitute the cosine of 3.

### `{sin(3)}`
Substitute the sine value of 3.

### `{tan(3)}`
Substitute the tangent value of 3.

### `{round(3.5)}`
Replaces 4, which is the rounded value of 3.5.

### `{roundUp(3.5)}`
Replaces 4, which is the rounded value of 3.5.

### `{roundDown(3.5)}`
Replaces 3, which is the rounded value of 3.5.



***