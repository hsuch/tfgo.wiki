Below is documentation for all messages exchanged between the client and the server.

## Client -> Server
### CreateGame
CreateGame is the message type sent when the player creates a game from the Host Game menu.
```
{
  “Action”: “CreateGame”,
  “Data”: {
    “Name”: “Abc”,
    “Password”: “Abc”,
    “Description”: “Abc”,
    “PlayerLimit”: 123,
    “PointLimit”: 123,
    “TimeLimit”: “1h23m3s”,
    “Mode”: “SingleCapture”/”MultiCapture”/”Payload”,
    “Boundaries”: [{“X”: 12.3, “Y”: 1.23}, {“X”: 23.4, “Y”: 2.34}],
    “Host”: {“Name”: “Abc”, “Icon”: “Abc}
  }
}
```

***

### ShowGames
ShowGames is the message type sent to request the Join Game page (aka the lobby). At this time, the player's name and icon are also sent to the server.

```
{
  "Action": "ShowGames",
  "Data": {"Name": "Abc", "Icon": "Abc"}
}
```
***

### ShowGameInfo
The message type sent to request the detail page for a particular game from the lobby.
```
{
  “Action”: “ShowGameInfo”,
  “Data”: {“GameID”: “Abc”}
}
```

***

### JoinGame
The message type sent to join a game.
```
{
  “Action”: “JoinGame”,
  “Data”: {“GameID”: “Abc”}
}
```

***
### StartGame
Sent to request to start a game.

```{“Action”: “StartGame”}```

***
### LocationUpdate
Sent every tick while a game is running, to inform the server of the player's location.
```
{
  “Action”: “LocationUpdate”,
  “Data”: {“Location”: {“X”: 1.23, “Y”: 12.3}, “Orientation”: 1.23}
}
```

***
### Fire
Sent by the player upon executing an attack.
```
{
  “Action”: “Fire”,
  “Data”: {
    “Weapon”: “Abc”,
    “Direction”: 1.23
  }
}
```

## Server -> Client
### PlayerListUpdate
Sent to update the player list on the "waiting" screen when a new game is created, and then whenever a new player joins.
```
{
  “Type”: “PlayerListUpdate”,
  “Data”: [{“Name”: “Abc”, “Icon”: “Abc”}, {“Name”: “Abc”, “Icon”: “Abc”}]
}
```

***
### AvailableGames
Sent as a response to ShowGames; contains the data for all games within the lobby.
```
{
  “Type”: “AvailableGames”,
  “Data”: [
    {
      “ID”: “Abc”
      “Name”: “Abc”,
      “Mode”: “SingleCapture”/”MultiCapture”/”Payload”,
      “Location”: {“X”: 1.23, “Y”: 12.3},
      “PlayerList”: [{“Name”: “Abc”, “Icon”: “Abc”}, {“Name”: “Abc”, “Icon”: “Abc”}],
    },
    (more of the same)
  ]
}
```

***
### GameInfo
Sent as a response to ShowGameInfo; contains the data for a certain game's detail view.
```
{
  "Type": "GameInfo",
  "Data": {
    “Description”: “Abc”,
    “PlayerLimit”: 123,
    “PointLimit”: 123,
    “TimeLimit”: “1h23m3s”, (actually in this format)
    “Boundaries”: [{“X”: 12.3, “Y”: 1.23}, {“X”: 23.4, “Y”: 2.34}],
    “PlayerList”: [{“Name”: “Abc”, “Icon”: “Abc”}, {“Name”: “Abc”, “Icon”: “Abc”}],
  }
}
```

***
### JoinGameError
Sent as a response to JoinGame if the game is full or has started.
```
{
  “Type”: “JoinGameError”,
  “Data”: “GameFull”/”GameStarted”
}
```

***
### GameStartInfo
Sent to each player once a game has "started" (as in, all players are present but the timer is not ticking down yet; note that it contains actual "game start" time as well as duration, to sync player clocks across devices)
```
{
  “Type”: “GameStartInfo”,
  “Data”: {
    “PlayerList”: [{“Name”: “Abc”, “Team”: “Red”/”Blue”}, {“Name”: “Abc”, “Team”: “Red”/”Blue”}],
    “RedBase”: {“Location”: {“X”: 1.23, “Y”: 12.3}, “Radius”: 1.23},
    “BlueBase”: {“Location”: {“X”: 1.23, “Y”: 12.3}, “Radius”: 1.23},
    “Objectives”: [{“Location”: {“X”: 1.23, “Y”: 12.3}, “Radius”: 1.23}, …],
    “StartTime”: "2017-02-14 17:24:26"
  }
}
```

***
### GameUpdate
Sent to all players every tick to update game state.
```
{
  "Type": "GameUpdate",
  "Data": {
    “PlayerList”: [{“Name”: “Abc”, “Orientation”: 1.23, “Location”: {“X”: 1.23, “Y”: 12.3}, ...],
    "Points": {“Red”: 100, “Blue”: 250},
    "Objectives": [
      {
        "Location": {“X”: 1.23, “Y”: 12.3}
        "Occupying": [“Abc”, “Def”],
        "BelongsTo": “Red”/”Blue”/”Neutral”,
        "Progress": 75  //Ticks upwards when occupied by opposite team, flips BelongsTo when it’s 100
      }, ...
    ]
  }
}
```

***
### StatusUpdate
Sent to a particular player to update their status.
```
{“Type”: “StatusUpdate”, “Data”: “OutOfBounds”}
{“Type”: “StatusUpdate”, “Data”: “BackInBounds”}
{“Type”: “StatusUpdate”, “Data”: “Respawn”}
{“Type”: “StatusUpdate”, “Data”: “Respawned”}
```

***
### TakeHit
Can be considered a special case of StatusUpdate. Is sent when the player takes damage. If the hit is fatal, the respawn StatusUpdate message is sent instead.

`{“Type”: “TakeHit”, “Data”: {“Health”: 123, “Armor”: 123}}`