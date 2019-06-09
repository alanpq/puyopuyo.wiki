### Definition

The board should have the properties:
- `map`, a 2D array of segments,
- `match`, an int defining the required length of a chain,
- `state`, any of the three [states](https://github.com/oofsauce/puyopuyo/wiki/State/) defined in `utils.js`

with methods:
- `CheckSurroundingCells(color, cells, checked_cells)`, which returns an array of cells along the same chain, to be called recursively,
- `DestroyGroups()`, which destroys any group it finds found by recursively calling `CheckSurroundingCells()` which exceeds the `match` limit,
- `EmitUpdate()`, callback method,
- `PlaceBlock(x, y, cells)`, place the cells of a block from given `x` and `y` coords by calling `SetCell()`, then triggering `SettleBoard()`,
- `SetBoardMap(map)`, sets the instance's `map` to the passed `map`,
- `SetCell(x, y, color)`, sets the color of the `x` and `y` position on `map` to the passed `color`,
- `SettleBoard()`, iterate through `map` and move blocks down if there is a space below them in the map,