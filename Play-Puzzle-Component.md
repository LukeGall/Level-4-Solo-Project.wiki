# Play Puzzle Component
This component is used to play a puzzle given it from either the original puzzles page or the online puzzles page.

## Component 
### Properties
@Input puzzle - The Puzzle object given, it will get the information about the puzzle plus the board itself from the puzzle.
@Output home - An EventEmitter to go back to the page with the list of puzzles

### hasUserName
A simple function to check if the puzzle given has a username to display

### Other functions
All other functions for this component call functions through the Puzzle or PuzzleBoard object

## Template
The play puzzle component contains a selection bar used to place the pieces onto the board. Next to the selection bar it contains the board side where it contains a material card component used to give the information about the puzzle, including the name, description, difficulty, expected output and if the user wins the puzzle. 
Below the prompt for the user it lists the marbles available using the dispensers but without the buttons to increase or decrease the count. The board is then shown, with any pieces that are locked having a darker grey background than the slots which can have pieces placed. The triggers are then below the board giving the user the option to start the marble down the screen, plus the speed slider