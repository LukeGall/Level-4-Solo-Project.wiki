# Prompt Card Component
This component is used when creating a puzzle to give details on how to proceed with creation. Uses 'onPush' change detection strategy to improve runtime performance. 

## Component
### Properties
* @Input() boardState - This property contains the an BoardState enum used for the different states when creating a puzzle

### propmtOutput
A simple function that used the boardState enum to return a string of instructions that will then be displayed to the user

## Template
This component uses a material card component to give the output of the various different instructions for the user. 