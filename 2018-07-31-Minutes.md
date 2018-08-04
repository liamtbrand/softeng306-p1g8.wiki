# Today's Agenda:

## What has already been done

- Greedy implementation that takes a task graph and outputs a valid schedule (not optimal) (**Robert**).
- A* with TERRIBLE memory usage (does create optimal solution however), has BASIC performance tests (**James**).
- Structures in place for task graphs/tasks/dependencies.
- I/O has been done (**James**), with thorough tests. Can (?) run through entire dataset without crashing.
- **(For the above three, MORE tests need to be written).**
- Basic interfaces for the ALGORITHM written up (**James**).
- Little bit about Visualisation Design (wiki page up) (**Cyrus**).

***

-EXPLANATIONS (From Robert and James)
Notes:
Edit 'greedy' algorithm to be able to take partial schedules. (Robert)

Make code more reasonable (James and everyone)
Triple nested loops, unintuitive loop counters, etc.

***

## What needs to be done for Basic Impl. 
Molly emailing to inquire into whether we need to return optimal schedule (will determine whether we need to do branch-and-bound).

### TO DO:
- CLI
- More tests (I/O, checking valid solution for Robert's greedy algorithm, with edge cases)
- Branch-and-Bound (possibly, dependent on above note with lecturer) 
- Refine Robert's greedy algorithm using pre-computed path lengths 
- Add COMMENTS and TESTS (need good documentation)
- MAKE A NEW MEETING TIME FOR THIS WEEK

### Who's doing what:
- Molly is on Branch-and-Bound and Visualisation Design
- Robert is on greedy algorithm using pre-computed path lengths 
- Liam is on CLI and bolstering test suite (CLI done by MONDAY (please))
- Cyrus is on bolstering test suite and helping Molly with Branch-and-Bound
- Everyone; **MAKE MORE VERBOSE COMMENTS/DOCUMENTATION** in current code
- Robert is on minimum heuristics 
- James is on Schedule Storage

***

## What needs to be done for Final Impl:
- Visualisation
- Parallelisation
- system for generating children of partial solutions
- Schedule storage
- Heuristics
- Greedy Algorithm cut-and-paste into A* (Partial schedule as input for greedy algorithm)

- Testing and cleanup

## Who's doing what

***

## Algorithm Implementation Discussion and Finalisation





