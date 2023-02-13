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
| Display the Leaderboard and show the players name and some info| Leaderboard

| Class: MapCalculation| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Obtains the player's location and QRCode location | QRCode
| Calculates distance between player and QRCode| PlayerDatabase

| Class: QRCode| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Keeps an instance and properties of a QRCode | Player
| Keeps a score of the QRCode| Score
| Keeps a location of the QRCode|Location
| Is assigned to a player once added|HashCalculator
| Keeps an hash of the QRCode|QRGeolocation
||QRCodeDatabase
||map

| Class: Player| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Stores Players stats of QRCode | Leaderboard
| Stores and updates the player's location| QRCode
| Receive information about scan and stores the QRCode|Map
| |Scan
| |PlayerScore
| |PlayerDatabase

| Class: Score| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Represents the score of a QRCode | Player
| Recieve hash of QRCode and generate a score of qrcode| QRCode

| Class: Wallet| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Stores all of the players QRCodes information | Player

| Class: PlayerScore| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Represents the player's score | Player
| Can be used to compare with other player score | Scan
| Different compare methods to compare to different players | HashCalculator

| Class: HashCalculator| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Transform the QRCode into a hash | QRCode

| Class: HashCalculator| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Transform the QRCode into a hash | QRCode


