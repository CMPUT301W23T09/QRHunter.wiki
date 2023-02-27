# Player

## PlayerDatabase
| Responsibilities                                    | Collaborators                 |
| --------------------------------------------------- | ----------------------------- |
| Connects to the player Firebase collection database | Player                        |
| Creates new player data in the database             | QRCodeDatabase                |
| Retrieve player data from the database              | LandingScreenController       |
| Updates player data in the database                 | PlayerProfileController       |
| Deletes player data in the database                 | PlayerEditAccountActivity     |
|                                                     | PlayerEditAccountController   |
|                                                     | PlayerSearchResultsController |

## Player
| Responsibilities                      | Collaborators             |
| ------------------------------------- | ------------------------- |
| Contains device associated with UUID  | PlayerDatabase            |
| Contains a unique username            | LandingScreenActivity     |
| Contains contact information          | QRCode                    |
| Contains the player's scanned QRCodes | LandingScreenController   |
|                                       | PlayerEditAccountActivity |
|                                       | QRCodeListController      |
|                                       | PlayerLeaderboard         |
|                                       | LeaderboardController     |
|                                       | Comment                   |
|                                       | Photo                     |

## LandingScreenActivty
| Responsibilities                                                                | Collaborators           |
| ------------------------------------------------------------------------------- | ----------------------- |
| Displays landing signup screen                                                  | LandingScreenController |
| Prompts player to enter contact information                                     |                         |
| Displays text fields for player to enter their username, phone number and email |                         |

## LandingScreenController
| Responsibilities                                                                                  | Collaborators         |
| ------------------------------------------------------------------------------------------------- | --------------------- |
| Checks if player data is in player database                                                       | PlayerDatabase        |
| If player data is not found displays the landing screen                                           | Player                |
| Validates whether a player username is unique, if not prompt player to enter another display name | LandingScreenActivty  |
|                                                                                                   | LandingScreenActivity |

## PlayerProfileActivity
| Responsibilities                                                                                                | Collaborators               |
| --------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Displays the amount of QR codes the profile's player has scanned and their ranking from PlayerProfileController | NavigationBarFragment       |
| Displays the amount of points the profile's player has and their ranking from PlayerProfileController           | PlayerEditAccountActivity   |
| Displays the worth of the top QR code the profile's player and it's ranking from PlayerProfileController        | QRCodeFragment              |
| Contains the NavigationBarFragment to allow swapping to other activities                                        | PlayerProfileController     |
| Contains the QRCodeListFragment to display the QR codes of the player                                           | QRCodeListFragment          |
| Allow user to switch to PlayerEditAccountActivity                                                               | PlayerSearchResultsActivity |

## PlayerProfileController
| Responsibilities                                                                                                   | Collaborators         |
| ------------------------------------------------------------------------------------------------------------------ | --------------------- |
| Retrieves player information from the PlayerDatabase to be shown on the PlayerProfileActivity                      | PlayerDatabase        |
| Retrieves QRCode related information obtained from the QRCodeDatabase to be displayed to the PlayerProfileActivity | PlayerProfileActivity |
|                                                                                                                    | QRCodeDatabase        |

## PlayerEditAccountActivity
| Responsibilities                                                  | Collaborators         |
| ----------------------------------------------------------------- | --------------------- |
| Displays page where the player can view their contact information | PlayerDatabase        |
| Displays a button to edit existing contact information            | Player                |
|                                                                   | PlayerProfileActivity |

## PlayerEditAccountController
| Responsibilities                                    | Collaborators              |
| --------------------------------------------------- | -------------------------- |
| Allows the player to edit their contact information | PlayerDatabase             |
|                                                     | PlayerEditAccountAcitivity |

## PlayerSearchResultsActivity
| Responsibilities                                                                          | Collaborators                 |
| ----------------------------------------------------------------------------------------- | ----------------------------- |
| Contains the PlayerSearchFragment to allow searching for players                          | PlayerSearchFragment          |
| Displays search results from PlayerSearchResultsController matching the searched username | PlayerSearchResultsController |
| Allows users to select a player search result to navigate to PlayerProfileActivity        | PlayerProfileActivity         |
| Contains the NavigationBarFragment to allow swapping to other activities                  | NavigationBarFragment         |

## PlayerSearchFragment
| Responsibilities                                                 | Collaborators                 |
| ---------------------------------------------------------------- | ----------------------------- |
| Search bar to recieve user input on a player name to be searched | PlayerSearchResultsActivity   |
| Allows user to change activity to PlayerSearchResultsActivity    | PlayerSearchResultsController |
|                                                                  | LeaderboardActivity           |

## PlayerSearchResultsController
| Responsibilities                                                                                               | Collaborators               |
| -------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Searches for matching players from PlayerDatabase given a username and sends it to PlayerSearchResultsActivity | PlayerDatabase              |
|                                                                                                                | PlayerSearchResultsActivity |
|                                                                                                                | PlayerSearchFragment        |

# QRCode

## QRCode
| Responsibilities                                | Collaborators             |
| ----------------------------------------------- | ------------------------- |
| Stores location of QR code                      | Player                    |
| Stores photos of QR code                        | Location                  |
| Stores the hash value of the QR code            | Photo                     |
| Stores the name of the QR code                  | Comment                   |
| Stores the visual representation of the QR code | QRCodeFragment            |
| Stores the score of the QR code                 | QRCodeListFragment        |
| Stores comments on QR code                      | QRCodeListController      |
| Store players that scanned this code            | QRCodeDatabase            |
|                                                 | QRLeaderboard             |
|                                                 | MapActivity               |
|                                                 | QRCodeLocalSearchFragment |
|                                                 | ScannerController         |

## QRCodeFragment
| Responsibilities                                                                                                    | Collaborators         |
| ------------------------------------------------------------------------------------------------------------------- | --------------------- |
| Displays name, score, visual representation, comments, players, user's photo, and geolocation values kept in QRCode | PlayerProfileActivity |
| Shows all other players who scanned this QRCode                                                                     | QRCode                |
| Displays button to delete QR code                                                                                   | QRCodeListController  |
| Allows user to select long comments to view their full contents                                                     | QRCodeListFragment    |
| Allows user to select their comment to edit it                                                                      | MapActivity           |
| Displays close button to close the activity                                                                         | ScannerActivity       |
| Notify QRCodeListController of any confirmed changes                                                                |                       |

## QRCodeListFragment
| Responsibilities                                                             | Collaborators         |
| ---------------------------------------------------------------------------- | --------------------- |
| Displays visual representation and score of QR codes                         | PlayerProfileActivity |
| Allows user to select a QR code to see more information                      | QRCode                |
| Gets sorted list of QR codes                                                 | QRCodeFragment        |
| Allows user to sort QR codes by score/date in ascending and descending order | QRCodeListController  |

## QRCodeListController
| Responsibilities                                                                         | Collaborators      |
| ---------------------------------------------------------------------------------------- | ------------------ |
| Retrieves list of QR codes that the user has scanned                                     | Player             |
| Gets current values of each QR code that user has scanned                                | QRCodeFragment     |
| Notifies the database to remove a QR code from user account                              | QRCodeListFragment |
| Updates values of stored in QRCode class                                                 | QRCode             |
| Notifies the database about updates to the values/status of a QR code                    |                    |
| Sorts the QR codes that the user has scanned by score/date in ascending/descending order |                    |
| Notifies QRCodeListFragment to display the list of QR codes                              |                    |

## QRCodeDatabase
| Responsibilities                                                                                    | Collaborators           |
| --------------------------------------------------------------------------------------------------- | ----------------------- |
| Connects to the QR Firebase collection database                                                     | PlayerDatabase          |
| Add QR codes with location, photos, hash, name, visual representation, score, comments, and players | PlayerProfileController |
| Update values for a QR code in the Firestore database                                               | QRCode                  |
| Read values of a QR code from Firestore database                                                    | QRCodeDatabaseConnector |
| Delete a QR code from Firestore database                                                            | LeaderboardController   |
| Retrieve the top QR codes sorted by points in descending order                                      | MapController           |
| Retrieve QR codes around a location from the database                                               | ScannerController       |
| Retrieve QR codes a player has scanned                                                              |                         |

# Leaderboard

## LeaderboardActivity
| Responsibilities                                                                                                               | Collaborators           |
| ------------------------------------------------------------------------------------------------------------------------------ | ----------------------- |
| Allows user to select which ranking they want to see(highest total points, number of QR codes scanned, or top-scoring QR code) | LeaderboardController   |
| Displays top players of the ranking                                                                                            | PlayerSearchFragment    |
| Display estimate of user’s rank in each ranking using the Leaderboard                                                          | NavigationBarFragment   |
| Contains the PlayerSearchFragment to switch to searching for players                                                           | PlayerLeaderboard       |
| Contains the NavigationBarFragment to allow swapping to other activities                                                       | QRLeaderboard           |
|                                                                                                                                | NavigationBarController |

## PlayerLeaderboard
| Responsibilities                                               | Collaborators         |
| -------------------------------------------------------------- | --------------------- |
| Stores a list of players and their ranking in descending order | Player                |
| Retrieve a player's ranking                                    | LeaderboardActivity   |
|                                                                | LeaderboardController |

## QRLeaderboard
| Responsibilities                                               | Collaborators         |
| -------------------------------------------------------------- | --------------------- |
| Stores a list of QRCodes and their ranking in descending order | LeaderboardActivity   |
| Retrieve a QRCode's ranking                                    | QRCode                |
|                                                                | LeaderboardController |

## LeaderboardController
| Responsibilities                                       | Collaborators       |
| ------------------------------------------------------ | ------------------- |
| Get top players/QR codes based on each ranking system  | Player              |
| Store top players for each ranking system              | LeaderboardActivity |
| Get estimate of user’s rank for each ranking system    | QRCodeDatabase      |
| Store estimate of user’s rank for each ranking system  | PlayerLeaderboard   |
| Store currently selected ranking                       | QRLeaderboard       |
| Notify LeaderboardActivity to display selected ranking |                     |

# Comment

## Comment
| Responsibilities                        | Collaborators |
| --------------------------------------- | ------ |
| Stores string comment of a player       | Player |
| Stores the player that made the comment | QRCode |

# Map

## Location
| Responsibilities               | Collaborators     |
| ------------------------------ | ----------------- |
| Stores geolocation coordinates | QRCode            |
|                                | MapActivity       |
|                                | MapController     |
|                                | ScannerController |

## MapActivity
| Responsibilities                                                         | Collaborators             |
| ------------------------------------------------------------------------ | ------------------------- |
| Displays local map based on user location                                | MapController             |
| Displays pins of QR codes                                                | NavigationBarFragment     |
| Contains the NavigationBarFragment to allow swapping to other activities | QRCode                    |
| Allows the user to search for local QR codes                             | Location                  |
| QR codes can be clicked to open the QRCodeFragment                       | QRCodeLocalSearchFragment |
|                                                                          | QRCodeFragment            |
|                                                                          | NavigationBarController   |

## QRCodeLocalSearchFragment
| Responsibilities        | Collaborators |
| ----------------------- | ------------- |
| Display nearby QR codes | MapActivity   |
|                         | MapController |
|                         | QRCode        |

## MapController
| Responsibilities                                             | Collaborators             |
| ------------------------------------------------------------ | ------------------------- |
| Gets user’s current location                                 | MapActivity               |
| Gets local map from current location                         | QRCodeLocalSearchFragment |
| Gets QR codes in local area                                  | Location                  |
| Sends local map to MapActivity for display                   | QRCodeDatabase            |
| Sends location of nearby QR codes to MapActivity for display |                           |

# Scanner & Photo

## ScannerActivity
| Responsibilities                                                                                | Collaborators           |
| ----------------------------------------------------------------------------------------------- | ----------------------- |
| Allows user to scan surroundings for a QR code                                                  | ScannerController       |
| Displays result upon successful scan                                                            | QRCodeFragment          |
| Allows user to choose whether to upload a location photo                                        | NavigationBarFragment   |
| Allows user to choose whether to record location and swaps to ScannerLocationActivity if chosen | NavigationBarController |
| Contains the NavigationBarFragment to allow swapping to other activities                        |                         |

## ScannerController
| Responsibilities                                                  | Collaborators           |
| ----------------------------------------------------------------- | ----------------------- |
| Allows user to take photos                                        | ScannerActivity         |
| Detects QR code from scan                                         | Photo                   |
| Converts scanned image into QR hash                               | QRCode                  |
| Generates score, name, and visual representation of QR code       | QRCodeDatabase          |
| Records geolocation of QR code if user agrees                     | Location                |
| Opens up ScannerLocationActivity if user agrees to record a photo | ScannerLocationActivity |
| Receives a photo from ScannerLocationActivity                     |                         |
| Compresses photos                                                 |                         |
| Notifies the database to add a QR code to user account            |                         |

## Photo
| Responsibilities                 | Collaborators           |
| -------------------------------- | ----------------------- |
| Stores an image                  | Player                  |
| Stores player who took the image | QRCode                  |
|                                  | ScannerController       |
|                                  | ScannerLocationActivity |

## ScannerLocationActivity
| Responsibilities                         | Collaborators     |
| ---------------------------------------- | ----------------- |
| Allows user to take photos               | ScannerController |
| Returns taken photo to ScannerController | Photo             |

# NavigationBar

## NavigationBarFragment
| Responsibilities                                                       | Collaborators               |
| ---------------------------------------------------------------------- | --------------------------- |
| Displays Scan QR, My Profile, QR Finder, & Social as clickable options | PlayerProfileActivity       |
|                                                                        | PlayerSearchResultsActivity |
|                                                                        | LeaderboardActivity         |
|                                                                        | MapActivity                 |
|                                                                        | ScannerActivity             |

## NavigationBarController
| Responsibilities                                                                                     | Collaborators       |
| ---------------------------------------------------------------------------------------------------- | ------------------- |
| Allows changing the current activity to one of the Scan QR, My Profile, QR Finder, or Social screens | ScannerActivity     |
|                                                                                                      | ProfileActivity     |
|                                                                                                      | MapActivity         |
|                                                                                                      | LeaderboardActivity |

