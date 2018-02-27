Below is documentation for all messages exchanged between the client and the server.
## Most recent changelog (a.k.a. todo list):
See message entries for full message examples, if not specified here.

### RegisterPlayer added
Sent after player chooses name/icon on opening screen and presses the "Yep, that's me" button.
```
{"Action": "RegisterPlayer", "Data": {"Name": "Abc", "Icon": "Xyz"}}
```

### ShowGames modified
"Data" field removed. Player info will be sent at opening screen.

### CreateGame modified
"Host" removed.
Added "CapturePoints": [Number] for MultiCapture implementation.
If game type is "Payload", don't show PointLimit to players; it's an unneeded field for that gamemode.

### JoinGame modified
Added "Password" field.

### JoinGameError modified
If the user enters an incorrect password, a JoinGameError will be sent with data "WrongPassword".

### LeaveGame (Client -> Server) added
Sent to the server when the user leaves a game.

`{"Action": "LeaveGame"}`

### LeaveGame (Server -> Client) added
Sent to the client if the host leaves a game, indicating that the client must leave as well.

`{"Type": "LeaveGame"}`

### GameStartInfo modified
Objectives each have a new "ID" field [String], which is a new field in Data.
Added "Pickups" field.

### GameUpdate modified
The "ID" field has been added to objectives, to aid differentiating them.

### AcquireWeapon added
Sent to client upon client picking up a weapon.

`{"Type": "AcquireWeapon", "Data": "WeaponName"}`

### PickupUpdate added
Sent to all clients upon a pickup updating status.

`{"Type": "PickupUpdate", "Data": {"Location": (the usual), "Available": true/false}}`

### TakeHit renamed to VitalsUpdate
Self explanatory.

## Client -> Server

### RegisterPlayer
RegisterPlayer is sent when the client presses the "Yep, that's me" button on the opening screen.

```{"Action": "RegisterPlayer", "Data": {"Name": "Abc", "Icon": "Xyz"}}```

### CreateGame
CreateGame is the message type sent when the player creates a game from the Host Game menu.
Note that PointLimit is unused when the gamemode is Payload. The value of it should ideally just be 0 or something; don't parse it if the gamemode is Payload.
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
    "CapturePoints": 1
    “Boundaries”: [{“X”: 12.3, “Y”: 1.23}, {“X”: 23.4, “Y”: 2.34}]
  }
}
```

***

### ShowGames
ShowGames is the message type sent to request the Join Game page (aka the lobby). ~~At this time, the player's name and icon are also sent to the server.~~ Player data is no longer sent here.

```
{
  "Action": "ShowGames"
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
  “Data”: {“GameID”: “Abc”, "Password": "Abc"}
}
```
Yes we're doing plaintext passwords apparently. I feel like a god damn sinner.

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

### LeaveGame
Sent by the client when the client leaves a game.

`{"Action": "LeaveGame"}`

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
Sent as a response to JoinGame if the game is full or has started, or if the user entered the wrong password.
```
{
  “Type”: “JoinGameError”,
  “Data”: “GameFull”/”GameStarted/WrongPassword”
}
```

***
### LeaveGame
Sent to the player if the host leaves a game, indicating that the player should also leave.

`{"Type": "LeaveGame"}`

***
### GameStartInfo
Sent to each player once a game has "started" (as in, all players are present but the timer is not ticking down yet; note that it contains actual "game start" time as well as duration, to sync player clocks across devices).
```
{
  “Type”: “GameStartInfo”,
  “Data”: {
    “PlayerList”: [{“Name”: “Abc”, “Team”: “Red”/”Blue”}, {“Name”: “Abc”, “Team”: “Red”/”Blue”}],
    “RedBase”: {“Location”: {“X”: 1.23, “Y”: 12.3}, “Radius”: 1.23},
    “BlueBase”: {“Location”: {“X”: 1.23, “Y”: 12.3}, “Radius”: 1.23},
    “Objectives”: [{“Location”: {“X”: 1.23, “Y”: 12.3}, “Radius”: 1.23, "ID": "Abc"}, …],
    "Pickups": {"Location": {"X": 1.23, "Y": 12.3}, "Type": "Health"/"Armor"/"WeaponName", "Amount": 123}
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
        "ID": "Abc",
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
### VitalsUpdate
Sent when the player takes damage or heals self. If the hit is fatal, the respawn StatusUpdate message is sent instead.

`{“Type”: “VitalsUpdate”, “Data”: {“Health”: 123, “Armor”: 123}}`

***
### AcquireWeapon
Sent when the player gets a weapon pickup.

`{"Type": "AcquireWeapon", "Data": "WeaponName"}`

***
### PickupUpdate
Sent when a pickup changes status.

`{"Type": "PickupUpdate", "Data": {"Location": (the usual), "Available": true/false}}`