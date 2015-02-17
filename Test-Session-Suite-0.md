### Test Session Suite 0

**Product Name**: PokéScraper

**Team Members**: T.J. Agne, Micah Alconcel, Robert Morgan

### Setup Information

1. Visit the GitHub repository located [here](https://github.com/agne16/CS441).
1. Download the project as a ZIP file using the "Download ZIP" button located on the right side of the page.
1. Extract the contents of the ZIP file to any easily accessible location on your computer.
1. You will now have a folder named "CS441-master" on some location in your computer which will now be referred to as the "project folder" for the remainder of the test suite.

### Tests

**Test Case Number**: P2-0-00

**Author**: T.J. Agne

**Name**: "Loading images from API"

**Purpose**: Confirm that JavaScript can successfully request an image from the API and load it to an HTML webpage.

**Precondition**: Computer is turned on and has access to a network connection. Google Chrome is installed on the computer.  

**Steps**: 

1. In the project folder, navigate to PokeScraperWeb
1. Use Google Chrome to load calendar.html



**Postcondition**: 

Browser will have a display similar to the image below. The date and time will instead be that of your computer's date and time when calendar.html was loaded. The Pokemon images loaded correspond to the Pokemon position in the Pokedex based on the respective increment of time.

![](http://i.imgur.com/5zGMW4Q.png)


----
**Test Case Number**: P2-0-01

**Author**: T.J. Agne

**Name**: "Calculate and display Body Mass Index (BMI)"

**Purpose**: Confirm that JavaScript can successfully obtain height and weight of a Pokemon, convert to correct units in order to calculate and add BMI to HTML.

**Precondition**: Computer is turned on and has access to a network connection. Google Chrome is installed on the computer.  

**Steps**: 

1. In the project folder, navigate to PokeScraperWeb
1. Use Google Chrome to load bmi.html
1. Follow the series of prompts that appear (three of them). The default inputs (1, 9, 6) are adequate for the purposes of the test. _Do note that inputting a larger range (inputs one and two) will require more time to load everything._

**Postcondition**: 

Browser will have a display similar to the image below. A table will be made using the range Pokemon IDs from the Pokedex. A Pokemon's image, ID, name, description, height, weight, and BMI will be shown on the table.  A refresh button is also added if you would like to see the prompts again.

_It should also be noted that server information is incomplete for Pokemon 650 above. The webpage does not crash, but calculations return NaN._

![](http://i.imgur.com/Sm76bdH.png)

----
**Test Case Number**: P2-0-02

**Author**: T.J. Agne

**Name**: "Gather and do calculations on Pokemon's Base Stats"

**Purpose**: Confirm that JavaScript can successfully obtain base stats in order to calculate combat value and display on HTML.

**Precondition**: Computer is turned on and has access to a network connection. Google Chrome is installed on the computer.  

**Steps**: 

1. In the project folder, navigate to PokeScraperWeb
1. Use Google Chrome to load stats.html
1. Follow the series of prompts that appear (two of them). The default inputs (1 and 9) are adequate for the purposes of the test. _Do note that inputting a larger range (inputs one and two) will require more time to load everything._

**Postcondition**: 

Browser will have a display similar to the image below. A table will be made using the range Pokemon IDs from the Pokedex. A Pokemon's image, ID, name, base stats, and BMI will be shown on the table.  A refresh button is also added if you would like to see the prompts again.

_It should also be noted that server information is incomplete for Pokemon 650 above. The webpage does not crash, but BMI calculations return NaN._

![](http://i.imgur.com/Tx1Q6IQ.png)