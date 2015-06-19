# Proces Book
## Minor Programmeren - Final Project

### Week 22

Week 22 mainly consisted out of researching and scraping to prepare my dataset, initially consisting of 71 genres. During the week, i brought the final number of genres down to a number of 50. Besides preparing my dataset, i did also test working with the Echo Nest API to retrieve artist specific information like related artists, popularity/familiarity, year of origin etc. 

### Week 23

_Monday 1/6_

I mainly kept working on my dataset. Each sub-genre is now categorized in:
* Genre name
* Year of origin
* Related genres

_Tuesday 2/6_

Today i started working with D3 to create my first prototype making use of the Bubble Chart lay out. Next to this, i figured out how to pass arguments via the browser's URL to give any chosen sub-genre as an argument to the next page in order to look up artists for this genre. 

_Wednesday 3/6_

Finished my Bubble Chart prototype. Although the first (working) prototype looks nice, i have come across a major problem. When initializing the bubble chart, all bubbles (in my case, the sub-genres) are drawn on the SVG element in order of the dataset. This means that it's not possible (it might be although not very convenient to try) to give specific screen coordinates to a bubble. 

_Thursday_ 4/6

Due to another course i'm following, i didn't get the chance to make any progress this day. 

_Friday 5/6_

My day started with making the decision to leave the bubble chart and start using a force directed layout. In order to do his, i had to rebuild my dataset, linking every sub-genre to another (source:target). This took my a few hours but i finished my first design in the afternoon. This design places the sub-genres as a (sort of) graph which shows connected sub-genres. 

_Saturday 6/6_

Today i started finetuning some things to make my visualization structured and clear:
* Adding curved lines (links) between the nodes for aesthetic purposes.
* Adding colors to the nodes which will get a function later on (grouping together specific genres).
* When hovering over a node, the radius of the node grows.
* When selecting a specific node, nodes that aren't connected change in opacity.

After finishing these aspect, i started to continu the specific artists page (for a given genre) by incorporating the API results with real information on the screen. When selecting a given genre, an API request is made and gives back 30 (top) artists for this genre. Although the results look promising, it still needs some tweaking to filter out irrelevant artists and so. When selecting a specific artist, another API request is made and returns the following:
* Familiarity
* Hotness (based upon ratings from different sites)
* Years active

I've started with this return info which i can extend later on. 

_Sunday 7/6_

Today i finished a working prototype of the artists page. First, it gives 30 top artists for a given genre and places these artists on the screen with nodes and text. When selecting one of these artists, 29 new artists (nodes) with text will appear on the screen and the selected artist (for which the API looks for similar artists) is placed on top with bold text and a larger corresponding node (the artists are shown beneath each other). 

I've also started sorting and thinking about a mapping for the genres i chose as sub-genres to the genres available in the Echo Nest API. As an example, i have identified "Tech House" as 1 genre. The Echo Nest however makes, for an example, a differentiation between "Tech House", "Deep Tech House", "Funky Tech House" etc. This is important for the correctness of artists for a given genre when an API request is done. 

### Week 24 

_Monday 8/6_

* Implemented scaling of artists based upon familiarity (x axis) and popularity (y axis). Each request gives back 30 artists.
* Finished mapping: i wrote a function that returns specific search terms, depending on the genre. Still needs some fine tuning to prevent wrong artists showing up given a specific genre. 
* Implemented D3 range/domain scaling variables in stead of the function i wrote to minimize my code.


_Tuesday 9/6_

* Cleaned up and structured my code. 
* Implemented a new function to extract a query string from URL. The function i wrote myself kept giving errors. I now implemented a function retrieved from: http://stackoverflow.com/questions/901115/how-can-i-get-query-string-values-in-javascript
* Cleaned up github repository.

_Wednesday 10/6_

* Added functionality in genres page. When hovering over a genre, the name of the genres shows as a (sort of) tooltip.
* Added x and y axis in genres page (for year of origin (x) and intensity coefficient (y). 
* Did some research in embedding the deezer music player on artists page.

_Thursday 11/6_

* Added x and y axis in artists page (for popularity (x) and familiarity (y). 
* Added coloring function to artists page in which each artist gets a different color.
* Added functionality when hovering over a page, the artist name shows as a (sort of) tooltip. 
* Code review done with Onno.

_Friday 12/6_ 

* Added functionality to artists page: when clicking an artist, the name of the artist and a link to the Last FM artist page is added to the page (when simultaneously loading related artists for the selected artist). 
* Added scaling functionality to artists page: Both familiarity and popularity can range between 0 and 1. However, when searching for related artists, the spread between the lowest and highest coefficients sometimes is very little. Because of this, if added a scaling property which transforms the lower and upper bounds of the x and y scales, depending on the minimum and maximum values for both familiarity and popularity coefficients. 

### Week 25

_Monday 15/6_ 

* Wrote code to retrieve additional artist information (Deezer artist ID and a linkt to a picture of artist). 
* Embedded the deezer music player on artist page which looks for random songs from artist with deezer artist ID as input value. The player is updated when selecting a new artist. 
* Tried some things for solving an error in my code. Saving the deezer artist ID in a local variable gave errors sometimes. Looking into this problem tomorrow. 
* Fixed issue above. Added a functionality which checks if an object is undefined or not.

_Tuesday 16/6_

* Build a navigation bar with bootstrap theme.
* Changed lay out for all pages an added some text where needed.  

_Wednesday 17/6_

* Code review with Onno. 
* Tried some things with lay out. 

_Thursday 18/6_

* Finished basic lay out with all functionalities.

_Friday 19/6_

* Finished lay out with first "story telling" texts.

### References 
* _Techno Rebels: The Renegades of Electronic Funk_ - Dan Sicko, ISBN-13: 978-0814334386 
* _Last Night a DJ Saved My Life_ - Bill Brewster & Frank Broughton, ISBN 13: 9780802136886
* _http://techno.org/electronic-music-guide/_
* _http://en.wikipedia.org/wiki/List_of_electronic_music_genres_
* _http://en.wikipedia.org/wiki/Techno_
* _http://dragoneer.aisites.com/subgenres.html_
* _http://housemusicevolution.weebly.com/styles.html_
* _Echo Nest API_ - list of all documented music genres, retrieved by API request
* _D3.js_