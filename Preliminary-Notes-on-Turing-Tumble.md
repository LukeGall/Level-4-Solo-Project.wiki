# Basic Turing Tumble Notes

* Turing Tumble is a marble game that can build mechanical computers using various components and gears
Can help teach people how simple switches work which act as the building block to computers. Can teach logic gates, truth tables, conditionals, binary etc
* The balls act as the electricity going through a circuit board.

* The game board has two flippers, one that releases the blue marbles and one that releases the red ones.

### 6 different parts
* **Ramp** directs balls left or right depending on which way it is put in, this moves a ball along the vertical track. These are like wires in normal computing terms.
* **Crossover** lets ball paths cross over, so can cross paths that some balls may have. Crossover acts as 2 wires crossing over each other, but not touching.
* **Bit**, points left or right storing logic. These act as switches which allow the balls to change the course of the next set of electricity.
* **Interceptor** stops any more balls being released, if the ball stops, 'electricity' stops meaning it no longer runs
* **Gears** and **Gear Bits** are the components that help make the board turing complete, the bit part stores logic. Gears and gear bits let other gear bits to turn each other. Can turn gear bits above, side or below them. 
### Turing Completeness

By using gears we can send info back up the board, so we could send up to the top that a register is above a certain number i.e. for loops. This is meant to make the game board [Turing Complete](https://en.wikipedia.org/wiki/Turing_completeness). Different combinations of gear bits and bits made different logical pieces, like the latch which lets one blue left and the rest right (2 gear bits top left and bottom with a gear). Set switch lets you make all bits point in a certain direction, lets you test the direction (bit value) without changing it. Can also make a flip flop using gear and gear bits to remember info about it before it drops

