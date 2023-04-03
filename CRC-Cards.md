# Player

## PlayerDatabase
| Responsibilities                                     | Collaborators                 |
| ---------------------------------------------------- | ----------------------------- |
| Connects to the player Firebase collection database  | Player                        |
| Creates new player data in the database              | QRCodeDatabase                |
| Retrieve player data from the database               | PlayerProfileController       |
| Updates player data in the database                  | PlayerEditAccountFragment     |
| Deletes player data in the database                  | PlayerEditAccountController   |
|                                                      | GameController                |

## Player
| Responsibilities                          | Collaborators             |
| ----------------------------------------- | ------------------------- |
| Contains device associated with UUID      | PlayerDatabase            |
| Contains a unique username                | MainActivity              |
| Contains contact information              | QRCode                    |
| Contains the player's scanned QRCodes     | PlayerEditAccountFragment |
| Contains the profile photo of the player  | QRCodeListController      |
|                                           | PlayerLeaderboard         |
|                                           | LeaderboardController     |
|                                           | Comment                   |
|                                           | LocationPhoto             |
|                                           | GameController            |
|                                           | VisualFetcher             |
|                                           | SearchQueryEntry          |

## PlayerProfileFragment
| Responsibilities                                                                    | Collaborators               |
| ----------------------------------------------------------------------------------- | --------------------------- |
| Displays the amount of QR codes the profile's player has scanned and their ranking  | PlayerProfileController     |
| Displays the amount of points the profile's player has and their ranking            | PlayerEditAccountFragment   |
| Displays the worth of the top QR code the profile's player and it's ranking         | QRCodeFragment              |
| Contains the QRCodeListFragment to display the QR codes of the player               | QRCodeListFragment          |
| Allow user to switch to PlayerEditAccountFragment                                   | PlayerSearchResultFragment  |
|                                                                                     | PlayerSearchController      |

## PlayerProfileController
| Responsibilities                                             | Collaborators         |
| ------------------------------------------------------------ | --------------------- |
| Retrieves player information to be shown on the profile      | PlayerDatabase        |
| Retrieves player scanned QRCodes to be shown on the profile  | PlayerProfileFragment |
|                                                              | QRCodeDatabase        |

## PlayerEditAccountFragment
| Responsibilities                                                   | Collaborators         |
| ------------------------------------------------------------------ | --------------------- |
| Displays page where the player can view their contact information  | PlayerDatabase        |
| Displays a button to edit existing contact information             | Player                |
|                                                                    | PlayerProfileFragment |

## PlayerEditAccountController
| Responsibilities                                     | Collaborators              |
| ---------------------------------------------------- | -------------------------- |
| Allows the player to edit their contact information  | PlayerDatabase             |
|                                                      | PlayerEditAccountFragment  |

# QRCode

## QRCode
| Responsibilities                                 | Collaborators             |
| ------------------------------------------------ | ------------------------- |
| Stores locations of QR code                      | Player                    |
| Stores photos of QR code                         | QRLocation                |
| Stores the hash value of the QR code             | LocationPhoto             |
| Stores the name of the QR code                   | Comment                   |
| Stores the visual representation of the QR code  | QRCodeFragment            |
| Stores the score of the QR code                  | QRCodeListFragment        |
| Stores comments on QR code                       | QRCodeListController      |
| Store players that scanned this code             | QRCodeDatabase            |
|                                                  | Leaderboard               |
|                                                  | MapFragment               |
|                                                  | QRCodeSearchFragment      |
|                                                  | ScannerController         |
|                                                  | VisualFetcher |

## QRCodeFragment
| Responsibilities                                                 | Collaborators         |
| ---------------------------------------------------------------- | --------------------- |
| Displays QRCode data and player comments                         | PlayerProfileFragment |
| Shows all other players who scanned this QRCode                  | QRCode                |
| Displays button to delete QR code                                | QRCodeListController  |
| Allows user to select long comments to view their full contents  | QRCodeListFragment    |
| Allows user to select their comment to edit it                   | MapFragment           |
| Displays close button to close the activity                      | ScannerFragment       |
| Notify QRCodeListController of any confirmed changes             |                       |

## QRCodeListFragment
| Responsibilities                                                              | Collaborators         |
| ----------------------------------------------------------------------------- | --------------------- |
| Displays visual representation and score of QR codes                          | PlayerProfileFragment |
| Allows user to select a QR code to see more information                       | QRCode                |
| Gets sorted list of QR codes                                                  | QRCodeFragment        |
| Allows user to sort QR codes by score/date in ascending and descending order  | QRCodeListController  |

## QRCodeListController
| Responsibilities                                                                          | Collaborators      |
| ----------------------------------------------------------------------------------------- | ------------------ |
| Retrieves list of QR codes that the user has scanned                                      | Player             |
| Gets current values of each QR code that user has scanned                                 | QRCode             |
| Notifies the database to remove a QR code from user account                               | QRCodeFragment     |
| Updates values of stored in QRCode class                                                  | QRCodeListFragment |
| Notifies the database about updates to the values/status of a QR code                     |                    |
| Sorts the QR codes that the user has scanned by score/date in ascending/descending order  |                    |
| Notifies QRCodeListFragment to display the list of QR codes                               |                    |

## QRCodeDatabase
| Responsibilities                                                | Collaborators           |
| --------------------------------------------------------------- | ----------------------- |
| Connects to the QR Firebase collection database                 | PlayerDatabase          |
| Add QR codes to database                                        | PlayerProfileController |
| Update values for a QR code in the Firestore database           | QRCode                  |
| Read values of a QR code from Firestore database                | LeaderboardController   |
| Delete a QR code from Firestore database                        | MapController           |
| Retrieve the top QR codes sorted by points in descending order  | ScannerController       |
| Retrieve QR codes near a location from the database             | QRCodeSearchController  |
| Retrieve QR codes a player has scanned                          |                         |

# Leaderboard

## LeaderboardFragment
| Responsibilities                                                          | Collaborators           |
| ------------------------------------------------------------------------- | ----------------------- |
| Allows user to select which ranking they want to see                      | PlayerSearchController  |
| Displays top players of the ranking                                       | LeaderboardController   |
| Displays estimate of user’s rank in each ranking using the Leaderboard    | Leaderboard             |
| Displays a search bar for searching for players                           | PlayerLeaderboard       |
*ranking refers to highest total points, number of QR codes scanned, or top-scoring QR code

## Leaderboard
| Responsibilities                                                | Collaborators         |
| --------------------------------------------------------------- | --------------------- |
| Stores a list of players and their ranking in descending order  | Player                |
| Retrieve a player's ranking                                     | LeaderboardFragment   |
| Stores a list of QRCodes and their ranking in descending order  | LeaderboardController |
| Retrieve a QRCode's ranking                                     | QRCode                |
|                                                                 | LeaderboardFragment   |
|                                                                 | LeaderboardController |

## LeaderboardController
| Responsibilities                                        | Collaborators               |
| ------------------------------------------------------- | --------------------------- |
| Get top players/QR codes based on each ranking system   | Player                      |
| Store top players for each ranking system               | QRCodeDatabase              |
| Get estimate of user’s rank for each ranking system     | LeaderboardFragment         |
| Store estimate of user’s rank for each ranking system   | PlayerLeaderboard           |
| Store currently selected ranking                        | Leaderboard                 |
| Notify LeaderboardFragment to display selected ranking  | LeaderboardSettingsFragment |

## LeaderboardSettingsFragment
| Responsibilities                                                      | Collaborators         |
| --------------------------------------------------------------------- | --------------------- |
| Displays filter options for leaderboards                              | LeaderboardController |
| Notify LeaderboardController to filter leaderboards by filter options |                       |

## PlayerSearchResultFragment
| Responsibilities                                                     | Collaborators          |
| -------------------------------------------------------------------- | ---------------------- |
| Receives search results of player search from PlayerSearchController | PlayerSearchController |
| Displays search results of player search                             | SearchQueryEntryList   |

## PlayerSearchController
| Responsabilities                                                                                           | Collaborators              |
| ---------------------------------------------------------------------------------------------------------- | -------------------------- |
| Handles navigating between PlayerSearchResultFragment and LeaderboardFragment                              | PlayerSearchResultFragment |
| Receives the player search query from LeaderboardFragment                                                  | LeaderboardFragment        |
| Searches for players that match the query                                                                  | GameController             |
| Notify PlayerSearchResultFragment to display search results                                                | PlayerProfileFragment      |
| Notifies GameController to show the corresponding player's ProfileFragment when a search result is clicked |                            |

## SearchQueryEntry
| Responsibilities                                | Collaborators        |
| ----------------------------------------------- | -------------------- |
| Stores the player that corresponds to the entry | Player               |
| Stores the name of the player                   | SearchQueryEntryList |
| Stores the device ID of the player              |                      |

## SearchQueryEntryList
| Responsibilities                  | Collaborators              |
| --------------------------------- | -------------------------- |
| Stores a list of SearchQueryEntry | SearchQueryEntry           |
|                                   | PlayerSearchResultFragment |

# Comment

## Comment
| Responsibilities                                       | Collaborators |
| ------------------------------------------------------ | ------------- |
| Stores string comment of a player                      | Player        |
| Stores the username of the player who made the comment | QRCode        |
| Stores the id of the player who made the comment       |               |

## CommentController
| Responsibilities                          | Collaborators |
| ----------------------------------------- | ------------- |
| Stores list of comments                   | Comment       |
| Notify QRCodeFragment to display comments | QRCodeFragment|

# Map

## QRLocation
| Responsibilities                | Collaborators     |
| ------------------------------- | ----------------- |
| Stores geolocation coordinates  | QRCode            |
| Stores region                   | MapFragment       |
|                                 | MapController     |
|                                 | ScannerController |

## MapFragment
| Responsibilities                                                          | Collaborators             |
| ------------------------------------------------------------------------- | ------------------------- |
| Displays local map based on user location                                 | MapController             |
| Displays pins of QR codes                                                 | QRCodeSearchController    |
| Displays a button to search for nearby QR codes                           |                           |
| Displays a search bar to search for qr codes by coordinates/address       |                           |

## MapController
| Responsibilities                                                         | Collaborators              |
| ------------------------------------------------------------------------ | -------------------------- |
| Gets user’s current location                                             | QRCodeDatabase             |
| Gets local map from current location                                     | QRLocation                 |
| Gets QR codes in local area                                              | MapFragment                |
| Sends local map to MapFragment for display                               | QRCodeSearchResultFragment |
| Sends location of nearby QR codes to MapFragment for display             | QRCodeFragment             |
| Open up a corresponding QRCodeFragment when location markers are clicked |  |

## QRCodeSearchResultFragment
| Responsibilities                        | Collaborators |
| --------------------------------------- | ---------------------- |
| Display the results of a QR code search | QRCodeSearchController |

## QRCodeSearchController
| Responsibilities                                                          | Collaborators              |
| ------------------------------------------------------------------------- | -------------------------- |
| Get a search query from MapFragment                                       | MapFragment                |
| Search for qr codes near a location                                       | QRCodeDatabase             |
| Opens up a QRCodeSearchResultFragment corresponding to the search results | QRCodeSearchResultFragment |

# Scanner & Photo

## ScannerFragment
| Responsibilities                                                          | Collaborators           |
| ------------------------------------------------------------------------- | ----------------------- |
| Allows user to scan surroundings for a QR code                            | QRCodeFragment          |
| Displays result upon successful scan                                      | ScannerController       |
| Allows user to choose whether to upload a location photo                  |                         |
| Allows user to choose whether to their record location                    |                         |

## ScannerController
| Responsibilities                                                   | Collaborators           |
| ------------------------------------------------------------------ | ----------------------- |
| Allows user to take photos                                         | QRCode                  |
| Detects QR code from scan                                          | QRCodeDatabase          |
| Converts scanned image into QR hash                                | LocationPhotoFragment   |
| Generates score, name, and visual representation of QR code        | ScannerFragment         |
| Records geolocation of QR code if user agrees                      | LocationPhoto           |
| Opens up LocationPhotoFragment if user agrees to record a photo    | QRLocation              |
| Receives a photo from LocationPhotoFragment                        |                         |
| Compresses photos                                                  |                         |
| Notifies the database to add a QR code to user account             |                         |


## CameraController
| Responsibilities                                                          | Collaborators               |
| ------------------------------------------------------------------------- | -----------------------     |
| Starts the camera                                                         |Camera Scanner Controller    |                 
| Displays live Camera feed on the screen of the device                     |CameraLocationPhotoController|
| Manages Camera preview                                                    |                             |
| Manages location Capture and QR code scan                                 |                             |
| Shuts down the camera when it's no longer needed.   
 
## CameraScannerController
| Responsibilities                          | Collaborators     |
| ----------------------------------------- | ----------------- |
| Enables camera to scan for QR codes       | ScannerController |
|                                           | Camera Controller |             

## LocationPhoto
| Responsibilities                  | Collaborators           |
| --------------------------------- | ----------------------- |
| Stores an image                   | Player                  |
| Stores player who took the image  | QRCode                  |
|                                   | ScannerController       |
|                                   | LocationPhotoFragment   |

## LocationPhotoFragment
| Responsibilities                          | Collaborators     |
| ----------------------------------------- | ----------------- |
| Allows user to take photos                | ScannerController |
| Returns taken photo to ScannerController  | LocationPhoto     |


## CameraLocationPhotoController
| Responsibilities                          | Collaborators         |
| ----------------------------------------- | --------------------- |
| Enables Camera to take location photos    | Camera Controller     |
| Binds Camera to LocationPhoto Fragment    | LocationPhotoFragment |


# NavigationBar

## NavigationBarFragment
| Responsibilities                                                        | Collaborators               |
| ----------------------------------------------------------------------- | --------------------------- |
| Displays Scan QR, My Profile, QR Finder, & Social as clickable options  | GameActivity                |

## NavigationBarController
| Responsibilities                                                 | Collaborators       |
| ---------------------------------------------------------------- | ------------------- |
| Notify GameController to change the current fragment             | GameController      |

# Landing

## LandingActivity
| Responsibilities                                                   | Collaborators  |
| ------------------------------------------------------------------ | -------------- |
| Shows registration page with entries for username and contact info | MainController |
| Notify MainController to process registration info                 |                |
| Displays registration error messages                               |                |

## LandingController
| Responsibilities                                                   | Collaborators  |
| ------------------------------------------------------------------ | -------------- |
| Navigates to GameActivity if player has already registered         | PlayerDatabase |
| Processes registation details and ensures usernames are unique     | Player         |
| Notify MainActivity to display error messages, if any errors occur | MainActivity   |
|                                                                    | GameActivity   |

# General

## GameActivity
| Responsibilities                                    | Collaborators         |
| --------------------------------------------------- | --------------------- |
| Shows navigation bar                                | NavigationBarFragment |
| Shows current fragment on screen                    | GameController        |
|                                                     | MainController        |

## GameController
| Responsibilities                                               | Collaborators           |
| -------------------------------------------------------------- | ----------------------- |
| Notify GameActivity to change the content displayed on screen  | GameActivity            |
|                                                                | NavigationBarController |
|                                                                | PlayerSearchController  |

## VisualFetcher
| Responsibilities                                                         | Collaborators |
| -------------------------------------------------------------------- --- | ------------- |
| Receives a unique string to generate a image(unique to the string) from  | QRCode        |
| Connects to a visual generator API                                       | Player        |
| Retrieves visual data generated from API                                 |               |