# Schedule Storage and Reconstruction
A* algorithms, and the related family run faster the more schedules they can store. We only have access to a limited amount of memory, so an important part of the optimisation will be to limit the storage of the schedule.

This document explores the levels of compression we can apply as well as the computational trade-offs that will come along with this.

## Delta Compression
Schedules are often related to each other, each child schedule will by definition differ from a parent schedule by at most one task. Therefore storing a schedule as a parent and a delta is a quick way of achieving compression, at the expense of computation time, as each query must traverse the schedule tree.

## Minimum Size
The minimum information that must be stored in the task, the processor and the parent schedule. Everything else can be calculated from this information.

The task has a maximum of 22, and the processor has a similar maximum. They will both fit into 5 bits. The parent index will have to be large enough to individually identify all stored schedules. 32 bits allows for 4 billion schedules. This leads to a minimum size of 42 bits, or ~6B. This will allow ~700 million schedules to be stored in 4GB of memory.

## Other Storage
If we are more liberal with the amount of storage that we use, then we can avoid expensive computations. Storing the lower bound is a very beneficial improvement, as this term must be queried often over the life of a schedule.

## Object size
Objects in Java have a size overhead of 12B, and should be avoided for this sort of high volume, low size storage.

## Computation
The following items are needed for lower bound and children calculation and will needed to be calculated or stored:

* start times of tasks
* end times of tasks
* first task on processor
* last task on processor
* number of tasks
* number of processors
* critical path
* idle time
* available tasks
* allocatable tasks

| Data | Size |
|---|---|
| critical path | 1 |
| idle time | 1 |
| task -> { start, end, processor } | N |
| task -> { data ready times, allocatable } | N^2 |
| processor -> { tasks } | N^2 |

These can be calculated through several passes:
1. Pass through the schedule tree populating the task to processor mappings
2. Pass through the task list in allocation order populating start-times, end-times, critical path, idle time, and available tasks
3. Pass through the available tasks populating data ready times

These three passes will likely take up the majority of the computational time.