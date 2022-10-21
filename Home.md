# DESIGN DOCUMENT
## MINI PROJECT 1
Ian Gauk
Yuxi Chen
Luke Wismer

## General overview
 
The general overview of the system gives a high-level introduction and may include a diagram showing the flow of data between different components; this can be useful for both users and developers of your application.
 
## Detailed design
 
The detailed design of your software should describe the responsibility and interface of each primary function or class (not secondary utility functions/classes) and the structure and relationships among them. Depending on the programming language being used, you may have methods, functions, or classes.

### MenuHelper
This class is meant to help us create menus for our application; this includes obtaining input from our users and error handling.

#### Methods
`makeMenu(dict)`
`makeSongInformationMenu( ... ?)`

Method that takes dict of text to display and a function to call
KEY 1
KEY 2
…
KEY N

Waits for input and calls the function associated with the key, if wrong input is provided then display an error message and wait for input more

Make a song information menu which displays song information
Should receive already formatted artists who perform on it, playlists that it is in
names of artists who perform on it, its id, duration and names of playlists it is in HTF will we display this?)

### SQLHelper
This class is meant to help us display the results of our SQL queries in a readable fashion to the user. Generally methods in this class will receive a cursor that is already pointing to an executed function and then output the prettier row results to the standard output.

#### Methods
`sqlPrintAll(cursor)`
`sqlPrintPaginated(cursor)`

With a method that takes in a cursor and outputs the rows from the query in a pretty way
For column headers loop through C.description[i][0]
With a method that takes in a cursor and outputs the rows from the query 5 at a time
Using the menu util class to provide some type of pagination, allow the user to swap between pages
Song and playlist search, and Artist search
1ST solution attempt for search playlists and songs (ALSO WOULD WORK FOR ARTISTS)
* Create a view for the query on playlists and songs
  * One query per keyword entered, using the LIKE operator
  * Join all these together
  * Group by the song name or playlist name
  * Then count the number of songId or playlistId
  * Then finally group the number 

[Stak overflow link, order by number of matches](https://stackoverflow.com/questions/4410521/sql-multiple-words-search-ordered-by-number-of-matches)


## Testing Strategy
 
The testing strategy discusses your general strategy for testing, with the scenarios being tested, the coverage of your test cases and (if applicable) some statistics on the number of bugs found and the nature of those bugs.

## Group Work Strategy

The group work strategy must list the breakdown of the work items among partners, both the time spent (an estimate) and the progress made by each partner, and your method of coordination to keep the project on track. The design document should also include documentation of any decision you have made which is not in the project specification or any coding you have done beyond or different from what is required.


