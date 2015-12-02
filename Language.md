Swordio is a programming language based around enemy movements on a map. This document describes map and enemy behaviour, as well as tile types.

## The Map

Your program takes place on a map, made out of tiles. Each tile is made up of a single character, with rows separated by newlines. The top row of this map defines enemy types, while the remaining rows are where your instructions are placed.

The program runs as a loop, where every iteration is called a 'tick'. On every second tick, a new enemy is spawned on the instruction row. This enemy has a 'type' property, which is dependent on the instruction type that the enemy spawned on. Spawning takes place from left to right, and then wraps. That is, on the first tick, an enemy is spawned in the top left cell, on the third tick in the top second-left cell, etc.

Each enemy has a direction which is, by default, downwards. Every tick, the enemy will 'look' in the cell in front of the enemy, in order to determine what action to take. This does not happen in the initial tick when the enemy is spawned (spawning takes place after ticking).

If an enemy reaches the bottom of the map, it will 'enter the castle'. This means that a certain action will be executed, depending on the type of enemy. After this action has been executed, the enemy is killed (i.e it disappears from the map and does not interact with anything anymore). If there are no more enemies on the map, as checked at the end of each tick, the program will terminate.

Enemies also carry a stack of numbers. This stack enables you to move information, and can also be used by enemies when they enter the castle.

The map is technically infinite - this means that if a cell is pushed or placed off the map, the map will simply expand to fit. The same behaviour applies for enemies, except for the bottom of the map, as this is the location of the castle.

It is worth noting that two enemies _can_ be in the same tile at once. However, this should be avoided, as enemy tick order should not be relied on.

## Tile Types

The following table describes each tile type. Unknown tiles will simply behave like grass.

Name | Character | When encountered by enemy
-----|-----------|------------
Grass | ` ` (space) | The enemy will move forward into this cell.
Shield | `0` | The enemy will wait a certain number of cells, determined by the value of the tile on the other side of this tile, minus 32, which will be decremented every time. After this, the shield will be replaced with grass.
Rock | `B` | Causes the enemy to wait while the cell is in front of the enemy.
Sword | `1` | Kills the enemy. This will only happen the number of times determined by the ASCII value of the tile on the other side of this tile, minus 32, which will be decremented every time. When this value is 0, the sword will be replaced with grass.
Acid | `U` | Instantly kills the enemy.
Back deflector | `\` | Changes an enemies direction - from top to right, bottom to left, and vice versa.
Forward deflector | `/` | Same as back deflector, but top to left and bottom to right.
Flimsy back deflector | `(` | Same as back deflector, however only works a certain number of times, with the same behaviour as the sword.
Flimsy forward deflector | `)` | Same as flimsy back deflector, however as a forward deflector instead.
Trampoline | `=` | Causes the enemy to skip forward a certain number of cells, determined by the ASCII value of the tile on the other side of this tile, minus 32. The skip number is excluding the trampoline itself.
Weak trampoline | `~` | Behaves like the trampoline, but each time it is interacted with, the jump distance decreases. When the jump distance reaches 0, the trampoline is replaced with grass.
Load | `V` | Loads (pushes) a value onto the enemies stack. The value is determined by the ASCII value of the tile on the other side of this tile, minus 32. The enemy is then moved to the opposite tile.
Unload | `^` | Takes off (pops) the top-most value on the enemies stack and places it in the enemies current location. The enemy is then moved forwards.
Peek | `.` | Places the value of the top-most item on the enemies stack in the enemies current location, without popping it. The enemy is then moved forwards.
Push | `>` | Pushes all cells on the opposite side of this tile from the enemy, stopping when grass is encountered. Any enemies in the line will also be moved. The new empty space will be filled with grass, and the enemy will be moved to it.
Pull | `<` | Pulls all cells on the opposite side of this tile from the enemy, stopping when grass is encountered. The closest cell will be destroyed. Any enemies in the line will also be moved. The enemy will then be moved forwards.
Shave | `-` | Decrements the ASCII value of the enemy by 1. If the value is now < 32, the enemy is killed.
Grow | `+` | Increments the ASCII value of the enemy by 1.
Morph | `*` | Changes the enemy to have the same type as the tile on the other side of this tile.
Ninja | `J` | Compares the enemies value with the ASCII value of the tile on the other side of this tile. If the enemy has a greater value, it is moved to the opposite tile. Otherwise, it is killed.
Peaceful Ninja | `N` | Allows enemies to pass through a certain number of times, determined by the ASCII value of the tile on the opposite side of this tile. After this amount of times, any enemies will be killed.
Sensei | `X` | Compares the enemies value with the ASCII value of the tile on the opposite side of this tile. If the values are the same, the enemy can move to the opposite tile. Otherwise, it is killed.
Pirate | `G` | Compares the top item on the enemies stack with the ASCII value of the tile on the opposite side of this tile. If the enemy has a greater value, it is moved to the opposite cell. Otherwise, it is killed.
Captain | `W` | Compares the top item on the enemies stack with the ASCII value of the tile on the opposite side of this tile. If the enemy has the same value, it is moved to the opposite tile.
Gate | `:` | Forces the enemy to wait, until all other gates with the same value in the opposite tile are occupied. After this, the enemy will be moved to the opposite tile.
Accountant | `C` | Places the number of items in the enemies stack, plus 32, onto the tile where the enemy is located. The enemy then moves forwards as usual.
Add | `A` | Pops the top alue from the enemies stack, adds it to the value of the tile opposite to the enemy, and places it in the enemies current location. The enemy is then moved to the opposite tile.
Subtract | `S` | Pops the top value from the enemies stack, subtracts the value of the tile opposite to the enemy from it, adds 32, and places it in the enemies current location. The enemy is then moved to the opposite tile.
Multiply | `M` | Pops the top value from the enemies stack, multiplies it by the value of the tile opposite to the enemy from it minus 32, and places it in the enemies current location. The enemy is then moved to the opposite tile.
Divide | `D` | Pops the top value from the enemies stack, divides it by the value of the tile opposite to the enemy from it minus 32, and places it in the enemies current location. The enemy is then moved to the opposite tile.
Sine | `!` | Pops the top value from the enemies stack, finds the result of `sin(value)`, and places it in the enemies current location. The enemy is then moved forwards.
Cosine | `@` | Pops the top value from the enemies stack, finds the result of `cos(value)`, and places it in the enemies current location. The enemy is then moved forwards.
Tangent | `#` | Pops the top value from the enemies stack, finds the result of `tan(value)`, and places it in the enemies current location. The enemy is then moved forwards.
Arcsine | `$` | Pops the top value from the enemies stack, finds the result of `asin(value)`, and places it in the enemies current location. The enemy is then moved forwards.
Arcosine | `%` | Pops the top value from the enemies stack, finds the result of `acos(value)`, and places it in the enemies current location. The enemy is then moved forwards.
Arctangent | `&` | Pops the top value from the enemies stack, finds the result of `atan(value)`, and places it in the enemies current location. The enemy is then moved forwards.
Nuclear Bomb | `?` | Annihilates all enemies currently on the map, thus ending the program.

## Enemy Types

Enemy types determine the behaviour of enemies when they are spawned, when they move (for some), and when they enter the castle. It is worth noting that enemies with a type that is not implemented will simply behave as a 'dummy' enemy (that is, they won't contain anything in their stack on spawning, will move forward normally, and will do nothing when entering the castle).

Enemy types are implementation-specific - that is, different interpreters may have a different set of enemy types.

The 'official' Javascript interpreter currently has the following types implemented:

Name | Character | Behaviour
-----|-----------|----------
Print ASCII | `a` | When entering the castle, adds 32 to each number in the enemies stack, and then prints them in order from bottom to top.
Print Number | `b` | When entering the castle, prints each item in the enemies stack as a number separated by spaces, in order from bottom to top.
ASCII Input | `c` | Contains the given input as ASCII values in the stack minus 32 when spawned, where the first character is the bottom-most number, and the last character is the top-most number. Does nothing when entering the castle.
Number Input | `d` | Contains the given numerical inputs as values in the stack when spawned, where the first input is the bottom-most number, and the last input is the top-most number. Does nothing when entering the castle.
Random | `e` | Contains a random number between 0 and 1 in the stack when spawned. Does nothing when entering the castle.
Pi | `f` | Contains $\pi$ in the stack when spawned. Does nothing when entering the castle.
E | `g` | Contains $e$ in the stack when spawned. Does nothing when entering the castle.
Phi | `h` | Contains $\phi$ (the golden ratio) as the only item in the stack. Does nothing when entering the castle.
Dummy | `i` | Contains nothing on spawn, does nothing when entering the castle.
Destructor | `j` | Replaces any cell in its path with grass before interacting with it. Does nothing when entering the castle.