# Player

## PlayerDatabaseHandler
| Responsibilities          | Collaborators |
| ------------------------- | ------------- |
| Retrieves player entities | Player        |

# QRCode

## QRCode
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Stores location of QR code | Location |
| Stores photo of QR code | Photo |
| Stores the hash value of the QR code | Comment |
| Stores the score of the QR code |  |
| Stores comments on QR code |  |

# QRCodeDatabase
| Responsibilities | Collaborators |
| Add QR codes with hash, location, photo, score, and comments  | QRCodeDatabaseConnector |
| Update values for a QR code in the Firestore database | QRCode |
| Read values of a QR code from Firestore database |  |
| Delete a QR code from Firestore database |  |

# QRCodeDatabaseConnector
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Connects to Firestore database | QRCodeDatabase |

# Old CRC cards (delete later)
## Player
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Contains a collection of QR codes the player has scanned | QRCode |
| Track total score | Leaderboard |
| Take QR code photos | Photo |
| Leave comments on QR codes | Comment |

## QRCode
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Able to be scanned by QR code scanner | Scanner |
| Provides | Player |
| ---------------- | Leaderboard |
| Placeholder | Placeholder

## Photo
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Store image of QR code | QRCode
| Store image with QR code location | Location

## Location
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Determines the position of the player | Map |
| ---------------- | Photo |
| ---------------- | QR Code |
| Placeholder | Placeholder

## Scanner
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Scan code  | QRCode

## Map
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Display local map | Location
| Display nearby QR codes | QRCode
| Display user's location relative to local map |

## Leaderboard
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Show top scoring individual codes | QRCode
| Show top scoring players by total points | Player
| Show top scoring players by number of codes |
| Show individual place for each category |
| Ranks players | 

## Comment
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Placeholder | Player | 