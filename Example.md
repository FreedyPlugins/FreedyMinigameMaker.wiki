## example config
```yaml
miniGames:
  example:
    maxPlayers: 20 
    maxStartPlayers: 1 
    waitForStartTime: 0 
    conStartCmd: 
    -fut {player} sendMsg game START! 
    -fut {allPlayer} do teleport 
    -fut {player} gameMode game ADVENTURE 
    -fut {player} health game 20 
    -fut {player} food game 20 
    -fut {allPlayer} kit FIGHT
    teleportCmd: 
    -fut {player} teleport private {game} {playerIndex} 
gameList:
-example
```
