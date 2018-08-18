# Description
Implementation of `Algorithm` interface that produces good but not always optimal complete schedules. This algorithm has relatively low memory usage and is sufficiently fast on small to medium-sized graphs without any additional optimizations. Larger graphs take significantly longer to compute using this algorithm.

# Purpose
This algorithm was designed and implemented as a platform for optimization and improvement. It was the first algorithm implemented that reliably returned an optimal schedule.

# Implementation
The branch and bound algorithm is recursive and carries out a depth-first search on the solution tree. The greedy algorithm was utilised when deciding which solutions to search first. Once a complete solution is found, the algorithm bounds back up the tree and branches in a different direction until either a better complete solution is found or the solution is found to be worse than one already found.