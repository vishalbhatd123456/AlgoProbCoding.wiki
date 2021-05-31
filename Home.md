1) Merge Overlapping Intervals :

NOTE: Edge Cases and notes : 
 
1) Always the start of any particular interval will be always less than or equal to the end of the interval.
2) [1,6] & [6,7] are considered overlapping.
3) Check for empty input array cases in real interview.

PseudoCode 👍 

 input -> [[9,10], [1,2], [6,8], [4,7] , [3,5]]

STEP 1 : Sort(input)

[[1,2], [3,5], [4,7], [6,8], [9,10]];

STEP 2: Check if end >= start, if so then overlapping

[1,2] , [3,4] -> Non Overlapping
[1,2] , [2,4] -> Overlapping
[3,7], [5,9] -> Overlapping
[4,7], [9,10] -> Non Overlapping.

Unfortunately, appending this to the output 2D array cannot handle the case of multiple interval onerlaps

A better approach would be to actually append the interval to output array, and then maintain a reference to it, to handle multiple overlaps.

[[1,2]{reference} ... ]

Continue the iteration again over the output array as well.

2nd Example : [[1,2], [3,4],[4,6], [4,8],[10,15],[12,14]]

output1 : [[1,2], [3,4] => [1,2], [3,6] => [1,2] , [3,8], [10,15]] => [1,2], [3,8], [10,15]]

Stack for the last value in the 2D output array.

Performance : Time-Complexity : O(NlogN) for sorting + one traversal
Space-Complexity : O(N)

