# Selection Bar Component
This component is used in almost every view with a board and is used to select pieces, options and confirmations when acting with a plain board or puzzle board. This uses an onPush change detection strategy to only update when it's 'input' properties change, when they do the 'ngChanges' function is called to update different booleans.  

## Component
### Properties
* @Input partList - The list of pieces that can be used for a user in a puzzle
* @Input heldPart - Which piece is currently being held by the user
* @Input isPuzzleBoard - A simple check if different elements should be displayed to the user
* @Input boardState - What state the puzzleBoard is currently
* @Input inPlay - If a marble is currently falling down the board
* @Output clickHolding - The output property for which piece has been clicked by the user
* @Output stepBoard - The output event for when someone wants to step forward in the playback
* @Output triggerPlay - The output event for playing or pausing the board
* @Output reset - The output event for when the user wants to reset the board
* @Output confStartingPieces - The output event for when the user wishes to confirm the starting set up for the puzzle
* @Output displayAnswer - The output event for show solution button for the puzzle
* @Output clearMarbles - The output event for when the user wished to clear the collected marbles
* @Output exampleEmitter - The output event to choice which example to place onto the board
* @Output goBack - The output event when a user goes back a stage when creating a puzzle
* notStarting - boolean that indicates if the puzzle is starting
* isPlaying - boolean indicating if the puzzle board is getting played

### clicked
The function to emit which piece was clicked

### delete
The function that uses the click function to delete a piece

### isSelected
A simple boolean function to check if the piece is currently being held, used in an ngClass

### hasAmount
A check to see if the pieces should display the number available, only used for puzzle board

### getNotStarting
A simple boolean check function 

### getInfo
Uses a switch statement to get the tooltip information for the pieces to be displayed to the user

### getPic
Uses a service to get the image of a piece

### getIsPlaying
A simple boolean function to check the board state

### getDiff
A private function used to return the difficulty rating of a piece used in sorting

### sortByDiff 
Sorts the pieces displayed to the user by the difficulty rating

## Template
This template uses an ngFor to get the list of pieces to display to the user, sorting the key by using the sortByDiff function, each button displayed can call the clicked function and displayed the tooltip for the piece.

The next section includes the various options available to the user based on if it's a plain board, puzzle board or a puzzle being created. Including the playback options and the confirmation buttons needed to make a puzzle.

The last section is used in the plain board page where users can select different examples to display on the board

