# boardPiece
This abstract class is used to represent the various pieces that can be placed onto the board component. 

## Properties
* imgLink - The link to it the pieces SVG icon
* imgBlueMarble - The link to the SVG where the component is holding a blue marble
* imgRedMarble - The link to the SVG where the component is holding a red marble
* position - The position of the piece
* type - A enum representing the type of the piece so it can easily be used in switch statements
* locked - A boolean to indicate if the piece is locked, so it can't be edited
* info - A string which will be used to display a tooltip when a user hovers over the button to select the board piece

## ProcessMarble
When a piece processes a marble it will make the changes to the marble given but then make a new 'Marble' object with these properties, before returning itself if it changed and the new marble in an array. By returning a new Marble instance, it makes sure that the inPlay marble property of the board class works with 'immutable' marbles such that the 'onPush' change detection strategy works.

# Bit piece
This piece extends the BoardPiece abstract class and contains it's required assets and information. When it processes a marble it will send the marble in the opposite direction to where the Bit is facing and then switch the Bit's direction. Changing it's state after it has processed a marble lets the Bit 'save' state

# Crossover piece
This piece extends the abstract class and contains it's required assets and information. When it processes a marble it sends the marble in the direction it is already going.

# GearBit piece
This piece extends the abstract class and contains it's required assets and information. When it processes a marble it has the same logic as Bit piece, so it sends the marble in the opposite direction and then will change the direction the GearBit is pointing.

This piece also contains an array of 'joins' containing a number for every Gear connection it has.
* 1 = Gear to the left
* 2 = Gear above
* 3 = Gear to the right
* 4 = Gear below
The array can contain a combination of these number to indicated possible Gear connections

# Gear piece
This piece extends the abstract class and contains it's required assets and information. It can't process a marble so it changes it's direction to stopped and gives the marble an incorrect position. 

# Interceptor piece
This piece extends the abstract class and contains it's required assets and information. This piece processes the marble by stopping the marble and making it's direction stopped.

# Ramp piece
This piece extends the abstract class and contains it's required assets and information. This piece will send the marble in the direction the ramp piece is facing. 