# Storage

![](Storage%20UML.png)

The storage system stores the schedules as a task ID, a processor number, a lower bound and the id of the parent schedule. This is enough information to sort the schedules and reconstruct them when needed at a relatively low cost. This means that
each schedule can be stored in 8 bytes of information, giving A* a large queue in which it can store schedules.