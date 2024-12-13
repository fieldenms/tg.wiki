### Test conditions

Let's use a new entity, `TestActivity`, whose structure resembles that of `WorkActivity`, and which is audited.
`TestActivity` has only persistent properties. There are 67 of them and all are audited.

### Variations on test data

1. PK + unique index for key members.
   * Audit entity: PK on `id`, UNIQUE INDEX on (`auditedVersion`, `auditedEntity`).  
   * Audit-prop: PK on `id`, UNIQUE INDEX on (`auditEntity`, `property`).  
2. 1 + FKs.
   * Audit entity: 1 + FK on entity-typed properties.
   * Audit prop: 1 + FK on `auditEntity`.
3. 1 + indices.
4. 1 + 2 + 3.

These are referred to as `TestDataN` with `N` varying.

### Results

*Note*: 1E9 in nanoseconds = 1 second.

Interpreting results:
* `Mean [x,y]` represents an arithmetical mean on a subrange of values from `x%` to `y%`.
  The values in a range are ordered chronologically by their recorded time.
  This information can be used to estimate the effects of database operations that happened prior to
  the range start.
  For exampe, the first value in the range `[75,100]` is recorded after 75% of operations were
  performed.

#### TestData1

##### Test 1.1: save new entity without auditing

This test measures baseline time `T1.1`.

1. 1 thread, 1 concurrent task, 30 warmup iters, 100 iters.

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

2. 10 threads, 10 concurrent tasks, 30 warmup iters, 100 iters.

This test measures baseline time `T1.2`.

Total saved entities: 1300.

```
[WARMUP] Save time statistics:
  Mean: 4.658499861633336E8 ns
  Standard deviation: 1.1914279696602307E8 ns
  Min: 3.08605647E8 ns
  Max: 1.010237318E9 ns
  10th percentile: 3.682842197E8 ns
  25th percentile: 3.9464711675E8 ns
  50th percentile: 4.310022135E8 ns
  75th percentile: 5.0446443225E8 ns
  90th percentile: 5.79955315E8 ns
  Mean [0,25]:  9.6466218E8 ns
  Mean [25,50]: 9.6466218E8 ns
  Mean [50,75]: 9.6466218E8 ns
  Mean [75,100] 4.658499861633336E8 ns
```

```
Save time statistics:
  Mean: 2.9344062348300016E8 ns
  Standard deviation: 7.105534302473229E7 ns
  Min: 2.06309062E8 ns
  Max: 6.31811144E8 ns
  10th percentile: 2.282024973E8 ns
  25th percentile: 2.4135107675E8 ns
  50th percentile: 2.666915315E8 ns
  75th percentile: 3.326615715E8 ns
  90th percentile: 3.968688215E8 ns
  Mean [0,25]: 6.31811144E8 ns
  Mean [25,50]: 6.31811144E8 ns
  Mean [50,75]: 6.31811144E8 ns
  Mean [75,100]: 2.9344062348300016E8 ns
```

* `T1.2` is 1.87 times slower than `T1.1`.

##### Test 1.2: save new entity with auditing

This test measures time `T1.2`.

1. 1 thread, 1 concurrent tasks, 30 warmup iters, 100 iters.

```
[WARMUP] Save time statistics:
  Mean: 8.577101181333333E8 ns
  Standard deviation: 1.9543185050930005E8 ns
  Min: 6.47975489E8 ns
  Max: 1.506159411E9 ns
  10th percentile: 7.069433093E8 ns
  25th percentile: 7.2267449225E8 ns
  50th percentile: 7.7858537E8 ns
  75th percentile: 8.975653295E8 ns
  90th percentile: 1.1166775449E9 ns
```

```
Save time statistics:
  Mean: 7.3445700991E8 ns
  Standard deviation: 1.1355240970238604E8 ns
  Min: 5.93401213E8 ns
  Max: 1.111737372E9 ns
  10th percentile: 6.188810838E8 ns
  25th percentile: 6.5730557675E8 ns
  50th percentile: 6.9499498E8 ns
  75th percentile: 7.8875776475E8 ns
  90th percentile: 9.15425315E8 ns
```

`T1.2` is ~4.7 times slower than `T1.1`.

##### Test 1.3: save new entity with auditing, without audit-props

This test measures time `T1.3`.

1. 1 thread, 1 concurrent tasks, 30 warmup iters, 100 iters.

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
* `T1.3` is ~2 times faster than `T1.2`.

##### Test 1.4: save new entity with auditing, batch insert audit-props

This test measures time `T1.4`.

For each audit-entity, audit-prop records are inserted in batches (a single batch since there are
only 67 of them) instead of one-by-one.

1. 1 thread, 1 concurrent tasks, 30 warmup iters, 100 iters.

```
[WARMUP] Save time statistics:
  Mean: 6.627531513333334E8 ns
  Standard deviation: 2.2500942118689594E8 ns
  Min: 4.70322287E8 ns
  Max: 1.639610183E9 ns
  10th percentile: 4.824599097E8 ns
  25th percentile: 5.02445569E8 ns
  50th percentile: 6.205424825E8 ns
  75th percentile: 7.4914616925E8 ns
  90th percentile: 8.357853534E8 ns
Warmup finished.
```

```
Save time statistics:
  Mean: 4.8502605301E8 ns
  Standard deviation: 8.5904473966327E7 ns
  Min: 3.9436093E8 ns
  Max: 7.6263736E8 ns
  10th percentile: 4.23245275E8 ns
  25th percentile: 4.3527134925E8 ns
  50th percentile: 4.515445125E8 ns
  75th percentile: 4.87908608E8 ns
  90th percentile: 6.495762122E8 ns
```

* `T1.4` is ~3 times slower than `T1.1`.
* `T1.4` is ~1.5 times faster than `T1.2`.
* `T1.4` is ~1.2 times times slower than `T1.3`.


