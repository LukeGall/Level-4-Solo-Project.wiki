# Board Part Components

## CollectedMarbles Component
Uses 'onPush' change detection strategy to improve performance 

### Properties
* @Input marbles - This component is given an array of `MarblePair` to display

### Template
This component will uses the `ngClass` directive to decide which class the div should be that displays the individual pairs in the array. This is looped over using a ngFor directive and each Pair can either be a blue circle or a red circle decided by inspecting the pair's colour property.

## Dispenser Component
Uses 'onPush' change detection strategy to improve performance 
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
Uses 'onPush' change detection strategy to improve performance 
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
* imgLink - String image path of the piece 
* blueImgLink - String image path of the piece with a blue marble 
* redMarblePath - String image path of the piece with a red marble
* needsFlip - Boolean indicating if the piece image should be flipped
* isLocked - Boolean indicating if the piece is locked 
* Joins - Array of the 'joins' of a Gear Bit piece, indicating if it is connected to a Gear in any of the 4 directions
* hasL - Boolean if it has a connection to the left
* hasR - Boolean if it has a connection to the left
* hasU - Boolean if it has a connection above
* hasD - Boolean if it has a connection below

### ngOnChanges
This component uses 'onPush' so uses OnChanges to update various boolean properties when it detects that an input property has changed. In this case it will update the various booleans only when the piece changes

### getNeedsFlip
A condition function that works out if a Ramp, Bit or GearBit piece needs it's svg icon flipped on the y axis to show that it's changed direction

### getImg
Gets the image path of this piece

### getJoins
Gets the array of 'joins' from a Gear Bit piece and sets all the boolean properties related to it

### getMarbleImg
Gets the marble image path for a piece

### getLocked
Gets the pieces 'locked' property 

### Template
The piece first checks if it is locked and will set a different background if it is. It will check if the current marble is in the same position as this piece, if so will check which colour this marble is and display the correct icon for this piece with that coloured marble. If the marble isn't in this position then it will just display the default icon for this piece, flipping it if required.

This template makes use of a CSS Grid to overlay small Unicode arrows when a Gear Bit is connected to a Gear in any 4 directions. If connected the <div> using an ngIf will display this small arrow 

 

