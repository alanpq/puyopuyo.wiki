### Definition
Rotation tests are defined in `rotTests` in `utils.js`. Each value should be a function which returns an array of offsets to be applied to the block, which are sequentially tested when placing a block at a given rotation. Each `rotTest` function should be named after it's corresponding `blocks` function, and accepts the parameter:
 - `newRot`, the rotation the block is being tested for

It should store an array of test arrays whose indices correspond to each rotation of the block. The first element of each test array should contain no offset (i.e. a value of `[0, 0]`), followed by each required offset.

### Example
The `basic` rotation test function is as follows:
```javascript
const rotTests = {
  basic: (newRot) => {
    const tests = [
      [ [0, 0], [0, 1] ],         // Rotation 0, index 0
      [ [0, 0], [1, 0], [0, 1] ], // Rotation 1, index 1
      [ [0, 0] ],                 // Rotation 2, index 2
      [ [0, 0], [-1, 0], [0, 1] ] // Rotation 3, index 3
    ]

    return tests[newRot];         // Returned to the board
  } 
}
```

If passed a `newRot` of `1`, it will return `[ [0, 0], [1, 0], [0, 1] ]`. These values are then added to the position of each cell returned by the block function. If this rotation cannot be placed, the board will then read the next element of the test array and add that offset to the block. This is repeated until a valid offset at which to place the block is found, or there are no more tests. For `rot` of `1`, the process looks like this:

Red indicates a block in an invalid position, green indicates a success, filled orange is the root cell
![rotTest fail](https://user-images.githubusercontent.com/33574023/59161662-95f86400-8add-11e9-8220-5ec68a4e2bc5.png)
![rotTest succeed](https://user-images.githubusercontent.com/33574023/59161663-97c22780-8add-11e9-869d-8d50f4d62d0c.png)

As defined in `tests[1]`, all cells first have an offset of `[0, 0]`. This fails, and so next have an offset of `[1, 0]` applied to them. All cells (including the root cell shown in orange) are checked to be in a valid location by the board, and when this succeeds, we stop testing