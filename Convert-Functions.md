# Convert Functions

## slotsToString
This function takes a 2D array of slots and returns its string representation. Each slot will get turned into either ',' or '.' for Pins and Component slots. Every slot is separated via a space with each row being separated by a newline. If the slot contains a piece then it is given a character 'R', 'B' etc. If the piece has a direction then either 'r' or 'l' is appended to it. Once every slot has been converted it will be returned as this string.

## parseSlotString
This function creates a new 2D array of slots and then goes through every slots, checking which slot or piece it represents, making sure to add the correct position element to each new slot.