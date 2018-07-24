# Architectural Design

![DataFlow Diagram](https://github.com/liamtbrand/softeng306-p1g8/wiki/DataFlow%20Diagram.jpg)

## Topics

### Modules

- DOTFile
  - Module to read TaskGraph objects into memory from DOT files.
- TaskGraph
  - Framework to create immutable representations of Task Graphs.

## Interfaces / Contracts
### DOT File Reader
* readDOTFile(Path path): TaskGraph

### DOT File Writer
* writeDOTFile(Path path, TaskGraph graph, Schedule schedule): void

### Algorithm
* produceCompleteSchedule(TaskGraph graph, int numberOfProcessors): Schedule
* setMonitor(RuntimeMonitor monitor): void

### RuntimeMonitor
This component listens to the Algorithm and get updates as the algorithm progresses.

* updateBestSchedule(Schedule optimalSchedule): void
* logMessage(String msg): void
* Whatever else is needed

### TaskGraph
TaskGraph is an immutable representation of the DAG, including the weight annotations.

* getRoots(): Collection<Task>

Returns all tasks that do not have any dependents.

* getAll(): List<Task> //In topological order

Returns a list of all tasks.

### Task
Represents a single task in the DAG, with a weight, name and dependencies.

* getName(): String
* getChildren(): Collection<Dependency>
* getCost(): int

### Dependency
Represents a data dependency between two tasks, and a communication cost.

* getChild(): Task
* getParent(): Task
* getRemoteCost(): int

### Schedule
Represents an allocation of tasks to different processors.

* getNumberOfProcessors(): int
* getTasksOnProcessor(int processor): List<Tasks>