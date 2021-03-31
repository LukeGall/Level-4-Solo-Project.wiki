# Puzzle Card Component
## Component
Uses a 'onPush' change detection strategy to improve runtime performance. 

### Properties
* @Input puzzle - Gets given the puzzle that it will display on it's card based template
* @Input index - The number given to this puzzle such that when it emits to it's parent component that it has been clicked it shall return which puzzle it was
* @Output puzzleClicked - An EventEmitter that will send to it's parent when it is selected 

### hasUserName
A simple function that checks if the puzzle contains an author 

## Template
This template uses a material accordion component to display the list of puzzle in expandable cards that can be selected to give more details on the puzzle. Each expansion card contains the title and difficulty of the puzzle on the front of the panel. Once the panel is clicked and it expands and displays a material tab group component. This tab group component gives three tabs, one giving the description of the puzzle, one showing the initial starting set up of the puzzle and the final tab giving the details of the expected output for the puzzle. This tab has a play button at the bottom which will launch the puzzle using the playPuzzle component.   