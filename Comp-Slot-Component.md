# Comp Slot Component
## Component
### Properties
* @Input compSlot - The `CompSlot` object that is passed to the component to gain access to it's piece property
* @Input x - The x coordinate of this slot
* @Input y - The y coordinate of this slot
* @Input marble - The current in play marble of the board
* @Output slotClicked - An EventEmitter sending a Pos object back up when this slot is clicked

### isMarbleFall
A function used to work out if a marble is over this CompSlot without the component holding a board piece so therefore 'falling'

## Template
This component is covered by a full body div that contains the click function used to emit this slots position to it's parent component. Within this slot we have a simple check to display the piece component if this slot contains a piece. If not it will check if a marble is over this slot, if so it will display the svg icon for the coloured marble 'falling'. This will give the user an idea where the marble is at all time during it's time in play.