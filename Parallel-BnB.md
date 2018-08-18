# Parallel Branch and Bound

This is the default algorithm that is used with the launch argument -p n where n > 1. It produces optimal schedules by using multiple threads the max number of threads is dictated by the value of n. 

The parallelism is achieved by having multiple threads search down different paths. Each thread has access to a global [AtomicReference](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/atomic/AtomicReference.html) of the best found complete schedule. Paths are not explored if the heuristic of any partial schedule is greater or equal our current best. 

The threads are managed by a [ForkJoinPool](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ForkJoinPool.html), child schedules are "Forks" allowing us to use the ForkJoin framework. 

# Atomic Usage

Because we are working with threads Atomics are used, when setting the value of the best schedule care needs to be taken to ensure you are updating to a better schedule. This is why the [compareAndSet](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/atomic/AtomicReference.html#compareAndSet-V-V-) method is used.