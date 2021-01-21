# Home Page Component
## Template
This page is used as an initial page for the user to see when the open the web app. It used a grid list to display three paragraphs giving details on the purpose of the app, the tutorial page and what the Turing Tumble board game is all about.

It then uses another grid list to display the 4 example boards that can selected in the plain-board page. These boards are displayed to give examples of what a fairly complicated Turing Tumble board may look like and they all link to the plain-board page.

# Tutorial Page Component
## Component
### Properties 
It first exports a tableData object used in the material ui table component. It contains the name, imgLink, description and isLike fields for this table.

* ITEM_DATA - This array of tableData objects contains instances of rows for the table that will be displayed, it is used for each of the different pieces that can placed on the board.
* OPTION_DATA - This array is just of any type just to give a place to place 2 strings for the name and description for a table giving data for the different button options.
* dataSource - The data source using the ITEM_DATA for the table of components
* optionData - The data source for the table using the table of option buttons
* displayColumns - The columns names used for the table of components
* exampleMarbles - A property of example marbles used to display what collected marbles are like
* examplePuzzle - An example puzzle used to display the puzzle component

## Template
The tutorial page used a material tab group (https://material.angular.io/components/tabs/overview) to give three separate tabs one for General Instructions, Component information and Puzzles. The first tab, General Instructions, gives basic details on how to work and use the application, while showing what collected marbles looks like, giving a table to options and how they work, a plain board to show how they look, and a look at the slot and component slot parts.

The second tab gives information on all the different pieces that can be placed onto the board. This uses a table to give information on what the pieces are called, a description of how they work, what they look like and what metaphor is used to connect this piece to a piece in a physical computer. 

The last tab gives information on how to play and create puzzles. It gives an example of what a puzzle selection looks like while listing the steps needed for a user to create their own puzzle.
