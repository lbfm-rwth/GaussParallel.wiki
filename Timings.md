```
THREADS: 4
gap> n := 6000;; chopSize := 6;; q := 5;;
gap> A := RandomMat(n, n, GF(q));;
gap> prepare();; compute();; evaluate();;
Wall time  parallel execution: 33602589
CPU  time  parallel execution: 91265000
Wall time Gauss pkg execution: 118641260
Lock statistics(estimates):
acquired - 155332, contended - 5583, factor - 4%
Locks acquired and contention counters per thread:
[ [ 5, 40473, 1909 ], [ 6, 51717, 871 ], [ 7, 20885, 879 ], [ 8, 42257, 1924 ] ]

THREADS: 1
gap> n := 6000;; chopSize := 6;; q := 5;;
A := RandomMat(n, n, GF(q));;gap> 
gap> prepare();; compute();; evaluate();;
Wall time  parallel execution: 91321314
CPU  time  parallel execution: 90335000
Wall time Gauss pkg execution: 118826044
Lock statistics(estimates):
acquired - 161553, contended - 108, factor - 0%
Locks acquired and contention counters per thread:
[ [ 5, 161553, 108 ] ]
```