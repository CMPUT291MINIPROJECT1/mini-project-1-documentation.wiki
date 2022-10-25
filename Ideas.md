1ST solution attempt for search playlists and songs (ALSO WOULD WORK FOR ARTISTS)
* Create a view for the query on playlists and songs
  * One query per keyword entered, using the LIKE operator
  * Join all these together
  * Group by the song name or playlist name
  * Then count the number of songId or playlistId
  * Then finally group the number 

[Stack overflow link, order by number of matches](https://stackoverflow.com/questions/4410521/sql-multiple-words-search-ordered-by-number-of-matches)