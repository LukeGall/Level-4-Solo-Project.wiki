# Make Puzzle Service
This service is used to create and run puzzles, most importantly uploading puzzles and downloading them. For the converter functions, the top level Object assign call will make the object a puzzle and will match all it's children to it's properties. However all properties get assigned the base JS object class so don't preserve type information so this must be converted recursively. 

## Service class
### Properties
* puzzleBoard - The puzzleBoard that is getting updated by the user
* curPuzzle - The current puzzle getting edited that will get uploaded

### getPuzzles
Takes a string for the firebase path and returns an Observable array of puzzles from the external server that will then be displayed in the puzzle list component

### toPuzzle
The top level function that will convert a downloaded puzzle from it's base JSON format into the objects required to make use of their properties and methods

### convertMarArray
Assigning each marble in the array given to a new Marble object so it's type information can be used

### convertSlots
This function will take a 2d array of slots and convert each slot into it's correct type so that type information can be preserved. Even though the passed parameter is a Slot object it doesn't contain the required info and needs to be converted via Object.assign

### convertPiece
A function that uses a switch statement to turn a BoardPiece into it's correct type, so that the icons and functions can be preserved. It also updated the piece with it's new image links which are stored incorrectly on the server but would take a long time to individually edit

### convertPuzzleBoard
The top level PuzzleBoard converted that goes through all it's properties and calls the individual convert functions on them. It also resets the speed of the puzzle and the inPlayMarble in case this data was uploaded to the server. The board pieces needed converted back to the JS Map object, as JSON stringify can't convert maps so the property is uploaded as an array

### confirmForm
Sets the puzzle title, description and difficulty to the values in the form and turns the piece objects into arrays before uploading to the server

### form
The form has 3 fields which are all required to be entered by the user. The difficulty also uses a validator to ensure no values outwith the correct range are enter for the difficulty

###