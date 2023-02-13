# Player

## PlayerDatabase
| Responsibilities          | Collaborators |
| ------------------------- | ------------- |
| Connects to the player Firebase collection database | Player |
| Creates new player data in the database | QRDatabase |
| Retrieve player data from the database |
| Updates player data in the database |
| Deletes player data in the database |

## Player
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Contains device associated with UUID | LandingScreenActivity  |
| Contains a unique username | QRCode |
| Contains contact information | |
| Contains the player's scanned QRCodes |

## LandingScreenActivty
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays landing signup screen | LandingScreenController |
| Prompts player to enter contact information | |
| Displays text fields for player to enter their username, phone number and email |

## LandingScreenController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Checks if player data is in player database | PlayerDatabase |
| If player data is not found displays the landing screen | LandingScreenActivity |
| Validates whether a player username is unique, if not prompt player to enter another display name | Player |


## PlayerProfileActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays the amount of QR codes the profile's player has scanned and their ranking from PlayerProfileController | NavigationBarFragment |
| Displays the amount of points the profile's player has and their ranking from PlayerProfileController | PlayerEditAccountActivity
| Displays the worth of the top QR code the profile's player and it's ranking from PlayerProfileController | QRCodeFragment
| Contains the NavigationBarFragment to allow swapping to other activities | PlayerProfileController
| Contains the QRCodeListFragment to display the QR codes of the player | QRCodeListFragment
| Allow user to switch to PlayerEditAccountActivity |

## PlayerProfileController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Retrieves player information from the PlayerDatabase to be shown on the PlayerProfileActivity | PlayerDatabase |
| Retrieves QRCode related information obtained from the QRCodeDatabase to be displayed to the PlayerProfileActivity | QRCodeDatabase
| | PlayerProfileActivity

## PlayerEditAccountActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays page where the player can view their contact information  | PlayerDatabase |
| Displays a button to edit existing contact information | Player |

## PlayerEditAccountController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows the player to edit their contact information | PlayerEditAccountAcitivity|
| | PlayerDatabase |

## PlayerSearchResultsActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Contains the PlayerSearchFragment to allow searching for players | PlayerSearchFragment |
| Displays search results from PlayerSearchResultsController matching the searched username | PlayerSearchResultsController
| Allows users to select a player search result to navigate to PlayerProfileActivity | PlayerProfileActivity
| Contains the NavigationBarFragment to allow swapping to other activities | NavigationBarFragment

## PlayerSearchFragment
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Search bar to recieve user input on a player name to be searched | PlayerSearchResultsController |
| Allows user to change activity to PlayerSearchResultsActivity | PlayerSearchResultsActivity

## PlayerSearchResultsController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Searches for matching players from PlayerDatabase given a username and sends it to PlayerSearchResultsActivity | PlayerDatabase |
| | PlayerSearchResultsActivity |

# QRCode

## QRCode
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Stores location of QR code | Location |
| Stores photos of QR code | Photo |
| Stores the hash value of the QR code | Comment |
| Stores the name of the QR code | Player |
| Stores the visual representation of the QR code |  |
| Stores the score of the QR code |  |
| Stores comments on QR code |  |
| Store players that scanned this code |  |

## QRCodeFragment
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays name, score, visual representation, comments, players, user's photo, and geolocation values kept in QRCode | QRCode |
| Shows all other players who scanned this QRCode
| Displays button to delete QR code | QRCodeListController |
| Allows user to select long comments to view their full contents |  |
| Allows user to select their comment to edit it |  |
| Displays close button to close the activity |  |
| Notify QRCodeListController of any confirmed changes |

## QRCodeListFragment
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays visual representation and score of QR codes | QRCode |
| Allows user to select a QR code to see more information | QRCodeFragment |
| Gets sorted list of QR codes | QRCodeListController |
| Allows user to sort QR codes by score/date in ascending and descending order |  |

## QRCodeListController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Retrieves list of QR codes that the user has scanned | QRCode |
| Gets current values of each QR code that user has scanned | QRCodeListFragment |
| Notifies the database to remove a QR code from user account | QRCodeFragment |
| Updates values of stored in QRCode class | Player |
| Notifies the database about updates to the values/status of a QR code | |
| Sorts the QR codes that the user has scanned by score/date in ascending/descending order |  |
| Notifies QRCodeListFragment to display the list of QR codes |  | 

## QRCodeDatabase
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Connects to the QR Firebase collection database |
| Add QR codes with location, photos, hash, name, visual representation, score, comments, and players | QRCode |
| Update values for a QR code in the Firestore database | QRCodeDatabaseConnector  |
| Read values of a QR code from Firestore database |  |
| Delete a QR code from Firestore database |  |
| Retrieve the top QR codes sorted by points in descending order
| Retrieve QR codes around a location from the database |
| Retrieve QR codes a player has scanned |

# Leaderboard

## LeaderboardActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows user to select which ranking they want to see(highest total points, number of QR codes scanned, or top-scoring QR code) | LeaderboardController |
| Displays top players of the ranking | PlayerSearchFragment |
| Display estimate of user’s rank in each ranking using the Leaderboard | NavigationBarFragment |
| Contains the PlayerSearchFragment to switch to searching for players | PlayerLeaderboard |
| Contains the NavigationBarFragment to allow swapping to other activities | QRLeaderboard |

## PlayerLeaderboard
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Stores a list of players and their ranking in descending order | Player |
| Retrieve a player's ranking | Player |

## QRLeaderboard
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Stores a list of QRCodes and their ranking in descending order | QRCode |
| Retrieve a QRCode's ranking | QRCode |

## LeaderboardController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Get top players/QR codes based on each ranking system | QRCodeDatabase |
| Store top players for each ranking system | LeaderboardActivity |
| Get estimate of user’s rank for each ranking system | Player |
| Store estimate of user’s rank for each ranking system | PlayerLeaderboard |
| Store currently selected ranking | QRLeaderboard |
| Notify LeaderboardActivity to display selected ranking |  |

# Comment

## Comment
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Stores string comment of a player  | Player |
| Stores the player that made the comment |

# Map

## Location
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Stores geolocation coordinates  |  |

## MapActivity
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Displays local map based on user location | MapController |
| Displays pins of QR codes | NavigationBarFragment |
| Contains the NavigationBarFragment to allow swapping to other activities | QRCode
| Allows the user to search for local QR codes | Location
| QR codes can be clicked to open the QRCodeFragment | QRCodeLocalSearchFragment
| | QRCodeFragment


## QRCodeLocalSearchFragment
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display nearby QR codes | MapController |
| | QRCode |

## MapController
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Gets user’s current location | Location |
| Gets local map from current location | QRCodeDatabase |
| Gets QR codes in local area | |
| Sends local map to MapActivity for display |  |
| Sends location of nearby QR codes to MapActivity for display |  |

# Scanner & Photo

## ScannerActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows user to scan surroundings for a QR code | ScannerController |
| Displays result upon successful scan | QRCodeFragment |
| Allows user to choose whether to upload a location photo | NavigationBarFragment |
| Allows user to choose whether to record location and swaps to ScannerLocationActivity if chosen |  |
| Contains the NavigationBarFragment to allow swapping to other activities | 

## ScannerController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows user to take photos | Photo |
| Detects QR code from scan | ScannerActivity |
| Converts scanned image into QR hash  | QRCode |
| Generates score, name, and visual representation of QR code | QRCodeDatabase |
| Records geolocation of QR code if user agrees | Location |
| Opens up ScannerLocationActivity if user agrees to record a photo | ScannerLocationActivity |
| Receives a photo from ScannerLocationActivity | QRCodeDatabase |
| Compresses photos 
| Notifies the database to add a QR code to user account |  |

## Photo
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Stores an image | Player |
| Stores player who took the image

## ScannerLocationActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows user to take photos | Photo |
| Returns taken photo to ScannerController | ScannerController

# NavigationBar

## NavigationBarFragment
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays Scan QR, My Profile, QR Finder, & Social as clickable options |

## NavigationBarController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows changing the current activity to one of the Scan QR, My Profile, QR Finder, or Social screens | ScannerActivity |
| | ProfileActivity |
| | MapActivity |
| | LeaderboardActivity |