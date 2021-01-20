# Pin Component
## Component
### Properties 
* @Input pin - The property that holds the pin object that is passed to this component
* @Input marble - The current in play marble that can be used to display if a marble 'falls'
* @Input x - The x coordinate of this component
* @Input y - The y coordinate of this component
* @Output slotClicked - An EventEmitter that will emit the position of this component to it's parent component

### isMarbleFall
A simple function used to check if the in play marble is currently over the Pin component, used to check if it has fallen

## Template
If this Pin holds a piece then it will use the piece component to display this piece. If there is no piece to display then it will check if the current in play marble is over this component, if so it will display the required icon to show that the marble has fallen. If the marble isn't here then it will just display the Pin icon