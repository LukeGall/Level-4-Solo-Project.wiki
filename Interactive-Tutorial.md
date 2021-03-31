# Interactive Tutorial Component
This component represents the Interactive Tutorial page, some code duplication exists for the 'Board' and 'Selection Bar' component as different HTML elements had to be edited or highlighted for the tutorial. For future work, time could be spent on streamlining this Component to reduce code reuse without massively editing the 'Board' and 'Selection Bar' components.

Users will be given a board with a prompt card at the top detailing tutorial information as well as an 'Action' prompt they must perform to progress to the next stage of the tutorial such as "Click the Ramp piece"

## Component Class
### Properties
* Board - The Board class displayed to the user
* uploadedBoard - Used to upload a configuration to the site
* state - Which Tutorial stage the user is currently on, ranging from 0 - 18
* rampsPlaced - Used in an Action check in one of the stages, details how many Ramps have been placed by a user. One of the Actions to progress is "Place x ramps" this is used to capture that requirement.
* crossoversPlaced - Used in an Action check in one of the stages, details how many Crossovers have been placed by a user. One of the Actions to progress is "Place x Crossovers" this is used to capture that requirement.
* bitPlaced - Used in an Action check in one of the stages, details how many Bits have been placed by a user. One of the Actions to progress is "Place x Bits" this is used to capture that requirement.
* gearBitsPlaced - Used in an Action check in one of the stages, details how many Gear Bits have been placed by a user. One of the Actions to progress is "Place x Gear Bits" this is used to capture that requirement.
* gearsPlaced - Used in an Action check in one of the stages, details how many Gears have been placed by a user. One of the Actions to progress is "Place x Gears" this is used to capture that requirement.
* blueTrigger - How many times a users has trigged a blue marble, used in an Action requirement.
*rampButton - This array contains the 'State' numbers that the Ramp Piece button should be visible to the user
* crossButton - The states the crossover button should be visible in
* bitButton - The states the bit button should be visible in 
* interceptorButton - The states that the interceptor button should visible in 
* gearButton - The states that the gear button should be visible in
* gearBitButton - The states that the Gear Bit button should be visible in 
* stepButton - The states the 'Step Forward' button should be visible in
* playButton - The states the 'Play / Pause' button should be visible in 
* resetBoardButton - The states the 'resetBoardButton' should be visible in 
* resetMarblesButton - The states the 'resetMarblesButton' should be visible in
* saveButton - The states the Save and Upload board buttons should be visible in

### getPartArray
Used in the selection bar part of the template to get the array for each piece type to work out when it should be visible to a user

### goBack
Go to the previous instruction, resetting counters 

### saveBoard
Save board as implemented in the plain board component but increases the state when used in state 17.

### uploadBoard
Upload Board functionality as implemented in the plain board component.

### clickedFlipper
Similar to the implementation found in the plain board but will increase the state based on certain conditions 

### setHolding
Updates the piece a user is holding but can update the state

### clearBoard
Similar to plain board component but updates the state based on state conditions 

### slotClicked
The same as the plain board component but will update state based on some conditions

### otherFunctions
Any other functions not directly mentioned follow the implementation discussed in the plain board or selection bar documentation 

## Template
The interactive tutorial page looks very similar to the plain board page but contains a prompt card at the top detailing the tutorial to the users. The prompt contains tutorial information as well as a 'Action' which when performed will progress to the next instruction. 

It contains a selection bar as before but every piece and option contains a condition on the Disabled property of the button such that the button is only useable if required for the tutorial instruction. Such as only the ramp being visible when users are asked to place ramps etc

The prompt bar contains multiple divs which act as the various instructions when the 'state' is at a certain point, from 0 - 18.

The rest of the template follows the plain-board component but acts conditions to buttons to disable them and uses the slotPipe to highlight the different slots when needed.

