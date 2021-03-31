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
This function is responsible for dealing with the logic of the marble going down the board while in play. It first gets the `inPlayMarble` and checks that it is within the bounds of play using the `marbleInBounds` function and hasn't been intercepted. If true it will get the current slot that the marble is over using its position values. If this slot is a `CompSlot` it will then get the piece it holds and call it's `processMarble` function this function returns the new marble to update and if the piece changes as well. If the piece returned by the process marble isn't null (so has been changed) then it will set the new piece as well as the new marble. By getting new marbles and pieces it keeps the slot piece as 'immutable' and helps with the change detection. If the piece the marble has gone through was a `GearBit` then it will also call the `gearSpin` function. It will finally check that if the marble goes of the side of the board, it will reset these positions to mimic the behaviour in the physical Turing Tumble game where there is walls to stop the marble going to far to the left or right.

If the `CompSlot` has no piece or the marble reaches a `Pin` then the marble will fall.

If the marble is out of bounds but doesn't have a stopped direction then it will call the `workOutFlipperColour` function which will collect the marble and trigger the next marble.

## marbleInBounds
A condition to check the marble is within the play bounds of the board

## marbleFall
A function that resets the `inPlayMarble` and pauses execution

## workOutFlipperColour
A function which takes a `Marble` and works out which new marbles it will release. It first checks if the marble is on the last possible `CompSlot` piece, which is on the last row in the centre, it will then process this marble using that piece. It will check the y position of the marble and release a blue or red marble accordingly. It will update the `collectMarbles` list by calling the `updateList` function

## updateList
This function updates the list of `MarblePair` held by the board. If the last marble pair is the same colour as the one just collected it will update this lists number. If not it will add a new Pair to the list of the marble colour collected. 

## getSetOfJoining
This function uses a breadth first style search approach to find all the connected `GearBit` pieces and return this set. It has a `setVisited` parameter which stores the list of positions it has visited it uses a string to ensure that the JS set can't compare the objects added as adding the `Pos` object, which is used to represent the positions of pieces, doesn't detect the same objects added as JS defines all objects as unique unless pointing at the same location and you can not add a equals method like in Java. 

It gets the x and y position of the piece and then gets the slot it represents. If this slot isn't null and contains a `Gear` or `GearBit` piece it will add the `GearBit` object to the `acceptedSet` and then for every connecting location it will call `getSetOfJoining` recursively if it isn't in the visited set.

## gearSpin
This function first uses `getSetOfJoinging` to get the set of `GearBit`s that are all connected together. It starts by going for each piece in the set but firstly gets the direction of the first GearBit in the set and stores this value. After the first piece it will then go through the rest of the pieces and switch the direction of any GearBit if it doesn't match the first reached piece.

## clickPiece
This function is called from the slot that gets clicked, it gets the position of this slot. It returns a boolean `changed` if the slot had it's piece changed. If the marble is intercepted it will first reset the inPlayMarble to ensure that an intercepted marble can't get given a new piece where it is currently positioned on the board. If we are clicking a slot that contains a piece then we work out the opposite direction for when we need to just change this piece's direction. It then uses a private function 'getNewPiece' to get a new Piece object based on the currently 'heldPiece'. 

If delete was held it checks that the slot has a piece to delete and that isn't locked, if true then it will delete this piece and set `changed` to true.

If the slot clicked was a `Pin` and the user is holding a `Gear` then it will check this slot is empty before adding this `Gear` to this slot. After adding a Gear it will make sure to call the `gearSpin` function.

Else if the slot clicked was a 'CompSlot' it checks if there isn't a piece or if the slot isn't locked and it isn't trying to replace a slot's piece with the same piece. It will set `changed` to true and add this new piece, if this piece is a Gear or GearBit then it will gearSpin in this position.

At the end of the function it will check if the piece has been changed, if it hasn't then it will call the pieces `click` function if locked otherwise will just place the newPiece in this slot (which has already had its direction flipped). If this piece was A Gear or GearBit then it should spin this piece as well.

## setExample
Gets the slots from the example object using a switch statement then sets the boards slots to the returned slots.

## getNewPiece
Takes a 'Piece', 'Direction', 'Pos' and an optional 'boolean'

This function is a switch statement that creates a piece based on the given 'oldPiece'. So if given a Ramp it will make a new Ramp, this makes a new Piece instead of just updating it in order to improve the Change Detection of the site. 

If a Gear Bit is to be made it will also work out the 'connections' of this Gear Bit, this is needed for the small white arrows of the piece when on the board. It will work out if it has Gears above, left, right or below it adding a number to a 'connections' list.    