### Test Session Suite 0

**Product Name**: PokéScraper

**Team Members**: T.J. Agne, Micah Alconcel, Robert Morgan

### Setup Information

1. Visit the GitHub repository located [here](https://github.com/agne16/CS441).
1. Download the project as a ZIP file using the "Download ZIP" button located on the right side of the page.
1. Extract the contents of the ZIP file to any easily accessible location on your computer.
1. You will now have a folder named "CS441-master" on some location in your computer which will now be referred to as the "project folder" for the remainder of the test suite.

### Tests

**Test Case Number:** P2-1-00

**Author:** Micah Alconcel

**Name:** "Loading images from API"

**Purpose:** Confirm that JavaScript can successfully obtain the Pokemon's primary and (if applicable) secondary type, and display it in an HTML webpage. Also to confirm that JavaScript can output the `<a>` tag to HTML correctly.

**Precondition:** Computer is turned on and has access to a network connection. Google Chrome is installed on the computer.

**Steps:**

1. In the project folder, navigate to PokeScraperWeb
1. Use Google Chrome to load stats.html
1. Look at the column labelled "types" for a few seconds. The page should look something like the image below, with different Pokemon appearing based on what indexes were entered at the prompt upon opening the page.
![huehuehue](http://i574.photobucket.com/albums/ss181/Hugh_Jepenis/table.png)
1. Click on one of the Pokemon images.


**Postcondition:**
The Bulbapedia article for the Pokemon clicked will open in a new tab. Affirm that the article is indeed for the Pokemon you clicked. Clicking Charmander, for example, should bring you to the article for <a href="http://bulbapedia.bulbagarden.net/wiki/Charmander_(Pok%C3%A9mon)">Charmander.</a>
![](http://i574.photobucket.com/albums/ss181/Hugh_Jepenis/charmanderchar.png)