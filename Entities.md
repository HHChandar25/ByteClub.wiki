### Player

* Moves on the grid.

* Can push blocks when adjacent.

* Can hold blocks using Shift.

### PushableObject

* Can be pushed by player or command blocks.

* Cannot move diagonally.

* Collides with obstacles.

### PushablePlusBlock

* Acts as a “plus terminal” in circuits.

* Moves only when activated by yellow commands.

* Can push other blocks like a chain.

### PushableMinusBlock

* Used as minus terminal in circuits.

* Can be part of chain movement.

### CommandBlock

* Activates on a timer when circuit is complete.

* Moves blocks in a specific direction.

* Comes in colors: gray, yellow, green.

* Color determines which blocks it can move.

### Obstacle

* Static block that cannot be moved.

* Can be part of walls and boundaries.