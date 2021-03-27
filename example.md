## example config
```
miniGames:
  example:
    maxPlayers: 20 #max players
    maxStartPlayers: 1 #game start number
    waitForStartTime: 0 # Dash period to start in ticks (1 tick=0.05 sec, 20 tick=1 sec)
    conStartCmd: #game start event command bundle
    -fut {player} sendMsg game START! #START! Send message to players in minigames
    -fut {allPlayer} do teleport # Execute the teleport command bundle with each player's name once as many as mini game players.
    -fut {player} gameMode game ADVENTURE # Changes the game mode of mini-game players to adventure.
    -fut {player} health game 20 #Recovers health for mini-game players
    -fut {player} food game 20 #minigame player hunger recovery
    -fut {allPlayer} kit FIGHT
    teleportCmd: #teleport command bundle
    -fut {player} teleport private {game} {playerIndex} #player number
gameList:
-example
#A command bundle is a collection of several mini-game commands under one name.
# {playerIndex} gets the player's number from the list of players who participated in the mini-game.
It doesn't start at #1, it starts at 0. When a player enters a minigame and the player list changes, the player number may change.
```
