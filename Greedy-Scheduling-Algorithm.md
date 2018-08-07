# Description
Implementation of `Algorithm` interface that produces good but not always optimal complete schedules. This algorithm has a polynomial run time and low memory usage.

# Purpose
You can use this greedy algorithm to get a nice upper-bound on a optimal schedule in a short time. 

# Implementation
The greedy algorithm starts with a topological order of tasks, tasks that can be allocated at the same time are ordered by greatest bottom level first. For each task, it is allocated to the processor that will allow it the earliest start time.