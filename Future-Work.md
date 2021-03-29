# Future Work Ideas
## Add Custom Board layouts
Currently all boards follow the physical version, users could have the ability to edit the layout by placing different dispensers, flippers and editing the board size or have different sets they can choose. Work for this has been started on the 'CustomBoardLayouts' branch but has been left for future work

Would need to 
* Add new 'Slot' classes for dispenser and flipper that could then fit in the boards slot array - done
* Update puzzles currently stored on the server to include these new types
* Update the convert feature to include these new slots
* Add an 'edit mode' to the plain board component that would then let you add new slots etc

## Full Gravity Simulation
Could add gravity simulation as like the 'Turing Tumble Simulation', would likely use matterjs for the simulation.

## Program efficiency
Try to make the program more efficient 

* Reduce DOM size by improving HTML and component size
* Reduce initial load of the home page by splitting site into modules 
* Use Lighthouse to find issues and fix them

## Fix issues
* Make the site responsive on a mobile device
* Use bootstrap to make the site fully responsive on desktop

## Improve Home page
Add more information and make it more eye catching, maybe add animations of boards in play

## Interactive tutorial
Add a new page where it is an interactive tutorial where users can play through a board or puzzle with prompts on how to play the game and how pieces work

## Puzzle Environment Improvements
Add new features to improve the online puzzle environment including 
* Comments and puzzle ratings
* User page where people can edit or delete their previous puzzles
* More custom filters

  