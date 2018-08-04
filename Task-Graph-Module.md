> package se306group8.scheduleoptimizer.taskgraph

Create immutable representations of TaskGraphs.

## Overview

## Topics

### Creating TaskGraphs

*class* **TaskGraphBuilder**<br>
&emsp;&emsp;`Build a TaskGraph object.`

*class* **TaskGraph**<br>
&emsp;&emsp;`An immutable representation of the DAG, including the weight annotations.`

*class* **Task**<br>
&emsp;&emsp;`An object that represents a single task in a task graph, with a weight, a name, and dependencies.`

*class* **Dependency**<br>
&emsp;&emsp;`An object that represents a dependency between two tasks in a graph, with a weight.`

### UML
![](TaskGraph%20UML.png)

### Equals
Equality testing on graphs was a needed piece of functionality for testing. Care had to be taken to make sure that the equality test did not get stuck in an infinite loop. The equality check progresses up from the point where the equals method was called to the top of the DAG, as well as down. But the chain of calls never reverses.

To speed computation reference equality checks are taken at every point and are used as an early exit from the recursion.