# Puzzle List Component
## Component
### Properties
* puzzles - A list of puzzles to display
* puzzleId - The id of the puzzle to play
* puzzlePage - The current page of puzzles to display
* fullPuzzles - The entire list of puzzles to display
* pageSize - The amount of puzzles to be displayed on each page
* curIndex - The current page index
* fullDiffList - The full list of difficulties that can be displayed 
* difficultyList - The list of difficulties that are currently displayed on the page
* frmControl - The FormControl used to filter the puzzles based on the difficulties 
* separatorKeysCodes - The codes used to input difficulty into the filter
* @Input path - The path of puzzles that should be accessed using the puzzle service
* @ViewChild matAutocomplete - The ViewCHild used to view the auto complete in the template
* @ViewChild diffInput - The element reference for the HTML element related to the difficulty input

### ngOnInit 
This lifecycle hook calls the following function when this component is initialised. This function uses the puzzleService to get an Observable object using the given path to access the external firebase server. After subscribing to this observable object it shall set the list of puzzles to the puzzle created after using the toPuzzle function which creates a puzzle object from a JSON string representation. The fullPuzzle list is then cloned from this list and the puzzlePage is creaetd from a slice of this full page.

### pageSizeChange
The function that updates how many puzzles should be displayed in every page

### setPuzzleTo
This function sets the puzzleId to the number given plus the pageSize times the curIndex to ensure that the puzzleId is correct for the fullPuzzlelist

### checkPuzzleId
A simple function to check that the puzzle id isn't undefined 

### goHome
Sets the puzzleId to null to update the template to display the puzzle list again 

### changePage
Sets the currentIndex to the one given, works out the changeAmount based on this index to work out the new slice needed for the puzzlePage list

### changeDif
This function is used change the difficulty's that will be displayed onto the screen for the user. It first sorts the list in numerical order, sets the list of puzzles to empty and goes through the full list of puzzles and adds every puzzle that matches the filter of difficulty list. It will then reset the current index.

### resetDiff
This function is used when the difficulty list has all difficulty in place or none of them. It sets the puzzle list to the clone of the full puzzle list and goes back to the first page.

### remove
This function takes the difficulty to remove from the clicked difficulty from the list, if the list is available and the difficulty list isn't zero it will call changeDif. If it is zero it will reset the list of puzzles.

### addDiff
This function will take a MatChipInputEvent, the value of this chip will be extracted and then will check if that the difficulty added is valid and if so will push this value if it isn't already on the difficulty list. It will then reset the input value for the filter list and reset the form control so that the form doesn't still contain the difficulty just inputted. 

### addAutoCmpt
This function is used when a user selects one of the auto complete options. It gets the value from the auto complete and adds it to the list if it is not already in the list

## Template
This page uses a loading spinner at the top of the page until the puzzle list if filled by the puzzleService call to get the puzzles from the backend server. After getting the list of the puzzles it will check if the puzzleId is null if so it shows the lists of puzzles using an ngFor to loop through the puzzles on the current page and display them using the puzzle card component. 

The page has a difficulty filter at the top which uses a material chip list which allows users to add difficult inputs following the material UI convention, the input form is given the autoComplete details and will return the value inputted by the user to the addDiff function. Every value in the difficulty list is displayed in the material chip list and can be removed by using by clicking on the 'x' next to it's value.

It has a form input at the top of the page where users can update the number of puzzles they want displayed per page. Only edited on 'Enter' press

The page contains a paginator as the footer using a Material paginator component to select the page the user wishes to access.

If the puzzleId isn't null it will display this puzzle using the play puzzle component.

    