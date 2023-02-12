# Player

## PlayerDatabase
| Responsibilities          | Collaborators |
| ------------------------- | ------------- |
| Connects to the player Firebase collection database | Player |
| Creates new player data in the database |
| Retrieve player data from the database |
| Updates player data in the database |
| Deletes player data in the database |

## Player
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Has a device ID and username |
| Has contact information |

## PlayerProfileActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays the amount of QR codes the profile's player has scanned and their ranking from PlayerProfileController | NavigationBarFragment |
| Displays the amount of points the profile's player has and their ranking from PlayerProfileController | PlayerEditAccountActivity
| Displays the worth top QR code the profile's player and it's ranking from PlayerProfileController| QRCodeActivity
| Displays all QR codes the player has scanned and allows them to switch to QRCodeActivity | PlayerProfileController
| Contains the NavigationBarFragment to allow swapping to other activities |
| Allow user to switch to PlayerEditAccountActivity | 

## PlayerProfileController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Retrieves player information from the PlayerDatabase to be shown on the PlayerProfileActivity | PlayerDatabase |
| Retrieves the total points/codes scanned/top code the player has obtained from the QRDatabase to be displayed to the PlayerProfileActivity | QRDatabase
| | PlayerProfileActivity

## PlayerEditAccountActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Placeholder | Placeholder |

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

## QRDatabase
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Connects to the QR Firebase collection database | QRCode |
| Creates a new QR code in the database | Player |
| Retrieve a QR code from the database |
| Retrieve QR codes around a location from the database |
| Retrieve QR codes a player has scanned |
| Updates a QR code in the database |
| Deletes a QR code from the database |

## QRCode
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Stores location of QR code | Location |
| Stores photo of QR code | Photo |
| Stores the hash value of the QR code | Comment |
| Stores the name of the QR code | Player |
| Stores the visual representation of the QR code |  |
| Stores the score of the QR code |  |
| Stores comment on QR code |  |
| Store player that scanned this code |  |

## Location
| Responsibilities | Collaborators |
| ------------- | ------------- |
| TODO |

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
| Displays top players of the ranking | PlayerSearchFragment |
| Display estimate of user’s rank in each ranking | NavigationBarFragment |
| Contains the PlayerSearchFragment to switch to searching for players |
| Contains the NavigationBarFragment to allow swapping to other activities |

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
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Stores image of QR code location | Location |

## CameraActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows user to take photos | Photo |
| | CameraController |

## CameraController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Saves images taken by CameraActivity into a Photo | Photo |
| Sends the photo to ScannerController to store in a QRCode object | ScannerController |

# Comment

## Comment
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Stores string comment of a player  | Player |

# Map

## Location
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Stores geolocation coordinates  |  |

## MapActivity
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Displays local map based on user location | MapController |
| Displays pins of nearby QR codes |  |

## QRSearchActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allow user to search for nearby QR codes | MapController |
| Displays nearby QR codes |  |

## MapController
| Responsibilities | Collaborators |
| ------------------------- | ------------- |
| Gets user’s current location | Location |
| Gets local map from current location | QRCodeDatabase |
| Gets QR codes in local area | |
| Sends local map to MapActivity for display |  |
| Sends location of nearby QR codes to MapActivity for display |  |

# Scanner

## ScannerActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows user to scan surroundings for a QR code | ScannerController |
| Displays result upon successful scan | QRCodeActivity |
| Allows user to choose whether to upload a location photo | NavigationBarFragment |
| Allows user to choose whether to record location |  |
| Contains the NavigationBarFragment to allow swapping to other activities | 

## ScannerController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Detects QR code from scan | ScannerActivity |
| Converts scanned image into QR hash  | QRCode |
| Generates score, name, and visual representation of QR code | QRDatabase |
| Records geolocation of QR code if user agrees | Location |
| Opens up CameraActivity if user agrees to record a photo | CameraActivity |
| Receives a photo from CameraActivity | QRCodeListController |
| Stores the QR code information in a QRCode object |  |
| Notifies the database to add a QR code to user account |  |
| Notifies QRCodeListController to update the list of QR codes that the user has scanned |  |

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