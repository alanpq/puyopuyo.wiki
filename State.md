### Definition
Used to define the state of the board, so that player control can be disabled while other game functions need to run, or so that the player can interact with menus, etc.

The `state` constant defined in `utils.js` has 3 possible states:
- `0` - `DEFAULT`,  player can move this block left+right
- `1` - `SETTLING`, unresponsive while board goes through combos/falling blocks
- `2` - `PAUSE`,    generic unresponsive - used for game over screen, etc

