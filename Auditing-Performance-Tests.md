### Test conditions

Let's use a new entity, `TestActivity`, whose structure resembles that of `WorkActivity`, and which is audited.
`TestActivity` has only persistent properties. There are 67 of them and all are audited.

### Results

*Note*: 1E9 in nanoseconds = 1 second.

#### Test 1.1: save new entity without auditing

This test measures baseline time `T1.1`.

1. 1 thread, 1 operation per thread, 30 warmup iters, 100 iters.

```
[WARMUP] Save time statistics:
  Mean: 1.9915088336666667E8 ns
  Standard deviation: 4.618658471510797E7 ns
  Min: 1.53351755E8 ns
  Max: 3.51975501E8 ns
  10th percentile: 1.575736748E8 ns
  50th percentile: 1.89615115E8 ns
  90th percentile: 2.677326732E8 ns
```

```
Save time statistics:
  Mean: 1.5684820404000002E8 ns
  Standard deviation: 3.737117102968479E7 ns
  Min: 1.17970991E8 ns
  Max: 2.91448251E8 ns
  10th percentile: 1.235386875E8 ns
  50th percentile: 1.43060434E8 ns
  90th percentile: 2.2437731730000004E8 ns
```

#### Test 1.2: save new entity with auditing

This test measures time `T1.2`.

1. 1 thread, 1 op/thread, 5 warmup iters, 20 iters.
   The number of iterations is reduced because enabling auditing increases the number of saves for
   each operation: audited entity (1) + audit-entity (1) + audit-props (67).

```
[WARMUP] Save time statistics:
  Mean: 1.31754327668E10 ns
  Standard deviation: 5.4086300076971E8 ns
  Min: 1.2553307666E10 ns
  Max: 1.3820523039E10 ns
  10th percentile: 1.2553307666E10 ns
  50th percentile: 1.3274559679E10 ns
  90th percentile: 1.3820523039E10 ns
```

```
Save time statistics:
  Mean: 1.229745189235E10 ns
  Standard deviation: 4.055448593768059E8 ns
  Min: 1.1749067391E10 ns
  Max: 1.3637619925E10 ns
  10th percentile: 1.18366498917E10 ns
  50th percentile: 1.22778332715E10 ns
  90th percentile: 1.27702671289E10 ns
```

`T1.2` is ~78 times slower than `T1.1`.

#### Test 1.3: save new entity with auditing, without audit-props

This test measures time `T1.3`.

1. 1 thread, 1 op/thread, 30 warmup iters, 100 iters.

```
[WARMUP] Save time statistics:
  Mean: 4.987132896E8 ns
  Standard deviation: 1.2549573887492329E8 ns
  Min: 3.55831606E8 ns
  Max: 7.94750852E8 ns
  10th percentile: 3.63876391E8 ns
  50th percentile: 4.972453245E8 ns
  90th percentile: 7.054543405E8 ns
```

```
Save time statistics:
  Mean: 3.8875159972E8 ns
  Standard deviation: 1.2312170626883343E8 ns
  Min: 2.65888855E8 ns
  Max: 8.95171218E8 ns
  10th percentile: 2.833634818E8 ns
  50th percentile: 3.397568415E8 ns
  90th percentile: 5.945943302E8 ns
```

* `T1.3` is ~2.5 times slower than `T1.1`.
* `T1.3` is ~31 times faster than `T1.2`.

#### Test 1.4: save new entity with auditing, batch insert audit-props

This test measures time `T1.4`.

For each audit-entity, audit-prop records are inserted in batches (a single batch since there are
only 67 of them) instead of one-by-one.

1. 1 thread, 1 op/thread, 30 warmup iters, 100 iters.

```
[WARMUP] Save time statistics:
  Mean: 1.1290954531333334E9 ns
  Standard deviation: 1.7118150794885808E8 ns
  Min: 9.74989659E8 ns
  Max: 1.808951392E9 ns
  10th percentile: 9.835894485E8 ns
  50th percentile: 1.0891136E9 ns
  90th percentile: 1.3324465727E9 ns
```

```
Save time statistics:
  Mean: 1.03726587255E9 ns
  Standard deviation: 1.0174591872045287E8 ns
  Min: 9.22034649E8 ns
  Max: 1.323541895E9 ns
  10th percentile: 9.484627742E8 ns
  50th percentile: 9.92333474E8 ns
  90th percentile: 1.2042379738000002E9 ns
```

* `T1.4` is ~6.6 times slower than `T1.1`.
* `T1.4` is ~11 times faster than `T1.2`.
* `T1.4` is ~2.6 slower times slower than `T1.3`.

