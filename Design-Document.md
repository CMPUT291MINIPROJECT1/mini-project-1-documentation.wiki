# DESIGN DOCUMENT
## MINI PROJECT 1 Team
<p>Ian Gauk</p>
<p>Yuxi Chen</p>
<p>Luke Wismer</p>

## General Overview
 
The general overview of the system gives a high-level introduction and may include a diagram showing the flow of data between different components; this can be useful for both users and developers of your application.

The application is broken down into classes that represent the application's screens. These screens have an API to interact with the database however they might need to. Data flow from screen to screen through the help of a controller class, which defines what is needed for these swaps. We also have a config file that holds global variables and a single cursor instance used throughout the application.
 
## Detailed design
 
The detailed design of your software should describe the responsibility and interface of each primary function or class (not secondary utility functions/classes) and the structure and relationships among them. Depending on the programming language being used, you may have methods, functions, or classes.

### Login screen
This class is meant to represent the login screen. Creating an instance of this class display the login options. It interacts primarily with the `LoginAPI`.

#### Login API
This class is the API to communicate with our database for the login screen, it provides methods to verify logins and create users.

### User screen
This class is meant to represent the primary user screen. Creating an instance of this class displays the options available to a user such as creating and ending a session and searching for songs or artists by keywords. This class interacts primarily with the `UserApi`, it keeps track of the current user id and session.

#### User API
This class is the API used to communicate with our database from the user screen. It provides methods to create and end sessions and search for songs.

### Songs
This class is meant to represent the choices one can make when they have selected a song. It allows users to listen to songs, add songs to playlists and get more information about them. It collaborates directly with the `SongAPI` and keeps track of the current user id, song and session number.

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
 
The testing strategy discusses your general strategy for testing, with the scenarios being tested, the coverage of your test cases and (if applicable) some statistics on the number of bugs found and the nature of those bugs.

We created some unit tests to verify the code in isolation using pythons `unittest` library and `mock` libraries to test specific functionality. Further testing was done manually by consistently using the application in all of its iterations and poking for errors against the specifications on the project page.

### Some bugs found through unit testing and user testing
* Infinite loops in the login screen when the user has no login and when it is impossible to select a correct row number
* Bug selecting a row in a paginated cache (invalid row when the row was within the range)
* Bug where rows would not print with correct spacing (overflow when printing using the `SqlHelper` methods)
* Users were able to enter blank keywords or no keywords

## Group Work Strategy

The group work strategy must list the breakdown of the work items among partners, both the time spent (an estimate) and the progress made by each partner, and your method of coordination to keep the project on track.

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
Time spent (approximate): 12h
* Created artist selection UI and implementation
* Completed queries for artists and songs based on keywords
* Maintained program flow from selecting artists all the way through to playing a song
* Provided comments and documentation to public methods 
* Performed code quality checks and frequently documented new issues in the repository to optimize code quality


