# DESIGN DOCUMENT
## MINI PROJECT 1 Team
* Ian Gauk
* Yuxi Chen
* Luke Wismer

## General Overview

The application is broken down into classes that represent the application's screens. These screens have an API to interact with the database however they might need to. Data flow from screen to screen through the help of a controller class, which defines what is needed for these swaps. We also have a config file that holds global variables and a single cursor instance used throughout the application.
 
## Detailed design

### Welcome Screen

The welcome screen is the first screen of the program, user can choose to login or sign up. If the user chooses to login, the program will check if the user id and password are correct. If the user chooses to sign up, the program will check if the user id is already taken. If the username is not taken, the program will create a new user and add it to the database.

### Welcome Screen API

This class is the API to communicate with our database for the welcome screen, it provides methods to verify logins and create users.

### User screen
This class is meant to represent the primary user screen. Creating an instance of this class displays the options available to a user such as creating and ending a session and searching for songs or artists by keywords. This class interacts primarily with the `UserApi`, it keeps track of the current user id and session.

#### User API
This class is the API used to communicate with our database from the user screen. It provides methods to create and end sessions and search for songs.

### Songs
This class is meant to represent the choices one can make when they have selected a song. It allows users to listen to songs, add songs to playlists and get more information about them. It collaborates directly with the `SongAPI` and keeps track of the current user id, song and session number.

### Artist Screen

The class is meant to represent the artist screen. Creating an instance of this class displays the options available to an artist such as add a song and Find top fans and playlists. This class interacts primarily with the `ArtistApi`, it keeps track of the current user id and session.

#### Artist API

This class is the API used to communicate with our database from the artist screen. It provides methods to add a song and find top fans and playlists.

#### Songs API
This class is the API used to communicate without a database from the songs screen. It provides methods to create playlists, get song information, and more. Interacts with the `UserApi` to create sessions when these do not already exist.

### MenuHelper
This file contains methods that are meant to help us create menus for our application; this includes obtaining input from our users and error handling. It is imported by every single screen class to create standardized menus throughout the application.

#### Methods
```
# Creates a selectable menu from a dictionary of possible options and method references
create_menu(dict)
```

### SQLHelper
This file contains classes and functions meant to help us display the results of our SQL queries in a readable fashion to the user. Generally, methods in this class will receive a cursor that is already pointing to an executed function and then output the prettier row results to the standard output. This file is imported by every single screen in order to cache or print out results in a standardized fashion.

#### Methods
```
# Receives a cursor and outputs the rows from any cursor output in a pretty way
sql_print_all(cursor)
```

#### Classes
```
# Simple query cache that takes a cursor and provides helper methods for printing out results
class QueryCache
```
```
# Paginated query cache that takes a cursor and provides helper methods for printing out paginated results
class PaginatedQueryCache
```

## Testing Strategy
We created some unit tests to verify the code in isolation using pythons `unittest` library and `mock` libraries to test specific functionality. Further testing was done manually by consistently using the application in all of its iterations and poking for errors against the specifications on the project page.

We also use the test database posted on e-class to test our program.

### Some bugs found through unit testing and user testing
* Infinite loops in the login screen when the user has no login and when it is impossible to select a correct row number
* Bug selecting a row in a paginated cache (invalid row when the row was within the range)
* Bug where rows would not print with correct spacing (overflow when printing using the `SqlHelper` methods)
* Users were able to enter blank keywords or no keywords

## Group Work Strategy

### Method of coordination
We used discord primarily to communicate what group members were doing and what was left to be done (plus GitHub issues for issues found along the way) as well as our documentation page.

### Ian
Time spent (approximate): 24h
* Create a menu helper file including `create_menu` method
* Created the login screen
* Implemented base of user screen including starting and ending sessions and searching for songs or playlists by keywords
* Implemented a `ScreenHelper` file that allowed us to traverse between different screens and handle circular dependencies
* Created a SQL helper file and unit tests for this that allows us to standardize printing output of cursor results and caches results for pagination when required using query caches and helper methods
* Created the `Song` screen and API methods to interact with any given song as required
* Created the documentation page and updated it regularly
* Performed smoke tests on the application
* Standardized UI design

### Luke
Time spent (approximate): 13h
* Created artist selection UI and implementation
* Completed queries for artists and songs based on keywords
* Maintained program flow from selecting artists all the way through to playing a song
* Provided comments and documentation to public methods 
* Performed code quality checks and frequently documented new issues in the repository to optimize code quality
* Tested the API functions with test data


### Yuxi

Time spent (approximate): 24h

* Implement the initial setup of the database
* Created the welcome screen with the function of login and sign up
* Created the welcome screen API
* Created the artist screen with the function of add a song and find top fans and playlists
* Created the artist screen API
* Introduced the config file to store global variables and the cursor instance
* Optimized the code and fixed some bugs
* Tested the program with the test database
* Tested the UI

