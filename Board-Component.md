# Board Component
This component displays the virtual Turing Tumble board plus is the parent of the `collectedMarbles` component.  

## Component class

### Properties
* @Input board - This board property is given to the board so that this component can display any board given to it, be it a plain board for the main game, a puzzle board in play or a puzzle getting created. 
* @Input gapAtBottom - A simple boolean that is given to display if a gap should be left at the bottom of the board for the collectedMarbles, this is only used for the 4 example boards on the home page

### slotClicked
This function takes an event given by the @output property on the `Pin` and `CompSlot` components, it will take this event giving details of it's position and will call the board objects `click` function.

### marblePresent
A function used to check if the in play marble in currently in the position given by the x and y parameters. Used when deciding if the marble is in the last row of the board and needs to be displayed.


## Template
The board template makes use of the material grid list (https://material.angular.io/components/grid-list/overview) to space the different components into the grid shape required for the Turing Tumble board. 

It has an initial grid list used to correctly place two Unicode arrows used to show where the blue and red marbles spawn.

The main grid list loops through the slots of the board object using an `*ngFor` directive. For each slot it checks the slot name, and either place a `Pin` or a `CompSlot` component, sending the slot, coordinates of this slot and the `inPlayMarble` of the board. It has a final check for the last row of the board where there is space for the marble to fall without needing a component, this is used to ensure that the marble is always displayed to the user when in play.

The final grid list creates a blue and red line to help display the part of the board that a marble can drop in to release a new marble of that colour. 

A small gap is put at the bottom of the board to display the `collectedMarbles` component.  