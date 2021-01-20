# Board Part Components

## CollectedMarbles Component

### Properties
* @Input marbles - This component is given an array of `MarblePair` to display

### Template
This component will uses the `ngClass` directive to decide which class the div should be that displays the individual pairs in the array. This is looped over using a ngFor directive and each Pair can either be a blue circle or a red circle decided by inspecting the pair's colour property.

## Dispenser Component

### Properties 
* @Input marbleColour - This input property is a string giving the colour of the dispenser
* @Input marbles - The array of `Marble`s that will be displayed and used in the component
* @Input buttons - A simple boolean used to decide if the buttons for this dispenser should be displayed, this is false when playing a puzzle as a user shouldn't be allowed to increase the marbles available to them   
* @Output increaseMarble - An `EventEmitter` that emits the colour of the marble to increase
* @Output decreaseMarble - An `EventEmitter` that emits the colour of the marble to decrease

### Template
Using a ngClass directive based on the marbleColour property it will display the length of the marble array in coloured circle.

It will also display two material mini floating action buttons to increase and decrease the marbles.

## Flipper Component

### Properties
* @Input colour - The string input representing the colour of marbles this flipper will trigger
* @Input inPlay - The inPlay property used to disable the trigger buttons when the marble is in play
* @Output clickedFlipper - A string EventEmitter used to tell the parent property that which coloured flipper has been triggered

### Template
This template onlt contains a simple button that will call it's EventEmitter, it will be disabled if the board class is in play

## Piece Component

### Properties
* @Input piece - The BoardPiece that is passed to this component to be displayed
* @Input marble - The in play marble needed to check if this piece should display the marble icon

### needsFlip
A condition function that works out if a Ramp, Bit or GearBit piece needs it's svg icon flipped on the y axis to show that it's changed direction

### Template
The piece first checks if it is locked and will set a different background if it is. It will check if the current marble is in the same position as this piece, if so will check which colour this marble is and display the correct icon for this piece with that coloured marble. If the marble isn't in this position then it will just display the default icon for this piece, flipping it if required.

 

