### Definition
A block represents a controllable piece of Puyos (referred to as segments of the block). A block should be a function exported from the `blocks` constant in `blocks.js`, taking two arguments: `colors`, and `rot`.

- `colors` should be an array of color values passed to the block,

- `rot` should be the rotational value of the block, representing 1 step counter-clockwise from the bottom of the 'root' of the block

A block should return an array containing it's segments. Each segment should be another array containing 3 elements for `relative x`, `relative y`, and `color`. The first element of the return value should be the 'root' segment, with an x and y of 0. All other blocks then branch off from the root at a relative x and y position.

### Example
The basic block of PuyoPuyo has two segments. The implementation of the basic block is as follows:
```javascript
export const blocks = {

    basic: (colors, rot) => {
        if (rot % 2 == 0) {
            return [[0, 0, colors[0]], [0, rot-1, colors[1]]]
        } else {
            return [[0, 0, colors[0]], [rot-2, 0, colors[1]]]
        }
    },
    ...
}
```

We take in `colors` and `rot`, and return an array of 2 segments: `[0, 0, colors[0]]`, the root segment, followed by a relevant segment based on it's rotation (either `[0, rot-1, colors[1]]` or `[rot-2, 0, colors[1]]`). The result will look like:
![](https://user-images.githubusercontent.com/33574023/59153402-8979fa00-8a50-11e9-973a-574395ff35e5.png)