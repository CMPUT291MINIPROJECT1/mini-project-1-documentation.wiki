# DESIGN DOCUMENT
## MINI PROJECT 1 Team
<p>Ian Gauk</p>
<p>Yuxi Chen</p>
<p>Luke Wismer</p>

## General overview
 
The general overview of the system gives a high-level introduction and may include a diagram showing the flow of data between different components; this can be useful for both users and developers of your application.

This is still to be determined, but the general idea thus far is to create different classes that represent the screens of the application and have their own API to interact with the database however they might need to. Data is meant to flow from screen to screen, so one screen may provide the information that another screen requires.

The challenge so far has been to find a design where the screens do not need to know what the next screen is, the best would be some type of controller class that controls the flow of data throughout the application, but then how do we know when a screen is done what it needs to do? How we have it now makes it so that we cannot have circular loops between components. What we could have instead is potentially a single class that acts as an interface to going to the screens that just instantiates the classes... imma try that rn actually.
 
## Detailed design
 
The detailed design of your software should describe the responsibility and interface of each primary function or class (not secondary utility functions/classes) and the structure and relationships among them. Depending on the programming language being used, you may have methods, functions, or classes.

### Login screen
This class is meant to represent the login screen. Creating an instance of this class display the login options.

#### Login API
This class is the API to communicate with our database for the login screen, it provides methods to verify logins and create users.

### User screen
This class is meant to represent the primary user screen. Creating an instance of this class displays the options available to a user such as creating and ending a session and  

### MenuHelper
This class is meant to help us create menus for our application; this includes obtaining input from our users and error handling.

#### Methods
```
# Creates a selectable menu from a dictionary of possible options and method references
makeMenu(dict)
```

### SQLHelper
This class is meant to help us display the results of our SQL queries in a readable fashion to the user. Generally methods in this class will receive a cursor that is already pointing to an executed function and then output the prettier row results to the standard output.

#### Methods
```
# Receives a cursor and outputs the rows from any cursor output in a pretty way
sqlPrintAll(cursor)
```
```
# Takes in a cursor and breaks the output into pages (? we will have to see if this works) and displays the requested page
# in a pretty way
sqlPrintPaginated(cursor, page_max, page)
```

Using the menu util class to provide some type of pagination, allow the user to swap between pages
Song and playlist search, and Artist search

## Testing Strategy
 
The testing strategy discusses your general strategy for testing, with the scenarios being tested, the coverage of your test cases and (if applicable) some statistics on the number of bugs found and the nature of those bugs.

## Group Work Strategy

The group work strategy must list the breakdown of the work items among partners, both the time spent (an estimate) and the progress made by each partner, and your method of coordination to keep the project on track.

### Method of coordination
We used discord primarily to communicate what group members were doing and what was left to be done as well as our documentation page.

### Ian
Time spent (approximate): 5h
* Finalized the menu helper class `create_menu`
* Created the login screen
* Started on the session screen and implemented start and end session
* Worked on documentation


