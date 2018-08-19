# Pruning

The algorithm currently uses 3 types of pruning.

## Duplicate removal

We use a stateless system of duplicate removal; when a child schedule is generated a particular parent is chosen in a deterministic manor. If this parent does not equal the parent that was actually used, it is not explored. This avoids the need for a HashMap or other such structure.

This has the side effect of causing some trees to not generate children, even though these children might be optimal. This is alleviated by exploring the tree in such a way that the best parents (the ones that generate the most children) are visited first.

## Fork Join Fixed Order

If the schedule meets the characteristics then the order in which the tasks are explored is fixed. This fixed order may cause schedules that would be selected as the best parent to not be generated. As a result of this duplicate removal is forced to not consider parents that are formed by fixed orderings. This means that the tree is not over-pruned.

## Local Fork Join Order

As well as enforcing the fork join fixed order, the local ordering of tasks is also enforced to follow the local fork join order. This allows the algorithm to take advantage of the fork join ordering even if the whole system does not follow the ordering.