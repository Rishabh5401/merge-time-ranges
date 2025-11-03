# Merge Time Ranges

This Node.js module merges discontinuous time ranges within a given threshold.

## Usage

```bash
node test.js

Example 1

const module = require('./Interview_Q.js')
const ranges = [
  [1000, 2000],
  [2500, 4000],
  [3900, 4100],
  [8000, 9000],
  [9050, 9500]
];
const threshold = 200;

console.log(module.mergeTimeRanges(ranges, threshold));
Expected Output:

[
  [1000, 2000],
  [2500, 4100],
  [8000, 9500]
]
Example 2

const module = require('./Interview_Q.js')
const ranges = [
  [0, 10],
  [15, 20],
  [25, 30]
];
const threshold = 4;

console.log(module.mergeTimeRanges(ranges, threshold));
Expected Output:

[
  [0, 10],
  [15, 20],
  [25, 30]
]
Example 3

const module = require('./Interview_Q.js')
const ranges = [
  [0, 10],
  [12, 15],
  [17, 25],
  [27, 35]
];
const threshold = 3;

console.log(module.mergeTimeRanges(ranges, threshold));
Expected Output:

[
  [0, 35]
]
