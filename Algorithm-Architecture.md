![](./Algorithm%20UML.png)

The algorithm system is split into several sections:
* The schedule storage system, made up of **Schedule**, **ListSchedule**, and **TreeSchedule**. These classes and interfaces make up the schedule storage classes. They are designed to hold information about partial and complete schedules and ease most of the computational work.
* The **MinimumHeuristic** and **ChildScheduleFinder** classes are modular parts of the computation process. They are designed to be fitted together and re-used for different algorithms.