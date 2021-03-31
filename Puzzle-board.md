# Puzzle Board

## Properties
* startingSlots - The 2d array of slots that contains the pieces for starting setup of the puzzle
* solutionSlot - The pieces that are the solution set for the puzzle
* expectedResults - The `MarblePair` array that will store the expected output for the puzzle
* boardState - The enum that will determine which state the creation of the puzzle is in
* correctResults - A boolean for if the output on the board matches the expectedResults
* startingBlueMarbles - The number of blue marbles in the starting set up
* startingRedMarbles -  The number of red marbles in the starting set up
* startingPieces - A map which will be used for the number of pieces that is available for a user to place to complete the puzzle

## increaseMarble
Only increases the marbles if not playing the puzzle, if increased, it will make sure that it calls `cloneMarbles` to get the updated starting marbles list

## cloneMarbles
Clones the marbles using cloneDeep from lodash (https://lodash.com/) to make the startingMarbles match the current marbles if the puzzle is still getting made

## decreaseMarbles
Like increaseMarble, will decrease the given colour marbles if not playing the current board

## confirmedStartingSlots
If the board is currently still in the starting position, this function will go through all the pieces currently on the board and call their `lock` function, making this pieces locked from deletion or changes. It will then clone the current slots on the board and make this the startingSlots.

## confirmBoard
Sets the board state to the completed done state and then clones the solutionSlot. Makes sure the slots for the object gets set to the startingSlots before it gets sent to the server. It then resets the details on the object, like the collectedMarbles, blueMarbles etc to make sure it is ready to be played by the player.

## showAnswer
Clones the solutionSlot and sets it to the displayed slots

## resetBoard
Will firstly reset the inPlayMarble and remove the collected marbles. If the board is in the solutionMaking phase it will reset the marbles by setting them to the starting slots and resets the `boardPieces` so it doesn't over count the amount of pieces needed to complete the puzzle. If the phase is playing then it will reset the pieces to the boardPieces to the numbers set while creating the puzzles. It will also reset the marbles to their starting values as well, so users get the correct amount needed to complete the puzzles.

## clearMarble
Calls the super version found in the Board class while also resetting the blue and red marble variables.

## goBackToStarting
Goes back to the starting setup phase, setting the new phase and making the board slots go back to the starting slots.

## goBackToSolution
Goes back to the solution phase of the puzzle.

## clickPiece
During the inital starting phase this function just calls the version in the Board class.

During the solution making phase, it will call the super version and check if the piece has changed from the returned value of the function. If changed then it will check if `delete` was used, if so will increase the amount of pieces available for the piece deleted. If not delete then it will decrease the amount of pieces available for the piece placed, while resetting the collected marbles. This makes sure no impossible puzzles can be made where the expected amount is found then all the solution pieces are deleted.

If the user is currently playing the puzzle then it will again call the super function and find out if the piece has changed. If it has then it will check if the piece was deleted. If not deleted then check if a user has enough of those pieces to check, if not then it will remove the piece just placed and set changed to false. If there is a piece available then it decrease this number from the pieces available. If it did delete a piece, then it will increase the number of those pieces available.

## updateList
Call the Board version of this function then will have a check to see if the collectedMarbles equals the expectedOutput, if true will update the `correctResults` boolean

## changePieceAmount
A helper function to update the map object storing the amount of pieces available to the user 