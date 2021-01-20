# Plain Board Component
This component acts as the plain-board page and will display a plain Turing Tumble board that the user can use to simulate the a physical Turing Tumble board, it also includes some examples to show the power of the Turing Tumble board.

## Component
### Properties
* board - The board property which stores the board object required to hold the data of the Turing Tumble board
* uploadedBoard - A File property used to hold the possible board that the user can upload.

### setExample
Uses the board class method to change the slots of the board to the slots held in the example board

### saveBoard
Creates a new Blob object which will store a JSON representation of the slots of the board in a plain text format. It then uses saveAs to save this Blob as 'TuringTumbleBoard.txt' on the users system.

### uploadBoard
This function will take the fileList given by the user from a prompt on the template. It will grab the first file from the list and ensure that it is a 'txt' file. If it then it will use a FileReader to get the text data from this file and then uses JSON parse to turn this string representation to get the list of slots, it will then use the convertSlots function to make sure that all the slots are converted back into their type representation so the class functions are correct. This is all in a try catch block to ensure that no incorrect files are uploaded.

### Other functions
The rest of the functions use the board objects named equivalent, for example decreaseMarble uses board.decreaseMarble.

## Template
The output of this page has two main sections, the 'selection bar' and the 'board side'. In the selection bar div tag it uses a selectionBar component to give the user the ability to pick and place pieces onto the board, as well as select the examples that can be used for this board. 

On the board side, it displays the two dispenser components for the board at the top as well as two button to save and upload a txt file containing information on the board. It will then use the board component to display the board on the screen. At the bottom of the board it will display the two trigger buttons plus a speed slider to control how quickly the marble falls down the board while in play   