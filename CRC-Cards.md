| Class: Map| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Diplays QRcodes that other players have scanned | Post
||User
||QRCodeDatabase
||Player
||PlayerDatabase
||Map

| Class: QRCodeDatabase| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Stores all combinations of QRCodes and its location | QRCode
||Map
||Player

| Class: PlayerDatabase| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Stores players information and the players QRCode collection| Player
||Leaderboard

| Class: Leaderboard| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Calculates different rankings of each player based on QRCode scores | Player
|Updates LeaderboardDisplay| PlayerDatabase
||LeaderboardDisplay

| Class: LeaderboardDisplay| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| LeaderboardDisplay| Leaderboard



