# Documentation for the Board.ts class

## Properties of class
* slots - An array of `Slot` objects which contains the rows of slots on the Turing Tumble board
* blueMarbles - The list of blue marbles currently stored in the board's dispenser that can be released 
* redMarbles - The list of red marbles currently stored in the board's dispenser that can be released
* inPlayMarble - The current `Marble` in play that is visible on the board
* collectedMarbles - A list of `MarblePair`'s which contains information on the marbles that have been collected at the bottom of the board
* boardPieces - A `Map` displaying details of the board pieces placed on the board
* heldPiece - The current `Piece` held by the user
* inPlay - A boolean conveying if the board is currently running
* intercepted - A boolean converying if the in play marble has been intercepted by an `Interceptor` 
* playLock - A boolean used to lock and unlock the play() function 
* speedInMs - The current playback speed in ms

## constructor
The constructor takes the number of marbles that will be stored in blue and red marlbles to begin with then creates the various `Pin` and `CompSlot` objects that will be stored in the Slots array, to create the default Turing Tumble board pattern.

## resetBoard
The function first clears the board off any collected marbles or in play marbles and then loops through every non-null slot and removes any piece that may be held by that slot. It clears the marbles to stop the `inPlayMarble` retaining it's position information for the next time the board is run.

## clearMarbles
Resets the `inPlayMarble` and `collectedMarbles` list.

## setHeldPiece
Sets the `heldPiece` property to the passed `Piece` 

## increaseMarble
Takes a string representing the colour of marble added by the user. It will then push this new coloured marble onto either the `blueMarbles` or `redMarbles` list

## decreaseMarble
Takes a string representing the colour of the marble to remove from either `blueMarbles` or `redMarbles`

## startMarble
Takes the colour of the marble to release from the dispenser and start the game. First checks the board isn't already in play before calling the `play()` function

## releaseMarble
Takes the colour of the marble to pop from it's associated list

## stepForward
This playback function will firstly pause execution by setting `inPlay` to false and will then call `dropMarble()` if a marble is in play

## toggle
The playback function that will either play or pause execution based on the `inPlay` value

## setSpeed
A function to set the playback speed, while keeping within the set bounds

## play
An async function which can only be entered if the `playLock` is free. It will then own this lock and first call the `sleep` function to ensure the first marble after play has been resumed or started doesn't jump to it's next position. It will then enter a while loop that calls the `dropMarble` function before waiting using the `sleep` function, this while loop terminates if the inPlayMarble becomes null or the playback is paused by the `inPlay` value

## sleep
A function that returns a promise that resolves itself after waiting for the time held in `speedInMs`

## dropMarble
This function is responsible for dealing with the logic of the marble going down the board while in play. It first gets the `inPlayMarble` and checks that it is within the bounds of play using the `marbleInBounds` function and hasn't been intercepted. If true it will get the current slot that the marble is over using its position values. If this slot is a `CompSlot` it will then get the piece it holds and call it's `processMarble` function which will move the marble down the board. If the piece the marble has gone through was a `GearBit` then it will also call the `gearSpin` function. It will finally check that if the marble goes of the side of the board, it will reset these positions to mimic the behaviour in the physical Turing Tumble game where there is walls to stop the marble going to far to the left or right.

If the `CompSlot` has no piece or the marble reaches a `Pin` then the marble will fall.

If the marble is out of bounds but doesn't have a stopped direction then it will call the `workOutFlipperColour` function which will collect the marble and trigger the next marble.

## marbleInBounds
A condition to check the marble is within the play bounds of the board

## marbleFall
A function that resets the `inPlayMarble` and pauses execution
