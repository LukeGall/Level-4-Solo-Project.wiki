# slotPipe
This pipe is used only for the Interactive Tutorial page, which gets given a Stage and a slot Pos and then returns a boolean if this slot should get highlighted during this State.

It uses a switch based on the state. Most states don't have any highlighting so return false, some only have a single position to check if this has been the one given. For some states it will test if the given position is contained in a "casePos" array in which is checks if this position should be highlighted during this state. This is used for cases when multiple positions should be highlighted  