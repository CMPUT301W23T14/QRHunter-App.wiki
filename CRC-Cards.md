## QR Code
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

| Class: QRCodeDatabase| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Stores all combinations of QRCodes and its location | QRCode
||Map
||Player

| Class: Score| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Represents the score of a QRCode | Player
| Recieve hash of QRCode and generate a score of qrcode| QRCode

| Class: QRGeolocation| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| represents the geolocation of the QRcode | QRCode
| Send to the QRCodeDatabase| QRCodeDatabase

| Class: QRGeolocation| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| represents the geolocation of the QRcode | QRCode
| Send to the QRCodeDatabase| QRCodeDatabase

| Class: QRDisplay| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Creates the viisualization of a QRCode based on hashvalue | QRCode

| Class: HashCalculator| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Transform the QRCode into a hash | QRCode

| Class: HashCalculator| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Transform the QRCode into a hash | QRCode

## Player
| Class: Player| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Stores Players stats of QRCode | Leaderboard
| Stores and updates the player's location| QRCode
| Receive information about scan and stores the QRCode|Map
| |Scan
| |PlayerScore
| |PlayerDatabase

| Class: PlayerDatabase| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Stores players information and the players QRCode collection| Player
||Leaderboard

| Class: PlayerScore| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Represents the player's score | Player
| Can be used to compare with other player score | Scan
| Different compare methods to compare to different players | HashCalculator

| Class: Wallet| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Stores all of the players QRCodes information | Player

## Map
| Class: Map ||
| ----------- | ----------- |
| Responsibilities | Collaborators
| Diplays QRcodes that other players have scanned | Post
| Displays the players current position |User
| Displays the nearby QRCodes |QRCodeDatabase
||Player
||PlayerDatabase
||QRGeolocation

| Class: MapCalculation| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Obtains the player's location and QRCode location | QRCode
| Calculates distance between player and QRCode| PlayerDatabase
## Leaderboard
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

## Scanner

| Class: Scan| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Turn the photo of the QRcode into information | QRCode
|  Provide information to the player  | Player

| Class: TakePhoto| |
| ----------- | ----------- |
| Responsibilities | Collaborators
| Takes a photo of the QRCode | Scan


