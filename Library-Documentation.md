### module.exports

##### Procedure

See [Procedure](#procedure-1).

##### ProgramMap

See [ProgramMap](#programmap-1).

##### Enemy

See [Enemy](#enemy-1).

##### createMap(str)

See [ProgramMap.fromString()](#programmapfromstringprogram).

##### createProcedure(str)

Creates a new procedure (i.e runnable program) from a map string. Returns a [Procedure](#procedure-1).

##### run(str[, input])

Runs the Swordio map string provided, with the input specified. Returns the program output.

##### cells

An object containing two properties: `names` and `classes`. `names` is a mapping of cell characters to class names, while `classes` is a mapping of class names to [Cell](#cell)s. To add a new cell type, add properties to both of these objects.

##### enemies

An object containing enemies. Contains a mapping of enemy characters to enemy behavior objects. Enemy behavior objects contain three functions: `spawn(enemy, map)`, `encounter()`, and `run(enemy, map`). `spawn` is run when an enemy is first spawned, `encounter` is run before an enemy encounters a cell, and `run` is run when the enemy enters the castle.

### Procedure

##### Procedure.prototype.constructor(map)

Creates a new procedure from the [ProgramMap](#programmap-1) provided.

##### Procedure.prototype.run([input[, onOutput]])

Runs the procedure with the provided input, and returns output. Additionally, `onOutput` can be used to provide a function which will be called immediately after anything is output, with the text as the first parameter.

### ProgramMap

##### ProgramMap.prototype.constructor(cells, defs)

Creates a new map using the provided 2D character array, `cells`, to create the cell objects, and and the character array `defs` to define enemy spawning positions.

##### ProgramMap.prototype.tick()

Updates all enemies, checks to see if all enemies are dead (and if so, sets `this.running` to false), and spawns a new enemy on every second invocation, while the program is running.

##### ProgramMap.prototype.get(x, y)

Returns the [Cell](#Cell) at position `(x, y)`, accounting for position offsets (i.e to allow map resizing).

##### ProgramMap.prototype.set(x, y, char)

Sets the cell at position `(x, y)` to the type of cell specified by `char`. Accounts for position offsets (i.e to allow map resizing).

##### ProgramMap.prototype.setCell(x, y, cell)

Sets the cell at position `(x, y)` to the [Cell](#Cell) provided. Also accounts for position offsets (i.e to allow map resizing).

##### ProgramMap.prototype.expand(expand)

Expands the map the amount specified by the object `expand`, with the properties `left`, `right`, `top` and `bottom`. Each property should contain a non-negative integer specifying how much to expand in that direction.

##### ProgramMap.fromString(program)

Returns a [ProgramMap](#programmap-1) created from the map string provided. The first line should be column definitions, while the remaining lines are each map row. Rows are separated by line feeds (`\n`), carriage returns (`\r`) are removed.

### Enemy

##### Enemy.prototype.constructor(map, type, x, y)

Creates a new enemy on the [ProgramMap](#programmap-1) provided, with the type specified by the character `type`, spawning at the position `(x, y)`.

##### Enemy.prototype.tick()

Updates the enemy by encountering the next cell, if applicable, or running its task and then killing itself when entering the castle.

##### Enemy.prototype.kill()

Sets `this.isAlive` to false.

### Cell

##### Cell.prototype.constructor(map)

Creates a cell that belongs to the [ProgramMap](#programmap-1) provided.

Each specific cell type subclasses the Cell class.

##### Cell.prototype.encounter(enemy, vector)

Runs the cell-specific task when an [Enemy](#enemy-1) 'encounters' a cell. `vector` is an object containing the direction that the enemy is currently moving, with properties `x` and `y`.

##### Cell.type

A string containing the character that represents the cell.