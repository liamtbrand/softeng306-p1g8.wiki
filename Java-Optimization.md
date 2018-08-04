# Java Optimization

**DON'T OPTIMIZE UNTIL YOU HAVE PROFILED, AND ONLY WHEN YOU ARE DONE WRITING CODE**

The two main ways we will achieve non-algorithmic speedups are by avoiding pointer indirection (which are terrible for cache) and convincing Java to use [vectorised](http://prestodb.rocks/code/simd/) instructions. These two optimizations can gain two orders of magnitude in performance if done correctly.

* Have simple inner loops, so that the JVM can vectorise. (Java 8 is very bad at this, Java 9/10/11 is much better)
* Avoid complicated data structures that are used in performance critical locations. Arrays of Arrays of Arrays of Objects containing arrays is going to involve 4 pointer indirections for every read.
* Bit twidlings like replacing `*2` with `<< 1` is unhelpful and is done already by the compiler much better than humans ever could. Let the poor compiler do its job and focus on the big stuff, that is what humans are good at.