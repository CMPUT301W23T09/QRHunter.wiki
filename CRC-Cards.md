# Player

## PlayerDatabaseHandler
| Responsabilities          | Collaborators |
| ------------------------- | ------------- |
| Retrieves player entities | Player        |

## Player
| Responsabilities | Collaborators |
| ------------- | ------------- |
| Placeholder | Placeholder |

## ProfileActivity
| Responsabilities | Collaborators |
| ------------- | ------------- |
| Placeholder | Placeholder |

## EditAccountActivity
| Responsabilities | Collaborators |
| ------------- | ------------- |
| Placeholder | Placeholder |

## PlayerSearchActivity
| Responsabilities | Collaborators |
| ------------- | ------------- |
| Placeholder | Placeholder |

# QRCode

## QRCode
| Responsabilities | Collaborators |
| ------------- | ------------- |
| Stores location of QR code | Location |
| Stores photo of QR code | Photo |
| Stores the hash value of the QR code | Comment |
| Stores the name of the QR code | Player |
| Stores the visual representation of the QR code |  |
| Stores the score of the QR code |  |
| Stores comment on QR code |  |
| Store player that scanned this code |  |

## QRCodeActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays name, score, visual representation, comments, players, photo, and geolocation values kept in QRCode | QRCode |
| Displays button to delete QR code | QRCodeListController |
| Allows user to select long comments to view their full contents | QRCodeEditActivity |
| Allows user to select their comment to edit it |  |
| Displays close button to close the activity |  |

## QRCodeEditActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays original comment made by user (if any) | QRCode |
| Allows user to add/edit their comment | QRCodeListController |
| Displays button to confirm changes |  |
| Notify QRCodeListController of any confirmed changes |  |

## QRCodeListActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays visual representation and score of QR codes | QRCode |
| Allows user to select a QR code to see more information | QRCodeActivity |
| Gets sorted list of QR codes | QRCodeListController |
| Allows user to sort QR codes by score/date in ascending and descending order |  |

## QRCodeListController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Stores list of QR codes that the user has scanned | QRCode |
| Queries for QR codes that user has scanned | QRCodeDatabase |
| Gets current values of each QR code that user has scanned | QRCodeListActivity |
| Notifies the database to remove a QR code from user account | QRCodeActivity |
| Updates values of stored in QRCode class | Player |
| Notifies the database about updates to the values of a QR code | |
| Sorts the QR codes that the user has scanned by score/date in ascending/descending order |  |
| Notifies QRCodeListActivity to display the list of QR codes |  | 

## QRCodeDatabase
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Add QR codes with location, photos, hash, name, visual representation, score, comments, and players | QRCode |
| Update values for a QR code in the Firestore database | QRCodeDatabaseConnector  |
| Read values of a QR code from Firestore database |  |
| Delete a QR code from Firestore database |  |

# Leaderboard

## LeaderboardActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows user to select which ranking they want to see(highest total points, number of QR codes scanned, or top-scoring QR code) | LeaderboardController |
| Displays top players of the ranking | |
| Display estimate of user’s rank in each ranking | |

## LeaderboardController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Get top players based on each ranking system | QRCodeDatabase |
| Store top players for each ranking system | LeaderboardActivity |
| Get estimate of user’s rank for each ranking system | Player |
| Store estimate of user’s rank for each ranking system |  |
| Store currently selected ranking |  |
| Notify LeaderboardActivity to display selected ranking |  |

# Photo

## Photo
| Responsabilities | Collaborators |
| ------------------------- | ------------- |
| Stores image of QR code location | Location |

# Comment

## Comment
| Responsabilities | Collaborators |
| ------------------------- | ------------- |
| Stores string comment of a player  | Player |


# Map

## Location
| Responsabilities | Collaborators |
| ------------------------- | ------------- |
| Stores geolocation coordinates  |  |

## MapActivity
| Responsabilities | Collaborators |
| ------------------------- | ------------- |
| Displays local map based on user location | MapController |
| Displays pins of nearby QR codes |  |

## QRSearchActivity
| Responsabilities | Collaborators |
| ------------- | ------------- |
| Allow user to search for nearby QR codes | MapController |
| Displays nearby QR codes |  |

## MapController
| Responsabilities | Collaborators |
| ------------------------- | ------------- |
| Gets user’s current location | Location |
| Gets local map from current location | QRCodeDatabase |
| Gets QR codes in local area | |
| Sends local map to MapActivity for display |  |
| Sends location of nearby QR codes to MapActivity for display |  |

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