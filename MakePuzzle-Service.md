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

### convertPuzzleBoard
The top level PuzzleBoard converted that goes through all it's properties and copies them to the new puzzle board object. It uses the external parseSlotString function to turn the string representation of the starting slots into the correct slots for the puzzle to be played. All other properties are copied using object assign.

### confirmForm
Sets the puzzle title, description and difficulty to the values in the form and turns the piece objects into arrays before uploading to the server

### form
The form has 3 fields which are all required to be entered by the user. The difficulty also uses a validator to ensure no values outwith the correct range are enter for the difficulty
