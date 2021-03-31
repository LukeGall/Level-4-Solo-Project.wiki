# Make Puzzle Component
This component page is used to allow a user to create a new online puzzle that can be uploaded to an external firebase server

## Component
### Properties
* @Input puzzleBoard - A puzzleBoard can be given to the component for testing purposes but also for a possible extension to the app where puzzles made by users can be edited so an existing puzzle could possibly be passed to this component. If not passed then the constructor will create a new puzzleBoard for this property.

### confirmBoard
This function uses the external `puzzleService` to set the board and then confirm this board.

### onSubmit
This function is used for the form at the end of the make puzzle page to confirm the form held in the puzzle service then resetting the board and changing the view to the home page.

### Other functions
All the other functions in this component access the function with the same name as it in the puzzleBoard class.

## Template
This template is only displayed to the user if they are authenticated, this is because the puzzle will need the user name of before it can submit this puzzle. The user name is currently only displayed as an attribute for the puzzle but can be extended later to allow different puzzles to be rated and then edited / deleted by the users that created them. So keeping the author details will allow any puzzles made now to still be used if this extension is created. 

If the puzzle is still in the creation stage (so not in the Done phase) then it will use a selectionBar component to display all the buttons needed to place the various pieces onto the board. The next section will be used to display the board and any parts it needed, it uses a material grid list to display the 2 dispensers, one for the blue marbles and one for the red marbles. Above these dispensers it uses the prompt card to display information useful for the user while creating the puzzle, giving them pointers and a direction to go in. It then displays the puzzle board using the Board component. At the bottom of this board side it will display the flippers and speed slider.

Once the puzzle board has been be made and moves onto the confirmation stage, the template will update and display a form group that uses the form found in the puzzleService class. It asks the user to input a title, difficulty and description for the puzzle before giving them a submission button to upload the puzzle.

Users can go to the previous stage during a puzzle by clicking a button at the bottom of the selection bar.